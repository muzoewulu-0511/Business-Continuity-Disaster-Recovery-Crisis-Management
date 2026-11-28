# Nexus Technologies – Privacy and Data Protection Assessment

![GDPR](https://img.shields.io/badge/Framework-GDPR-blue)
![Privacy](https://img.shields.io/badge/Focus-Privacy%20%26%20Data%20Protection-green)
![DPIA](https://img.shields.io/badge/Assessment-Data%20Protection%20Impact%20Assessment-purple)
![Project Status](https://img.shields.io/badge/Status-Assessment%20%26%20Proposal-orange)

## Project Overview

This project presents a comprehensive Privacy and Data Protection Assessment for Nexus Technologies, a fictional organization that collects and processes personal data belonging to customers, prospects, employees, job applicants, and business partners.

The assessment evaluates the organization's privacy practices against the General Data Protection Regulation (GDPR), identifies compliance gaps and associated privacy risks, and recommends practical controls to strengthen privacy governance.

It also includes a Data Protection Impact Assessment (DPIA) for a proposed AI-powered customer profiling system and a phased 30–90-day Privacy Improvement Plan.

**Prepared by:** Maureen Uzoewulu  
**Role:** Privacy & GRC Consultant  
**Date:** 28 November 2026

## Problem Statement

Nexus Technologies processes personal data across multiple business functions and systems but lacks several important privacy governance processes and controls.

The assessment identifies challenges including:

- No formally appointed Data Protection Officer (DPO) or established privacy governance structure.
- No consolidated Record of Processing Activities (ROPA).
- Incomplete documentation of lawful bases for processing and consent practices.
- Outdated and incomplete privacy notices.
- No formal procedure for handling data subject rights requests.
- No approved data retention and deletion schedule.
- Incomplete data processing agreements with third-party processors.
- Unassessed international data transfers.
- No formal personal data breach response procedure.
- Excessive access to customer information.
- A proposed AI profiling system progressing without a completed DPIA.

These weaknesses create compliance, operational, security, and reputational risks. The project provides a structured approach to identifying and addressing them.

## Project Objectives

- Assess existing privacy practices against GDPR requirements.
- Identify personal data categories, processing purposes, lawful bases, storage locations, recipients, and retention periods.
- Conduct a privacy gap analysis.
- Develop a risk register using likelihood and impact scoring.
- Recommend administrative and technical privacy controls.
- Complete a DPIA for the proposed AI-powered customer profiling system.
- Evaluate risks to customers and other affected individuals.
- Establish conditions that must be satisfied before the AI system goes live.
- Develop a practical 30–90-day privacy improvement roadmap.
- Define privacy KPIs and governance reporting arrangements.

## Key Project Components

### 1. Personal Data Inventory

The assessment identifies 11 categories of personal data processed across five groups of individuals:

- Customers
- Prospects
- Employees
- Job applicants
- Business partners and suppliers

The inventory considers:

- Personal data categories and examples.
- Processing purposes.
- GDPR lawful bases.
- Systems and storage locations.
- Recipients and third parties.
- Proposed retention periods.
- Data sensitivity classifications.

It also identifies employee health and diversity information as special category data and recognizes that AI profiling may generate new inferred information about customers.

### 2. GDPR Privacy Gap Analysis

The project identifies nine privacy compliance gaps.

| Gap ID | Area | Identified Weakness |
|---|---|---|
| G1 | Records of processing | No consolidated ROPA or data mapping |
| G2 | Lawful basis and consent | Inadequate documentation of lawful bases and consent |
| G3 | Transparency | Outdated and incomplete privacy notices |
| G4 | Data subject rights | No formal rights request procedure or tracking log |
| G5 | Data minimization and retention | No approved retention schedule |
| G6 | Processors and international transfers | Incomplete DPAs and unassessed transfers |
| G7 | Personal data breach management | No formal breach response procedure |
| G8 | Accountability and governance | No DPO or established privacy governance |
| G9 | Security of processing | Excessive access and insufficient data protection controls |

### 3. Privacy Risk Register

The assessment translates the identified gaps into nine privacy risks using a cause, event, and consequence approach.

The programme risk methodology uses:

**Risk Score = Likelihood × Impact**

| Score | Risk Rating |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 20–25 | Critical |

The report identifies seven High risks and two Medium risks.

Each risk includes:

- Associated privacy gap.
- Risk description.
- Likelihood and impact scores.
- Inherent risk rating.
- Risk owner.
- Target residual risk.

Recommended controls are intended to reduce all nine risks to Medium or Low.

### 4. Recommended Privacy Controls

The report proposes nine control areas addressing the identified GDPR gaps.

Key recommendations include:

- Establish a ROPA and maintain data-flow maps.
- Document lawful bases and legitimate interests assessments.
- Improve consent management and cookie practices.
- Publish updated privacy notices.
- Establish a data subject rights procedure.
- Implement data retention and secure deletion processes.
- Strengthen vendor due diligence and data processing agreements.
- Establish a personal data breach response procedure.
- Appoint a DPO and create a Privacy Steering Group.
- Apply role-based access, least privilege, MFA, encryption, and data loss prevention.

Controls are assigned owners, implementation timeframes, and evidence requirements.

## Data Protection Impact Assessment (DPIA)

### 5. AI-Powered Customer Profiling System

The project includes a DPIA for a proposed AI-powered customer profiling system.

The system is intended to use customer information from:

- CRM systems.
- Billing systems.
- Website and application analytics.
- Helpdesk platforms.

The proposed processing combines and analyzes customer information to generate:

- Customer segments.
- Propensity scores.
- Churn predictions.
- Inferred interests and preferences.

The outputs are intended to support personalized product recommendations, customer segmentation, and marketing campaigns.

Credit decisions, pricing, eligibility decisions, account suspension, and other legally or similarly significant decisions are explicitly outside the proposed system's scope.

### 6. DPIA Risk Assessment

The DPIA identifies 11 risks affecting customers and other individuals.

Examples include:

- Lack of transparency about profiling.
- Inference of special category data.
- Bias and unfair treatment.
- Function creep into significant automated decisions.
- Excessive data collection and reuse.
- Inaccurate or outdated customer profiles.
- Security breaches involving consolidated profile information.
- Unauthorized vendor reuse of customer data.
- Unlawful international transfers.
- Difficulty objecting to profiling or removing information.
- Potential targeting of vulnerable customers.

The report identifies eight High and three Medium inherent risks.

A separate 3 × 3 risk matrix is used for the DPIA, based on likelihood and severity of harm to individuals.

### 7. AI Profiling Risk Mitigation

The report proposes 11 mitigation measures, including:

- Updating privacy notices to explain profiling.
- Excluding special category data and sensitive proxy features.
- Conducting bias and fairness testing.
- Restricting outputs to approved marketing and personalization purposes.
- Requiring meaningful human review for any future significant decisions.
- Applying data minimization and pseudonymization.
- Monitoring model accuracy and performance.
- Encrypting profile data and restricting access.
- Preventing unauthorized vendor reuse of customer data.
- Establishing appropriate international transfer safeguards.
- Providing a simple profiling opt-out.
- Excluding accounts belonging to individuals under 18 and applying safeguards for vulnerable customers.

The assessment projects four Medium and seven Low residual risks after the recommended measures are implemented.

### 8. AI System Go-Live Conditions

The report recommends that the AI profiling system must not move from pilot to production until eight conditions are satisfied and evidenced.

These include:

1. DPO approval of the legitimate interests assessment and purpose compatibility assessment.
2. Updated privacy notices and a functioning profiling opt-out.
3. An appropriate DPA and international transfer safeguards, where required.
4. Completion of special category data exclusion and bias testing.
5. Successful security testing and remediation of high findings.
6. Technical restrictions limiting the system to approved marketing and personalization uses.
7. Evidence that the pilot provides a clear benefit over rules-based segmentation.
8. DPO sign-off of the DPIA and Executive Sponsor acceptance of residual risks.

## 30–90 Day Privacy Improvement Plan

The report provides a phased roadmap to address the identified privacy gaps and DPIA mitigation requirements.

| Phase | Timeline | Focus |
|---|---|---|
| Phase 1 | Days 1–30 | Mobilize and stabilize |
| Phase 2 | Days 31–60 | Build and implement |
| Phase 3 | Days 61–90 | Monitor and improve |

### Phase 1: Mobilize and Stabilize

Key activities:

- Appoint a DPO.
- Establish a Privacy Steering Group.
- Pause production deployment of AI profiling until go-live conditions are met.
- Issue a breach response procedure.
- Establish an interim data subject rights process.
- Review excessive access to customer information.
- Begin data mapping and ROPA development.
- Identify third-party processors.

### Phase 2: Build and Implement

Key activities:

- Finalize the ROPA and lawful basis register.
- Complete legitimate interests assessments.
- Publish updated privacy notices.
- Improve consent management.
- Approve retention and deletion schedules.
- Sign DPAs and address international transfers.
- Introduce mandatory privacy training.
- Integrate DPIA screening and privacy-by-design checks into project approvals.
- Implement additional data protection controls.
- Complete required AI DPIA measures before the pilot.

### Phase 3: Monitor and Improve

Key activities:

- Conduct a personal data breach tabletop exercise.
- Test the data subject rights procedure.
- Run a controlled AI pilot using pseudonymized data.
- Complete bias, accuracy, and security testing.
- Obtain the DPO's go/no-go recommendation.
- Complete the first retention deletion exercise.
- Launch a privacy KPI dashboard.
- Update the privacy risk register and plan the next improvement cycle.

## Privacy KPIs and Governance

The project proposes measurable indicators to monitor privacy programme effectiveness.

| KPI | Proposed Target |
|---|---|
| ROPA coverage | 100% by Day 60 |
| Rights requests completed within one month | At least 95% |
| Breaches assessed within 24 hours of discovery | 100% |
| Notifiable breaches reported within 72 hours | 100% |
| Critical processors with compliant DPAs | 100% by Day 60 |
| Restricted transfers with documented safeguards and TRA | 100% |
| Staff completing privacy training | At least 95% by Day 60 |
| Marketing contacts with valid consent records | 100% |
| Quarterly access reviews completed on time | 100% |
| Records past retention deleted or anonymized | 100% at scheduled runs |
| New projects screened for DPIA | 100% |

The proposed governance arrangements include:

- Privacy Steering Group meetings every two weeks during the initial 90-day period, then monthly.
- Monthly DPO reporting to executive management.
- Quarterly reporting to the board.
- Regular updates to the privacy risk register and DPIA.

## Standards and Regulatory References

The report references the following regulatory and professional materials:

- General Data Protection Regulation (GDPR).
- GDPR Articles 5–7: Data protection principles, lawful basis, and consent.
- GDPR Articles 12–22: Transparency and data subject rights.
- GDPR Article 28: Processor requirements.
- GDPR Articles 32–35: Security, breach notification, and DPIAs.
- GDPR Articles 37–39: Data Protection Officer requirements.
- GDPR Articles 44–49: International data transfers.
- GDPR Article 22: Automated individual decision-making.
- GDPR Article 36: Prior consultation with the supervisory authority.

## Technologies and Tools

This is a privacy assessment and governance documentation project, not a software development project.

The primary deliverable is a Microsoft Word report.

The work applies privacy assessment methods, risk scoring, data mapping, DPIA methodology, and structured improvement planning.

**Additional tools used:** [Add any spreadsheet, diagramming, or other tools actually used.]

## Installation and Access

No software installation or application deployment is required to review this project.

To access the project:

1. Clone or download the repository.
2. Open the `README.md` file to understand the assessment.
3. Navigate to the `documents/` folder.
4. Open the assessment report using Microsoft Word or a compatible document viewer.

Example:

```bash
git clone [repository-url]
cd [repository-folder]
