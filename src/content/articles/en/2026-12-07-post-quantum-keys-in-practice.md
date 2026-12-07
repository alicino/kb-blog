---
title: "Practical guide: how to create post-quantum keys and migrate an environment"
description: "A step-by-step guide with OpenSSL 3.5 to generate ML-KEM and ML-DSA keys, sign files, issue post-quantum certificates, configure hybrid TLS and check whether the migration worked. Every command was actually executed, with the real output."
publishDate: 2026-12-07
author: "Alicino"
category: "Segurança"
tags: ["security", "cryptography", "post-quantum", "openssl", "ml-kem", "ml-dsa", "tls", "certificates"]
draft: false
---

<img src="/assets/img/2026-12-07-chaves-pos-quanticas-na-pratica-en-1.png" alt="Cover about creating post-quantum keys and migrating environments in practice, with OpenSSL" width="1200" height="333" />

> **Notice:** this is a preliminary study. Post-quantum cryptography is under active development, and both the standards and the tooling change frequently. Commands, sizes and recommendations here may change in future versions. Confirm the behaviour in your own environment before applying it in production.

## Why this guide exists

I wrote a post explaining [what post-quantum cryptography is and why the subject came back to the centre of the conversation](/en/articles/2026-12-05-post-quantum-cryptography). There I mentioned that a command exists to generate post-quantum keys, similar to `ssh-keygen`.

While writing that appendix, I got stuck twice. The first time was discovering that the `openssl` on my computer did none of that. The second was understanding which command does what, because documentation scattered across the internet uses three different generations of `openssl` syntax, and almost all of it is out of date.

This guide is what I wish I had found. Every command here was executed on **OpenSSL 3.5.10** before publishing, and the outputs shown are the real ones, copied from the terminal.

## First of all: the version barrier

Support for post-quantum algorithms arrived in **OpenSSL 3.5**, released in April 2025. If you are on an earlier version, none of this will work.

Confirm what you have:

```bash
openssl version
openssl list -kem-algorithms | grep -i ml-kem
openssl list -signature-algorithms | grep -iE "ml-dsa|slh-dsa"
```

### If you use macOS, pay attention

Here is the first trap, and it catches nearly everyone who develops on a Mac.

The `openssl` that ships with macOS **is not OpenSSL**. It is **LibreSSL**, a fork maintained by OpenBSD, and it ships no post-quantum algorithms at all. On my computer, the output was this:

```
LibreSSL 3.3.6
(0 post-quantum algorithms available)
```

In other words: **installing the real OpenSSL is the mandatory first step**. Three routes:

```bash
# macOS, via Homebrew
brew install openssl@3
# the executable lives at $(brew --prefix openssl@3)/bin/openssl

# Debian/Ubuntu
sudo apt install openssl    # check it is >= 3.5

# Any system, via container (the most predictable)
docker run --rm -it alpine:3.22 sh -c 'apk add openssl && sh'
```

If you use a Mac and would rather not touch the system, **the container is the smoothest route**: it always has a recent version, and you do not risk breaking anything that depends on the system's LibreSSL.

So you do not type the full path every time, a variable helps:

```bash
export OSSL=$(brew --prefix openssl@3)/bin/openssl
$OSSL version
```

## The two kinds of key, and why it confuses people

This is the point that causes the most confusion, and it is worth understanding before typing any command.

In post-quantum cryptography there are **two main algorithms**, and they do **completely different things**:

**ML-KEM** agrees on a secret key. It is the equivalent of what Diffie-Hellman does today: two parties who have never met can reach a shared secret while talking in public. You do not use an ML-KEM to prove who you are.

**ML-DSA** creates and verifies digital signatures. It is the equivalent of RSA in the authentication role: it proves a message came from whoever claims to have sent it, and that nobody altered it on the way.

The confusion is natural, because RSA did **both things**. That is why a single key pair often served to encrypt and to sign. In the new algorithms, the roles were separated, and each has its own command.

The practical rule:

- want to **agree on a secret** between two parties? Use **ML-KEM**
- want to **sign or prove authenticity**? Use **ML-DSA**

## Generating a key pair for signing (ML-DSA)

Starting with the most useful in daily work. The flow is the same as `ssh-keygen`: you generate the private key, and the public key is derived from it.

```bash
# generate the private key
openssl genpkey -algorithm ML-DSA-65 -out sign.key

# derive the public key
openssl pkey -in sign.key -pubout -out sign.pub

# inspect the contents
openssl pkey -in sign.key -text -noout
```

The private key starts like this:

```
ML-DSA-65 Private-Key:
seed:
    a3:30:a1:20:fe:76:e2:c6:86:5d:bb:01:ba:d3:94:
    11:b7:3e:68:de:70:b8:56:77:36:52:68:ef:00:94:
    ...
```

Notice there are **no numeric parameters** as in RSA, where you would see two giant primes and an exponent. ML-DSA relies on a short seed, from which everything else is derived.

### About the 65 suffix

The `65` is not the version. It is the **parameter set**, and there is a scale:

| Name | Approximate equivalence | When to use |
|---|---|---|
| ML-DSA-44 | NIST level 2 | when performance matters more |
| **ML-DSA-65** | NIST level 3 | **the balance, a good default** |
| ML-DSA-87 | NIST level 5 | maximum security, slower |

If you have no specific reason, **ML-DSA-65 is the sensible choice** and it is what I use in the examples.

## Signing and verifying a file

With the key pair ready, the cycle is the usual one: sign, then verify.

```bash
# create a test file
printf "line 1\nline 2\n" > message.txt

# sign
openssl pkeyutl -sign -inkey sign.key -rawin -in message.txt -out message.sig

# verify
openssl pkeyutl -verify -pubin -inkey sign.pub -rawin -in message.txt -sigfile message.sig
```

Verification answers:

```
Signature Verified Successfully
```

The generated signature is **3309 bytes**. Hold on to that number, because we come back to it later: it is large, and that has consequences.

### What the -rawin flag does

It is worth explaining, because this is where old tutorials go wrong.

The `-rawin` flag tells `openssl` to treat the file as the data to be signed, and not as an already computed hash. Without it, the command complains, and the error message is not obvious at all.

If you compare it with the old way of signing with RSA (`openssl dgst -sha256 -sign`), you will notice the flow changed. `pkeyutl` is the modern interface, and it works uniformly across old and new algorithms.

### Testing whether verification really detects tampering

A test worth running, because verification that accepts everything is useless. Change the file and verify again, with the **same signature**:

```bash
printf "line 1\nline 2 TAMPERED\n" > message2.txt
openssl pkeyutl -verify -pubin -inkey sign.pub -rawin -in message2.txt -sigfile message.sig
```

The output is a failure, as it should be:

```
Signature Verification Failure
209D77A5FFFF0000:error:030000EA:digital envelope routines:EVP_DigestVerify:
provider signature failure:crypto/evp/m_sigver.c:781:ML-DSA-65 digest_verify:
```

It is ugly, but it is the correct behaviour: the file changed, the signature no longer matches.

## Agreeing on a secret with ML-KEM

Now the other kind of key, the one that agrees on a secret between two parties. Here there is an important difference from what you might expect.

In classical Diffie-Hellman, **both sides contribute** and reach the same secret together. ML-KEM works differently, in a model called **encapsulation**:

1. one side publishes a public key
2. whoever wants to talk to them **encapsulates** a secret using that public key
3. the owner of the private key **decapsulates** and recovers the same secret

Generating the pair:

```bash
openssl genpkey -algorithm ML-KEM-768 -out kem.key
openssl pkey -in kem.key -pubout -out kem.pub
```

And performing the encapsulation:

```bash
openssl pkeyutl -encap -inkey kem.pub -out secret.bin -secret shared.bin
```

The resulting secret is **32 bytes**, the expected size for ML-KEM-768.

As with ML-DSA, the number is the parameter set: **512**, **768** or **1024**. The 768 is the one appearing in browsers, inside the hybrid exchange.

## Issuing post-quantum certificates

Here things get genuinely useful for anyone running a server. `openssl` signs X.509 certificates with ML-DSA without any tricks.

### Creating a certificate authority

```bash
# CA key
openssl genpkey -algorithm ML-DSA-65 -out ca.key

# self-signed CA certificate
openssl req -new -x509 -key ca.key -out ca.crt -days 365 \
  -subj "/CN=Test Post-Quantum CA/O=Laboratory"
```

Checking the result:

```bash
openssl x509 -in ca.crt -noout -subject -issuer -dates
```

```
subject=CN=Test Post-Quantum CA, O=Laboratory
issuer=CN=Test Post-Quantum CA, O=Laboratory
notBefore=Dec  5 03:22:12 2026 GMT
notAfter=Dec  5 03:22:12 2027 GMT
```

And the algorithm, which is what matters:

```bash
openssl x509 -in ca.crt -noout -text | grep -i "signature algorithm"
```

```
Signature Algorithm: ML-DSA-65
```

### Issuing a server certificate

The flow is the classic one, and it works exactly as you already know with RSA.

```bash
# server key
openssl genpkey -algorithm ML-DSA-65 -out server.key

# certificate request
openssl req -new -key server.key -out server.csr \
  -subj "/CN=server.example.test"

# signing by the CA
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out server.crt -days 365
```

And verifying the chain:

```bash
openssl verify -CAfile ca.crt server.crt
```

```
server.crt: OK
```

The whole chain, signed with ML-DSA, verifying correctly. It is worth inspecting what the certificate shows:

```bash
openssl x509 -in server.crt -noout -text | grep -iE "signature algorithm|public key algorithm"
```

```
Signature Algorithm: ML-DSA-65
    Public Key Algorithm: ML-DSA-65
```

## The price of migration: size

Here is the part nobody mentions in the announcements, and it changes architecture decisions.

I compared the sizes of the generated files with their 3072-bit RSA equivalents:

| File | Size |
|---|---|
| RSA-3072 certificate | 1,468 bytes |
| ML-DSA-65 certificate | **7,562 bytes** |
| CA certificate (ML-DSA-65) | **7,619 bytes** |
| RSA-3072 private key | 2,484 bytes |
| ML-DSA-65 private key | 5,604 bytes |
| ML-DSA-65 signature | 3,309 bytes |

The post-quantum certificate is **more than five times larger** than the RSA equivalent. And the signature alone is 3.3 KB.

It does not look like much until you multiply. A site handling 100,000 connections per second is sending hundreds of megabytes per second **extra**, just in certificates. Add what every browser stores in cache, and the bandwidth and memory arithmetic stops being a detail.

This is exactly why there is research into leaner formats, such as the **Merkle Tree Certificates** Cloudflare is implementing, and why key size became an engineering subject.

## Configuring TLS with post-quantum

This is the part with the greatest real-world impact, because TLS is where the migration is already under way.

### The available groups

`openssl` lists the supported negotiation groups:

```bash
openssl list -tls-groups | tr ':' '\n' | grep -iE "mlkem|x25519"
```

```
x25519
X25519MLKEM768
MLKEM512
MLKEM768
MLKEM1024
SecP256r1MLKEM768
SecP384r1MLKEM1024
```

The names with **two algorithms together** are the **hybrids**: `X25519MLKEM768` combines the classical X25519 exchange with ML-KEM-768. That is the combination browsers use today, and it is what RFC 10024 standardises.

### Testing locally

I set up a test TLS server to watch the negotiation happen. Generating a quick certificate and bringing the server up:

```bash
# certificate (RSA, for reasons explained below)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out tls.key
openssl req -new -x509 -key tls.key -out tls.crt -days 30 -subj "/CN=localhost"

# server on port 8443
openssl s_server -accept 8443 -cert tls.crt -key tls.key -www &
```

Testing with the hybrid group forced:

```bash
echo "test" | openssl s_client -connect 127.0.0.1:8443 -groups X25519MLKEM768 -brief
```

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Negotiated TLS1.3 group: X25519MLKEM768
```

The server negotiated the hybrid post-quantum group. Compare it with the result forcing only the classical one:

```bash
echo "test" | openssl s_client -connect 127.0.0.1:8443 -groups X25519 -brief
```

```
Protocol version: TLSv1.3
Negotiated TLS1.3 group: x25519
```

It is the same server, with two different groups. The difference lies entirely in the client: if it asks for hybrid, it gets hybrid.

### About the certificate still being RSA

You probably noticed I used RSA for the test server certificate. **That is intentional, and it is the current state of the internet.**

Look at the separation, because it is the central point of the whole migration:

- the **key exchange** (the hybrid group) is already post-quantum
- the **certificate** (which proves the server's identity) is still classical

The reason is that a browser only accepts a certificate if it recognises the authority that signed it. Since no public certificate authority issues ML-DSA certificates in production, the world still depends on RSA to prove identity. That is what I explained in the previous post: encryption has migrated, authentication has not.

## The SSH case: where migration has already happened

SSH deserves a section of its own, for two reasons. It is the access nearly everyone uses every day, and it is where migration is **further along than most people realise**.

### Two different things, and only one protects against recording

Before any command, it is worth fixing a distinction that confuses people and changes what you actually need to do:

**The key exchange** is the secret agreed at the start of each connection. It is temporary, exists only for that session, and is what actually encrypts your traffic.

**The identity key** is the `id_ed25519` or `id_rsa` file that proves you are you. It does not encrypt anything: it authenticates.

The practical consequence is direct. An adversary who records your session today **decrypts it later** by attacking the key exchange, not your identity key. In other words: **changing the identity key alone does not solve the recording problem**. They are two separate migrations, and the first is the one that matters for data that must stay secret.

### What your SSH already negotiates

Check what your version offers:

```bash
ssh -Q kex | grep -iE "mlkem|sntrup"
ssh -Q key | grep -iE "mldsa|mlkem"
```

If the two lines below appear, you already have support:

```
mlkem768x25519-sha256
ssh-mldsa44-ed25519@openssh.com
```

The first is the **hybrid key exchange with ML-KEM**. The second is the **identity key type with ML-DSA**.

### Generating a post-quantum identity key

Here there is a syntax trap that cost me a few minutes, and it is worth recording.

The type is listed as `ssh-mldsa44-ed25519@openssh.com`, but **that is not the name `ssh-keygen` accepts**. Try it that way and it answers `unknown key type`. In practice, the accepted name is **`mldsa44-ed25519`**, without the prefix or the suffix:

```bash
ssh-keygen -t mldsa44-ed25519 -f id_pq -C "my post-quantum key"
```

The output confirms the type:

```
Your identification has been saved in id_pq
Your public key has been saved in id_pq.pub
```

And inspection shows the algorithm:

```bash
ssh-keygen -l -f id_pq
```

```
256 SHA256:V3wPAqfhQTpIR+NN6iJeFVd0eHvX9uertRL2cH4wC44 test (MLDSA44-ED25519)
```

### The price, in numbers

I compared the file sizes with an ordinary ed25519 key:

| File | Size |
|---|---|
| ed25519 private | 419 bytes |
| **ed25519 public** | **107 bytes** |
| mldsa44-ed25519 private | 4,018 bytes |
| **mldsa44-ed25519 public** | **1,896 bytes** |

The public key is **nearly 18 times larger**: 107 bytes against 1,896. It is not a problem for a single file, but it shows up again where it always does, which is multiplied across simultaneous connections and cached certificates.

### Before using it in production

An honest warning, because this can cost you access to your server.

The key only works if **both sides** run an OpenSSH with support for the type. The type is an OpenSSH extension, not an IETF standard: older versions will reject it.

The safe order is:

1. confirm support on the server with `ssh -Q key | grep mldsa`
2. install the new key **while keeping the old one** in `authorized_keys`
3. test a connection forcing the new key (`ssh -i id_pq -o IdentitiesOnly=yes user@server`)
4. only remove the old one once the new one works

And remember the distinction from this section: if your goal is to protect against **traffic recording**, changing the identity key does not solve it. What solves it is the key exchange, which already comes by default.

Both are hybrid on purpose: they combine the classical algorithm with the post-quantum one, so the connection only falls if **both** are broken at once.

### NTRU Prime, which arrived earlier

It is worth mentioning a historical detail, because it explains why key exchange has been settled for longer than it seems.

Before ML-KEM was chosen by the NIST, OpenSSH was already using **NTRU Prime**, back in 2017. It appears as `sntrup761x25519-sha512`, has been in OpenSSH since **version 8.5, from 2021**, and it is also a lattice algorithm.

In other words: many servers have already protected their key exchange against quantum attacks **since 2021**, and the administrator is not always aware of it.

### Checking what your server actually negotiates

Here is the part that separates configuration from reality. To see which algorithm was chosen on a connection, use the verbosity flag:

```bash
ssh -vv user@server.example.test 2>&1 | grep -i "kex:"
```

The line of interest is this one:

```
debug1: kex: algorithm: mlkem768x25519-sha256
```

If `mlkem768x25519-sha256` or `sntrup761x25519-sha512` appears, **your session is quantum-resistant**.

### Why your identity key is probably still classical

If key exchange is already settled, why is the identity key not?

Because it has a problem key exchange does not: **it must exist on both sides before the connection**. A session key is agreed on the spot; an identity key is stored in the server's `authorized_keys` and in your `~/.ssh/`, and you depend on **both** sides understanding the new format.

Add to that: the `ssh-mldsa44-ed25519` type is an **OpenSSH extension**, not yet an IETF standard, and **only recent versions on both sides** support it. Migrating means coordinating server and client, with the risk of losing access if something goes wrong.

That is why order matters: **key exchange first**, which already comes by default and requires coordinating nothing, and only then the identity key, when the payoff justifies the operation.

## Checking whether the migration actually worked

Here is the part that separates configuration from outcome. **Accepting** a configuration is not the same as **using** it: a badly configured server can have the algorithm enabled and still never negotiate it.

For a public site, the most direct test:

```bash
openssl s_client -connect example.com:443 -brief 2>&1 | grep -i "negotiated"
```

On servers that have already migrated, the hybrid group appears. On older servers, the classical one appears. And it is worth testing more than once, because the result depends on what the load balancer picks for each connection.

One detail that confuses people: **not every server accepts the client's group list**. Some ignore the preference and choose their own group. If you force a hybrid and the server negotiates classical, it may be its limitation, not your mistake.

## What has to be discarded, and what does not

There is a mistaken intuition going around about this migration, and it is worth taking apart: **the idea that old or small machines will not cope with post-quantum cryptography.**

That is not the case, but the answer carries a nuance that almost never appears.

**ML-KEM** and **ML-DSA** are **competitive with or faster than** RSA and elliptic curves in the main operation. Their cost is one of **size**, not processing. Academic research has measured this on modest hardware, and the conclusion is consistent.

But the NIST standards are not only those two. There is also **SLH-DSA** (FIPS 205), which takes a different approach: instead of lattices, it uses **hash functions**, and therefore does not depend on the difficulty of a lattice problem to stay secure.

The trade-off is honest and explicit: **more conservative security in exchange for speed**. In OpenSSL 3.5 measurements, taken on an ARM processor, the difference is stark:

| Operations per second | ML-DSA-65 | SLH-DSA-SHA2-128s |
|---|---|---|
| Key generation | 9,546 | **37.9** |
| Signing | 1,592 | **5.0** |
| Verification | 9,425 | 4,727 |

Key generation is **more than 250 times slower** in SLH-DSA. And signing, around 300 times.

That changes the question. It is not "can the hardware cope with post-quantum cryptography?", but rather **"which algorithm did I choose, and for what?"**. SLH-DSA is not a poor option: it is the right choice for anyone needing security with the fewest assumptions, such as signing firmware or roots of trust in long-lived scenarios. In those cases, key generation rarely happens, and the cost disappears. But it would be a poor algorithm for a server signing under load.

### What measurement on small hardware shows

A 2025 study evaluated three post-quantum algorithms (BIKE, HQC and CRYSTALS-Kyber) in a client-server environment built with a **Raspberry Pi 3 B+ and a Raspberry Pi 5**, using the liboqs library with mbedTLS. The authors' conclusion is direct: **integrating post-quantum algorithms on constrained hardware is practical**, with Kyber offering the best balance between performance, energy consumption and memory use.

An earlier study, from 2024, benchmarked the algorithms selected by the NIST on a **Raspberry Pi 4**, precisely treating the device as representative of an IoT appliance, that is, an ordinary machine rather than a server. The result points to **CRYSTALS-Kyber and CRYSTALS-Dilithium** as the most efficient in key encapsulation and signature functions respectively.

And there is a third data point, which helps calibrate the real floor: a survey on post-quantum cryptography in embedded systems uses the **ARM Cortex-M4 as its reference architecture**, not a server processor. The genuine limit appears in **microcontrollers**, where some implementations simply do not fit, because their keys exceed the available memory.

### The right criterion is where the key is stored

If processing power does not decide, what does? **Where the key is stored.**

The question that separates one case from another is simple: is that key in **code you can update**, or burned into **silicon you cannot**?

**Key in software.** It lives in a file, a library or an operating system. It is solved with an update, without replacing equipment. A computer from ten years ago runs post-quantum cryptography without difficulty.

**Key burned into hardware.** It lives in a TPM, an HSM, a Secure Enclave or a root of trust soldered into firmware. Here replacement may be unavoidable, and the reason **is not performance**: it is that the algorithm is physically printed and accepts no other.

The NSA itself organises its recommendation in that direction, by putting priority on **firmware and hardware roots of trust**, precisely because those are the items that cannot be fixed with a software update.

### The three risk categories

| Category | What happens | Action |
|---|---|---|
| **Key in software** | it updates | no equipment replacement |
| **Device with fixed firmware** | accepts the algorithm only if built in | assess replacement |
| **Microcontroller with little RAM** | keys may exceed memory | assess case by case |

Notice that the last two categories describe **appliances**, not computers. An old server usually falls into the first. A router, a camera or a printer falls into the second. That is the point where the intuition goes wrong: it looks for the problem where the problem is not.

### The Raspberry Pi case

Many people have a Raspberry Pi at home or in the lab, so it is worth answering the direct question: **can it cope?**

**Yes, comfortably on models 3, 4 and 5.** The two studies cited above used exactly those models, and the result was positive. OpenSSL 3.5 compiles for ARM with no adaptation at all, and there is no architecture barrier: ARM Cortex-A processors have cryptographic instructions that accelerate these algorithms.

The real caveats are different, and none of them is about calculating capacity:

**Models with little memory.** A Pi Zero has 512 MB of RAM. Post-quantum keys are larger (we measured: 1,896 bytes for the ML-DSA public key, against 107 for ed25519), and across many simultaneous connections that weighs. A Pi 4 or 5 with 4 GB or more feels no difference.

**The VideoCore firmware.** The Pi has a GPU whose firmware takes part in the boot chain and **cannot be updated by the user**. If it uses classical cryptography in its signatures, that is in the silicon and will not come out with an update. It is the case the NSA classifies as a priority.

**Older system versions.** Raspberry Pi OS is Debian-based, and older releases ship an OpenSSL earlier than 3.5. Check before relying on the commands in this guide.

### What this means in practice

If your equipment keeps its key in software, **the work is configuration, not purchasing**. Most of the migration will not consume hardware budget: it will consume time on inventory, updating and testing.

Where there is a real replacement cost is in a short, specific list: **old HSMs and TPMs with fixed algorithms**, device firmware that never receives updates, and network equipment with cryptography implemented in dedicated chips.

## Five common mistakes, and how to avoid them

Closing, the stumbles I made myself or have seen reproduced out there.

**Using the system openssl on macOS.** I mentioned it already, and it is the most frequent. It is LibreSSL, it has no post-quantum, and the error message does not help you find that out. Confirm with `openssl version` before anything else.

**Confusing ML-KEM with ML-DSA.** They are different functions, and picking the wrong one leads to commands that fail without a clear explanation. Remember: KEM agrees on a secret, DSA signs.

**Omitting -rawin when signing with pkeyutl.** The resulting error does not mention the missing flag. If your signature fails in a strange way, check this first.

**Assuming a post-quantum certificate works in a browser.** It does not. No public authority issues ML-DSA in production, so post-quantum certificates are only useful today for internal environments and testing. The key exchange is what you can genuinely migrate now.

**Configuring the algorithm and not testing the negotiation.** Enabling it in the configuration file is half the work. The other half is confirming, with `s_client`, that the hybrid group was actually negotiated.

## Command summary

For quick reference, the commands we covered:

```bash
# check support
openssl version
openssl list -kem-algorithms | grep -i ml-kem
openssl list -signature-algorithms | grep -iE "ml-dsa|slh-dsa"

# key pair for signing
openssl genpkey -algorithm ML-DSA-65 -out sign.key
openssl pkey -in sign.key -pubout -out sign.pub

# sign and verify
openssl pkeyutl -sign -inkey sign.key -rawin -in file.txt -out file.sig
openssl pkeyutl -verify -pubin -inkey sign.pub -rawin -in file.txt -sigfile file.sig

# key pair for agreeing on a secret
openssl genpkey -algorithm ML-KEM-768 -out kem.key
openssl pkey -in kem.key -pubout -out kem.pub
openssl pkeyutl -encap -inkey kem.pub -out secret.bin -secret key.bin

# certificate authority and server certificate
openssl genpkey -algorithm ML-DSA-65 -out ca.key
openssl req -new -x509 -key ca.key -out ca.crt -days 365 -subj "/CN=My CA"
openssl genpkey -algorithm ML-DSA-65 -out server.key
openssl req -new -key server.key -out server.csr -subj "/CN=server.example.test"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365
openssl verify -CAfile ca.crt server.crt

# available TLS groups
openssl list -tls-groups | tr ':' '\n' | grep -i mlkem

# test a site's negotiation
openssl s_client -connect example.com:443 -brief 2>&1 | grep -i negotiated
```

## Sources

- [OpenSSL 3.5: the first release with post-quantum support](https://openssl-library.org/post/2025-04-08-openssl-3-5/) — the announcement of the release that brought ML-KEM and ML-DSA
- [OpenSSL documentation: genpkey](https://docs.openssl.org/master/man1/openssl-genpkey/) — reference for the key generation command
- [OpenSSL documentation: pkeyutl](https://docs.openssl.org/master/man1/openssl-pkeyutl/) — reference for signing, verification and encapsulation
- [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) — the specification of the encapsulation algorithm
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) — the specification of the signature algorithm
- [RFC 10024: Hybrid Key Agreement for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.pdf) — the standard for hybrid groups such as `X25519MLKEM768`
- [Cloudflare: Merkle Tree Certificates](https://blog.cloudflare.com/merkle-tree-certificates/) — why post-quantum certificate size became an engineering problem
- [Open Quantum Safe: liboqs](https://openquantumsafe.org/) — reference library, used in the constrained hardware studies cited above
- [Evaluating Post-Quantum Cryptographic Algorithms on Resource-Constrained Devices](https://arxiv.org/abs/2507.08312) — benchmark of BIKE, HQC and CRYSTALS-Kyber on Raspberry Pi 3 B+ and 5, concluding that integration on constrained hardware is practical
- [Constrained Device Performance Benchmarking with the Implementation of Post-Quantum Cryptography](https://www.mdpi.com/2410-387X/8/2/21) — benchmark of the NIST algorithms on a Raspberry Pi 4, with Kyber and Dilithium as the most efficient
- [SoK: The Engineer's Guide to Post-Quantum Cryptography for Embedded Devices](https://eprint.iacr.org/2024/1345.pdf) — survey using the ARM Cortex-M4 as reference architecture and pointing out the real limits of microcontrollers
- [Adapting Constrained Devices for Post-Quantum Cryptography](https://www.ietf.org/archive/id/draft-ietf-pquip-pqc-hsm-constrained-07.html) — the IETF draft on the challenge in HSMs and key storage devices
