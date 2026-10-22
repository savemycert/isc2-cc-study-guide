# Domain 5: Security Operations and Incident Response (17%)

The day-to-day defensive domain: protecting data through its life, watching for attacks, responding when one lands, keeping assets under control, and testing defenses. Most questions hinge on telling look-alike terms apart.

## Understand data security

- **Classification**: sort data by sensitivity and value; the class sets access, encryption, storage, transport, and destruction rules. **Classification first, protection follows.**
  - Commercial: public → internal → confidential → restricted (names vary). Government: unclassified → confidential → secret → top secret.
- **Labeling**: puts the class on the asset (header, metadata, sticker) so handlers know the rules.
- **Data states:** _at rest_ (stored; disk or database encryption), _in transit_ (crossing a network; TLS), _in use_ (in memory; endpoint hardening and access control). In use is hardest, because processing normally needs readable data.
- **Masking**: hides some or all characters of a displayed value (card shown as ****-4321). Typical uses: restricting what staff in lower-privilege roles can view, and producing safe test data. No key and no reversal for the viewer, and the real value still exists.
- **Sanitization**: makes data unrecoverable, even forensically, before media is reused, sold, or discarded.
  - **Delete, empty recycle bin, quick format ≠ sanitization.** Only pointers go; the bits stay.
  - _Overwriting (wiping)_: new patterns over every location; media reusable.
  - _Degaussing_: magnetic field scrambles HDDs and tapes, usually ruining them. **Useless on SSDs and optical discs.**
  - _Physical destruction_: shred, pulverize, incinerate. Most certain; for the most sensitive data.
  - Cryptographic erasure (destroy the key) also exists; the three above are the core set.

|                  | Symmetric            | Asymmetric                       | Hashing     |
| ---------------- | -------------------- | -------------------------------- | ----------- |
| Keys             | One shared secret    | Public + private pair            | None        |
| Reversible       | Yes, same key        | Yes, with the paired key         | No, one-way |
| Main job         | Bulk confidentiality | Key exchange, digital signatures | Integrity   |
| Speed            | Fast                 | Slow                             | Fast        |
| Standard example | AES                  | RSA                              | SHA-256     |

- **Symmetric** weakness = **key distribution**: both sides need the same secret, one per pair of parties.
- **Asymmetric**: anyone encrypts with your public key; only your private key decrypts. Signing with the private key gives authentication, integrity, and non-repudiation.
- **Hybrid** (secure web sessions): asymmetric sets up a fresh symmetric key, symmetric carries the data.
- **Hashing**: any input → fixed-length digest; one flipped bit changes it completely. Used for integrity checks and password storage. Must be collision resistant. **No confidentiality.**
- **Quantum-resistant (post-quantum) cryptography**: ordinary-computer algorithms built to survive quantum attack. The worry centers on today's asymmetric algorithms such as RSA, and on **harvest now, decrypt later**.
- **Cues:** "which data needs the strongest controls" → classification; "last four digits" → masking; "unrecoverable before disposal" → sanitization; "stolen laptop, files unreadable" → encryption at rest.
- **Trap:** deletion as destruction, masking as encryption, hashing for secrecy. All wrong.

📖 Full lesson: [Data Security: Classification, Masking, Sanitization, and Encryption Basics](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/data-security-classification-encryption/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand security operations

- **Logs** record events (logins, file access, connections, errors); **monitoring** reviews them continuously. Logs also serve accountability, troubleshooting, compliance, and evidence.
- Protect logs: copy them to a central store attackers on a host cannot alter, and synchronize clocks so timelines line up.
- **SIEM** jobs: _aggregate_ events from many sources, _normalize_ formats, _correlate_ related events, _alert_ analysts. It detects; it does not block.
- **SOC**: the team that watches, investigates, and escalates. SOC = people; SIEM = their tool.
- **Triage**: rank alerts by **severity** and **business impact**. Malware on a server with customer financial data outranks the same alert on an isolated test box.
  - **Incident use cases** (ransomware behavior, brute force, exfiltration) predefine sources, triggers, priority, and next steps.
  - Outcome: false positive, benign, or escalate.
- **Correlation**: failed logins, then a foreign login, then a new admin account, then a big upload = one critical incident. Requiring several signals also **cuts false positives** and alert fatigue.

| Actor              | Profile                              | Usual motive                           |
| ------------------ | ------------------------------------ | -------------------------------------- |
| Nation-state / APT | Funded, stealthy, long-term presence | Espionage, sabotage                    |
| Organized crime    | Ransomware and fraud as a business   | Money                                  |
| Hacktivist         | Attacks for a cause                  | Ideology, protest                      |
| Insider            | Has legitimate access                | Revenge, money, coercion, carelessness |
| Script kiddie      | Runs others' tools                   | Notoriety, thrills                     |

- Insiders are dangerous because of access, not skill. APTs are defined by persistence and stealth.
- **Cyber threat intelligence (CTI)**: threat data turned into **actionable** knowledge. A list of bad IPs is data; "this group is phishing our sector, tighten email filtering" is intelligence.
  - _Strategic_: executives, long-term trends.
  - _Operational_: security managers and IR, current campaigns and methods.
  - _Tactical_: SOC and tools, IOCs (hashes, domains, IPs) for the SIEM.
- **MITRE ATT&CK**: public knowledge base of adversary behavior. **Tactic** = goal (why); **technique** = method (how).
- **Cyber Kill Chain** (Lockheed Martin), 7 stages: Reconnaissance → Weaponization → Delivery → Exploitation → Installation → Command and control → Actions on objectives. Cut any link and the intrusion fails.
- **Cues:** "collects and correlates logs" → SIEM; "ransom" → organized crime; "defacement over a policy" → hacktivist; "patient, funded, state secrets" → APT.

📖 Full lesson: [Security Operations: Logging, Monitoring, SIEM and Threat Intelligence](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-operations-logging-monitoring-threat-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand Incident Response (IR)

- **Event**: any observable occurrence. **Incident**: an event that harms or credibly threatens confidentiality, integrity, or availability, or breaks policy. Every incident is an event; few events are incidents.
- Declaring an incident activates the team, starts formal records, and can start notification deadlines, so the IRP must define it.
- **IRP**, approved in advance: definitions and severity levels, roles (including who may take systems offline), contact and escalation lists, per-phase procedures and playbooks, communication and notification rules. Review it on a schedule and after every incident or exercise.
- **NIST phases, in order:**
  1. Preparation (plan, team, training, monitoring, exercises)
  2. Detection and Analysis (confirm, scope, prioritize, document)
  3. Containment, Eradication and Recovery
  4. Post-Incident Activity (lessons learned, fed back into Preparation)
- Phase 3 order is fixed: **contain** → **eradicate** → **recover**. Eradicating before containing invites reinfection; recovering before eradicating puts clean systems back in a compromised network.
- **SANS PICERL**: Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned. Same work in six steps.
- **CSIRT**: predefined cross-functional team: IR lead (single decision point), analysts and IT, management (authorizes disruption, accepts risk), legal, communications, HR for insider cases.
- **Data-handling policy** supports IR: flags sensitive data, sets log retention so evidence exists, limits access to collected material. When legal action is possible, isolate a machine rather than wiping it.
- **Chain of custody**: unbroken written record of who collected each evidence item, when, how, where it was kept, and who touched it since. A gap can make evidence inadmissible.
- **Testing the plan** (part of Preparation):
  - _Tabletop_: facilitator walks the team through a scripted scenario; production untouched. Cheap and safe; exposes gaps like missing after-hours authority or unanswered legal questions.
  - Simulations and full-scale exercises take real actions under control.
  - Findings are documented and fed into plan updates.
- **Cues:** "discussion-based rehearsal" → tabletop; "documented evidence handling" → chain of custody; "harm to CIA" → incident.

📖 Full lesson: [Incident Response: The IR Plan, Phases, CSIRT and Tabletop Exercises](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/incident-response-plan-tabletop-exercises/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand asset protection

- **Asset inventory** comes first: an asset nobody knows about goes unpatched, unmonitored, and unassessed. Record type, owner, location, versions, data classification, criticality; keep it current with reviews and automated discovery.

| Lifecycle stage | Security work                                     |
| --------------- | ------------------------------------------------- |
| Acquisition     | Vet the vendor, add to inventory, assign an owner |
| Deployment      | Build to baseline, harden, patch before go-live   |
| Use             | Monitor, control access, keep the record accurate |
| Maintenance     | Patch and update via change management            |
| Disposal        | Sanitize or destroy media, remove from inventory  |

- **End of life (EOL)**: vendor support ends, so **no more security patches**. **Replace** before the date; if you can't yet, **isolate** (restricted segment, no internet, minimal connections, monitoring) as a stopgap. More scanning fixes nothing.
- **Disposal**: overwrite, degauss, or destroy; document it; get a certificate of destruction from third parties. Remember printer drives, phones, and USB sticks.
- **Secure baseline**: the approved, documented configuration for a system type. Gives **consistency** and makes deviations **detectable**.
- **Hardening**: shrink the attack surface: disable unneeded services and accounts, remove unused software, change default passwords, close unused ports, patch.
- **Configuration drift**: slow, unplanned divergence from the baseline, usually from small undocumented fixes. Detect with baseline audits or compliance tools; roll back or approve through change management.
- **Change management**, in order: Request → Review and approval (often a change advisory board) → Test, with a **rollback plan** ready → Implement (maintenance window) → Document.
- **Emergency change**: implement first with expedited approval, then review, approve, and document afterward. It skips the wait, never the accountability.
- Unmanaged change is a leading cause of incidents and outages. Fix: enforce the process.
- **Cues:** "device nobody knew about" → inventory; "drifting from approved settings" → drift; "undocumented change caused an outage" → change management failure; "no more vendor patches" → EOL, replace or isolate.

📖 Full lesson: [Asset Lifecycle, Configuration Management, and Change Management](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/asset-protection-lifecycle-configuration-change-management/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand security testing

- Legitimate testing is **authorized, scoped (rules of engagement), and documented**. Without permission it is an attack.
- **Teams:** _red_ plays the attacker, usually unannounced; _blue_ monitors, detects, responds; _purple_ is red and blue **collaborating** in real time to tune detection. Purple is not a separate team or a referee.

|           | Vulnerability scan          | Penetration test               |
| --------- | --------------------------- | ------------------------------ |
| Who       | Automated tool              | Skilled people with tools      |
| Action    | Identifies known weaknesses | Exploits them to prove impact  |
| Coverage  | Broad, shallow              | Narrow, deep                   |
| Frequency | Regular, frequent           | Periodic or after major change |

- Scans can raise false positives and miss business-logic or chained flaws. A pen test often starts with a scan.
- **SAST** (static): reads source code **without running it**, early in development, pinpointing file and line.
- **DAST** (dynamic): attacks the **running application** from outside, no source needed; finds runtime and configuration issues.
- **Threat modeling**: find threats **during design**, before anything is built. **STRIDE** = S Spoofing, T Tampering, R Repudiation, I Information disclosure, D Denial of service, E Elevation of privilege.
- **Physical penetration testing** targets people and premises:
  - _Phishing_: simulated lures; measures clicks and reports.
  - _Tailgating_: slipping through a secured door behind an authorized person. _Piggybacking_, where distinguished, means the insider knowingly lets them in.
  - _Impersonation_: posing as a courier, technician, new hire, or executive.
- **Cues:** "simulates attackers" → red; "share findings to improve" → purple; "without running it" → SAST; "running application" → DAST; "exploit, demonstrate impact" → pen test; "still being designed" → threat modeling.
- **Trap:** blended definitions (a scan that exploits, a static tool testing runtime behavior) are distractors.

📖 Full lesson: [Security Testing: Red, Blue, and Purple Teams, Scanning, SAST, and DAST](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-testing-red-blue-purple-teaming/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

[← Back to the study guide](../README.md)
