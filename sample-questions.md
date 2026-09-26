# CC Sample Questions with Answers

20 worked practice questions for the **ISC2 Certified in Cybersecurity (CC) (CC)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CC practice questions](https://www.savemycert.com/practice/isc2-certified-in-cybersecurity/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide) on SaveMyCert.

## Question 1

*Security Principles*

**Which element of the CIA triad ensures that information is accessible only to people who are authorized to see it?** Choose one.

- **a.** Availability
- **b.** Integrity
- **c.** Non-repudiation
- **d.** Confidentiality

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Availability ensures authorized users can reach systems and data when needed; it does not restrict who may view information.
- **b** ❌ Integrity is about protecting information from unauthorized modification, not about who is allowed to view it.
- **c** ❌ Non-repudiation prevents someone from denying an action they performed; it is not part of the CIA triad and does not control viewing access.
- **d** ✅ Confidentiality is the principle of restricting information access to authorized individuals and preventing disclosure to anyone else.

**The concept.** The CIA triad is the foundation of information security: Confidentiality, Integrity, and Availability. Confidentiality means only authorized people, processes, or systems can access information.

**Why this is correct.** Restricting access to authorized viewers is the textbook definition of confidentiality. Integrity concerns accuracy and protection from tampering, and availability concerns timely, reliable access, so neither matches the question. Non-repudiation is a separate assurance concept outside the triad.

**How to reason it out**

1. Recall the three elements of the CIA triad: Confidentiality, Integrity, Availability.
2. Match the phrase 'accessible only to authorized people' to the definition of each element.
3. Only confidentiality is defined by controlling who can view or access information.
4. Eliminate integrity (modification), availability (uptime), and non-repudiation (denial of actions).

> **Exam tip:** Confidentiality means only authorized parties can access information; think of it as protection against unauthorized disclosure.

</details>

📖 Learn this topic: [CIA Triad, AAA, and Non-Repudiation: Core ISC2 CC Security Concepts](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cybersecurity-concepts-cia-triad-aaa/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 2

*Security Principles*

**An organization encrypts the customer database stored on its file server. Which security principle does this control primarily support?** Choose one.

- **a.** Authorization
- **b.** Confidentiality
- **c.** Accounting
- **d.** Availability

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Authorization defines what an authenticated user is permitted to do; encryption protects the readability of data, not permission decisions.
- **b** ✅ Encryption scrambles data so that anyone without the decryption key cannot read it, which directly protects against unauthorized disclosure.
- **c** ❌ Accounting records what users did, typically through logging; encrypting stored data does not create a record of activity.
- **d** ❌ Encryption does not keep systems running or data reachable; controls like backups and redundancy support availability.

**The concept.** Security controls map to CIA triad goals. Encryption is the classic confidentiality control because it renders data unreadable to anyone without the correct key.

**Why this is correct.** Encrypting data at rest means that even if the database file is stolen or accessed by an unauthorized person, its contents remain unreadable. That is a protection against unauthorized disclosure, which is confidentiality. It does not keep the server online, log activity, or grant permissions.

**How to reason it out**

1. Identify what the control does: encryption makes data unreadable without a key.
2. Ask which CIA goal is served when unauthorized people cannot read data.
3. Preventing unauthorized disclosure is confidentiality.
4. Confirm the distractors map elsewhere: backups map to availability, logs map to accounting, permissions map to authorization.

> **Exam tip:** On the exam, map encryption to confidentiality, hashing to integrity, and backups or redundancy to availability.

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

- **a.** Policy
- **b.** Procedure
- **c.** Guideline
- **d.** Standard

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A policy is a high-level statement of management intent, and compliance with it is mandatory for everyone in the organization.
- **b** ❌ A procedure gives mandatory step-by-step instructions for completing a task and must be followed as written.
- **c** ✅ A guideline is the only governance document that is optional. It offers recommended practices and helpful advice that staff may adapt to the situation.
- **d** ❌ A standard defines specific mandatory requirements, such as an approved encryption algorithm, and must be followed.

**The concept.** The internal governance hierarchy consists of policies, standards, procedures, and guidelines. Policies, standards, and procedures are all mandatory; guidelines alone are optional recommendations.

**Why this is correct.** Guidelines exist to offer helpful, flexible advice, such as tips for creating a strong passphrase. Because they are recommendations, staff can deviate from them when circumstances justify it. Policies state mandatory management intent, standards set mandatory specific requirements, and procedures give mandatory step-by-step instructions, so none of those three can be treated as optional.

**How to reason it out**

1. Recall the four internal governance document types: policy, standard, procedure, and guideline.
2. Classify policy, standard, and procedure as mandatory documents that require compliance.
3. Identify the guideline as the single document type that is recommended rather than required.
4. Select guideline as the only optional document.

> **Exam tip:** On the CC exam, guideline is always the answer when a question asks which governance document is optional or merely recommended.

</details>

📖 Learn this topic: [Security Governance: Laws, Frameworks, Policies, Standards, Procedures](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-governance-laws-frameworks-policies/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 5

*Security Principles*

**A firewall that filters network traffic is an example of which control type?** Choose one.

- **a.** Technical
- **b.** Compensating
- **c.** Physical
- **d.** Administrative

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A firewall is enforced by hardware and software that inspects and filters traffic, which is the definition of a technical, or logical, control.
- **b** ❌ Compensating describes a control function, a substitute used when a primary control is not feasible, not an implementation type.
- **c** ❌ Physical controls are tangible protections such as locks and fences; a firewall works in software and hardware logic, not as a physical barrier.
- **d** ❌ Administrative controls are policies, procedures, and training carried out by people; a firewall is enforced by technology.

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

**In the context of security, what is the primary role of governance?** Choose one.

- **a.** Analysts monitor logs for suspicious activity around the clock
- **b.** Technicians configure firewalls and endpoint protection tools
- **c.** Auditors test controls to confirm they meet regulatory requirements
- **d.** Leadership sets direction, establishes policy, and assigns accountability for security

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Log monitoring is a day-to-day security operations function, which executes under the direction that governance provides.
- **b** ❌ Configuring controls is an operational task carried out under governance direction, not governance itself.
- **c** ❌ Testing controls against regulations is a compliance and audit activity, not the leadership direction-setting role of governance.
- **d** ✅ Governance is the function through which senior leadership defines objectives, approves policy, and holds people accountable so security supports the business.

**The concept.** Governance is how organizational leadership directs and oversees security. Leaders define objectives, approve policies, allocate authority, and assign accountability so security activity aligns with business goals.

**Why this is correct.** Setting direction, establishing policy, and assigning accountability is the definition of governance. Configuring tools, auditing controls, and monitoring logs are all execution or verification activities performed under that governance, not governance itself.

**How to reason it out**

1. Ask whether the activity is about deciding and overseeing or about doing the work.
2. Governance activities involve leadership decisions such as policy approval and accountability assignment.
3. Eliminate the options describing hands-on technical work or audit testing, which are execution and verification tasks.

> **Exam tip:** Governance is leadership setting direction, policy, and accountability; it oversees rather than performing the technical work.

</details>

📖 Learn this topic: [Governance, Risk, and Compliance (GRC) for the ISC2 CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/governance-risk-compliance-grc/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 8

*Security Governance*

**What is the primary goal of business continuity (BC)?** Choose one.

- **a.** Restoring IT servers to their original state after an incident ends
- **b.** Preventing every possible disruption from ever occurring
- **c.** Prosecuting the attackers who caused an outage
- **d.** Keeping critical business functions running during a disruption

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Restoring IT systems after the fact is the focus of disaster recovery, which is a subset of the wider business continuity effort.
- **b** ❌ Disruptions such as natural disasters cannot all be prevented; BC accepts that disruptions happen and plans to operate through them.
- **c** ❌ Legal action against attackers involves law enforcement and forensics; it is not the goal of business continuity planning.
- **d** ✅ Business continuity focuses on sustaining the organization's essential functions while a disruption is happening, so the business keeps operating.

**The concept.** Business continuity is the discipline of keeping the organization's critical functions operating during a disruption, whether the cause is a cyberattack, a power failure, or a natural disaster. It is broader than IT and covers people, processes, and facilities.

**Why this is correct.** Sustaining critical functions during the disruption is the defining goal of BC. Restoring IT afterward is disaster recovery, prosecution is a legal matter, and preventing all disruptions is impossible.

**How to reason it out**

1. Recall that BC is about the whole business, not just IT systems.
2. Note the timing: BC operates during the disruption to keep essential functions alive.
3. Eliminate options describing after-the-fact IT restoration, legal action, or impossible prevention.

> **Exam tip:** Business continuity keeps critical business functions running during a disruption; it is broader than restoring IT.

</details>

📖 Learn this topic: [Business Continuity, Disaster Recovery, and Redundancy Explained](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/business-continuity-disaster-recovery-redundancy/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 9

*Security Governance*

**An employee receives an email that appears to come from her bank, warning that her account will be suspended unless she clicks a link and confirms her credentials. Which type of attack is this?** Choose one.

- **a.** Smishing
- **b.** Phishing
- **c.** Vishing
- **d.** Tailgating

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Smishing uses SMS text messages as the delivery channel, not email.
- **b** ✅ Correct. Phishing is a fraudulent email designed to trick the recipient into revealing credentials or clicking a malicious link, exactly what this bank impersonation email is doing.
- **c** ❌ Vishing is social engineering carried out over voice phone calls, not email.
- **d** ❌ Tailgating is a physical attack in which someone follows an authorized person through a secure door; it has nothing to do with email.

**The concept.** Phishing is the email-based form of social engineering, where an attacker impersonates a trusted organization to trick recipients into revealing credentials or clicking malicious links.

**Why this is correct.** The attack arrives by email, impersonates a trusted institution, and pressures the victim to click a link and enter credentials. That combination of email delivery plus deceptive impersonation is the textbook definition of phishing. Vishing and smishing use different channels, voice and SMS respectively, and tailgating is a physical intrusion technique.

**How to reason it out**

1. Identify the delivery channel of the attack: here it is email.
2. Confirm the attacker is impersonating a trusted party and requesting sensitive action, such as entering credentials.
3. Match the channel to the term: email means phishing, SMS means smishing, voice calls mean vishing.

> **Exam tip:** Phishing is defined by its channel: fraudulent messages delivered by email.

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

- **a.** Running a periodic access recertification
- **b.** Provisioning a new account with the access the role requires
- **c.** Deprovisioning the user account
- **d.** Disabling the account and preserving its audit data

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Recertification is a review activity performed on existing users throughout their tenure; it is not the event that occurs when someone first joins.
- **b** ✅ A Joiner is a new hire; the matching activity is provisioning, which creates the account and grants only the access defined for the person's role.
- **c** ❌ Deprovisioning corresponds to the Leaver event, when a person separates from the organization, not to a new hire joining.
- **d** ❌ Disabling an account while preserving audit data is part of handling a Leaver at separation, not a Joiner starting employment.

**The concept.** The Joiner-Mover-Leaver model maps organizational events to identity life cycle activities: joiners are provisioned, movers have access adjusted and reviewed, and leavers are deprovisioned.

**Why this is correct.** When a person joins the organization, the identity system must create their unique account and grant the access their defined role requires. That granting activity is provisioning, so Joiner maps directly to provisioning.

**How to reason it out**

1. Identify the JML event: a Joiner is a person newly entering the organization.
2. Match the event to the life cycle: entry requires creating an account, which is provisioning.
3. Apply least privilege at that moment: grant only the access the person's role was defined to need.
4. Contrast with the other events: Movers trigger access adjustment and review, Leavers trigger deprovisioning.

> **Exam tip:** Joiner means provision, Mover means adjust and review, Leaver means deprovision.

</details>

📖 Learn this topic: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 12

*Identity And Access Management (IAM) Concepts*

**Which statement best defines the principle of least privilege (PoLP)?** Choose one.

- **a.** Users should be granted all access they might plausibly need in the future
- **b.** The system should decide access based on security labels and clearances
- **c.** Users should be granted the minimum access required to perform their job duties
- **d.** Sensitive processes should be split so no single person can complete them alone

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Granting speculative future access is over-provisioning; least privilege grants only what is needed now, adding more later if the job changes.
- **b** ❌ Label and clearance enforcement describes mandatory access control, an access model, not the general principle of granting minimum access.
- **c** ✅ Least privilege limits every user to exactly the access their job requires, reducing the damage any account can do if misused or compromised.
- **d** ❌ Splitting a sensitive process between people is separation of duties, a different control from limiting each user's access to the minimum.

**The concept.** The principle of least privilege states that every user, process, and system should hold only the minimum access needed to perform its function.

**Why this is correct.** The defining word is minimum: access is scoped to current job duties and nothing beyond them. This limits what a compromised or malicious account can reach. The distractors describe over-provisioning, separation of duties, and mandatory access control, which are different ideas.

**How to reason it out**

1. Determine what tasks the user's job actually requires.
2. Grant only the access needed for those tasks, nothing speculative.
3. Review access periodically and remove anything no longer required.
4. Distinguish least privilege from separation of duties, which splits tasks between people rather than minimizing one person's access.

> **Exam tip:** Least privilege means the minimum access the job requires, granted now and trimmed whenever the need goes away.

</details>

📖 Learn this topic: [Logical Access Controls: Least Privilege, DAC, MAC, and RBAC](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/logical-access-controls-least-privilege-rbac/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 13

*Identity And Access Management (IAM) Concepts*

**What does provisioning mean in identity life cycle management?** Choose one.

- **a.** Creating a user account and granting it the access its role requires
- **b.** Removing a user account when an employee resigns
- **c.** Backing up user data before an account is deleted
- **d.** Confirming that existing users still need the access they hold

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Provisioning is the act of creating the identity and assigning the entitlements defined for the person's role, and no more than that.
- **b** ❌ Removing access at separation is deprovisioning, the final phase of the life cycle, not provisioning.
- **c** ❌ Preserving data before deletion is a records retention concern handled during deprovisioning; it is not what provisioning means.
- **d** ❌ Confirming that access is still appropriate is the review or recertification phase, which happens after access has already been granted.

**The concept.** Provisioning is the life cycle phase in which a user account is created and granted the specific access defined for the user's role.

**Why this is correct.** The defining feature of provisioning is granting access: the account is created and receives exactly the entitlements the roles definition phase said the job requires. Options describing removal, review, or data backup describe other phases of the life cycle.

**How to reason it out**

1. Start from the roles definition: the access a role needs has already been decided.
2. Create a unique account for the new user so their actions remain attributable.
3. Grant only the entitlements defined for the role, applying least privilege from day one.
4. Hand the account over to the review phase, which will later confirm the access is still needed.

> **Exam tip:** Provisioning grants access; it should grant only what the defined role requires and nothing extra.

</details>

📖 Learn this topic: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 14

*Networking and Cloud Security Concepts*

**How many layers does the OSI reference model contain?** Choose one.

- **a.** 8
- **b.** 4
- **c.** 5
- **d.** 7

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ There is no eighth layer in the OSI model; the model stops at Layer 7, the Application layer.
- **b** ❌ Four layers describes the TCP/IP model, not the OSI reference model.
- **c** ❌ Five layers is sometimes used in informal hybrid teaching models, but the OSI reference model defines seven layers.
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

**Which OSI layer is responsible for logical addressing and routing packets between networks using IP addresses?** Choose one.

- **a.** Layer 3, Network
- **b.** Layer 7, Application
- **c.** Layer 4, Transport
- **d.** Layer 2, Data Link

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The Network layer handles logical IP addressing and routing, moving packets between different networks. Routers operate at this layer.
- **b** ❌ The Application layer provides network services to user applications, such as HTTP and DNS, and does not perform packet routing.
- **c** ❌ The Transport layer manages end-to-end delivery with TCP and UDP and uses port numbers, not IP routing.
- **d** ❌ The Data Link layer handles physical MAC addressing and frame delivery within a local network segment, not routing between networks.

**The concept.** Each OSI layer has a distinct addressing and delivery responsibility. The Network layer (Layer 3) owns logical addressing and routing.

**Why this is correct.** IP addresses are logical addresses that identify hosts across interconnected networks. Layer 3, the Network layer, uses these addresses to route packets from a source network to a destination network. Routers are the classic Layer 3 device.

**How to reason it out**

1. Identify the type of address in the question: IP addresses are logical addresses.
2. Map logical addressing and inter-network routing to Layer 3, the Network layer.
3. Contrast with Layer 2, which uses physical MAC addresses for delivery inside a single network segment.

> **Exam tip:** IP addressing and routing belong to Layer 3, the Network layer, where routers operate.

</details>

📖 Learn this topic: [Network Security Basics: OSI Model, TCP/IP, Firewalls, and VPNs](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-osi-tcpip-firewalls-vpn/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 16

*Networking and Cloud Security Concepts*

**What is the primary security benefit of dividing a network into separate segments?** Choose one.

- **a.** It limits an attacker's ability to move laterally after compromising one system
- **b.** It increases the total bandwidth available to every device
- **c.** It removes the need to authenticate users
- **d.** It guarantees that no system on the network can ever be compromised

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Segmentation places boundaries between zones, so a compromise in one segment cannot spread freely to systems in other segments.
- **b** ❌ While segmentation can reduce broadcast traffic, its purpose in security architecture is containment, not adding bandwidth.
- **c** ❌ Segmentation is a network control and does not replace identity controls; users still must be authenticated and authorized.
- **d** ❌ No control prevents all compromise; segmentation contains incidents rather than making them impossible.

**The concept.** Network segmentation divides a network into zones with controlled boundaries so a compromise in one zone stays contained.

**Why this is correct.** On a flat network, an attacker who lands on any host can reach every other host. Segmentation inserts enforcement points between zones, so movement from one segment to another must pass filtering rules. This directly limits lateral movement and shrinks the blast radius of a breach.

**How to reason it out**

1. Picture a flat network: one compromised laptop can reach servers, printers, and databases alike.
2. Insert segment boundaries with firewalls or access controls between zones.
3. Observe the effect: the attacker is now confined to the compromised segment unless they can defeat the boundary controls.

> **Exam tip:** Segmentation's core value is containment: it limits lateral movement after a compromise.

</details>

📖 Learn this topic: [Network Security Architecture: Zero Trust, Defense in Depth, Segmentation](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-architecture-zero-trust-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 17

*Networking and Cloud Security Concepts*

**Which essential cloud characteristic allows a customer to provision computing resources automatically, without requiring human interaction with the cloud provider?** Choose one.

- **a.** Measured service
- **b.** Broad network access
- **c.** Resource pooling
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

**What is the primary purpose of data classification in an organization?** Choose one.

- **a.** To delete data that is no longer needed
- **b.** To compress data so it consumes less storage space
- **c.** To label data by sensitivity so the strength of protection matches the potential impact of disclosure
- **d.** To encrypt every file in the organization with the same algorithm

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Disposal is a separate lifecycle activity; classification informs disposal decisions but its purpose is labeling by sensitivity.
- **b** ❌ Compression is a storage efficiency technique and has nothing to do with assigning sensitivity levels.
- **c** ✅ Classification assigns sensitivity labels so that more sensitive data receives stronger controls and less sensitive data is not overprotected.
- **d** ❌ Classification decides how strongly data should be protected; it does not itself encrypt anything, and uniform treatment defeats its purpose.

**The concept.** Data classification labels information by its sensitivity, for example public, internal, confidential, and restricted, so that the level of protection applied is proportional to the harm its disclosure or loss would cause.

**Why this is correct.** The whole point of classification is matching protection to value: restricted data gets encryption, strict access control, and careful handling, while public data needs little. Without labels, an organization either overprotects everything at great cost or underprotects its most sensitive assets. Compression, encryption, and deletion are separate activities that classification may guide but does not perform.

**How to reason it out**

1. Recall that classification assigns sensitivity labels such as public, internal, confidential, and restricted.
2. Connect the label to its consequence: the label drives how strongly the data is protected and handled.
3. Eliminate options describing compression, encryption, or deletion, which are distinct activities that classification informs rather than performs.

> **Exam tip:** Classification labels data by sensitivity, and the label drives how strongly the data is protected.

</details>

📖 Learn this topic: [Data Security: Classification, Masking, Sanitization, and Encryption Basics](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/data-security-classification-encryption/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 19

*Security Operations and Incident Response*

**In a typical commercial classification scheme of public, internal, confidential, and restricted, which label demands the STRONGEST protection?** Choose one.

- **a.** Restricted
- **b.** Internal
- **c.** Confidential
- **d.** Public

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Restricted is the highest sensitivity tier in this scheme, reserved for data whose disclosure would cause the most severe harm, so it demands the strongest controls.
- **b** ❌ Internal data is meant to stay inside the organization but causes limited harm if exposed, so it sits near the low end of the scale.
- **c** ❌ Confidential data is sensitive, but in this scheme it ranks below restricted, which is the top tier.
- **d** ❌ Public data is approved for open release and requires the least protection of any tier.

**The concept.** Classification schemes order labels from least to most sensitive. A common commercial ladder is public, internal, confidential, restricted, and protection strength climbs with each rung.

**Why this is correct.** Restricted sits at the top of the ladder, covering data such as trade secrets or regulated personal data whose exposure would cause severe damage. Because classification drives protection, the top label gets the strongest controls: the tightest access, the strongest encryption, and the most careful handling and disposal. Public, internal, and confidential each rank lower and warrant progressively lighter controls.

**How to reason it out**

1. Order the labels from least to most sensitive: public, internal, confidential, restricted.
2. Apply the rule that protection strength follows sensitivity.
3. Select the top label, restricted, as the one demanding the strongest protection.

> **Exam tip:** In the public-internal-confidential-restricted ladder, restricted is the most sensitive tier and gets the strongest protection.

</details>

📖 Learn this topic: [Data Security: Classification, Masking, Sanitization, and Encryption Basics](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/data-security-classification-encryption/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

## Question 20

*Security Operations and Incident Response*

**What is the primary purpose of logging on systems and network devices?** Choose one.

- **a.** To automatically patch software vulnerabilities
- **b.** To block malicious traffic before it reaches the network
- **c.** To create a record of system events that can be reviewed later
- **d.** To encrypt sensitive data stored on servers

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Patching is handled by vulnerability and patch management processes; logs may reveal that patching is needed but they do not apply patches.
- **b** ❌ Blocking traffic is the job of preventive controls such as firewalls; logging only records what happened, it does not stop anything.
- **c** ✅ Logs capture events such as logins, configuration changes, and errors, creating a record that analysts can review during monitoring and investigations.
- **d** ❌ Encryption protects data confidentiality; logging is about recording events, not about scrambling stored data.

**The concept.** Logging is the practice of recording system, network, and application events so there is a historical record of what happened, when, and by whom. Logs are the raw material that monitoring and investigation depend on.

**Why this is correct.** A log is fundamentally a record of events. Without logs there is nothing for analysts to review, correlate, or investigate. The other options describe preventive or protective controls such as firewalls, encryption, and patch management, none of which is what logging does.

**How to reason it out**

1. Recall that logging is a detective capability, not a preventive one.
2. Match 'record of system events' to the definition of a log.
3. Eliminate options that describe blocking, encrypting, or patching, which are different control types.
4. Confirm that reviewable event records is the core purpose of logging.

> **Exam tip:** Logs record events; they do not prevent attacks. Monitoring and investigation are built on top of the records that logging creates.

</details>

📖 Learn this topic: [Security Operations: Logging, Monitoring, SIEM and Threat Intelligence](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-operations-logging-monitoring-threat-intelligence/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

---

[← Back to the CC study guide](README.md)
