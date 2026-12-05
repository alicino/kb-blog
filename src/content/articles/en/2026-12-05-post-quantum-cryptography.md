---
title: "What post-quantum cryptography is and why everyone is talking about it now"
description: "In December 2026 the NSA called for an immediate transition, nine technology giants signed a joint statement, and Cloudflare moved its deadline forward by two years. Here is what post-quantum cryptography is, why RSA and elliptic curves are at the centre of it, what quantum computers have to do with it, what AI changed and what to do today in your own environment."
publishDate: 2026-12-05
author: "Alicino"
category: "Segurança"
tags: ["security", "cryptography", "post-quantum", "quantum", "rsa", "ml-kem", "privacy"]
draft: false
---

<img src="/assets/img/2026-12-05-criptografia-pos-quantica-en-1.png" alt="Cover about what post-quantum cryptography is and why the topic is back at the centre of the discussion" width="1200" height="333" />

## Three days that put the subject back in the conversation

In early December 2026, three things happened in sequence, and together they explain why the topic came back.

On **30 November**, Anthropic published four mathematics papers on **lattice cryptography**, the foundation of post-quantum cryptography. Along with them came a Lean formalisation, a language used to prove theorems with computer assistance.

On **2 December**, the **NSA** published an advisory calling for an immediate transition to post-quantum cryptography. On the same day, **nine companies** signed a joint statement: Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle.

On **3 December**, **Cloudflare** announced it will be **fully post-quantum in 2027**, moving forward by two years the goal it had announced for 2029.

It is worth reading the order carefully. The NSA advisory came out one day after the papers, and it itself mentions "recent discoveries that impact the security of some cryptographic systems currently in use". The text does not make clear that those discoveries are about quantum computers.

That is where much of the confusion started, and it is what this post is about.

## Where the name "post-quantum" comes from

The term was born with the field. **Post-quantum cryptography** is cryptography designed to resist attacks from a **quantum computer**.

The word "post" suggests we are talking about something after an event: as if the quantum computer had already arrived and the cryptography came next, to solve the problem.

But the real order of things is the opposite. **We are not fixing something that broke. We are changing the lock before the key exists.** We have been doing this for nearly a decade, which is why the subject is old and the urgency is new.

The name carries a second confusion, a more serious one: it suggests the only risk is the quantum computer. As we will see further on, there is another risk in play, and it does not depend on any new computer existing.

If you prefer a more direct term, **quantum-resistant cryptography** describes it better: it is not "after" anything, it **resists** something. The two names coexist, but knowing what each one suggests helps explain why the topic confuses so many people.

## What today's cryptography does, and why it is vulnerable

To understand the risk, it is worth understanding what is at stake.

Almost everything you do online depends on two different services from cryptography, and they are quite distinct:

**Encryption** protects the content. It is what stops someone from reading what you send. An encrypted message can be intercepted, but it makes no sense to anyone without the key.

**Authentication** proves who you are talking to. It is what guarantees that site is really your bank, and not a lookalike page built to trick you.

Both services depend on the same kind of mathematics, and that is the kind at risk.

### RSA and elliptic curves, in plain terms

Two families of cryptography dominate the internet today, and both solve the same problem: **two people who have never met can agree on a secret key while talking in public**.

It sounds impossible. If you and I are in a crowded room, how do we agree on a secret without anyone overhearing? The answer is mathematics in which **doing is easy and undoing is impractical**.

**RSA**, created in 1977 and still in mass use, relies on the difficulty of **factoring very large numbers**. Multiplying two giant primes is fast. Finding out which primes those were, from the result, is the inverse problem, and no efficient shortcut is known.

**Elliptic curve** is a newer and more efficient family, relying on a similar problem called the **discrete logarithm**. It achieves the same security level with much smaller keys, which is why it became standard in modern connections: it protects most HTTPS traffic today.

Both work. The question is for how long.

### Why the quantum computer takes both down at once

There is a detail that makes all the difference here.

For decades, RSA and elliptic curves were attacked independently. A discovery that weakened one did not always affect the other, because the underlying mathematical problems are different. That gave room to manoeuvre: if one fell, the other would still be standing.

In 1994, **Peter Shor** described an algorithm that changes this. It solves both problems at once: factoring and the discrete logarithm. Both foundations of public-key cryptography fall to the same attack, which is why the transition is not "swap one algorithm for a better one", but rather **replacing the mathematical basis of the entire internet**.

The good news is that this algorithm requires a quantum computer of a size that does not exist yet. We come back to that shortly, because that is exactly where the discussion gets interesting.

## So is it the quantum computer or AI?

Here is the heart of the matter, and the part most texts on the subject muddle.

These are **two different paths**, with different causes, different timelines and different consequences. The sources do not agree on which arrives first, and it is worth knowing both instead of picking a side.

### Path 1: the quantum computer

This is the classic path, the one that gave the field its name. A quantum computer large enough runs Shor's algorithm and breaks RSA and elliptic curves.

**The obstacle is one of scale, and it is not small.** The known algorithms require **billions of logical qubits**. Today's quantum computers work in the **thousands** of qubits, and Cloudflare itself notes that breaking classical cryptography would require a 10x to 100x scaling. That is enormous progress compared to a decade ago, and still far from what is needed.

### Path 2: mathematical progress, accelerated by AI

This is the new path, and it is what changed the tone of the conversation in December.

The idea is that AI acts as an **aggregator of human knowledge**. No single person can read every mathematics and cryptography paper published. An AI can, and that makes it possible to **connect ideas from fields that were not talking to each other**.

Anthropic's four papers, from 30 November, are an example. They describe new strategies for attacking **lattice** problems, which are precisely the foundation of post-quantum cryptography.

It is worth underlining what that means, because it is counterintuitive: **those papers attack the new cryptography, not the old one.** They do not help break RSA. They investigate whether ML-KEM and ML-DSA, the recommended alternatives, are really sound.

### And why that does not mean the new cryptography is broken

This is where reading needs to stay calm, because the scare on the 30th was loud and the answer did not get the same headline.

Cloudflare responded with a technical post explaining why **post-quantum cryptography is still safe**, and two points deserve attention.

**First: the hardware does not exist.** The algorithms described require a quantum computer even larger than the one needed to break RSA. In other words: **if a quantum computer ever breaks something, it breaks elliptic curves and RSA before lattices.** The new cryptography is the harder target, not the easier one.

**Second: the runtime is impractical.** Cloudflare describes the research as a **"galactic algorithm"**: one that is only efficient at a theoretical scale, and in practice would require **more resources than exist in our galaxy**. In the paper's own estimates, attacking ML-DSA would cost on the order of `2^x` with `x` above a thousand, while the target security level for the smaller instance is `2^128`.

**And the point that sums up the shift in mindset**, in the most useful sentence I have read on the subject:

> AI does not change whether a cryptographic system is secure. It changes how quickly we understand its exact security level.

That reverses the intuition. AI is not breaking cryptography: it is **measuring it better**. That may reveal that a margin was smaller than thought, which is valuable information, and it is why standards are chosen with deliberate slack.

## The reason that depends on no bet at all

This is the most important point in the post, and what I would most like you to take from it.

The whole discussion above revolves around a question nobody can answer: **when** does classical cryptography fall. Next year? 2035? 2045?

There is one attack, however, that **does not depend on that answer**: it is called **harvest now, decrypt later**.

The reasoning is straightforward. If someone records encrypted traffic today and stores it, they can decrypt everything once the capability exists. Nothing needs to be predicted: you just store.

And the sum that matters is not about when the break happens, but about **how long the data needs to stay secret**:

- data that needs to stay secret for **10 years**, and whose break arrives in **8**, was already compromised the moment it was recorded
- data that needs to stay secret for **2 years** is probably safe

This is why the NSA writes that **"adversaries are already collecting encrypted information to decrypt once the capabilities become available"**. The collection is present. The decryption is future. And data recorded today cannot be reclassified later.

This argument has an important editorial consequence: it holds **regardless of who is right** about quantum computers or AI. Even if both paths take decades, recording traffic is already a workable attack.

## What the NSA recommends doing now

The NSA advisory of 2 December comes with a supporting document, **"Immediate Actions to Push Toward Post-Quantum"**, which organises the transition into six steps.

Note that the advisory is aimed at **National Security Systems**, not at every organisation. But the steps work for any environment, and this is how I would read them:

**1. Inventory cryptographic dependencies.** Find out where cryptography is used: public-key algorithms, digital signatures and firmware validation mechanisms. Without that map, migration has nowhere to start.

**2. Prioritise firmware signatures and hardware roots of trust.** This is the most important step and the least obvious one. **Hardware is what you cannot update later.** A server whose root of trust is burned into a chip today may require physical replacement in five years, and that completely changes the arithmetic. The NSA is explicit: failing at this "could create persistent vulnerabilities and require costly hardware replacement".

**3. Require CNSA 2.0 in acquisitions.** For new equipment, specify the approved algorithms at purchase time, and favour validated products.

**4. Build a transition plan for what is already deployed.** Including the possibility of hardware replacement where necessary.

**5. Ensure cryptographic agility.** The system needs enough processing power, memory and capacity to **change algorithm later**. This is a design requirement, and it is what separates those who can migrate quickly from those who get stuck.

**6. Track and report vulnerable systems.** Know where they are and follow them until they are resolved.

On what to do first technically, the document is practical: **TLS is where you get the quickest win with the least disruption**. Moving servers and load balancers to TLS 1.3 with post-quantum settings enabled covers most traffic, and the hybrid exchange standard is **RFC 10024**, which defines combinations such as `X25519MLKEM768`.

The word "hybrid" deserves an explanation, because it is good news.

## What hybrid means, and why nobody has to pick a side

When new algorithms appear, the natural reaction is suspicion: what if the new one has a flaw nobody has seen yet?

Hybrid algorithms solve exactly that fear, and the idea is elegant. Instead of choosing between the old and the new, **you use both at once**: the final key combines a classical exchange with a post-quantum one.

The practical consequence is reassuring: **breaking the connection would require breaking both algorithms at once.** If the new one has an unknown flaw, the classical one holds. If the classical one falls to a quantum computer, the new one holds.

This is why the migration is already under way without fanfare: **all four major browsers already negotiate hybrid post-quantum key exchange by default**. There is a good chance you are using post-quantum cryptography right now, without having done anything for it.

## Where the missing part still is

Here comes the most important detail in this section, and it is what explains why Cloudflare rushed.

Remember that encryption and authentication are different services? Well then:

- the **key exchange** (encryption) is already hybrid and post-quantum across most traffic
- the **certificates** (authentication) are still classical

In other words: **a good part of the internet already protects the content, but still proves identity with RSA or elliptic curves.**

Cloudflare explains why it went in that order, and the reasoning is sound. Someone can record your traffic today and decrypt it later, so anything that must stay secret for years needs post-quantum encryption **now**. Authentication is different: **breaking a certificate in the future does not reveal conversations that already happened**, because it validates the present, not the past.

So authentication could come second. What changed in December was the deadline: replacing certificates across the internet takes **years**, and if the clock is running faster, work has to start earlier.

Cloudflare calls this replacing the WebPKI, the certificate system browsers trust, and the key piece is a new format called **Merkle Tree Certificate (MTC)**, with first issuance planned for early 2027.

## What ML-KEM is, the standard the NIST recommends

If you hear about "ML-KEM" and want to know what it is, the answer is direct: **it is the algorithm that replaces RSA in the job of combining keys**.

ML-KEM stands for **Module-Lattice-Based Key-Encapsulation Mechanism**, and it is in NIST standard **FIPS 203**, published on **13 August 2024**.

It is worth unpacking the three parts of the name:

**KEM (Key-Encapsulation Mechanism)** is a key encapsulation mechanism. It does exactly what RSA and Diffie-Hellman do today: it allows two parties, talking in public, to agree on a secret key only they know. The difference is that a KEM was designed for that specific purpose, rather than as a by-product of another operation.

**Lattice** is the mathematical structure providing the security. Lattices are sets of points arranged in regular patterns across several dimensions, and the hard problem behind them is called **Module-LWE** (Module Learning With Errors). The basis is different from factoring and the discrete logarithm, which is why Shor's algorithm does not reach it.

**Module** indicates the specific variation used, chosen to balance security and size.

The standard defines **three parameter sets**, in increasing security and decreasing performance:

| Parameter | Typical use |
|---|---|
| **ML-KEM-512** | lower security, better performance |
| **ML-KEM-768** | balanced, and the one used in the browser hybrid |
| **ML-KEM-1024** | higher security, required by CNSA 2.0 |

There is a companion for digital signatures, **ML-DSA** (FIPS 204), which plays the role RSA plays in authentication. And a third, **SLH-DSA** (FIPS 205), for cases needing a different approach.

One honest detail about the standard: the NIST itself noted on **17 November 2025** that it had identified an issue in FIPS 203, to be corrected in a future revision. Worth following the errata, which is published alongside the document.

## What to do as a user

After that whole path, the practical part. And here it is worth being honest about what is and is not in your hands.

### What is already handled, probably without you knowing

**Update your browser.** If you use a recent version of Chrome, Firefox, Safari or Edge, hybrid post-quantum key exchange is already the default. It is the easiest item on the list and probably already done.

**Favour sites that have migrated.** Cloudflare protects 73% of human connections to its network with post-quantum encryption, and it does so on every plan, including free. It is not a paid feature.

**Keep your system updated.** Updates bring post-quantum support in libraries and services far more often than anyone notices.

### What is not affected, despite the scare

It is worth stating clearly, because it causes confusion: **a quantum computer does not break passwords or two-factor authentication.**

Shor's algorithm attacks **public-key** cryptography. Passwords are protected by hash functions and symmetric encryption, which behave differently: the best known attack against them halves the security, which is solved by doubling the key size.

This is why the advice to use long, unique passwords and enable two-factor authentication **still holds exactly as before**. Those practices need no update at all.

### What you do not control

And here is the uncomfortable truth, worth stating plainly: **as a user, you depend on whoever operates the service.**

If your bank has not migrated, its certificate is classical and you have no way to change that. If your provider does not use post-quantum in its infrastructure, the traffic does not change either. Your room to act is choosing suppliers who take the subject seriously, and **asking** is a legitimate way to apply pressure.

For anyone with their own server or website, the situation is different and more concrete: there you have levers, and they are the ones in step 6 of this post.

### A test that matters for anyone running a server

If you look after infrastructure, the NSA's six steps are the script. And the most urgent one is the least glamorous: **building the inventory**.

Without knowing where classical cryptography is in use, nobody can plan anything. Start with what cannot be updated later: firmware, update signatures and hardware roots of trust. It is the item the NSA calls a priority, and it is the one with the longest natural deadline.

## Extra: testing post-quantum keys in your terminal

If you have ever used `ssh-keygen` to generate a key pair, you will recognise the idea. **OpenSSL** does the same for post-quantum algorithms, and support arrived in version **3.5**, released in April 2025.

First, check what your version offers:

```bash
openssl version
openssl list -kem-algorithms | grep -i ml-kem
openssl list -signature-algorithms | grep -iE "ml-dsa|slh-dsa"
```

If the last two commands return nothing, your version does not have support yet. On macOS, for example, the system `openssl` is actually **LibreSSL**, which does not ship these algorithms; the way out is usually installing OpenSSL 3.5 through Homebrew or using a container.

### Generating an ML-KEM key pair

ML-KEM is used to **agree on a secret key**, so the key pair serves that purpose:

```bash
# generate the private key
openssl genpkey -algorithm ML-KEM-768 -out mlkem768.key

# extract the public key
openssl pkey -in mlkem768.key -pubout -out mlkem768.pub

# inspect it
openssl pkey -in mlkem768.key -text -noout
```

The structure is the same as `ssh-keygen`: a private key, a public key derived from it, and the public one is what you distribute.

### Generating an ML-DSA key pair and signing a file

For **digital signatures**, the algorithm is ML-DSA, and the flow is the usual one: generate, sign, verify.

```bash
# generate the pair
openssl genpkey -algorithm ML-DSA-65 -out mldsa65.key
openssl pkey -in mldsa65.key -pubout -out mldsa65.pub

# sign a file
openssl pkeyutl -sign -inkey mldsa65.key -rawin -in document.txt -out document.sig

# verify the signature
openssl pkeyutl -verify -pubin -inkey mldsa65.pub -rawin -in document.txt -sigfile document.sig
```

Verification answers with `Signature Verified Successfully`. I tested the six commands above on OpenSSL 3.5.10 before publishing, and all of them work as described.

### The price: much larger keys and signatures

Here is the detail that surprises people, and it explains why the migration is not just swapping an algorithm name.

I measured the sizes of the generated files and compared them with 3072-bit RSA, the classical equivalent in security level:

| Key | Size |
|---|---|
| RSA-3072, private | 2,484 bytes |
| RSA-3072, public | **625 bytes** |
| ML-KEM-768, private | 3,439 bytes |
| ML-KEM-768, public | **1,686 bytes** |
| ML-DSA-65, private | 5,604 bytes |
| ML-DSA-65, public | **2,726 bytes** |

The ML-DSA-65 public key is **more than four times larger** than its RSA equivalent. It does not look like much in a single file, but multiply it by every certificate a browser stores, and by every handshake on a high-scale connection, and the arithmetic stops being irrelevant.

This is why there is so much research into leaner formats, such as the **Merkle Tree Certificates** Cloudflare is building, and why key size is an engineering subject, not only a mathematical one.

## What the future holds

Closing, three things that seem clear looking at what happened in December.

**Cryptographic agility stops being a refinement and becomes a requirement.** The NSA listed the ability to change algorithms as a preparation item, and that is a change in purchasing criteria. Systems that cannot update algorithms will require hardware replacement, and the bill for that decision is being calculated now, in contracts, not in the future.

**Authentication is the next frontier.** Encryption is largely solved, and the work now is with certificates. It is a service that breaks along another dimension: it does not keep a secret, it proves identity. And a broken proof of identity allows something worse than reading a conversation, which is impersonating someone.

**And most importantly: the date matters less than the direction.** Nobody knows when classical cryptography falls, and the sources disagree about it honestly. What nearly all of them agree on is that **the transition takes years and has to start earlier**.

That is why the December news is not about a computer being finished. It is about a large group of organisations concluding that **waiting costs more than starting**.

## Summary

- **Post-quantum** is cryptography built to resist a quantum computer. The name misleads: it does not come "after" anything, it resists something. **Quantum-resistant cryptography** describes it better.
- **RSA and elliptic curves** are the two families protecting the internet today. **Shor's algorithm**, from 1994, takes both down in the same attack, because it solves factoring and the discrete logarithm at once.
- **Two paths are in play**, and sources disagree on which arrives first: the **quantum computer** (needs billions of qubits, today there are thousands) and **mathematical progress accelerated by AI**.
- **The 30 November papers attack the new cryptography, not the old one.** Cloudflare explains why ML-KEM remains safe: the attack would need more resources than exist in the galaxy.
- **The argument that depends on no bet** is *harvest now, decrypt later*: record encrypted traffic today and decrypt it later. If the data needs to stay secret longer than the break takes to arrive, it is already compromised.
- **What the NSA recommends** is six steps, starting with inventorying cryptographic dependencies and prioritising what cannot be updated later: firmware and hardware roots of trust.
- **ML-KEM** is the NIST standard (FIPS 203) that replaces RSA in combining keys. The basis is lattices, and there are three parameter sets.
- **As a user**, the basics are done: keep your browser updated. Passwords and two-factor authentication are not affected by quantum.
- **If you run a server**, the script is the NSA's, and the first step is the inventory.

## Sources

- [Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) — the announcement of the acceleration, the new timeline and the reasoning about the order between encryption and authentication
- [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/) — the technical response to Anthropic's papers, with the galactic algorithm and the required scale
- [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — the 2 December advisory, with the six steps and the reference to CNSA 2.0
- [Immediate Actions to Push Toward Post-Quantum](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf) — the NSA supporting document, detailing the steps and the firmware priority
- [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/) — the statement signed by Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — the ML-KEM specification, with the three parameter sets and the errata note
- [RFC 10024: Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.pdf) — the hybrid exchange standard, such as `X25519MLKEM768`, cited by the NSA
- [NSA: Post-Quantum Cryptography, a Digital Armor](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616296/post-quantum-cryptography-a-digital-armor/) — the NSA explanation of harvest now, decrypt later
- [Accelerating Mozilla's post-quantum cryptography transition](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) — how one of the largest browsers is handling the migration
- [Is Your Browser Quantum-Safe?](https://www.postquantumsecurity.org/publications/browsers_pqc.html) — comparison of post-quantum support across Chrome, Safari, Firefox and Edge
- [EUROPOL: Harvest now, decrypt later](https://www.europol.europa.eu/publications-events/publications/harvest-now-decrypt-later) — the same risk described by the European agency, useful as independent reading
