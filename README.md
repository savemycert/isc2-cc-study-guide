# CC Study Guide: ISC2 Certified in Cybersecurity (CC)

A free, open study guide for the **ISC2 Certified in Cybersecurity (CC)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Security Principles](#domain-1-security-principles)
  - [Domain 2: Security Governance](#domain-2-security-governance)
  - [Domain 3: Identity And Access Management (IAM) Concepts](#domain-3-identity-and-access-management-iam-concepts)
  - [Domain 4: Networking and Cloud Security Concepts](#domain-4-networking-and-cloud-security-concepts)
  - [Domain 5: Security Operations and Incident Response](#domain-5-security-operations-and-incident-response)
- [How to study for CC](#how-to-study-for-cc)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CC |
| Level | Foundational |
| Questions | 100–125 |
| Time limit | 120 min |
| Passing score | 700 / 1000 |
| Format | Adaptive (CAT), multiple choice & more |
| Exam fee | $199 |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [ISC2 Certified in Cybersecurity exam outline](https://www.isc2.org/certifications/cc/cc-certification-exam-outline) from ISC2.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Security Principles](#domain-1-security-principles) | 24% | 5 |
| 2 | [Security Governance](#domain-2-security-governance) | 17% | 4 |
| 3 | [Identity And Access Management (IAM) Concepts](#domain-3-identity-and-access-management-iam-concepts) | 20% | 2 |
| 4 | [Networking and Cloud Security Concepts](#domain-4-networking-and-cloud-security-concepts) | 22% | 3 |
| 5 | [Security Operations and Incident Response](#domain-5-security-operations-and-incident-response) | 17% | 5 |

That is 5 domains and 19 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

ISC2 publishes some weights with decimals (for example 17.3%). The figures here are rounded to add up to 100%.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-security-principles.md) | Security Principles: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-security-governance.md) | Security Governance: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-identity-and-access-management-iam-concepts.md) | Identity And Access Management (IAM) Concepts: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-networking-and-cloud-security-concepts.md) | Networking and Cloud Security Concepts: condensed revision notes per topic |
| [Domain 5 notes](notes/domain-5-security-operations-and-incident-response.md) | Security Operations and Incident Response: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Security Principles

**Weight: 24%.** Core cybersecurity concepts, risk management, governance, controls, and professional ethics.

📝 Revision notes: [Domain 1: Security Principles](notes/domain-1-security-principles.md)

- [ ] **Understand cybersecurity concepts**
  <br>Confidentiality, integrity, and availability (the CIA triad); Authentication, Authorization, and Accounting (AAA); non-repudiation; and privacy.
  - 📖 Lesson: [CIA Triad, AAA, and Non-Repudiation: Core ISC2 CC Security Concepts](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cybersecurity-concepts-cia-triad-aaa/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: CIA = Confidentiality (only authorized eyes), Integrity (accurate and unaltered), Availability (usable when needed)
  - Must know: Match controls to properties: encryption protects confidentiality, hashing protects integrity, backups and redundancy protect availability
- [ ] **Understand risk management concepts**
  <br>The risk management lifecycle and the risk management processes (identification, assessment, treatment, and monitoring).
  - 📖 Lesson: [Risk Management for the ISC2 CC Exam: Lifecycle, Assessment, and Treatment](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/risk-management-lifecycle-process/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Risk = likelihood x impact; it exists only where a threat can exploit a vulnerability in an asset
  - Must know: Threat is the external potential for harm; vulnerability is the internal weakness it exploits - keep them separate
- [ ] **Understand governance concepts**
  <br>Regulations and laws; frameworks and guidelines; and policies, standards (e.g., ISO, Center for Internet Security), and procedures.
  - 📖 Lesson: [Security Governance: Laws, Frameworks, Policies, Standards, Procedures](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-governance-laws-frameworks-policies/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Laws and regulations are mandatory, externally imposed, and enforced by government regulators with penalties
  - Must know: GDPR reaches non-EU organizations that offer goods or services to, or monitor, people in the EU; it turns on location, not citizenship
- [ ] **Understand cybersecurity controls**
  <br>Technical controls, administrative controls, and physical controls, and how they combine to reduce risk.
  - 📖 Lesson: [Security Controls: Technical, Administrative, and Physical Types](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-controls-technical-administrative-physical/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Control type describes implementation: technical (logical), administrative (managerial), or physical
  - Must know: Technical controls are enforced by hardware and software: firewalls, encryption, ACLs, IDS and IPS, MFA
- [ ] **Maintain professional and ethical conduct**
  <br>Professional code of conduct; due care and due diligence; and the ISC2 Code of Ethics.
  - 📖 Lesson: [ISC2 Code of Ethics, Due Care, and Due Diligence for the CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/isc2-code-of-ethics-due-care-due-diligence/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Due care is action: taking the reasonable precautions a prudent person would take; falling below that standard is negligence.
  - Must know: Due diligence is investigation and verification: the ongoing research and checking that informs due care and confirms it works.

### Domain 2: Security Governance

**Weight: 17%.** Governance, Risk, and Compliance; redundancy (BC/DR); security awareness; and measuring effectiveness.

📝 Revision notes: [Domain 2: Security Governance](notes/domain-2-security-governance.md)

- [ ] **Plan Governance, Risk, and Compliance (GRC)**
  <br>The purpose and importance of Governance, Risk, and Compliance (GRC), and GRC frameworks and tools.
  - 📖 Lesson: [Governance, Risk, and Compliance (GRC) for the ISC2 CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/governance-risk-compliance-grc/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Governance is leadership setting direction: policy, accountability, and alignment of security with business objectives.
  - Must know: Governance decides what should happen and verifies it did; management executes it day to day.
- [ ] **Understand redundancy**
  <br>Redundancy through Business Continuity (BC) and Disaster Recovery (DR).
  - 📖 Lesson: [Business Continuity, Disaster Recovery, and Redundancy Explained](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/business-continuity-disaster-recovery-redundancy/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: BC keeps critical business functions running during a disruption; DR restores IT systems and data after it.
  - Must know: DR is a subset of BC: BC covers people, processes, and facilities, while DR focuses only on IT.
- [ ] **Understand security awareness**
  <br>Organizational culture (importance of security, security leadership) and awareness concepts (social engineering, password protection, phishing).
  - 📖 Lesson: [Security Awareness: Social Engineering, Phishing, and Password Hygiene](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-awareness-social-engineering-phishing/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Security is everyone's responsibility; leadership tone from the top and a blame-free reporting culture make awareness effective
  - Must know: Executives get no exemptions: reduce friction with an easier factor such as a hardware key, because whaling targets need MFA most
- [ ] **Measure cybersecurity effectiveness**
  <br>Key metrics and Key Risk Indicators (KRIs); and dashboards, scorecards, and reports.
  - 📖 Lesson: [Measuring Security Effectiveness: Metrics, KPIs, and Key Risk Indicators](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/measuring-security-effectiveness-metrics-kris/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: You cannot manage what you do not measure; metrics turn security from faith into evidence for decisions
  - Must know: Good metrics are meaningful and actionable; a number nobody acts on is a vanity metric

### Domain 3: Identity And Access Management (IAM) Concepts

**Weight: 20%.** Identity lifecycle management and logical access controls.

📝 Revision notes: [Domain 3: Identity And Access Management (IAM) Concepts](notes/domain-3-identity-and-access-management-iam-concepts.md)

- [ ] **Understand identity life cycle management**
  <br>Roles definition, provisioning, review, and deprovisioning; and identity frameworks and tools.
  - 📖 Lesson: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: The identity life cycle is roles definition, provisioning, review and deprovisioning; it is a loop, and recurring review findings are fixed in the role definition.
  - Must know: Provision from the job's own role profile only: never copy a colleague's or manager's access, and have the resource owner approve any exception before it is granted.
- [ ] **Understand logical access controls**
  <br>The Principle of Least Privilege (PoLP), Separation of Duties (SoD), and access control models (e.g., DAC, MAC, RBAC).
  - 📖 Lesson: [Logical Access Controls: Least Privilege, DAC, MAC, and RBAC](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/logical-access-controls-least-privilege-rbac/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Least privilege: the minimum access current duties require, no more and no less, ending when the job or contract ends.
  - Must know: Administrators use a standard account daily and a personal privileged account only when needed; shared admin accounts destroy accountability.

### Domain 4: Networking and Cloud Security Concepts

**Weight: 22%.** Network security, network security architecture, and cloud security.

📝 Revision notes: [Domain 4: Networking and Cloud Security Concepts](notes/domain-4-networking-and-cloud-security-concepts.md)

- [ ] **Understand network security**
  <br>Networking concepts (OSI and TCP/IP models, IPv4/IPv6, VPN); firewalls (ports, applications); wireless (Wi-Fi, Bluetooth); and embedded systems (Industrial Control Systems) and the Internet of Things (IoT).
  - 📖 Lesson: [Network Security Basics: OSI Model, TCP/IP, Firewalls, and VPNs](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-osi-tcpip-firewalls-vpn/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: The OSI model has seven layers; the TCP/IP model has four, with the TCP/IP Application layer covering OSI layers 5 to 7.
  - Must know: IP addresses and routing are Layer 3; MAC addresses (48-bit, six hex pairs) and switches are Layer 2; TCP and UDP with port numbers are Layer 4.
- [ ] **Understand network security architecture**
  <br>Network segmentation (firewall zones, VLANs, micro-segmentation); Defense in Depth; and Zero Trust (ZT).
  - 📖 Lesson: [Network Security Architecture: Zero Trust, Defense in Depth, Segmentation](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-architecture-zero-trust-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Segmentation limits lateral movement: an attacker's foothold in one zone cannot freely reach systems in another.
  - Must know: The DMZ is a buffer zone between the untrusted internet and the trusted internal network, and it is where public-facing servers belong.
- [ ] **Understand cloud security**
  <br>Cloud characteristics (broad network access, rapid elasticity, measured service, on-demand self-service, resource pooling); service models; deployment models; and the shared security (responsibility) model.
  - 📖 Lesson: [Cloud Security: Shared Responsibility, IaaS vs PaaS vs SaaS, Deployment Models](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cloud-security-shared-responsibility-service-models/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: The five essential cloud characteristics: on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.
  - Must know: IaaS rents infrastructure (you manage the OS up), PaaS rents a managed platform (you bring code and data), SaaS rents a finished application (you bring data and users).

### Domain 5: Security Operations and Incident Response

**Weight: 17%.** Data security, security operations, incident response, asset protection, and security testing.

📝 Revision notes: [Domain 5: Security Operations and Incident Response](notes/domain-5-security-operations-and-incident-response.md)

- [ ] **Understand data security**
  <br>Data handling (classification, labeling, masking, sanitization); and encryption (symmetric, asymmetric, hashing, quantum-resistant cryptography).
  - 📖 Lesson: [Data Security: Classification, Masking, Sanitization, and Encryption Basics](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/data-security-classification-encryption/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Classification labels data by sensitivity (for example public, internal, confidential, restricted) and determines its protection; labeling marks the asset itself so DLP tools, gateways and people can enforce the class.
  - Must know: Classified data entered into a public generative AI service is data leakage (a confidentiality loss), not model poisoning, drift or prompt injection; AI-use rules are set per classification level, and labels let DLP block labeled data bound for public AI without banning the tool.
- [ ] **Understand security operations**
  <br>Logging and monitoring of security events; security event triage (incident use cases, prioritization, correlation); threat actors (types, motivations); cyber threat intelligence; and threat frameworks.
  - 📖 Lesson: [Security Operations: Logging, Monitoring, SIEM and Threat Intelligence](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-operations-logging-monitoring-threat-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Logs are the record of system events; monitoring means reviewing them continuously, not just after a breach.
  - Must know: A SIEM aggregates, normalizes, and correlates logs from across the environment and raises alerts; the SOC is the security team that operates it, while a NOC watches network availability and performance.
- [ ] **Understand Incident Response (IR)**
  <br>Implementing an Incident Response Plan (IRP) with data-handling policy; and Incident Response exercises (testing, tabletop).
  - 📖 Lesson: [Incident Response: The IR Plan, Phases, CSIRT and Tabletop Exercises](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/incident-response-plan-tabletop-exercises/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: An event is any observable occurrence; an incident is an event that harms or threatens confidentiality, integrity, or availability, or violates security policy.
  - Must know: The IRP is written and approved before an incident and defines criteria, roles and decision authority, escalation paths, procedures, and communication rules.
- [ ] **Understand asset protection**
  <br>Asset lifecycle management (End Of Life software and devices); and configuration and change management.
  - 📖 Lesson: [Asset Lifecycle, Configuration Management, and Change Management](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/asset-protection-lifecycle-configuration-change-management/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: You cannot protect what you do not know you have: the asset inventory is the foundation of asset protection.
  - Must know: The asset lifecycle runs acquisition, deployment, use, maintenance, and secure disposal; an asset is recorded at acquisition, even while it waits in storage.
- [ ] **Understand security testing**
  <br>Security readiness testing (blue, purple, and red teaming); application testing (vulnerability scanning, static and dynamic analysis, threat modeling); and physical penetration testing (phishing, tailgating, impersonation).
  - 📖 Lesson: [Security Testing: Red, Blue, and Purple Teams, Scanning, SAST, and DAST](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-testing-red-blue-purple-teaming/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
  - Must know: Red team attacks, blue team defends, purple team is red and blue collaborating to improve both; the white team referees and oversees the exercise.
  - Must know: An unannounced red team measures the blue team's unaided detection and response; purple teaming improves detections but cannot measure unaided performance.

## How to study for CC

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CC revision notes](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CC practice questions](https://www.savemycert.com/practice/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CC mock exam](https://www.savemycert.com/mocks/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CC cheat sheet](https://www.savemycert.com/cheat-sheet/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CC questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [ISC2 Certified in Cybersecurity exam outline](https://www.isc2.org/certifications/cc/cc-certification-exam-outline): the official source (ISC2)
- [CC certification overview](https://www.savemycert.com/certifications/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)
- [CC revision notes](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide): every lesson, free with an account
- [CC practice questions](https://www.savemycert.com/practice/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide): with an explanation on every option
- [CC mock exams](https://www.savemycert.com/mocks/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CC cheat sheet](https://www.savemycert.com/cheat-sheet/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by ISC2. ISC2 Certified in Cybersecurity (CC) and CC are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
