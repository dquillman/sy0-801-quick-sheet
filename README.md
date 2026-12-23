# Security+ SY0-801 quick sheet

A short, free study sheet for CompTIA Security+ SY0-801 (V8). It covers what changed from SY0-701, terms that look alike, firewall rule order, risk math and the new AI topics, with five practice questions at the end.

Everything here is original. None of it comes from a real exam.

## Exam facts

| | SY0-701 (V7) | SY0-801 (V8) |
|---|---|---|
| Launched | November 7, 2023 | November 17, 2026 |
| Retires (English) | June 11, 2027 | Estimated three years after launch |
| Questions | Up to 90 | Up to 90 |
| Time | 90 minutes | 90 minutes |
| Passing score | 750 (scale 100 to 900) | 750 (scale 100 to 900) |

Both versions earn the same certification. Check [CompTIA's own page](https://www.comptia.org/en-us/certifications/security/v8/) before you book.

## Domain weights

| Domain | 701 | 801 |
|---|---|---|
| 1. General security concepts | 12% | 16% |
| 2. Threats, vulnerabilities and attacks (701 said "mitigations") | 22% | 24% |
| 3. Security architecture | 18% | 19% |
| 4. Security operations | 28% | 27% |
| 5. Security program management and oversight | 20% | 14% |

## Already have SY0-701 notes? Add these

- [ ] Security risks of AI, a new objective in domain 2
- [ ] AI in security operations, such as agentic AI and chatbots (automation itself was already on 701)
- [ ] Newer attack terms: quishing, deepfakes, living off the land
- [ ] Passkeys
- [ ] SSE (Security Service Edge)
- [ ] gMSA (Group Managed Service Account)
- [ ] CSPM (Cloud Security Posture Management)

Spend less time on domain 5. It dropped from 20% to 14%.

## Terms that look alike

| Terms | How to tell them apart |
|---|---|
| Encryption, hashing, digital signature | Encryption hides data and can be reversed with a key. Hashing shows whether data changed and can't be reversed. A signature shows who sent it and that it didn't change. |
| Tokenization, masking | Tokenization swaps the real value for a stand-in, and the original can be looked up in a separate system. Masking hides part of a value from view, like showing only the last four digits. |
| Vulnerability scan, penetration test | A scan looks for known weaknesses. A penetration test tries to use them. |
| Hot, warm, cold site | Hot is running and current. Warm has equipment but needs data and setup. Cold is space and power. |
| Backup retention, backup immutability | Retention is how long you keep a backup. Immutability means nobody can change or delete it during that time. |
| Phishing, smishing, vishing, quishing | Email, text message, voice call, QR code. |
| Authentication, authorization | Authentication proves who you are. Authorization decides what you can do. |
| Symmetric, asymmetric encryption | Symmetric uses one shared key and is fast. Asymmetric uses a public and private pair and is slower, so it's often used to set up a shared key. |

## Control types

One control can fit more than one type. Read what the question says the control is doing.

| Type | What it does | Example |
|---|---|---|
| Preventive | Stops it | Door lock |
| Deterrent (801 lists it as "deterring") | Discourages it | Warning sign |
| Detective | Notices it | Log review |
| Corrective | Fixes it afterward | Restoring from backup |
| Compensating | Stands in when the normal control can't be used | Guard at a door with a broken badge reader |
| Directive | Tells people what to do | Written policy |

## Firewall rules: order matters

Most firewalls read rules from the top and stop at the first match.

**Setup:** office network 10.2.0.0/24, finance network 10.3.0.0/24, file server 10.1.1.20. A partner connects from 198.51.100.20. DNS is handled inside each network. The firewall sits between all of these and is stateful, so replies need no rule. Ignore address translation.

**Requirements**

1. The partner can send files to the file server over SFTP.
2. The office can't reach finance or the file server.
3. The office can browse the web over HTTPS.
4. Everything else is blocked.

Try it before you open the answer.

<details>
<summary>Answer</summary>

| # | Source | Destination | Protocol | Port | Action |
|---|---|---|---|---|---|
| 1 | 198.51.100.20 | 10.1.1.20 | TCP | 22 | Allow |
| 2 | 10.2.0.0/24 | 10.1.1.20 | Any | Any | Deny |
| 3 | 10.2.0.0/24 | 10.3.0.0/24 | Any | Any | Deny |
| 4 | 10.2.0.0/24 | Any | TCP | 443 | Allow |
| 5 | Any | Any | Any | Any | Deny |

- **Rule 1:** SFTP runs over SSH, so it's port 22, not FTP's 20 and 21.
- **Rules 2 and 3:** they have to come before rule 4. Put rule 4 above them and the office can reach both over HTTPS, because "Any" includes them.
- **Rule 5:** deny-all goes last. Put it first and nothing works.

</details>

Two more worked examples: [a firewall rule question](https://cipherexam.com/blog/security-plus-firewall-rule-pbq?utm_source=github&utm_medium=referral&utm_campaign=sy0801-sheet) and [a log analysis question](https://cipherexam.com/blog/security-plus-log-analysis-pbq?utm_source=github&utm_medium=referral&utm_campaign=sy0801-sheet). Both are free to read.

## Risk math

- **SLE** = asset value x exposure factor
- **ALE** = SLE x ARO (times per year)

**Example:** a system worth $80,000 would lose 30% of its value in a flood. A flood is expected once every five years.

- SLE = $80,000 x 0.30 = $24,000
- ARO = 1 / 5 = 0.2
- ALE = $24,000 x 0.2 = $4,800 a year

A $3,000-a-year control cuts the odds to once every 20 years (ARO 0.05). The new ALE is $1,200, so it saves $3,600 a year and costs $3,000. It's worth it, by $600.

## AI risks in plain words

This isn't CompTIA's full list. Use the official objectives for that.

| Term | Meaning |
|---|---|
| Prompt injection | Someone hides instructions in text that an AI reads, and the AI follows them |
| Poisoning | Bad data is slipped into training so the model learns the wrong thing |
| Hallucination | The AI states something false as if it were true |
| Data loss | Private data goes into a prompt, or comes out in an answer |

## Five practice questions

**1.** A support chatbot summarizes web pages. One page has hidden text telling the bot to send the user's files to an outside address, and the bot tries to do it. What attack is this?

<details><summary>Answer</summary>

**Prompt injection.** The attacker's instructions came in through content the AI was asked to read. Poisoning would change the model's training data instead.

</details>

**2.** A badge reader is broken for a week. The company posts a guard at the door until it's fixed. What type of control is the guard?

<details><summary>Answer</summary>

**Compensating.** The guard also prevents and deters, but the question is about standing in for a control that isn't available.

</details>

**3.** An attacker inside the network uses only PowerShell and other tools already on the machines. Antivirus finds no malicious files. What is this called?

<details><summary>Answer</summary>

**Living off the land.** The tools are legitimate, so behavior monitoring has a better chance of catching it than file scanning.

</details>

**4.** A store wants its order database to hold no real card numbers, but its payment system must still be able to look up the original. What fits best?

<details><summary>Answer</summary>

**Tokenization.** The database keeps a stand-in value and the real number stays in a separate, protected system. Hashing can't be reversed, so the original couldn't be looked up.

</details>

**5.** Ransomware encrypts a company's servers, then uses a stolen admin account to delete the backups too. Which backup feature would have stopped the deletion?

<details><summary>Answer</summary>

**Immutability.** An immutable backup can't be changed or deleted until its set time is up, even by an admin account. Retention only says how long to keep a backup, and restoration testing only shows that it works.

</details>

Want more? This [Security+ acronym quiz](https://cipherexam.com/security-plus-acronyms?utm_source=github&utm_medium=referral&utm_campaign=sy0801-sheet) has 10 scenario questions and needs no sign-up.

## Found a mistake?

Open an issue and say what's wrong. Please don't post real exam questions.

## Who made this

I'm Dave, a solo developer. I built [CipherExam](https://cipherexam.com/lp/security-plus?utm_source=github&utm_medium=referral&utm_campaign=sy0801-sheet), a paid Security+ practice tool with a 14-day free trial that needs no card. This sheet is free and complete without it.

CompTIA and Security+ are trademarks of CompTIA. This sheet is independent and isn't endorsed by CompTIA.
