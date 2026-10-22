# Domain 3: Identity And Access Management (IAM) Concepts (20%)

Only two sub-domains, but a fifth of the exam. Questions are short scenarios: which Joiner-Mover-Leaver event is described, what went wrong (privilege creep, orphaned account), which principle applies, and which access control model decides access.

## Understand identity life cycle management

- **Goal:** every account has an owner, every permission has a reason, and nothing lingers after someone moves on. Most access failures are life cycle failures, such as a departed contractor's account that was never disabled.
- **Four activities in the CC outline:**
  1. **Roles definition**: design the access a job needs _before_ anyone is hired into it.
  2. **Provisioning**: create the identity and grant that predefined access.
  3. **Review**: periodically confirm the access still matches the current job.
  4. **Deprovisioning**: disable or remove access when the person leaves or changes role.
- **Roles definition:**
  - Output: a documented role (for example, help desk technician) with a standard access profile.
  - It applies least privilege at design time. A role that only reads customer records gets read access only.
  - Managers and data owners know what the job needs, HR supplies job descriptions, and security checks least privilege and separation of duties.
  - **Order:** define for the role, then provision to the person.
- **Provisioning:**
  - Starts from an authorized request, usually triggered by HR for a new hire or a role change.
  - **Identity proofing**: confirm the person is who they claim to be before creating the account.
  - Every person gets a **unique account**, which gives **accountability**. Shared or generic accounts are the wrong answer whenever traceability matters.
  - Grant exactly the role profile. Adding access "just in case" is **over-provisioning**.
  - Exceptions go through their own documented approval.
  - Also issues authenticators (passwords, smart cards, tokens) and enrolls MFA where required.
- **Review (recertification / attestation):**
  - **Privilege creep**: access builds up as people transfer, get promoted, cover for colleagues, or join projects, and old rights are never removed. It is the classic **mover** risk.
  - The manager or data owner signs off on each entitlement that is still required, and the rest is removed.
  - Reviews run on a schedule or when a role changes, and more often for **privileged** accounts.
  - Reviews are **detective and corrective**: they find drift and remove it.
  - Scenario: someone changed roles and kept old permissions → a missing or failed review. The fix is to review and revoke.
- **Deprovisioning:**
  - Timeliness is the point. Access that outlives the job carries risk with no benefit.
  - **Orphaned account**: still active after its owner has left. Attackers favor them because nobody notices odd logins or password resets.
  - **Disable first, delete later.** Disabling blocks access but keeps mailbox, files, and audit history for handover and investigation. Deletion follows the retention policy.
  - **Involuntary termination:** disable at or before the moment the person is told.
  - Also collect badges, tokens, and equipment, and remove group memberships, shared mailboxes, and third-party or cloud accounts. Missing one cloud app still leaves an orphan.

| JML event            | Action                                                   | Risk if mishandled |
| -------------------- | -------------------------------------------------------- | ------------------ |
| Joiner (starts)      | Provision a unique account with role-defined access      | Over-provisioning  |
| Mover (changes role) | Add new-role access **and revoke old-role access**       | Privilege creep    |
| Leaver (exits)       | Deprovision promptly: disable, then remove per retention | Orphaned account   |

- **Worked example:** a billing clerk moves to the audit team. Grant audit access and **strip the billing write rights**, since an auditor who can edit the records under audit breaks separation of duties.
- **Tools, recognition only:**
  - _Directory service_: the central, authoritative store of accounts, groups, and attributes. It answers "who exists."
  - _Identity provider (IdP)_: authenticates users and sends identity assertions to applications, so each app doesn't keep its own passwords.
  - _Single sign-on (SSO)_: log in once to reach many apps. It reduces password fatigue but concentrates risk, so protect it with MFA.
  - _IAM / IGA_: runs the life cycle. It automates provisioning, routes access requests for approval, runs recertification campaigns, and logs who approved what.
- **HR-driven automation:** a hire or termination recorded in HR creates or disables accounts within minutes. That removes the human delay that creates orphans, and it applies role profiles consistently.
- **Trigger words:** new hire → provisioning; transferred or promoted → review and privilege creep; resigned or terminated → immediate deprovisioning; recertification or attestation → access review.

📖 Full lesson: [Identity Life Cycle Management: Provisioning, Review, and Deprovisioning](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/identity-lifecycle-management-provisioning-deprovisioning/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand logical access controls

- **Subject** = the active party (a user, or a process acting for one). **Object** = the resource (file, record, app function).
- Access control decides whether a subject may perform an action on an object. It happens **after** identification and authentication, so it is the **authorization** step.
- **Logical (technical) controls** enforce access in software: permissions, ACLs, security labels, role assignments. Compare physical (locks, mantraps) and administrative (acceptable use policy, background checks).
- **Principle of Least Privilege (PoLP)**: every user, process, and system gets the minimum access its task requires, whatever its rank.
  - Why: it limits the blast radius. A phished account, malware, an insider, or an accidental delete can only reach what that account holds.
  - Admins use a standard account day to day and switch to the privileged account only when a task needs it.
- **Need-to-know**: narrower and focused on information. Among people with the same level of access, a specific item goes only to those whose duties require it. A general with a high clearance can still lack need-to-know for a particular operation.
- **Separation of Duties (SoD)**: split a sensitive process so no one person completes it alone.
  - Example: the person who creates vendors must not approve vendor payments.
  - Fraud then needs **collusion**, which is harder to arrange and easier to detect.
  - Also split making a change from approving it, and both from auditing it, so nobody can hide their own work.
- **Dual control**: two people act together on the **same step at the same time** (two keys, a split master password). SoD instead assigns **different stages** to different people.
- **Job rotation** and **mandatory vacations**: mainly **detective**. A long-running fraud tends to surface when someone else takes over the work (rotation also cross-trains staff).

| Model                  | Who decides                        | Mechanism                                                      | Where you see it                              | Cue                                              |
| ---------------------- | ---------------------------------- | -------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------ |
| DAC (Discretionary)    | The resource **owner**             | Owner-set permissions and ACLs                                 | Mainstream operating systems, file sharing    | "creator decides", "user shares a file"          |
| MAC (Mandatory)        | The **system**, per central policy | Object **labels** vs subject **clearances**                    | Military, intelligence, classified government | "classification", "clearance", "cannot override" |
| RBAC (Role-based)      | Admins, through **roles**          | Permissions attached to job roles                              | Large enterprises                             | "job function", "same access as the team"        |
| ABAC (Attribute-based) | A policy engine                    | Rules over subject, object, action, and environment attributes | Fine-grained and dynamic environments         | "department + managed device + business hours"   |

- **DAC:** flexible and fast for collaboration. The weakness is that security depends on many owners choosing well. Owners overshare and forget to revoke, malware running as the user inherits their discretion, and there is no central guarantee that policy is applied.
- **MAC:** the **most rigid and restrictive** model. Even a file's creator cannot relabel or share it. A "secret" clearance cannot open "top secret" data. The cost is labeling and clearance overhead and slow sharing, so it is worth it only where confidentiality outweighs convenience.
- **RBAC:** the **most scalable** model. Access is granted by role membership, never person by person.
  - Onboarding assigns a role, a transfer swaps roles, and offboarding removes roles.
  - It pairs with JML, limits privilege creep, and simplifies reviews, because you certify the role once rather than each user.
- **ABAC:** the finest-grained, most context-sensitive option. Only recognition is tested: conditions decide access, not an owner, a label, or a role.
- **Model scenarios:**
  - Every new nurse automatically gets the same access as other nurses → RBAC.
  - A clerk chooses who may open the file she created → DAC.
  - Records carry labels no user can change, checked against each person's clearance → MAC.
  - Access only from managed devices during a shift → ABAC.
- **Traps:**
  - "Most restrictive" = MAC. "Scales best" = RBAC.
  - DAC is rarely the answer to "improve security." It is the flexible default whose gaps the other models close.
  - "Minimum access" → least privilege. "One person controls the whole process" → SoD failure, and the fix is to split it.

📖 Full lesson: [Logical Access Controls: Least Privilege, DAC, MAC, and RBAC](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/logical-access-controls-least-privilege-rbac/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

[← Back to the study guide](../README.md)
