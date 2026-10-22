# CC Sample Questions with Answers

20 worked practice questions for the **ISC2 Certified in Cybersecurity (CC) (CC)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CC practice questions](https://www.savemycert.com/practice/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide) on SaveMyCert.

## Question 1

*Security Principles*

**Which security principle is concerned with preventing the disclosure of sensitive information, whether business plans or personal records, to anyone who is not authorized to see it?** Choose one.

- **a.** Privacy
- **b.** Integrity
- **c.** Non-repudiation
- **d.** Confidentiality

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Privacy concerns individuals' rights over their own personal data. The stem also covers business plans, which are not personal data, so the broader principle is confidentiality.
- **b** ❌ Integrity protects information from unauthorized or accidental change. It is about whether the data can be trusted, not about who may read it.
- **c** ❌ Non-repudiation proves who performed an action so it cannot be credibly denied. It does not control who may read information.
- **d** ✅ Confidentiality keeps any sensitive information, business or personal, from being disclosed to people, processes or systems that are not authorized to see it.

**The concept.** Confidentiality means information is disclosed only to authorized people, processes and systems. Privacy is a related but narrower concept that applies to personal data about individuals.

**Why this is correct.** Preventing unauthorized disclosure of any sensitive information is the definition of confidentiality. Privacy is the tempting near-twin, but it covers only personal data and adds rights over collection and use; business plans fall outside it. Integrity is about unauthorized change and availability about timely access, so neither describes restricting who may see data.

**How to reason it out**

1. Identify what the stem protects against: disclosure to unauthorized people.
2. Note the scope: any sensitive information, including business data that is not about a person.
3. Disclosure control over any sensitive data is confidentiality; privacy is limited to personal data.
4. Rule out integrity (change) and non-repudiation (proof of who acted).

> **Exam tip:** Confidentiality = only authorized eyes, for any sensitive data; privacy = rights over personal data specifically.

</details>

📖 Learn this topic: [CIA Triad, AAA, and Non-Repudiation: Core ISC2 CC Security Concepts](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cybersecurity-concepts-cia-triad-aaa/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 2

*Security Principles*

**An organization encrypts the customer database stored on its file server. Which security principle does this control PRIMARILY support?** Choose one.

- **a.** Integrity
- **b.** Confidentiality
- **c.** Availability
- **d.** Non-repudiation

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Ordinary encryption hides content but is not the control used to detect changes; hashing and digital signatures are the integrity controls.
- **b** ✅ Encryption makes the stored data unreadable to anyone without the key, so a stolen copy or an unauthorized reader cannot see its contents. That protects confidentiality.
- **c** ❌ Encryption does nothing to keep the database reachable; if anything, losing the key can make the data unusable, so it does not support availability.
- **d** ❌ Non-repudiation proves who performed an action, typically with a digital signature. Encrypting a stored database does not tie any action to a person.

**The concept.** Each common control maps primarily to one CIA property: encryption protects confidentiality, hashing protects integrity, and backups and redundancy protect availability.

**Why this is correct.** Encrypting data at rest means that anyone who obtains the files without the decryption key sees only ciphertext, which keeps the content secret. Integrity is the tempting alternative, but detecting change is the job of hashing and signatures rather than plain encryption. Encryption adds nothing to availability or non-repudiation.

**How to reason it out**

1. Identify the control: encryption of stored data.
2. Ask what encryption does: makes content unreadable without the key.
3. Keeping content unreadable to unauthorized parties is confidentiality.
4. Remember the pairings: encryption -> confidentiality, hashing -> integrity, backups -> availability.

> **Exam tip:** Encryption is primarily a confidentiality control.

</details>

📖 Learn this topic: [CIA Triad, AAA, and Non-Repudiation: Core ISC2 CC Security Concepts](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cybersecurity-concepts-cia-triad-aaa/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 3

*Security Principles*

**In risk management terminology, which term describes anything of value to an organization that needs protection, such as data, hardware, or reputation?** Choose one.

- **a.** Control
- **b.** Asset
- **c.** Vulnerability
- **d.** Threat

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A control is a safeguard put in place to reduce risk; it protects assets rather than being the protected item.
- **b** ✅ An asset is anything of value to the organization, tangible or intangible, that could be harmed and therefore needs protection.
- **c** ❌ A vulnerability is a weakness that a threat could exploit; it is a gap in protection, not the item of value itself.
- **d** ❌ A threat is a potential event or actor that could cause harm to an asset; it is the danger, not the valuable item.

**The concept.** Risk vocabulary starts with the asset: anything of value to the organization. Threats endanger assets, vulnerabilities expose them, and controls protect them.

**Why this is correct.** The question describes items of value needing protection, which is the definition of an asset. Assets can be tangible, such as servers and buildings, or intangible, such as data, intellectual property, and reputation.

**How to reason it out**

1. Recall the core terms: asset, threat, vulnerability, control.
2. Match the phrase 'anything of value that needs protection' to its term.
3. That phrase defines an asset, including intangibles like data and reputation.
4. Eliminate threat (the danger), vulnerability (the weakness), and control (the safeguard).

> **Exam tip:** An asset is anything of value to the organization; risk management exists to protect assets from threats exploiting vulnerabilities.

</details>

📖 Learn this topic: [Risk Management for the ISC2 CC Exam: Lifecycle, Assessment, and Treatment](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/risk-management-lifecycle-process/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 4

*Security Principles*

**Which type of governance document is the only one that is optional, offering recommended practices rather than mandatory requirements?** Choose one.

- **a.** Standard
- **b.** Procedure
- **c.** Guideline
- **d.** Policy

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A standard defines specific mandatory requirements, such as an approved encryption algorithm, and must be followed.
- **b** ❌ A procedure gives mandatory step-by-step instructions for completing a task and must be followed as written.
- **c** ✅ A guideline is the only governance document that is optional. It offers recommended practices and helpful advice that staff may adapt to the situation.
- **d** ❌ A policy is a high-level statement of management intent, and compliance with it is mandatory for everyone in the organization.

**The concept.** The internal governance hierarchy consists of policies, standards, procedures, and guidelines. Policies, standards, and procedures are all mandatory; guidelines alone are optional recommendations.

**Why this is correct.** Guidelines exist to offer helpful, flexible advice, such as tips for creating a strong passphrase. Because they are recommendations, staff can deviate from them when circumstances justify it. Policies state mandatory management intent, standards set mandatory specific requirements, and procedures give mandatory step-by-step instructions, so none of those three can be treated as optional.

**How to reason it out**

1. Recall the four internal governance document types: policy, standard, procedure, and guideline.
2. Classify policy, standard, and procedure as mandatory documents that require compliance.
3. Identify the guideline as the single document type that is recommended rather than required.
4. Select guideline as the only optional document.

> **Exam tip:** Of policy, standard, procedure and guideline, only the guideline is a recommendation; the other three are mandatory once approved.

</details>

📖 Learn this topic: [Security Governance: Laws, Frameworks, Policies, Standards, Procedures](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-governance-laws-frameworks-policies/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 5

*Security Principles*

**A firewall that filters network traffic is an example of which control type?** Choose one.

- **a.** Technical
- **b.** Compensating
- **c.** Administrative
- **d.** Physical

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A firewall is enforced by hardware and software that inspects and filters traffic, which is the definition of a technical, or logical, control.
- **b** ❌ Compensating describes a control function, a substitute used when a primary control is not feasible, not an implementation type.
- **c** ❌ Administrative controls are policies, procedures, and training carried out by people; a firewall is enforced by technology.
- **d** ❌ Physical controls are tangible protections such as locks and fences; a firewall works in software and hardware logic, not as a physical barrier.

**The concept.** Control types describe how a control is implemented: technical controls are enforced by hardware or software, administrative controls by people and process, and physical controls by tangible measures.

**Why this is correct.** A firewall makes and enforces traffic decisions entirely through technology, placing it squarely in the technical, or logical, category alongside encryption, access control lists, and intrusion detection systems. It is not tangible like a fence, and it is not a people-driven process like training. Compensating is a distractor from the functions list, not a type.

**How to reason it out**

1. Ask how the control is implemented: by technology, by people and process, or by tangible measures.
2. Recognize that a firewall operates through hardware and software logic.
3. Map software and hardware enforcement to the technical control type.
4. Select technical.

> **Exam tip:** Firewalls, encryption, ACLs, IDS and IPS, and MFA are the classic technical controls.

</details>

📖 Learn this topic: [Security Controls: Technical, Administrative, and Physical Types](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-controls-technical-administrative-physical/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 6

*Security Governance*

**Which three disciplines are integrated in a GRC program?** Choose one.

- **a.** Gap analysis, remediation, and certification
- **b.** Governance, risk management, and compliance
- **c.** Goals, resources, and controls
- **d.** Guidance, response, and containment

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Gap analysis, remediation, and certification are activities that can happen inside a compliance effort, but they are not the three GRC disciplines.
- **b** ✅ GRC stands for Governance, Risk, and Compliance, the three disciplines an organization integrates so leadership direction, risk handling, and regulatory obligations work together.
- **c** ❌ Goals, resources, and controls are general management concepts; they are not what the letters G, R, and C represent in GRC.
- **d** ❌ Response and containment are incident response phases, not the disciplines the GRC acronym describes.

**The concept.** GRC is an integrated approach that combines governance (leadership setting direction and accountability), risk management (handling risk within the appetite leadership sets), and compliance (meeting external legal requirements and internal policies).

**Why this is correct.** The acronym GRC expands directly to Governance, Risk, and Compliance. The other options mix in incident response phases, generic management terms, and audit activities that are not the three named disciplines.

**How to reason it out**

1. Expand the acronym: G is governance, R is risk, C is compliance.
2. Recall that each letter is a full discipline, not a single task or project phase.
3. Eliminate options that list incident response steps or audit activities instead of the three disciplines.

> **Exam tip:** GRC is the integration of governance, risk management, and compliance into one coordinated program.

</details>

📖 Learn this topic: [Governance, Risk, and Compliance (GRC) for the ISC2 CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/governance-risk-compliance-grc/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 7

*Security Governance*

**In a GRC program, which activity is the PRIMARY role of governance?** Choose one.

- **a.** Identifying, assessing and treating risks to keep them within agreed limits
- **b.** Running daily security operations such as patching and log monitoring
- **c.** Testing controls and collecting evidence that the obligations are being met
- **d.** Setting security direction, approving policy and assigning accountability

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This is the risk pillar of GRC: the identify, assess, treat and monitor lifecycle that keeps risk within the appetite leadership has set. Leadership sets the limit; the risk discipline does this work.
- **b** ❌ Day-to-day execution such as patching and monitoring is management and operations. Governance decides what should happen and checks that it did; it does not run the daily work.
- **c** ❌ Testing controls and gathering evidence of conformance is compliance work, usually demonstrated through internal and external audits.
- **d** ✅ Governance is leadership directing the organization: it sets objectives and direction, approves the policies everyone follows and makes named roles accountable for results.

**The concept.** GRC combines three disciplines. Governance is leadership setting direction, policy and accountability; risk keeps exposure within the appetite leadership sets; compliance meets external and internal obligations and proves it with evidence.

**Why this is correct.** Governance answers 'what should we do, and who is accountable?'. The board and senior executives set direction, approve policy and assign accountability. The near-miss options each describe a real activity owned by someone else: the risk lifecycle belongs to the risk pillar, control testing and evidence belong to compliance, and daily patching and monitoring are management and operations.

**How to reason it out**

1. Recall the one-line definition of each GRC pillar.
2. Match each option to the pillar or function that owns it.
3. Identify the option describing leadership direction, policy approval and accountability.
4. Select that option as governance's primary role.

> **Exam tip:** Governance directs (direction, policy, accountability); risk treats; compliance proves; management executes.

</details>

📖 Learn this topic: [Governance, Risk, and Compliance (GRC) for the ISC2 CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/governance-risk-compliance-grc/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 8

*Security Governance*

**Leadership asks what continuity planning is PRIMARILY meant to achieve for the organization. Which answer is MOST accurate?** Choose one.

- **a.** Reduce the likelihood that a disruptive event happens in the first place
- **b.** Restore IT systems and data to normal operation after a disaster
- **c.** Rank each function by how long it can tolerate being unavailable
- **d.** Sustain critical functions at an acceptable level during a disruption

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Lowering likelihood is risk mitigation. Continuity planning accepts that disruptions happen and plans to operate through them.
- **b** ❌ This is the goal of disaster recovery, the IT-focused subset of business continuity that works after the event.
- **c** ❌ Ranking functions by tolerable downtime is the business impact analysis, an input to the continuity plan rather than its goal.
- **d** ✅ Correct. Business continuity keeps the functions the organization cannot survive without operating while the disruption is happening.

**The concept.** Business continuity (BC) is the discipline of keeping the organization's critical functions operating during a disruption, whether the cause is a cyberattack, a power failure or a flood. It covers people, processes, facilities and communications as well as IT.

**Why this is correct.** Sustaining critical functions during the disruption is the defining goal of BC. The tempting answer is restoring IT after the disaster, but that is disaster recovery, a subset of BC. Ranking functions by tolerable downtime is the BIA that feeds the plan, and reducing likelihood is risk mitigation, which BC does not replace.

**How to reason it out**

1. Recall that BC is about the whole organization, not only IT systems.
2. Note the timing: BC operates during the disruption.
3. Separate BC from its neighbours: DR (restore IT afterwards), BIA (analysis before) and mitigation (prevention).

> **Exam tip:** Business continuity = keep critical functions running during the disruption.

</details>

📖 Learn this topic: [Business Continuity, Disaster Recovery, and Redundancy Explained](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/business-continuity-disaster-recovery-redundancy/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 9

*Security Governance*

**The same email is sent to thousands of a bank's customers, warning that their accounts will be suspended unless they click a link and confirm their credentials. Which term BEST describes this attack?** Choose one.

- **a.** Spear phishing
- **b.** Phishing
- **c.** Vishing
- **d.** Smishing

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Spear phishing is personalized with researched details for one person or a small group. A single generic message sent to thousands of customers is the opposite of targeted.
- **b** ✅ Correct. Phishing is the bulk, generic form of email social engineering: one lure impersonating a trusted sender, sent to many recipients in the hope that a few respond.
- **c** ❌ Vishing is social engineering carried out over voice phone calls, not email.
- **d** ❌ Smishing uses SMS text messages as the delivery channel, not email.

**The concept.** Phishing is the email-based form of social engineering, where an attacker impersonates a trusted organization to trick recipients into revealing credentials or clicking malicious links.

**Why this is correct.** The attack is delivered by email, impersonates a trusted institution and is sent in bulk with a generic lure, which is the definition of phishing. Spear phishing is the tempting near-twin, but it is personalized for a specific person or small group; nothing here is tailored. Vishing and smishing use voice calls and SMS, not email.

**How to reason it out**

1. Identify the channel: email.
2. Identify the targeting: the same generic message goes to thousands of recipients.
3. Email plus bulk, generic targeting means phishing; email plus a researched individual target would mean spear phishing.

> **Exam tip:** Channel names the family, targeting names the variant: generic bulk email is phishing.

</details>

📖 Learn this topic: [Security Awareness: Social Engineering, Phishing, and Password Hygiene](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-awareness-social-engineering-phishing/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 10

*Identity And Access Management (IAM) Concepts*

**Which sequence correctly lists the phases of the identity life cycle in order?** Choose one.

- **a.** Review, provisioning, roles definition, deprovisioning
- **b.** Deprovisioning, review, provisioning, roles definition
- **c.** Roles definition, provisioning, review, deprovisioning
- **d.** Provisioning, roles definition, deprovisioning, review

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ There is nothing to review before any access has been granted, and roles must be defined before provisioning, not after it.
- **b** ❌ This is the life cycle exactly reversed; deprovisioning is the final phase, triggered when a person separates from the organization.
- **c** ✅ The life cycle starts by defining the access each role requires, then grants that access (provisioning), then periodically reviews it, and finally removes it when the person leaves (deprovisioning).
- **d** ❌ Provisioning cannot come first because you must define what access a role needs before you can grant it, and review must happen before deprovisioning, not after.

**The concept.** The identity life cycle describes how an identity and its access are managed from creation to removal: roles definition, provisioning, review, and deprovisioning.

**Why this is correct.** Access must be planned before it is granted, checked while it is in use, and removed when it is no longer needed. That logic forces the order: define the role and its required access first, provision an account with exactly that access, review the access periodically to confirm it is still appropriate, and deprovision the account when the person leaves.

**How to reason it out**

1. Roles definition: decide what access each job role requires before anyone is granted anything.
2. Provisioning: create the account and grant only the access the defined role needs.
3. Review: periodically recertify that each user still needs the access they hold.
4. Deprovisioning: remove access promptly when the person separates from the organization.

> **Exam tip:** Remember the life cycle as define, grant, check, remove: roles definition, provisioning, review, deprovisioning.

</details>

📖 Learn this topic: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 11

*Identity And Access Management (IAM) Concepts*

**In the Joiner-Mover-Leaver (JML) model, which identity life cycle activity corresponds to the Joiner event?** Choose one.

- **a.** Revoking access left over from the person's previous role
- **b.** Creating an account with the access that its role defines
- **c.** Disabling the account and removing its group memberships
- **d.** Confirming the account's access during a periodic review

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Removing old-role access is part of handling a Mover, an existing employee who changes role; a Joiner has no previous role inside the organization.
- **b** ✅ A Joiner is a person entering the organization, so the matching activity is provisioning: a unique account is created and given the access the role definition specifies.
- **c** ❌ That is deprovisioning, the activity triggered by the Leaver event when a person exits the organization.
- **d** ❌ That is the review activity. It applies to identities that already exist and is most closely tied to Movers, whose access drifts as roles change.

**The concept.** Joiner-Mover-Leaver maps the three events that change a person's relationship with the organization onto life cycle activities: Joiner to provisioning, Mover to review and adjustment, Leaver to deprovisioning.

**Why this is correct.** A Joiner is someone new to the organization, so nothing exists yet to review or remove. The activity that fits is provisioning: create the person's unique account and grant exactly the access their role was defined to need. Revoking previous-role access sounds like an onboarding step but describes a Mover, and disabling an account describes a Leaver.

**How to reason it out**

1. Identify the event: a Joiner enters the organization for the first time.
2. Ask what must happen first for a new person: an identity and access must be created.
3. Match that to the life cycle activity: provisioning, using the role definition.
4. Eliminate activities that need an existing account or an earlier role (review, revoking old access, disabling).

> **Exam tip:** Joiner = provisioning, Mover = review and adjust, Leaver = deprovisioning.

</details>

📖 Learn this topic: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 12

*Identity And Access Management (IAM) Concepts*

**Which statement BEST describes the principle of least privilege (PoLP)?** Choose one.

- **a.** The system grants access by comparing security labels with clearances
- **b.** Users receive the access they are likely to need in future roles
- **c.** Users receive the minimum access their current job duties require
- **d.** Sensitive processes are divided between two or more different people

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Comparing labels with clearances is how mandatory access control decides access; it is an access control model, not the least privilege principle.
- **b** ❌ Granting access for anticipated future roles is over-provisioning; least privilege grants what current duties need and adds more only when duties change.
- **c** ✅ This is the definition: every user, process and system holds only the minimum access its present task requires, and nothing extra.
- **d** ❌ Dividing a process between people is separation of duties, a separate control that limits what one person can complete, not how much access each holds.

**The concept.** The principle of least privilege states that every user, process and system should hold only the minimum access needed for its current function.

**Why this is correct.** The defining idea is minimum access for present duties. Access for possible future roles is over-provisioning, splitting a process between people is separation of duties, and comparing labels with clearances is mandatory access control. Each distractor is the definition of a neighbouring term from the same outline.

**How to reason it out**

1. Look for the option that limits the amount of access a single subject holds.
2. Check that the limit is tied to current job duties, not to future or possible needs.
3. Set aside options that describe splitting work between people (separation of duties).
4. Set aside options that describe an enforcement mechanism such as labels and clearances (MAC).

> **Exam tip:** Least privilege = the minimum access the current job requires, nothing more.

</details>

📖 Learn this topic: [Logical Access Controls: Least Privilege, DAC, MAC, and RBAC](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/logical-access-controls-least-privilege-rbac/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 13

*Identity And Access Management (IAM) Concepts*

**A contractor starts on Monday. IT verifies her identity, creates her account, and assigns the access profile already approved for the contractor role. Which identity life cycle phase does this describe?** Choose one.

- **a.** Provisioning
- **b.** Deprovisioning
- **c.** Review
- **d.** Roles definition

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Creating the account for a new person and granting the predefined role access is provisioning, the Joiner step of the life cycle.
- **b** ❌ Deprovisioning removes or disables access when a person leaves or no longer needs it, the opposite of what is happening here.
- **c** ❌ Review checks access that someone already holds to confirm it is still needed. The contractor has no access yet to review.
- **d** ❌ Roles definition happened earlier, when the contractor role's access profile was designed and approved. Here that profile is only being applied to a person.

**The concept.** Provisioning creates a new identity, verifies the person, issues authenticators and grants the access the role definition specifies.

**Why this is correct.** Every action in the scenario creates something for a new person: an identity check, an account and an access grant. That is provisioning. The tempting answer is roles definition, because the stem mentions the role's access profile, but that profile was designed and approved before the contractor arrived; applying it to a person is provisioning.

**How to reason it out**

1. List what is happening: identity verified, account created, access granted.
2. Note that the role's access profile already existed, so it is not being defined now.
3. Creating an account and granting predefined access for a newcomer is provisioning.

> **Exam tip:** Defining a role's access is roles definition; applying that access to a new person is provisioning.

</details>

📖 Learn this topic: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 14

*Networking and Cloud Security Concepts*

**How many layers does the OSI reference model contain?** Choose one.

- **a.** 5
- **b.** 8
- **c.** 4
- **d.** 7

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Five layers is sometimes used in informal hybrid teaching models, but the OSI reference model defines seven layers.
- **b** ❌ There is no eighth layer in the OSI model; the model stops at Layer 7, the Application layer.
- **c** ❌ Four layers describes the TCP/IP model, not the OSI reference model.
- **d** ✅ The OSI model has seven layers: Physical, Data Link, Network, Transport, Session, Presentation, and Application.

**The concept.** The OSI reference model is a conceptual framework that divides network communication into seven distinct layers, each with a defined responsibility.

**Why this is correct.** The OSI model defines exactly seven layers. From bottom to top they are Physical (1), Data Link (2), Network (3), Transport (4), Session (5), Presentation (6), and Application (7). The simpler TCP/IP model condenses these functions into four layers, which is a common source of confusion.

**How to reason it out**

1. Recall that OSI stands for Open Systems Interconnection and is the more detailed of the two common models.
2. Count the layers from the bottom up: Physical, Data Link, Network, Transport, Session, Presentation, Application.
3. Distinguish it from the TCP/IP model, which has only four layers covering the same overall functions.

> **Exam tip:** OSI has 7 layers; TCP/IP has 4. Memorize the seven OSI layer names in order.

</details>

📖 Learn this topic: [Network Security Basics: OSI Model, TCP/IP, Firewalls, and VPNs](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-osi-tcpip-firewalls-vpn/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 15

*Networking and Cloud Security Concepts*

**Which OSI layer is responsible for logical addressing and for choosing the path a packet takes toward a destination on a different subnet?** Choose one.

- **a.** Layer 3, Network
- **b.** Layer 7, Application
- **c.** Layer 4, Transport
- **d.** Layer 2, Data Link

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The Network layer assigns logical (IP) addresses and routes packets between subnets, which is the job routers perform.
- **b** ❌ The Application layer holds protocols users' software talks to, such as HTTP and DNS; it does no addressing or path selection of its own.
- **c** ❌ The Transport layer delivers data end to end between applications with TCP or UDP and port numbers; it relies on the layer below it to route packets.
- **d** ❌ The Data Link layer delivers frames between devices on the same local segment using hardware (MAC) addresses; it does not choose paths between subnets.

**The concept.** Each OSI layer has one job; logical (IP) addressing and routing between networks belong to Layer 3, the Network layer.

**Why this is correct.** Logical addressing means IP addresses, and choosing a path to another subnet is routing. Both are Layer 3 functions, which is why routers are called Layer 3 devices. The Data Link layer is the tempting near-twin because it also addresses devices, but it uses hardware MAC addresses and works only within one local segment.

**How to reason it out**

1. Spot the two clues: logical addressing (IP addresses) and path selection to another subnet (routing).
2. Recall that IP addressing and routing are the Network layer's job.
3. Separate it from Layer 2, which addresses by MAC within one local segment.
4. Eliminate Transport (ports, end-to-end delivery) and Application (user-facing protocols).

> **Exam tip:** IP addresses and routers: Layer 3, Network. MAC addresses and switches: Layer 2, Data Link.

</details>

📖 Learn this topic: [Network Security Basics: OSI Model, TCP/IP, Firewalls, and VPNs](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-osi-tcpip-firewalls-vpn/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 16

*Networking and Cloud Security Concepts*

**What is the PRIMARY security benefit of dividing a network into separate segments?** Choose one.

- **a.** It confines an attacker to the zone where they first got in
- **b.** It encrypts traffic so that captured packets are unreadable
- **c.** It adds redundant paths so one failed link does not cause an outage
- **d.** It authenticates each user before a request is allowed

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Boundaries between zones force traffic through control points, so a foothold in one zone cannot freely reach systems in another. That limits lateral movement and the blast radius.
- **b** ❌ Encryption protects confidentiality in transit. Segmentation controls which systems can reach each other; it does not make packets unreadable.
- **c** ❌ Redundant paths support availability. Segmentation's security purpose is containment, not resilience against link failure.
- **d** ❌ Per-request authentication is a Zero Trust and identity control. Segmentation is a network control that works on traffic between zones, not on user identity.

**The concept.** Network segmentation divides a network into zones with controlled boundaries so a compromise in one zone stays contained.

**Why this is correct.** On a flat network, an attacker who lands on any host can reach every other host. Segmentation inserts enforcement points between zones, so movement from one zone to another must pass filtering rules. It does not stop the first compromise; it limits lateral movement and shrinks the blast radius. Encryption, per-request authentication and redundancy are real controls, but they solve confidentiality, identity and availability problems.

**How to reason it out**

1. Picture a flat network: one compromised laptop can reach servers, printers and databases alike.
2. Insert boundaries with firewalls or access rules between zones.
3. Observe the effect: the attacker stays in the first zone unless they defeat a boundary.
4. Discard options that describe other security goals (confidentiality, identity, availability).

> **Exam tip:** Segmentation's core value is containment: it limits lateral movement after a compromise.

</details>

📖 Learn this topic: [Network Security Architecture: Zero Trust, Defense in Depth, Segmentation](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-architecture-zero-trust-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 17

*Networking and Cloud Security Concepts*

**Which essential cloud characteristic allows a customer to provision computing resources automatically, without requiring human interaction with the cloud provider?** Choose one.

- **a.** Measured service
- **b.** Broad network access
- **c.** Multi-tenant resource pooling
- **d.** On-demand self-service

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Measured service refers to metering and billing based on actual usage, not to how resources are requested.
- **b** ❌ Broad network access means services are reachable over standard networks from many device types, not automatic self-provisioning.
- **c** ❌ Resource pooling describes the provider serving many customers from shared physical hardware, not the ability to provision without human interaction.
- **d** ✅ On-demand self-service means customers can provision resources like servers and storage themselves, automatically, with no phone call or ticket to the provider.

**The concept.** The five essential cloud characteristics are on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service. On-demand self-service is the one that removes the human middleman from provisioning.

**Why this is correct.** On-demand self-service is defined as the consumer being able to unilaterally provision computing capabilities, such as server time and network storage, as needed and automatically. The key phrase in the stem, without requiring human interaction with the provider, is the textbook definition of this characteristic. The other three options are also essential characteristics, but each describes a different property: pooling is about multi-tenancy, broad network access is about reachability from many devices, and measured service is about pay-per-use metering.

**How to reason it out**

1. Identify the defining phrase in the stem: provisioning happens automatically without human interaction with the provider.
2. Match that phrase to the characteristic whose definition centers on self-provisioning: on-demand self-service.
3. Eliminate resource pooling, broad network access, and measured service because each defines a different cloud property, not automated self-provisioning.

> **Exam tip:** On-demand self-service means customers provision cloud resources themselves, automatically, with no human interaction with the provider.

</details>

📖 Learn this topic: [Cloud Security: Shared Responsibility, IaaS vs PaaS vs SaaS, Deployment Models](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cloud-security-shared-responsibility-service-models/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 18

*Security Operations and Incident Response*

**What is the PRIMARY purpose of classifying an organization's data?** Choose one.

- **a.** To apply one encryption standard uniformly to the stored files
- **b.** To decide which records have reached the end of their retention period
- **c.** To match the strength of protection to each data set's sensitivity
- **d.** To reduce storage costs by compressing rarely accessed records

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Uniform treatment is what classification exists to avoid: it lets protection differ by sensitivity instead of being identical everywhere.
- **b** ❌ Retention schedules govern how long data is kept. Classification can inform disposal handling, but its purpose is assigning sensitivity.
- **c** ✅ Classification sorts data by sensitivity and value so that the class drives handling rules: more sensitive data gets stronger controls, less sensitive data is not overprotected.
- **d** ❌ Compression is a storage-efficiency technique; it assigns no sensitivity and decides nothing about protection.

**The concept.** Data classification sorts information into categories such as public, internal, confidential and restricted according to its sensitivity and value; the class then drives how the data is handled.

**Why this is correct.** Classification exists so that protection is proportional: the label tells people and systems who may access the data, whether it must be encrypted, how it travels and how it is destroyed. Compression and retention are separate data-management activities, and applying one standard uniformly is the opposite of what classification achieves.

**How to reason it out**

1. Ask what problem classification solves: not all data deserves the same defenses.
2. Recall that the assigned class dictates the handling rules.
3. Reject options about storage efficiency or retention timing, which are different activities.
4. Reject uniform treatment, which removes the point of distinguishing sensitivity.

> **Exam tip:** Classification comes first; the strength of protection follows from it.

</details>

📖 Learn this topic: [Data Security: Classification, Masking, Sanitization, and Encryption Basics](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/data-security-classification-encryption/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 19

*Security Operations and Incident Response*

**A company's classification policy uses four labels, listed here alphabetically: confidential, internal, public and restricted. Which label demands the STRONGEST protection?** Choose one.

- **a.** Restricted
- **b.** Public
- **c.** Internal
- **d.** Confidential

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Restricted is the highest sensitivity tier in this scheme, reserved for data whose disclosure would cause the most severe harm, so it demands the strongest controls.
- **b** ❌ Public data is approved for open release and requires the least protection of any tier.
- **c** ❌ Internal data is meant to stay inside the organization but causes limited harm if exposed, so it sits near the low end of the scale.
- **d** ❌ Confidential data is sensitive, but in this scheme it ranks below restricted, which is the top tier.

**The concept.** Classification schemes order labels from least to most sensitive. A common commercial ladder is public, internal, confidential, restricted, and protection strength climbs with each rung.

**Why this is correct.** Restricted sits at the top of the ladder, covering data such as trade secrets or regulated personal data whose exposure would cause severe damage. Because classification drives protection, the top label gets the strongest controls: the tightest access, the strongest encryption, and the most careful handling and disposal. Public, internal, and confidential each rank lower and warrant progressively lighter controls.

**How to reason it out**

1. Put the labels in sensitivity order rather than the order they are listed: public, internal, confidential, restricted.
2. Apply the rule that protection strength follows sensitivity.
3. Select the top label, restricted, as the one demanding the strongest protection.

> **Exam tip:** In the public-internal-confidential-restricted ladder, restricted is the most sensitive tier and gets the strongest protection.

</details>

📖 Learn this topic: [Data Security: Classification, Masking, Sanitization, and Encryption Basics](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/data-security-classification-encryption/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 20

*Security Operations and Incident Response*

**A security team enables event recording on its servers, firewalls and identity systems. What is the PRIMARY value this provides?** Choose one.

- **a.** Stopping malicious connections before they reach internal hosts
- **b.** Keeping stored records confidential if a server is stolen
- **c.** A reviewable history of what happened, when and by whom
- **d.** Closing known software weaknesses on the affected hosts

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Stopping connections is what preventive controls such as firewalls and IPS do; recording events does not block anything.
- **b** ❌ Protecting stored data from disclosure is the job of encryption, not of event recording.
- **c** ✅ Logs capture logins, changes, connections and errors, creating the record that monitoring and investigations depend on.
- **d** ❌ Closing weaknesses is patch management; logs may reveal a missing patch but never apply one.

**The concept.** Logging records system, network and application events so there is a historical record of activity. It is a detective capability: it shows what happened rather than preventing it.

**Why this is correct.** A log is fundamentally a record of events, and that record is the raw material for monitoring, correlation and investigation. Blocking traffic, encrypting stored data and patching are preventive or protective controls with different purposes.

**How to reason it out**

1. Recall that logging is detective, not preventive.
2. Match 'what happened, when and by whom' to the definition of a log.
3. Reject options describing blocking, encryption or patching, which are other control types.

> **Exam tip:** Logs record events; they do not stop attacks. Monitoring and investigation are built on the record that logging creates.

</details>

📖 Learn this topic: [Security Operations: Logging, Monitoring, SIEM and Threat Intelligence](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-operations-logging-monitoring-threat-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

[← Back to the CC study guide](README.md)
