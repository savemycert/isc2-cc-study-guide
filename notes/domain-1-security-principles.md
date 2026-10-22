# Domain 1: Security Principles (24%)

The most heavily weighted CC domain, and the vocabulary base for the other four. Most items are short scenarios: name the property at stake, the risk response chosen, the document type, the control type or function, or the ethics canon that wins.

## Understand cybersecurity concepts

- **CIA triad**: the three goals every control serves.

| Property        | Plain meaning                           | Main controls                                                 | What breaks it                                                    |
| --------------- | --------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------- |
| Confidentiality | Only authorized parties can read it     | Encryption, access control, classification labels             | Sniffing, stolen laptops, phishing, shoulder surfing, oversharing |
| Integrity       | Data is accurate and unaltered          | Hashing, digital signatures, input validation, change control | Tampering, corruption, bad scripts, typing errors                 |
| Availability    | Usable by authorized people when needed | Redundancy, backups, UPS, DR sites, capacity planning         | DoS/DDoS, ransomware, power loss, hardware failure, disasters     |

- **Pairings to memorize:** encryption → confidentiality; hashing → integrity; backups and redundancy → availability.
- The three properties compete. More login steps and tighter permissions improve confidentiality but can slow or block legitimate users (availability). A hospital has to protect both at once.
- One incident can hit several properties. Ransomware makes files unusable (availability), and data-stealing variants also leak them (confidentiality).
- **Scenario cues:**
  - Staff member views a record with no business reason → confidentiality (a least-privilege or need-to-know failure).
  - Grades or payee details changed → integrity.
  - Site flooded offline → availability.
- **Integrity failures need no attacker.** A clerk's typo or a failing disk counts.
- **AAA, always in this order:**
  - _Authentication_: prove the identity you claimed. Identification (entering a username) comes just before it.
  - _Authorization_: decide what that proven identity may do (permissions, ACLs, roles).
  - _Accounting_: record what it actually did (logs, audit trails). It detects and supports investigation. It does not block anything.
- **Authentication factors:** something you know (password, PIN), something you have (smart card, security key, phone code), something you are (biometric).
- **MFA = two or more _different_ factor types.** Password plus PIN is still single-factor, because both are "know." Count the categories, not the prompts.
- **Non-repudiation**: the actor cannot credibly deny the action. The main mechanism is the **digital signature**, which is made with the signer's private key and checked with the public key. It also proves origin and integrity.
  - It fails with shared accounts. Logs can show the account acted, but not which person did.
- **Privacy vs confidentiality:**
  - Confidentiality protects any sensitive data (trade secrets, plans).
  - Privacy covers personal data only, and adds collection limits, purpose limits, retention limits, and the individual's rights.
  - You can keep data perfectly secret and still violate privacy by misusing it.
- **PII**: data that identifies a person alone or when combined (name, ID number, address, email, biometrics, date of birth plus postal code). GDPR is the most cited privacy law.
- **Trigger words:** altered/tampered → integrity; viewed/disclosed → confidentiality; offline/unreachable → availability; cannot deny → non-repudiation; personal data → privacy.

📖 Full lesson: [CIA Triad, AAA, and Non-Repudiation: Core ISC2 CC Security Concepts](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cybersecurity-concepts-cia-triad-aaa/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand risk management concepts

- **Vocabulary:**
  - _Asset_: anything of value (hardware, data, people, facilities, reputation).
  - _Threat_: a potential cause of harm (malware, flood, careless insider). A _threat actor_ is the entity behind an intentional threat. Natural events have no actor.
  - _Vulnerability_: a weakness a threat could exploit (unpatched server, weak password rules, untrained user, propped-open door).
  - _Likelihood_: how probable exploitation is. _Impact_: how much harm results.
- **Risk exists only where a threat meets a vulnerability in an asset you care about.** Threat = external potential for harm; vulnerability = internal weakness.
- **Risk = likelihood × impact.** A frequent but trivial event is low risk, and so is a catastrophic but near-impossible one. The goal is to prioritize, not to eliminate.
- **Risk matrix**: likelihood on one axis and impact on the other, banded into low, medium, and high.
- **Lifecycle (continuous):** identify → assess → treat → monitor → back to identify.
  - Identification comes first. Monitoring is what makes the process ongoing.
  - _Identification_ sources: asset inventory, scans, pen tests, audits, threat intel, incident history, interviews. The output is a **risk register** (risk, owner, rating, treatment).

|          | Qualitative                      | Quantitative                                                |
| -------- | -------------------------------- | ----------------------------------------------------------- |
| Output   | Ratings (low/medium/high, 1–5)   | Money: asset value, cost per incident, expected annual loss |
| Basis    | Expert judgment, workshops       | Data and frequency                                          |
| Plus     | Fast, cheap, easy to explain     | Supports cost-benefit decisions                             |
| Minus    | Subjective                       | Needs good data and effort                                  |
| Exam cue | "risk matrix", "high/medium/low" | dollar figures, "expected loss"                             |

- **Four treatments:**

| Response | Meaning                                             | Cue                                    |
| -------- | --------------------------------------------------- | -------------------------------------- |
| Avoid    | Stop or never start the risky activity              | "discontinue", "cancel the project"    |
| Mitigate | Add controls to cut likelihood or impact            | patching, firewalls, training, backups |
| Transfer | Shift the financial consequences to a third party   | insurance, outsourcing                 |
| Accept   | A documented, authorized decision to carry the risk | "leadership signs off"                 |

- **Traps:**
  - Avoid ends the activity, while mitigate keeps it running with controls.
  - Transfer moves the money, **not the accountability**. A breach is still your breach.
  - Ignoring a risk, or never finding it, is negligence, not acceptance.
  - **Management** accepts risk, not the security analyst.
- **Appetite vs tolerance:** appetite is leadership's overall stance on risk (a startup's is high, a bank's is low). Tolerance is the specific acceptable deviation for a given risk.
- **Inherent risk** = before controls. **Residual risk** = after controls. The target is residual risk at or below appetite and tolerance, never zero.
- **Monitoring:** register reviews, key risk indicators, control testing (an untested backup is a paper control), and reassessment triggered by mergers, new regulations, incidents, or new vulnerabilities.

📖 Full lesson: [Risk Management for the ISC2 CC Exam: Lifecycle, Assessment, and Treatment](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/risk-management-lifecycle-process/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand governance concepts

- **Hierarchy, top to bottom:** laws and regulations → frameworks → policy → standard → procedure, with guidelines alongside as advice.
- **Laws and regulations**: imposed by governments, mandatory, and backed by fines, sanctions, or criminal liability. You cannot opt out.
  - **GDPR**: EU regulation protecting personal data of people in the EU. It also reaches organizations based outside the EU.
  - **HIPAA**: US law protecting health information held by providers, insurers, and their business associates.
  - Only recognition is tested, not the articles.
- **Frameworks**: voluntary, externally written blueprints for a security program.
  - **NIST Cybersecurity Framework**: free, groups activities into high-level functions, used worldwide.
  - **ISO/IEC 27001**: the information security management system standard. Organizations can be audited and certified against it.
  - "Voluntary" can still be required by contract, or cited by a regulator as evidence of due care.
- **External standards bodies:** ISO/IEC, NIST, and CIS (configuration benchmarks and prioritized controls). Adopting one turns it into an internal mandatory standard.

| Document  | Mandatory? | Detail                                           | Example                                                     |
| --------- | ---------- | ------------------------------------------------ | ----------------------------------------------------------- |
| Policy    | Yes        | High-level management intent, technology-neutral | "Sensitive data must be protected from unauthorized access" |
| Standard  | Yes        | Specific, measurable values                      | "Laptops use AES-256 full-disk encryption"                  |
| Procedure | Yes        | Numbered, step-by-step tasks                     | Steps to reset a password after verifying the caller        |
| Guideline | **No**     | Recommended practice                             | "Consider a passphrase of several unrelated words"          |

- Two axes decide every classification: mandatory or not (only the guideline is optional), and level of detail (policy → standard → procedure).
- Policies stay high-level so they don't need re-approval every time a product changes.
- **Common policies:** acceptable use, data classification, access control.
- **Cues:**
  - "Management intent", "broad" → policy.
  - "Minimum 12 characters", specific settings → standard.
  - "Step-by-step", "checklist in order" → procedure.
  - "Recommended", "optional" → guideline.
  - "Which is voluntary?" → the framework.
- **Trap:** detailed does not mean optional. Procedures are mandatory.

📖 Full lesson: [Security Governance: Laws, Frameworks, Policies, Standards, Procedures](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-governance-laws-frameworks-policies/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand cybersecurity controls

- **Control**: any safeguard that reduces risk to an asset.
- There are two independent labels. **Type** is how the control is implemented. **Function** is what it achieves.
- **Types:**
  - _Technical (logical)_: enforced automatically by hardware or software. Examples: firewalls, encryption, ACLs, IDS/IPS, MFA, anti-malware.
  - _Administrative (managerial)_: people and process. Examples: policies, procedures, awareness training, background checks, risk assessments, separation of duties, job rotation, IR and BC plans.
  - _Physical_: protect tangible spaces and equipment. Examples: locks, guards, fences, badges and readers, CCTV, mantraps (access control vestibules), lighting, bollards, fire suppression.
- **Enforcement test:** ask what actually enforces it. Technology acting on its own → technical. Humans following rules → administrative. A barrier around a place → physical.
- **Boundary traps:**
  - A written password policy is administrative, while the login system rejecting short passwords is technical.
  - A badge reader is physical despite its electronics, because it controls entry to a space.
  - A security guard is physical, even though a guard is a person.
  - A hardware firewall is technical, because it governs network access.
- **Functions:**

| Function     | Does                                              | Examples                                                            |
| ------------ | ------------------------------------------------- | ------------------------------------------------------------------- |
| Preventive   | Blocks before it happens                          | Locked door, firewall rule, MFA, training                           |
| Detective    | Spots and records it                              | IDS, log review, CCTV review, audits                                |
| Corrective   | Restores after it happens                         | Restore from backup, patch the exploited flaw, quarantine malware   |
| Deterrent    | Discourages the attempt                           | Warning signs, visible cameras, visible guards                      |
| Compensating | Substitutes when the ideal control isn't feasible | Isolate and closely monitor an unpatchable legacy or medical device |

- **Deterrent vs preventive:** ask whether it still works if the attacker ignores it. A lock does (preventive). A sign does not (deterrent).
- **IDS vs IPS:** an IDS is technical and detective. An IPS is technical and preventive.
- **One type, often several functions:** CCTV is physical, detective, and deterrent. A fence is physical, deterrent, and preventive.
- **Defense in depth (layered security):** stack all three types so one failure is caught by the next. MFA backs up a phished password, disk encryption protects a stolen drive, and separation of duties limits an insider.
- **Trap:** if the question asks for a _type_, don't answer with a function such as "detective."

📖 Full lesson: [Security Controls: Technical, Administrative, and Physical Types](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-controls-technical-administrative-physical/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Maintain professional and ethical conduct

- **Why a code:** security staff hold broad, privileged access. A published code makes trust institutional and gives you firm grounds to refuse unethical orders.
- **Due care** = _doing_. Take the precautions a prudent person would take (the **prudent person rule**): patch, turn on MFA, back up, encrypt, train, respond. Its failure is **negligence**.
- **Due diligence** = _finding out_. The ongoing research and verification that shows what care is needed and whether it works: risk assessments, vendor reviews, audits, log reviews, and checking that patches landed.
- The two form a loop: diligence informs care, and further diligence verifies it.
- **Cues:** researching, assessing, evaluating, or verifying → due diligence. Implementing, fixing, or "prudent person" → due care.
- **ISC2 Code of Ethics** = a preamble plus four mandatory canons. Adherence is a **condition of certification** for every ISC2 member and certification holder, CC included.
  - The preamble stresses adhering to high standards, _and being seen to adhere_.
- **Canons, in priority order:**
  1. Protect society, the common good, necessary public trust and confidence, and the infrastructure.
  2. Act honorably, honestly, justly, responsibly, and legally.
  3. Provide diligent and competent service to principals.
  4. Advance and protect the profession.
- **Principals** = your employer and clients.
- **Conflicts:** the higher canon wins, mechanically, with no case-by-case weighing.
  - A manager says to hide a flaw that exposes hospital customers. Canons 1 and 2 outrank canon 3.
  - Push for fixing and disclosure **through proper channels**: escalate internally, document, and follow lawful disclosure.
- **Canon 2 is a floor:** an illegal act always violates the Code, but being legal alone is not enough.
- **Enforcement:** complaints go to ISC2 with evidence and are reviewed by an ethics committee. Sanctions go up to **revocation**. Filing a baseless complaint is itself unethical.
- **Answering method:** pick the right priority _and_ a responsible method. Distractors often pair the right priority with a reckless act, such as going to the press first.

📖 Full lesson: [ISC2 Code of Ethics, Due Care, and Due Diligence for the CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/isc2-code-of-ethics-due-care-due-diligence/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

[← Back to the study guide](../README.md)
