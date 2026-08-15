# Aviation Cybersecurity Risk Management & Operational Resilience Framework

> **Portfolio case study:** integrating NIST Cybersecurity Framework (CSF) 2.0 with aviation Safety Management System (SMS) principles.

## Project disclaimer

**Elite Airlines is a fictional organization created solely for this portfolio project.** This repository uses public cybersecurity incidents, public standards, government guidance, and industry publications. It contains no proprietary airline information and does not represent the security posture of any real organization.

## Executive summary

Commercial airlines depend on interconnected systems for reservations, check-in, baggage handling, crew scheduling, flight operations, maintenance, communications, safety reporting, and regulatory compliance. That dependence creates enterprise risk: a cyberattack, cloud outage, compromised supplier, or defective software update can interrupt several critical functions at once.

This case study proposes a cybersecurity risk management framework for the fictional Elite Airlines. It combines the six functions of **NIST CSF 2.0—Govern, Identify, Protect, Detect, Respond, and Recover—with aviation SMS practices for policy, risk management, assurance, and promotion**. The design treats cybersecurity as a shared business responsibility and connects technical controls to operational continuity, executive oversight, third-party risk, and continual improvement.

The July 2024 CrowdStrike disruption is used as a public, non-malicious example of systemic technology risk. Public reporting on SolarWinds, MOVEit, ransomware, and software vulnerabilities provides additional context for supply-chain, incident-response, and resilience scenarios.

## My role

**Akio Simmonds — SMS Subject Matter Expert (SME) – Cybersecurity GRC Analyst**

[LinkedIn](https://www.linkedin.com/in/akio-simmonds-693844203) · [GitHub](https://github.com/akiosimmonds)

I designed this portfolio case study to demonstrate how aviation Safety Management System principles can strengthen cybersecurity governance, risk management, and operational resilience. My work included:

- Translating the four components of aviation SMS into cybersecurity governance and assurance practices.
- Mapping SMS concepts to the six functions of NIST CSF 2.0.
- Defining cross-functional governance roles for executive, GRC, technical, security, safety, operational, and vendor stakeholders.
- Developing enterprise and third-party cyber risk assessment artifacts.
- Establishing executive cybersecurity measures and acceptance criteria.
- Designing ransomware and software supply-chain disruption tabletop exercises.
- Creating a validation strategy and implementation roadmap for the proposed framework.

This work reflects my interest in connecting aviation safety expertise with cybersecurity GRC so organizations can manage cyber risk using familiar, risk-based operational principles.

## Business problem

The framework addresses six related root causes identified in the case study:

1. Dependence on interconnected technology supporting critical airline operations.
2. Exposure to third-party technology and software supply-chain risk.
3. Insufficient executive-level cybersecurity governance.
4. Gaps in business continuity and disaster recovery readiness.
5. Inadequate risk assessment and technology change-control processes.
6. The need for role-based cybersecurity awareness and organizational learning.

The intended outcome is not the elimination of every disruption. It is the ability to anticipate risk, make informed decisions, maintain essential operations, coordinate response, recover critical services, and improve after testing or incidents.

## Framework design

![Aviation SMS and cybersecurity risk management framework](diagrams/sms-cybersecurity-risk-lifecycle.svg)

| Aviation SMS component | Cybersecurity application | Primary NIST CSF 2.0 functions |
|---|---|---|
| Safety Policy | Executive accountability, policy, risk tolerance, roles, resources | Govern |
| Safety Risk Management | Asset and dependency identification, risk assessment, treatment, change risk | Identify, Protect |
| Safety Assurance | Monitoring, control validation, exercises, metrics, corrective action | Detect, Respond, Recover |
| Safety Promotion | Role-based training, communication, lessons learned, security culture | Govern, Protect |

### Similarities Between Aviation SMS and Cybersecurity Risk Management

Aviation SMS and cybersecurity risk management apply similar principles to different types of organizational risk. SMS focuses on operational safety hazards, while cybersecurity risk management focuses on cyber threats, vulnerabilities, technology failures, and their business consequences. Both use structured governance, assessment, controls, assurance, communication, and continuous improvement to strengthen organizational resilience.

| Aviation SMS practice | Cybersecurity risk management equivalent |
|---|---|
| Identify operational hazards | Identify cyber threats, vulnerabilities, assets, and technology dependencies |
| Assess likelihood and severity | Assess likelihood and business or operational impact |
| Select and implement safety controls | Select and implement administrative, technical, and operational security controls |
| Monitor safety performance | Monitor cybersecurity controls, threats, vulnerabilities, and performance indicators |
| Investigate safety events | Detect, analyze, respond to, and recover from cybersecurity incidents |
| Validate that mitigations remain effective | Test controls, incident plans, continuity procedures, backups, and recovery capabilities |
| Communicate lessons and promote safety awareness | Deliver role-based training, exercises, threat awareness, and lessons learned |
| Continuously improve the SMS | Continuously improve cybersecurity governance, controls, and maturity |

The shared lifecycle can be summarized as:

> **Identify → Assess → Control → Monitor → Respond → Improve**

This common structure makes SMS a practical organizational model for explaining cybersecurity risk to aviation leaders and integrating cyber risk into established enterprise and operational decision-making.

Supporting guidance includes the NIST Risk Management Framework, NIST publications on risk assessment, controls, contingency planning, incident response, and supply-chain risk; ISO 31000; ISO 22301; COBIT 2019; CISA guidance; and public aviation guidance from ICAO, IATA, FAA, and TSA.

## Portfolio artifacts

| Artifact | What it demonstrates |
|---|---|
| [Cybersecurity governance model](framework/cybersecurity-governance-model.md) | Executive accountability, cross-functional ownership, assurance, and escalation |
| [NIST CSF 2.0 / SMS mapping](framework/nist-csf-2.0-sms-mapping.md) | Translation of aviation risk-management practices into cyber outcomes |
| [Cybersecurity risk register](risk-management/Cybersecurity-Risk-Register.xlsx) | Formula-driven inherent and residual risk prioritization |
| [Third-party risk assessment](risk-management/Third-Party-Risk-Assessment.xlsx) | Supplier criticality, control review, resilience, and treatment decisions |
| [Executive cybersecurity KPI dashboard](metrics/Executive-Cybersecurity-KPI-Dashboard.xlsx) | Governance, technical, training, vendor, and resilience reporting |
| [Framework validation and test plan](testing/framework-validation-test-plan.md) | Formative and summative evaluation with objective evidence |
| [Ransomware tabletop exercise](exercises/ransomware-tabletop-exercise.md) | Identification, isolation, communication, continuity, and recovery decisions |
| [Supply-chain disruption exercise](exercises/supply-chain-disruption-exercise.md) | CrowdStrike-style technology failure, change risk, and operational continuity |
| [Implementation roadmap](roadmap/implementation-roadmap.md) | Two-month Waterfall delivery sequence, ownership, gates, and outcomes |

## Governance and operating model

Executive leadership sponsors the framework, sets risk tolerance, allocates resources, reviews performance, and accepts material residual risk. The CISO owns the framework and coordinates cyber risk across business and technical functions. GRC maintains the risk register, policies, third-party requirements, compliance reviews, and executive reporting. IT and the SOC implement, operate, monitor, and validate technical capabilities. The SMS team contributes aviation risk assessment, assurance, and continuous-improvement expertise. Airport Operations validates continuity procedures and operational practicality. Critical vendors support secure delivery, remediation, evidence, communications, and contingency planning.

## Control and technology scope

The proposed capability set covers:

- Asset and technology-dependency management
- Identity and access management
- Endpoint protection
- Vulnerability management
- Centralized logging and continuous monitoring
- Backup, recovery, and operational continuity
- Change control and staged software validation
- Incident response and escalation
- Third-party and software supply-chain risk management
- Role-based awareness, exercises, and continuous improvement

The capstone uses Microsoft Defender for Endpoint, Microsoft Sentinel, Microsoft Entra ID, and Tenable Vulnerability Management as illustrative implementation technologies—not as claims about an existing deployment.

## Success measures

The portfolio dashboard operationalizes the project’s stated acceptance criteria. Two quantified targets come directly from the case study:

- At least **95% cybersecurity awareness training completion** before project closeout.
- At least **95% remediation of critical vulnerabilities identified during implementation** before executive acceptance.

Additional measures track completion of the enterprise risk assessment, approved policies, critical-vendor assessments, executive reporting, tabletop performance, and achievement of critical recovery objectives. Where the capstone defined a completion expectation but no numeric value, the workbook uses a transparent binary or percentage-completion measure rather than inventing operational results.

## Validation approach

The framework uses both formative and summative evaluation. Formative reviews identify deficiencies while policies, risk assessments, controls, and procedures are being developed. Summative testing determines whether the completed framework meets acceptance criteria and is ready to transition into normal operations.

Five core test cases are retained from the case study:

1. Vulnerability-management validation using Tenable Vulnerability Management.
2. A software supply-chain disruption tabletop modeled on a CrowdStrike-style outage.
3. A ransomware incident-response tabletop.
4. Business continuity and disaster recovery validation for a critical application disruption.
5. Governance documentation and compliance review.

## Implementation overview

The original two-month Waterfall plan is retained as a portfolio roadmap:

| Phase | Dates | Duration |
|---|---:|---:|
| Planning and project initiation | Aug 1–7, 2026 | 1 week |
| Framework design and risk assessment | Aug 8–21, 2026 | 2 weeks |
| Framework implementation | Aug 22–Sep 18, 2026 | 4 weeks |
| Testing, validation, and training | Sep 19–25, 2026 | 1 week |
| Project closeout and transition | Sep 26–30, 2026 | 5 days |

The roadmap is a proposed case-study implementation, not evidence that a real airline deployed these controls.

## Skills demonstrated

- Cybersecurity governance, risk, and compliance (GRC)
- NIST CSF 2.0 and risk-based control planning
- Aviation cybersecurity and SMS integration
- Enterprise and third-party cyber risk assessment
- Incident response and tabletop exercise design
- Business continuity, disaster recovery, and operational resilience
- Executive metrics, assurance, and continuous improvement
- Cross-functional stakeholder and implementation planning

## Public sources

The framework is grounded only in public sources cited in the original case study. See [Public Sources](references/public-sources.md) for the reference list used in this portfolio conversion.
