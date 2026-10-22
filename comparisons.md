# CC Commonly Confused Services and Concepts

Side-by-side comparisons of the CC services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Security Principles](#domain-1-security-principles)
- [Domain 2: Security Governance](#domain-2-security-governance)
- [Domain 3: Identity And Access Management (IAM) Concepts](#domain-3-identity-and-access-management-iam-concepts)
- [Domain 4: Networking and Cloud Security Concepts](#domain-4-networking-and-cloud-security-concepts)
- [Domain 5: Security Operations and Incident Response](#domain-5-security-operations-and-incident-response)

## Domain 1: Security Principles

### Confidentiality vs Integrity vs Availability

|                  | Confidentiality                                    | Integrity                                                     | Availability                                                    |
| ---------------- | -------------------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------- |
| What it protects | Secrecy: only authorized parties can read the data | Trustworthiness: data stays accurate and unaltered            | Access: authorized users can reach data and systems when needed |
| Key controls     | Encryption, access control, classification         | Hashing, digital signatures, input validation, change control | Redundancy, backups, UPS, DR sites                              |
| Typical failure  | Snooping, stolen laptop, phishing, oversharing     | Tampering, corruption, accidental edits                       | DoS/DDoS, ransomware, outages, disasters                        |
| Exam cue         | "viewed", "disclosed", "leaked"                    | "altered", "modified", "tampered"                             | "offline", "unreachable", "down"                                |

**Remember:** encryption protects confidentiality, hashing protects integrity, and backups protect availability.

### Authentication vs Authorization vs Accounting

|           | Authentication             | Authorization               | Accounting                     |
| --------- | -------------------------- | --------------------------- | ------------------------------ |
| Question  | Who are you?               | What may you do?            | What did you do?               |
| Mechanism | Passwords, MFA, biometrics | Permissions, roles, ACLs    | Logs, audit trails             |
| When      | At login                   | After login, on each access | Continuously, reviewed later   |
| Exam cue  | "prove identity", "factor" | "permissions", "allowed to" | "log", "audit trail", "record" |

**Remember:** they always run in this order. Accounting records actions and also supports non-repudiation, but it does not block anything.

### Policy vs Standard vs Procedure vs Guideline

|           | Policy                       | Standard                                  | Procedure                              | Guideline                     |
| --------- | ---------------------------- | ----------------------------------------- | -------------------------------------- | ----------------------------- |
| Mandatory | Yes                          | Yes                                       | Yes                                    | No                            |
| Detail    | High-level management intent | Specific, measurable values               | Ordered step-by-step instructions      | Flexible advice               |
| Example   | "Protect sensitive data"     | "AES-256 full-disk encryption on laptops" | Numbered steps to encrypt a new laptop | "Try a multi-word passphrase" |
| Exam cue  | "management intent", "broad" | "must use", specific settings             | "step-by-step", "in order"             | "recommended", "optional"     |

**Remember:** only the guideline is optional. The level of detail rises from policy to standard to procedure.

### Technical vs Administrative vs Physical controls

|              | Technical (logical)                       | Administrative (managerial)                                  | Physical                                      |
| ------------ | ----------------------------------------- | ------------------------------------------------------------ | --------------------------------------------- |
| Enforced by  | Hardware and software, automatically      | People following rules and processes                         | Tangible barriers and guards around a place   |
| Examples     | Firewalls, encryption, ACLs, IDS/IPS, MFA | Policies, training, background checks, risk assessments, SoD | Locks, fences, guards, badges, CCTV, mantraps |
| Classic trap | The system enforcing a password rule      | The written password policy                                  | Badge readers and guards are still physical   |
| Exam cue     | "software", "automatically blocks"        | "policy", "training", "hiring"                               | "door", "perimeter", "entry to the building"  |

**Remember:** classify by what enforces the control, not by who wrote the rule. Type (how it works) and function (what it achieves) are separate questions.

### Due Care vs Due Diligence

|              | Due care                                   | Due diligence                                          |
| ------------ | ------------------------------------------ | ------------------------------------------------------ |
| Essence      | Doing what is reasonable                   | Finding out what is reasonable                         |
| Activities   | Patching, encrypting, training, responding | Risk assessments, vendor reviews, audits, verification |
| Failure mode | Negligence: a known risk with no action    | Acting blind: controls aimed without investigation     |
| Exam cue     | "prudent person", "took precautions"       | "researched", "assessed", "evaluated", "verified"      |

**Remember:** diligence is the homework and care is the action. Each one needs the other.

## Domain 2: Security Governance

### Business Continuity vs Disaster Recovery

|          | Business continuity (BC)                                         | Disaster recovery (DR)                                           |
| -------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| Goal     | Keep essential business operations going                         | Bring IT systems and data back                                   |
| Scope    | Whole organization: people, processes, facilities, suppliers, IT | Technology only: systems, applications, data                     |
| Timing   | While the disruption is under way                                | Once the event has happened, until operations are back to normal |
| Example  | Staff take orders over the phone during the web store outage     | Rebuild the web store's servers from last night's backup         |
| Exam cue | "keep operating", "alternate workspace", "manual workaround"     | "restore systems", "recover data", "failover"                    |

**Remember:** DR is a subset of BC, and both are built on the findings of the BIA.

### RTO vs RPO

|          | Recovery Time Objective (RTO)                 | Recovery Point Objective (RPO)                                        |
| -------- | --------------------------------------------- | --------------------------------------------------------------------- |
| Question | How quickly must the system be back?          | How much data can we afford to lose?                                  |
| Measures | Downtime, looking forward from the outage     | Lost data, looking back from the outage                               |
| Drives   | Recovery method and recovery site choice      | Backup or replication frequency                                       |
| Exam cue | "restored within X hours", "maximum downtime" | "lose no more than X hours of data", "how old can the last backup be" |

**Remember:** RTO is about time to recover and RPO is about the point in time you recover to. The RPO sets how often you back up.

### Hot Site vs Warm Site vs Cold Site

|                | Hot site                                  | Warm site                         | Cold site                      |
| -------------- | ----------------------------------------- | --------------------------------- | ------------------------------ |
| What is ready  | Hardware, software, and near-current data | Power, network, and some hardware | Space, power, and cooling only |
| Recovery speed | Minutes to hours                          | Hours to days                     | Days to weeks                  |
| Cost           | Highest                                   | Moderate                          | Lowest                         |
| Exam cue       | "take over almost immediately"            | "some equipment in place"         | "empty facility", "cheapest"   |

**Remember:** pick the cheapest site that still meets the RTO.

### RAID vs Backups

|                  | RAID                                                            | Backup                                                    |
| ---------------- | --------------------------------------------------------------- | --------------------------------------------------------- |
| What it is       | Data spread or mirrored across several disks in one live system | A separate copy of data stored apart from the live system |
| Protects against | A single drive failing                                          | Data loss: deletion, corruption, ransomware, site loss    |
| Weakness         | Copies deletions and encryption to every disk at once           | Only proven once a restore has been tested                |
| Exam cue         | "drive failure", "keep running"                                 | "restore", "recover lost files", "off site"               |

**Remember:** RAID is redundancy, not a backup. You need both.

### KPI vs KRI

|             | Key Performance Indicator (KPI)                     | Key Risk Indicator (KRI)                            |
| ----------- | --------------------------------------------------- | --------------------------------------------------- |
| Question    | Are we hitting our goals?                           | Is exposure getting worse?                          |
| Orientation | Mostly lagging, looking back                        | Leading, looking ahead                              |
| Tied to     | The goals of a process                              | A specific risk and its threshold                   |
| Example     | Average time to patch critical systems last quarter | A growing count of overdue critical patches         |
| Exam cue    | "measures performance", "achievement of goals"      | "early warning", "leading indicator", "rising risk" |

**Remember:** a KPI grades the past. A KRI warns about the future, and crossing its threshold escalates to management.

## Domain 3: Identity And Access Management (IAM) Concepts

### DAC vs MAC vs RBAC

|             | DAC (Discretionary)                     | MAC (Mandatory)                                | RBAC (Role-based)                                          |
| ----------- | --------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| Who decides | The resource owner                      | The system, using centrally set policy         | Administrators, through role assignments                   |
| Mechanism   | Owner-managed permissions and ACLs      | Object labels compared with subject clearances | Permissions attached to job roles                          |
| Strength    | Flexible, fast sharing                  | Most restrictive; users cannot override        | Scales well; simplifies onboarding, transfers, and reviews |
| Weakness    | Relies on every owner choosing well     | Rigid and costly to administer                 | Roles need careful design and upkeep                       |
| Exam cue    | "creator decides", "user shares a file" | "classification", "clearance", "label"         | "job function", "same access as the team"                  |

**Remember:** ask who decides. The owner means DAC, the system means MAC, and the role means RBAC. When decisions depend on conditions such as device or time of day, it is ABAC.

### Least Privilege vs Need-to-Know

|          | Least privilege                                                 | Need-to-know                                                                      |
| -------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Scope    | All rights: read, write, execute, delete, administer            | Access to a specific piece of information                                         |
| Rule     | Grant only the minimum access the task requires                 | Share only with people whose current duties require that item                     |
| Example  | A payroll clerk gets the payroll app, not the customer database | A cleared officer is still denied details of an operation they are not working on |
| Exam cue | "minimum access", "only what the job needs"                     | "same clearance, but no business reason"                                          |

**Remember:** need-to-know narrows access further, even among people at the same authorization level.

### Separation of Duties vs Dual Control vs Job Rotation

|              | Separation of duties                                     | Dual control                                                   | Job rotation                                                    |
| ------------ | -------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------- |
| How it works | Different people own different stages of one process     | Two people must act together on the same step                  | People periodically move between roles                          |
| Main purpose | Prevent one person from both committing and hiding fraud | Stop any single person from completing a critical action alone | Detect long-running fraud when someone new takes over           |
| Example      | The vendor creator cannot approve vendor payments        | Two key holders, or a split master password                    | Rotating who reconciles the accounts                            |
| Exam cue     | "one person controls the whole process"                  | "two people at once"                                           | "cross-training", "fraud surfaces when someone else takes over" |

**Remember:** SoD splits the process, dual control doubles up on a single step, and rotation (like mandatory vacations) is mainly detective.

### Privilege Creep vs Orphaned Account

|                    | Privilege creep                                               | Orphaned account                                         |
| ------------------ | ------------------------------------------------------------- | -------------------------------------------------------- |
| JML stage          | Mover                                                         | Leaver                                                   |
| What happens       | Access from earlier roles is never removed and builds up      | The account stays active after its owner has left        |
| Why it's dangerous | One stolen credential exposes far more than one role's access | Nobody watches it, so misuse goes unnoticed              |
| Fix                | Periodic access reviews, and revoking old access at transfer  | Prompt, ideally automated, deprovisioning: disable first |
| Exam cue           | "changed roles and still has old permissions"                 | "former employee's account still works"                  |

**Remember:** reviews catch creep in people who stay, and deprovisioning prevents orphans when people leave.

## Domain 4: Networking and Cloud Security Concepts

### OSI Model vs TCP/IP Model

|              | OSI model                                                                   | TCP/IP model                                          |
| ------------ | --------------------------------------------------------------------------- | ----------------------------------------------------- |
| What it is   | Seven-layer conceptual reference for describing network functions           | Four-layer model that real networks implement         |
| Layers       | Physical, Data Link, Network, Transport, Session, Presentation, Application | Network Access, Internet, Transport, Application      |
| Key mappings | Layers 5-7 / Layer 4 / Layer 3 / Layers 1-2                                 | Application / Transport / Internet / Network Access   |
| Use it when  | Naming where a problem or control sits (routing = Layer 3, MAC = Layer 2)   | Describing how traffic actually flows on the internet |
| Exam cue     | "Seven layers", "which layer handles routing"                               | "Four layers", "Internet layer"                       |

**Remember:** TCP/IP's Application layer swallows OSI's top three, and its Internet layer is simply OSI Layer 3.

### Stateless Firewall vs Stateful Firewall

|                     | Stateless firewall                               | Stateful firewall                                            |
| ------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| What it is          | Packet filter that judges each packet on its own | Filter that tracks active connections in a state table       |
| Return traffic      | Needs broad rules to let replies back in         | Allows replies to sessions started from inside automatically |
| Unsolicited inbound | Cannot tell a probe from a reply                 | Dropped if it matches no known connection                    |
| Use it when         | Simple address and port filtering is enough      | You want tighter, simpler rules (the modern default)         |
| Exam cue            | "Each packet in isolation", "no memory"          | "Tracks connection state", "state table"                     |

**Remember:** stateful firewalls remember conversations; stateless firewalls see only the packet in front of them.

### Remote Access VPN vs Site-to-Site VPN

|                 | Remote access VPN                               | Site-to-site VPN                                      |
| --------------- | ----------------------------------------------- | ----------------------------------------------------- |
| Connects        | One user's device to the organization's network | Two whole networks, such as a branch and headquarters |
| Client software | Required on the user's device                   | None; the gateways build the tunnel                   |
| Duration        | Started by the user when needed                 | Permanent tunnel                                      |
| Exam cue        | "Employee on public Wi-Fi", "work from home"    | "Link two offices", "between two firewalls"           |

**Remember:** both give confidentiality over an untrusted network. The difference is one person versus two networks.

### Perimeter (Castle-and-Moat) vs Zero Trust

|                        | Perimeter model                          | Zero Trust                                                          |
| ---------------------- | ---------------------------------------- | ------------------------------------------------------------------- |
| Basis of trust         | Network location: inside is trusted      | No implicit trust; every request is verified                        |
| When access is checked | Once, at the edge or at login            | Continuously, per request                                           |
| Access granted         | Broad access to the internal network     | Least privilege, one resource at a time                             |
| Attitude to the inside | Assumed safe                             | Assume breach                                                       |
| Exam cue               | "Trusted internal network", "hard shell" | "Never trust, always verify", "assume breach", "micro-segmentation" |

**Remember:** if an answer grants access because the request came from inside the network, it is the perimeter model, not Zero Trust.

### IaaS vs PaaS vs SaaS

|                         | IaaS                                | PaaS                                   | SaaS                            |
| ----------------------- | ----------------------------------- | -------------------------------------- | ------------------------------- |
| What you rent           | Virtual machines, storage, networks | A managed platform to run your code    | A finished application          |
| Who patches the OS      | Customer                            | Provider                               | Provider                        |
| Customer still owns     | OS up, apps, data, access           | Apps, data, access                     | Data, users, settings           |
| Customer responsibility | Most                                | Middle                                 | Least                           |
| Exam cue                | "Rent virtual machines"             | "Deploy code without managing servers" | "Web email", "CRM in a browser" |

**Remember:** the more the provider manages, the less you secure, but data and identities stay yours in all three.

## Domain 5: Security Operations and Incident Response

### Symmetric Encryption vs Asymmetric Encryption vs Hashing

|              | Symmetric encryption            | Asymmetric encryption                               | Hashing                                              |
| ------------ | ------------------------------- | --------------------------------------------------- | ---------------------------------------------------- |
| Keys         | A single secret both sides hold | A public key plus a private key                     | None                                                 |
| Reversible   | Yes, with the same key          | Yes, with the other key of the pair                 | No, one-way                                          |
| Main purpose | Confidentiality for bulk data   | Key exchange and digital signatures                 | Integrity checks and password storage                |
| Speed        | Fast                            | Slow                                                | Fast                                                 |
| Example      | AES                             | RSA                                                 | SHA-256                                              |
| Exam cue     | "One shared key", "bulk data"   | "Key pair", "key distribution", "digital signature" | "One-way", "fixed-length digest", "verify integrity" |

**Remember:** hashing is never the answer to keeping data secret. It proves data did not change; it hides nothing.

### Masking vs Encryption vs Sanitization

|               | Masking                                               | Encryption                                        | Sanitization                                            |
| ------------- | ----------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------- |
| What it does  | Hides some or all characters in what is displayed     | Transforms data into ciphertext with a key        | Removes data from media so it cannot be recovered       |
| Original data | Still intact in the system                            | Recoverable by a key holder                       | Gone for good                                           |
| Use it when   | Staff need part of a value, or test data must be safe | Stored or transmitted data must stay confidential | Media is reused, sold, or discarded                     |
| Exam cue      | "Show only the last four digits"                      | "Unreadable without the key"                      | "Unrecoverable before disposal", "degauss", "overwrite" |

**Remember:** masking controls what people see, encryption controls who can read, and sanitization makes sure nothing is left to read.

### Vulnerability Scanning vs Penetration Testing

|            | Vulnerability scanning                                  | Penetration testing                                     |
| ---------- | ------------------------------------------------------- | ------------------------------------------------------- |
| What it is | Automated check against known weaknesses                | Authorized, largely manual attack simulation            |
| Action     | Identifies likely weaknesses                            | Exploits weaknesses to prove impact                     |
| Coverage   | Broad and shallow                                       | Narrow and deep                                         |
| Frequency  | Regular, often monthly or after changes                 | Periodic, such as yearly or after major changes         |
| Exam cue   | "Automated", "known vulnerabilities", "severity report" | "Exploit", "demonstrate what an attacker could achieve" |

**Remember:** the deciding verb is "exploit". A scan never exploits; a penetration test always tries to.

### SAST vs DAST

|             | SAST (static)                                | DAST (dynamic)                                                     |
| ----------- | -------------------------------------------- | ------------------------------------------------------------------ |
| Examines    | Source code that is never executed           | The live, running application                                      |
| Perspective | Inside out                                   | Outside in, like an attacker                                       |
| When        | Early in development                         | Once the application runs                                          |
| Finds       | Flaws in the code, located to the exact line | Problems that only show up at runtime, including misconfigurations |
| Exam cue    | "Without running it", "review the code"      | "Running application", "send malicious inputs"                     |

**Remember:** static reads the code, dynamic pokes the live app. Each catches what the other misses.

### Red Team vs Blue Team vs Purple Team

|              | Red team                                   | Blue team                                 | Purple team                                  |
| ------------ | ------------------------------------------ | ----------------------------------------- | -------------------------------------------- |
| Role         | Offense: simulates real attackers          | Defense: monitors, detects, responds      | Red and blue working together                |
| Relationship | Usually operates without warning defenders | Defends against red or real attackers     | Open sharing of techniques and detections    |
| Goal         | Show whether attackers can get in          | Show whether defenders notice and contain | Improve both sides through feedback          |
| Exam cue     | "Simulates adversaries"                    | "Detects and responds"                    | "Collaborate", "share findings in real time" |

**Remember:** red plus blue makes purple. It is a joint exercise, not a separate team.

[← Back to the study guide](README.md)
