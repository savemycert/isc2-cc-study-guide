# Domain 2: Security Governance (17%)

This domain covers how an organization directs and proves its security: GRC, continuity and recovery planning, the human layer, and the metrics that show whether any of it works. Expect definition swaps (RTO vs RPO, KPI vs KRI, BC vs DR) and "which pillar or which attack is this?" scenarios.

## Plan Governance, Risk, and Compliance (GRC)

- **GRC** runs three disciplines as one program:
  - _Governance_: are we doing the right things?
  - _Risk_: are we managing what could hurt us?
  - _Compliance_: can we prove it?
- **Governance**: the board and senior executives set objectives, approve policy, set risk appetite, fund the program, assign accountability, and oversee results. The goal is security **aligned with business objectives**.
  - Its outputs: an executive-signed policy, defined roles, a risk appetite statement, and regular oversight reviews.
  - _Tone at the top_: staff take security as seriously as leadership visibly does.

|         | Governance                                       | Management                              |
| ------- | ------------------------------------------------ | --------------------------------------- |
| Who     | Board, executives                                | Managers, operations teams              |
| Asks    | Is this the right direction, and did it deliver? | How is it carried out day to day?       |
| Example | Approve policy and risk appetite                 | Configure controls, run the patch cycle |

- **Risk pillar**: identify → assess (likelihood and impact) → treat (accept, avoid, mitigate, transfer) → monitor.
  - **Leadership sets the appetite**, which is where the risk pillar meets governance.
  - The **risk register** (risk, likelihood, impact, owner, treatment) should be shared across teams, not kept in one team's spreadsheet.
- **Compliance pillar**:
  - _External_ obligations: laws, regulations, and contracts (for example, payment card industry rules).
  - _Internal_ obligations: your own policies, standards, and procedures. Following your own rules counts as compliance too.
  - _Internal audit_: your own audit function checks you and finds gaps early.
  - _External audit_: an independent party such as a regulator or certification assessor. Its findings carry formal weight.
  - Audits run on **evidence**: policies, control records, logs, training records, sign-offs. If it is undocumented, auditors treat it as never done.
- **Compliant ≠ secure.** You can pass an audit and still be exposed, or be well defended but fail the audit because you can't show evidence.
- **Why integrate:** separate silos duplicate effort (the same control gets assessed twice), produce inconsistent decisions (one team accepts a risk another team's policy forbids), and leave blind spots that no team owns. One program gives one policy set, one register, one body of evidence, and consistent decisions.
- **Frameworks** give shared terminology, a coverage checklist for a full program, and a baseline auditors can test against. This topic tests recognition only.
- **GRC platform**: software that centralizes the policy library, risk register, control catalog (mapped to both risks and regulations), audit evidence, and leadership dashboards. Update a control once and it satisfies every framework that maps to it.
- **Pillar cues:**
  - Sets direction, approves policy, accountability, business alignment → governance.
  - Likelihood, impact, appetite, register, treatment → risk.
  - Law, regulation, audit, evidence → compliance.

📖 Full lesson: [Governance, Risk, and Compliance (GRC) for the ISC2 CC Exam](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/governance-risk-compliance-grc/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand redundancy

- **Redundancy**: keep more than one of anything you cannot afford to lose, so a single failure does not become a full outage.
- **Business continuity (BC)**: keeps critical _business functions_ going **during** a disruption. It covers people, processes, facilities, suppliers, communications, and IT.
- **Disaster recovery (DR)**: restores _IT systems and data_ **after** the event. **DR is a subset of BC.**
- **BCP**: written in advance, approved by leadership, and rehearsed.
  - It covers who activates the plan, how people are notified, which functions come first, and the workarounds (manual payment processing, remote work, an alternate facility, a second supplier already under contract).
  - It protects the _critical_ functions only. Everything else waits.
- **Business Impact Analysis (BIA)** comes **first** and feeds every plan.
  - It identifies critical functions and their dependencies, and how harm grows as an outage continues.
  - Its headline output is **maximum tolerable downtime** per function, which sets restore order and investment.
  - The RTO and RPO targets come from it.
- **DRP**: roles and contacts, backup locations and restore steps, recovery order (from the BIA), a status communication plan, and a definition of done (systems verified, data intact).
- **Testing** ranges from a plan read-through, to a tabletop walk-through of a scenario, to an actual failover. An untested plan is only a hypothesis.
- **BC or DR?** Taking orders by phone while the web store is down → BC. Rebuilding the store's servers from backup → DR.

|           | RTO (Recovery Time Objective)      | RPO (Recovery Point Objective)       |
| --------- | ---------------------------------- | ------------------------------------ |
| Question  | How fast must it be back?          | How much data can we lose?           |
| Direction | Forward from the outage (downtime) | Backward from the outage (lost work) |
| Drives    | Recovery method and site choice    | Backup or replication frequency      |
| Exam cue  | "restored within 4 hours"          | "lose at most 1 hour of data"        |

- **RPO sets backup frequency.** An RPO of 24 hours is met by nightly backups. An RPO of 1 hour needs hourly backups or continuous replication.
- **Backups**: separate copies you can restore from.
  - The rule of thumb is three copies, on two media types, with one off site.
  - Test backups by actually restoring them.
- **RAID**: spreads or mirrors data across disks so one drive failure does no harm. **RAID is not a backup.** Deletions and ransomware encryption are copied to every disk.
- **Power**: a **UPS** bridges short outages and allows a clean shutdown. **Generators** cover long outages.
- **Hardware and network**: dual power supplies, duplicate network paths, and **failover** pairs or clusters, where a standby assumes the load on its own when the primary dies. The combined result is **high availability**.

| Site | Contents                                             | Recovery         | Cost     |
| ---- | ---------------------------------------------------- | ---------------- | -------- |
| Hot  | Full hardware, software, near-current data           | Minutes to hours | Highest  |
| Warm | Power, network, some hardware; load systems and data | Hours to days    | Moderate |
| Cold | Space, power, cooling only                           | Days to weeks    | Lowest   |

- Match the site to the RTO. A cold site cannot meet a 4-hour RTO, and a hot site for a function that can wait a week wastes money.
- Cloud replication can act like a hot or warm site without a second building.

📖 Full lesson: [Business Continuity, Disaster Recovery, and Redundancy Explained](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/business-continuity-disaster-recovery-redundancy/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand security awareness

- Attackers go after people because people are easier to fool than well-configured systems. Awareness addresses human risk, technical controls address technical risk, and neither replaces the other.
- **Security is everyone's job.** A receptionist questioning an unbadged visitor is doing security work.
- **Culture:**
  - _Tone from the top_: leaders follow the same rules they ask of staff (badges, training, no payment shortcuts).
  - _Blame-free reporting_: thank people who report their own mistakes. Punishing them drives the next incident into hiding.
  - Fast reporting matters more than assigning fault.
- **Social engineering**: manipulating people to reveal information, grant access, or take an action for the attacker.
- **Psychological levers:** authority, urgency, scarcity, familiarity and liking, intimidation, social proof. **Authority plus urgency** is the classic business email compromise pattern.

| Attack         | Channel    | Target / tell                                                             |
| -------------- | ---------- | ------------------------------------------------------------------------- |
| Phishing       | Email      | Bulk, generic lure (fake reset, invoice)                                  |
| Spear phishing | Email      | A specific person or group, using researched details                      |
| Whaling        | Email      | Executives, often with legal or financial lures                           |
| Smishing       | SMS / text | Links in fake delivery or bank alerts                                     |
| Vishing        | Voice call | Live caller or robocall posing as support, a bank, or a government agency |

- **Memory hooks:** "sm" = SMS and "v" = voice. Personalized = spear. Aimed at the C-suite = whaling.
- **Pretexting**: an invented identity and story to justify a request (a fake auditor, a new hire who is "locked out"). It often sets up a later call or email.
- **Baiting**: a lure the victim picks up, such as a USB drive labeled "salaries" or a free pirated download. The victim starts the compromise.
- **Tailgating (piggybacking)**: following someone through a controlled door. Defenses: one badge swipe per person, mantraps or turnstiles, and staff who politely challenge strangers.
- **Passwords, current guidance:**
  - Length beats complexity: use long passphrases of roughly 15 or more characters. Forced symbol rules produce predictable patterns.
  - Never reuse a password, because credential stuffing replays leaked pairs on other sites.
  - Use a **password manager**, so you only memorize one master passphrase.
  - Use **MFA**, so a phished password alone fails.
- **Effective training:** continuous rather than yearly, role-specific (payment fraud drills for finance), and phishing simulations with friendly, non-punitive coaching. Track click rate and report rate.
- **Red flags:** unexpected requests for credentials, money, or gift cards; pressure to act fast, secretly, or outside process; lookalike domains or numbers; odd tone; link text that doesn't match the destination; surprise attachments.
- **Response loop:** don't interact, **verify out of band** (using a directory number, never one from the message), then **report**, including if you already clicked.

📖 Full lesson: [Security Awareness: Social Engineering, Phishing, and Password Hygiene](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/security-awareness-social-engineering-phishing/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Measure cybersecurity effectiveness

- **"You can't manage what you don't measure."** Metrics show accountability, guide where money goes, reveal trends, and justify budget. They close the governance loop: policy → control → measure → adjust.
- **Good metrics** are **meaningful** (tied to risk, compliance, or readiness) and **actionable** (someone decides differently because of them).
  - They are also consistently defined, objective (ideally collected automatically), understandable, and compared against a target.
- **Vanity metric**: impressive but drives no decision, such as "firewall blocked 10 million connections." The phishing _report_ rate is more useful.

| KPI                         | Measures                                                              |
| --------------------------- | --------------------------------------------------------------------- |
| Patching timeliness         | Time, or % within target, to apply patches (especially critical ones) |
| Incident counts             | Incidents per period by type and severity                             |
| MTTD (mean time to detect)  | From incident start to discovery                                      |
| MTTR (mean time to respond) | From detection to containment or resolution                           |
| Training completion         | % of staff who finished required awareness training                   |
| Phishing simulation         | Click rate and report rate                                            |
| Vulnerability findings      | Unresolved vulnerabilities per severity, plus their age               |

- **MTTD ends at detection, and MTTR starts there.** Shorter is better for both. For times and counts lower is better; for completion and report rates higher is better. The trend matters more than any single value.
- **KRI (Key Risk Indicator)**: a **leading** signal that exposure is rising before any loss occurs. It is tied to a specific risk and has a **threshold**; crossing it escalates to management for a decision.
  - Without a threshold and an escalation path, it is just a chart.
- **KRI examples:** critical vulnerabilities past their remediation deadline; staff overdue for training; a growing number of admin accounts; rising attack traffic against internet-facing systems; vendors with no completed security assessment.
- **KPI vs KRI:** the same data can feed either one. Average patch time last quarter is a KPI, because it grades past performance. A growing count of overdue critical patches is a KRI, because it warns of rising exposure.
- **Wording cues:** "measures performance" or "achievement of goals" → KPI. "Early warning", "leading indicator", "signals rising risk" → KRI.
- **Communication vehicles:**
  - _Dashboard_: visual, near-real-time status for operations teams.
  - _Scorecard_: performance against targets over a period, rated met, at risk, or missed. Used in management reviews.
  - _Report_: a scheduled or post-incident narrative explaining trends, with recommendations, for executives and the board.
- **Audience:**
  - Technical teams get specifics: which hosts lack which patches, noisy detection rules.
  - The board gets business risk: are we within appetite, how the trend compares with target and last period, likely cost, and the decision or investment requested.
  - Turn "400 open vulnerabilities" into "internet-facing exposure has doubled; two hires would restore the target."

📖 Full lesson: [Measuring Security Effectiveness: Metrics, KPIs, and Key Risk Indicators](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/measuring-security-effectiveness-metrics-kris/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

[← Back to the study guide](../README.md)
