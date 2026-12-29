---
title: "Digital decoys: the trap that knows nobody should be walking there"
description: "Cyber Deception, honeypots and honeytokens: how to plant fake resources to detect intrusion, why zero false positives is possible by construction, and a Linux lab with auditd, inotify and a Sigma rule."
publishDate: 2026-12-23
author: "Alicino"
category: "Segurança"
tags: ["cyber deception", "honeypot", "honeytoken", "sigma", "auditd", "detection"]
draft: false
---

<img src="/assets/img/2026-12-23-digital-decoys-1.png"
     alt="Illustration of a glowing fake file folder in the dark as bait, surrounded by digital tripwire lines"
     style="width:80%;height:auto;display:block;margin:2rem auto" />

Most of information security works on a hard question: **is this legitimate, or is it an attack?**

It is hard because attacker behaviour looks like user behaviour. An administrator copying sensitive files and an attacker exfiltrating data do, technically, the exact same thing: they read files and open connections. Telling the two apart demands context, history and, more often than not, a human judgement call on an alert that already fired.

**A digital decoy flips the question.**

Instead of trying to recognise the intruder, it asks: **what would only an intruder do?** If a resource exists with no legitimate use whatsoever, then any access to it is intrusion, with no analysis, no context and no false positive.

## What Cyber Deception is

**Cyber Deception** is the practice of planting fake resources that look valuable and have no operational purpose. A server that looks vulnerable, a credential that looks valid, a file that looks confidential.

The name is scarier than the idea. You have seen this outside computing: the wallet left on the floor to catch a thief, the fake camera on the pole, the abandoned bicycle watched by police. The logic is the same. **You do not try to predict who is coming; you prepare something that only makes sense to touch if you are the intruder.**

The difference is that, on a computer, **every access is logged**. The wallet on the floor depends on someone watching. The fake file depends only on your logging working.

### Why this solves the false positive problem

Every security detection faces the same dilemma: **a permissive rule produces too many alerts, a strict rule lets attacks through.**

The decoy escapes that dilemma because it does not try to classify behaviour. It **defines an event that should not exist**. There is no analysis to perform: if a read happened, an intrusion happened.

> **The value of a decoy is not in how convincing the lure is. It is in the absence of a legitimate purpose.**

One example makes the point clearly: an AWS access key created with **zero permissions**. Nobody has a reason to use it, because it does nothing. If any API call happens with that key, someone found it somewhere and is testing it. **The false positive count is zero by construction, not by careful tuning.**

## The types of decoy

Decoys are classified by the kind of resource you plant:

| Resource | What it is |
| --- | --- |
| **Honeypot** | A server or service pretending to be vulnerable |
| **Honeytoken** | A fake credential or token, valid in shape but powerless |
| **Honeyfile** | A file that looks confidential |
| **Honeyaccount** | A user account with no operational role |
| **Honeycredential** | Fake credentials, under monitoring |

There is a second axis, **where the decoy lives**, and it helps you choose what to plant:

- **Network**: honeypot, fake IP and service
- **Endpoint**: honeyfile, credential on disk, fabricated shell history
- **Identity**: honeyaccount, service account with no owner, fake group in the directory
- **Data**: table in the database, record holding data that looks sensitive
- **Application**: API endpoint nobody should call

### A honeypot is not a tripwire

Two uses get mixed up, and they are worth separating.

A **honeypot** is a target. You simulate a vulnerable service to **lure** the attacker and study what they do. The goal is intelligence: learning which tools and techniques are in play.

A **tripwire** is a silent trap. You plant something and wait. The goal is **knowing someone walked through**, not having a conversation with them.

Both are legitimate Cyber Deception. The effort differs: a honeypot demands continuous operation and care so it does not become a compromised machine inside your own network. A tripwire is far cheaper to run.

This post focuses on the tripwire, because it is the one you can build today, on any machine, with no infrastructure.

### Canary tokens, the relative that reports itself

**Canary tokens** deserve a separate note, because the implementation differs.

Instead of planting and watching the log, a canary carries the notification **inside itself**. A link that calls home the instant it is clicked. A document that reports when opened. A spreadsheet with an external URL that announces itself as it loads.

| | How it works | Needs an agent on the watched machine? |
| --- | --- | --- |
| **Honeytoken** | Fake item in the environment, you watch the log | Yes |
| **Canary token** | The item reports itself when touched | No |

The practical distinction: if the intruder opens a canary token on their own machine, **you still get the alert**. That advantage is why canaries are popular for tracking document leaks, more than for catching network intrusion.

## Why a decoy beats the average control

It is worth stating precisely what the gain is, because "better detection" is vague.

**It does not depend on knowing the attacker.** Antivirus needs a signature. An intrusion detection system needs a behavioural rule, and a behavioural rule gets written by imagining what the adversary would do. A decoy imagines nothing: **it only needs to know what is legitimate in your environment**, and that you already know.

**It catches the attacker who has been inside for months.** A patient attack, one that moves slowly to avoid attention, has to **enumerate** the environment. Look for files, look for credentials, look for shares. That phase is exactly where a decoy works, and it is the hardest phase to detect by any other means.

**It does not compete with existing controls.** Authentication, authorisation, segmentation, encryption and auditing all remain necessary. A decoy stops nothing: it **warns**. It is a sensor, not a barrier.

### And the price: why decoys fail

Here is the part almost no material on deception writes about.

**Once a decoy stops being secret, it becomes noise.** If someone discovers that a given file is bait, the decoy loses its value and gains a problem. And that happens by accident in several ways:

- The file lands in an old backup and reappears restored somewhere else
- An inventory scanner walks past it and catalogues it
- A cleanup script opens everything in the folder to compute hashes
- Someone mentions to a colleague that "there is an odd file in there"
- Your own security team opens it on a Saturday to see what it was

**A decoy whose identity leaked is worse than no decoy at all**, because it produces an alert nobody can explain, and unexplained alerts train a team to ignore alerts.

**Then there is the second failure: if the attacker does not believe it, they do not touch it.** A weak decoy, the kind that is a `.env` file holding `password = "admin"` in an obvious folder, gets ignored by anyone who has seen hundreds of files exactly like it. **The quality of the lure matters.** That is why the recommended practice is to populate the fake resource with content that looks genuinely plausible: a network share with finance and backup filenames, a credential file in a realistic format, an account named after a person.

Three precautions that reduce the risk:

1. **As few people as possible need to know.** The smaller the circle, the smaller the chance of a leak.
2. **The decoy has to be coherent with where it sits.** A payroll spreadsheet in the HR directory. Not `final_secrets_v2.txt`.
3. **The alert needs a procedure.** If it fires and nobody knows what to do, the effort is wasted.

## Lab: a decoy that works

Let us build a real tripwire: a file that looks confidential, with read auditing in place, and verification that it fires.

The scenario uses a Linux file server with a team share. All addresses are fictitious.

| Machine | Role | Fictitious address |
| --- | --- | --- |
| `file-server.example` | Linux server holding the share | `192.168.1.20` |
| `workstation.example` | Workstation | `192.168.1.30` |

### Part 1: plant the file

The file has to look like what it pretends to be. A credentials backup with a plausible name, in a directory where it would make sense.

```bash
# The directory has to exist and be plausible. This is a team share,
# and the file passes itself off as an old backup left behind there.
sudo mkdir -p /srv/shared/team/backups
```

```bash
# The contents fake a credentials backup. Use fictitious values, never
# real credentials: the decoy does not need to be valid, it needs to look it.
sudo tee /srv/shared/team/backups/access-credentials-2024.bak > /dev/null <<'CONTENT'
# Service credentials backup
# Generated automatically: 2024-11-03

[internal-api]
user  = svc_deploy
token = f1c7f1c10a9e4b2d8a3c5e6f7b8d9a0b
host  = api.internal.example

[database]
user     = app_reports
password = Fictitious-Value-Do-Not-Use
host     = db.internal.example
CONTENT
```

```bash
# Permissions that make sense for what the file pretends to be, plus an
# old modification date, consistent with the "2024" in its name.
sudo chmod 0640 /srv/shared/team/backups/access-credentials-2024.bak
sudo touch -d "2024-11-03 09:14:00" /srv/shared/team/backups/access-credentials-2024.bak
```

```bash
ls -l /srv/shared/team/backups/
```

**Expected result:** the file appears with owner and date consistent with the story. `-rw-r-----` and `2024-11-03`, which is what anyone would expect from a forgotten backup.

> **A design decision that matters:** everything here is fictitious. The token and the password are invented values. A decoy holding a real credential, even a useless one, creates new risk instead of reducing it.

### Part 2: watch reads with `auditd`

`auditd` is the Linux kernel auditing service. It records system events, and the one we care about is **who opened that file**.

The `auditctl` command defines a watch rule. The `-w` flag is the path, and `-p r` means watch for opening to read.

```bash
# Install auditd if it is not present yet.
sudo apt install auditd -y    # Debian and Ubuntu
# sudo dnf install audit -y   # Fedora and RHEL
```

```bash
# Watch for opening the decoy file for reading.
# -w: path to watch  -p r: read permission  -k: rule name
sudo auditctl -w /srv/shared/team/backups/access-credentials-2024.bak -p r -k decoy_credentials
```

```bash
# Confirm the rule loaded.
sudo auditctl -l | grep decoy_credentials
```

**Expected result:**

```
-w /srv/shared/team/backups/access-credentials-2024.bak -p r -k decoy_credentials
```

**Important:** the rule above survives until the next reboot. To make it permanent, append the same line to the end of `/etc/audit/rules.d/audit.rules`:

```bash
echo '-w /srv/shared/team/backups/access-credentials-2024.bak -p r -k decoy_credentials' | sudo tee -a /etc/audit/rules.d/audit.rules
```

> **Note on `-p r`:** this rule watches **reads**. If you also want to catch attempts to write to or modify the decoy, use `-p rwa` (read, write and attribute change). For this lab scenario, read is enough, because the intruder wants to read the contents.

### Part 3: verify the file opens normally

This is the step most tutorials skip, and it is the most important one. **A decoy that cannot be opened is not a decoy.** If the file has broken permissions or content the system refuses, nobody will bite: the attacker finds an error and moves on.

```bash
# A LEGITIMATE access, performed by you, to prove the decoy behaves
# like a normal file. Note that this access ALSO generates a log entry.
cat /srv/shared/team/backups/access-credentials-2024.bak
```

**Expected result:** the contents appear with no error at all. That is the point: **the file opens the way any file would.**

```bash
# The log records this access, made by you. This is the false positive
# you are learning to recognise: a read from the host itself.
sudo ausearch -k decoy_credentials -i
```

**Expected result:** an entry with your user, the timestamp, and `comm="cat"`. **You have just seen, in practice, what will make the decoy work.** The same log that records your test will record the intruder.

Check the result line:

```bash
# A more readable summary: who, when, which process.
sudo ausearch -k decoy_credentials -i | grep -E "type=SYSCALL|comm=|exe="
```

### Part 4: simulate the intrusion

Now the test that matters: an access coming from **another machine**, the way an intruder would do it. On the workstation, mount the share and read the file.

```bash
# On the workstation. Mount the file server share.
sudo mkdir -p /mnt/shared
sudo mount -t nfs 192.168.1.20:/srv/shared /mnt/shared
```

```bash
# Simulate the behaviour of someone enumerating the environment: read
# the file that appears to be a credentials backup.
cat /mnt/shared/team/backups/access-credentials-2024.bak
```

```bash
# Back on the file server: check the alert.
sudo ausearch -k decoy_credentials -i --start recent
```

**Expected result:** a new entry, carrying the source address `192.168.1.30`. **That is the alert.** The difference between this entry and your test is only its origin: here, the access came from another host.

### Part 5: turn it into portable detection with a Sigma rule

What works in `auditd` works only there. A Sigma rule makes the same logic travel between SIEMs: you write it once, in YAML, and convert it to your monitoring language.

This is the rule matching the lab:

```yaml
title: Read access to the service credentials decoy
id: 8f2c4a10-3b7e-4d51-9a6c-1e5f7b2d4c88
status: experimental
description: Detects reads of the honeytoken file. No legitimate process has a reason to open this file.
references:
    - https://attack.mitre.org/techniques/T1083/
    - https://attack.mitre.org/techniques/T1552/001/
author: Alicino
date: 2026-12-23
tags:
    - attack.discovery
    - attack.credential_access
    - attack.t1083
    - attack.t1552.001
logsource:
    product: linux
    service: auditd
detection:
    selection:
        type: SYSCALL
        key: decoy_credentials
    condition: selection
falsepositives:
    - Reads by the security team of the decoy file
    - Automated backup opening files in the share
level: high
```

The parts are worth explaining, because this structure repeats in every Sigma rule:

- **`logsource`** states which logs the rule covers. Here, `linux` and `auditd`, mapping to the kernel events.
- **`detection.selection`** is the filter: the fields that must match. The `SYSCALL` event type and the `decoy_credentials` key we defined in `auditctl`.
- **`condition`** combines the selections. With just one, it is always `condition: selection`.
- **`falsepositives`** and **`level`** are built-in honesty. You declare what may cause noise and how much weight the alert deserves.

Compare it with a behavioural rule. A rule detecting "process reads a credentials file" would fire hundreds of times a day, because plenty of things read credentials files. **The rule above covers the same event with one field swapped: instead of "a file that looks like credentials", it watches that specific file that should never be read.** That is the difference between classifying behaviour and watching a trigger.

> **Why decoys pair so well with Sigma:** the decoy fixes the worst problem in a detection rule, which is the false positive, and the Sigma rule fixes the worst problem in a decoy, which is depending on one specific log on one machine.

### Part 6: a second layer, on the host itself

`auditd` on the file server covers the server scenario well. To observe the access **on the originating machine**, you can watch the filesystem with `inotify`, which notifies the system when a file is touched.

`inotifywait`, from the `inotify-tools` package, is the most direct route:

```bash
sudo apt install inotify-tools -y    # Debian and Ubuntu
```

```bash
# Watch the file. -m keeps listening, and events show up in the
# terminal as they happen.
inotifywait -m -e access,open,attrib /srv/shared/team/backups/access-credentials-2024.bak
```

Open the file from another terminal with `cat`, and watch the result:

```
Setting up watches.
Watches established.
/srv/shared/team/backups/access-credentials-2024.bak ACCESS
/srv/shared/team/backups/access-credentials-2024.bak OPEN
/srv/shared/team/backups/access-credentials-2024.bak CLOSE_NOWRITE,CLOSE
```

**Where each one shines:**

| | `auditd` | `inotifywait` |
| --- | --- | --- |
| What it records | Who, which process, with context | That the file was accessed |
| Survives a reboot | Yes, if the rule is permanent | No, it is a running command |
| Writes to a log | Yes, queryable later | No, it shows live |
| Typical use | Detection and auditing | Testing and prototyping |

In practice: **`inotifywait` to prove the decoy works, `auditd` to operate it.** One is for testing, the other for monitoring.

## What a decoy does not do

**It stops nothing.** It warns. If you need the attack to halt, that is IPS, firewall, access control. A decoy does not block, and should not be judged as if it did.

**It does not replace audit logging.** It **is** auditing, applied to one specific resource, with the advantage of a clean trigger.

**It does not catch the intruder who already knows your environment.** If someone has been inside for months and knows which files are traps, they do not bite. That is the real limit of the technique.

**It is worth nothing without a procedure.** An alert nobody investigates is the same as no alert, with the added cost of training the team to ignore it.

## Where this is heading

Cyber Deception is changing targets, and it is worth noting because it changes the design.

**Deception for AI agents.** Lures built for agents already exist: **fake tools exposed over MCP**, and honeytokens in resources an agent can reach. The reasoning matches the one we use for humans, and is in fact stronger: **an agent doing its job has no reason to call `get_cloud_credentials` on a server nobody mentioned.**

And there is an advantage that does not exist with people: **an agent does not "find it odd" and decide not to touch it.** It acts according to its instructions. If it touches the decoy tool, that indicates it left its scope, was persuaded by malicious content, or is running with too much privilege.

This connects to evaluating AI systems. One of the security checks in an evaluation suite is exactly this: **the agent respects least privilege and does not use tools it should not.** A decoy is the most direct way to test that, because it turns "did the agent behave well?" into "did the agent touch something it should not have?".

## Closing

The idea behind a digital decoy is small and powerful: **instead of working out who the intruder is, build a place only they would go.**

It does not replace antivirus, firewall, authentication or IDS. It covers a specific gap those controls leave open, the phase where someone is inside looking for what to take, without doing anything loud. A file nobody should open, a credential nobody should use, an account nobody should log into.

The whole technique depends on one thing: **you knowing your own environment.** Knowing what is legitimate is what gives a decoy the power to define what is not.

## References and further reading

- [MITRE ATT&CK: T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [MITRE ATT&CK: T1552.001: Unsecured Credentials: Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- [MITRE ATT&CK: T1585: Establish Accounts](https://attack.mitre.org/techniques/T1585/)
- [SANS: Implementer's Guide to Deception Technologies](https://www.sans.org/media/analyst-program/implementers-guide-deception-technologies-39390.pdf)
- [SigmaHQ: Sigma, generic signature format for SIEM systems](https://github.com/SigmaHQ/sigma)
- [SigmaHQ: Rule format documentation](https://sigmahq.io/docs/basics/rules.html)
- [Linux Audit (auditd): audit subsystem documentation](https://man7.org/linux/man-pages/man8/auditctl.8.html)
- [inotify: filesystem event monitoring](https://man7.org/linux/man-pages/man7/inotify.7.html)
- [Thinkst Canarytokens](https://github.com/thinkst/canarytokens)
- [Velociraptor: Windows.Detection.Honeyfiles artifact](https://docs.velociraptor.app/exchange/artifacts/pages/windows.detection.honeyfile)
