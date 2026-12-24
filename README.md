# TalentBridge Recruitment – CV Screening & Shortlisting Workflow
## AI-Assisted Recruitment Workflow Automation | n8n | Gemini AI | Gmail


## Project Overview

TalentBridge Recruitment is an AI-assisted recruitment workflow automation project developed as the capstone project for the DSA AI Automation Cohort.

The project demonstrates how workflow automation and artificial intelligence can support the recruitment process, from receiving candidate applications and validating submitted information to screening CVs, capturing recruiter decisions and generating hiring manager reports.

Built with [n8n](https://n8n.io/), the solution integrates application forms, data validation, duplicate detection, AI-powered screening, structured candidate records, human recruiter review and Gmail notifications into one connected workflow.

The goal is to reduce repetitive recruitment administration, improve the organisation of candidate information and make missing, conflicting or unsupported information easier to identify.

**An important design principle:** This is a decision-support system, not an automated hiring system. AI provides preliminary screening assessments, while human recruiters remain responsible for reviewing candidates and making final recruitment decisions.



## The Problem

Recruitment involves several repetitive activities, including:

- Reviewing CVs and checking candidate qualifications.
- Validating submitted application information.
- Organising candidate records.
- Identifying incomplete applications and duplicate submissions.
- Comparing candidate information against vacancy requirements.
- Identifying conflicting or unsupported claims.
- Recording recruitment decisions and preparing management reports.

When handled manually, these activities can consume valuable time and make it difficult to maintain consistent records.

TalentBridge addresses these challenges by bringing the major recruitment activities into one integrated automation workflow.



## Project Objectives

The solution was designed to:

1. Receive candidate applications through an online application form.
2. Assign a unique application reference to each new application.
3. Validate required candidate information and check CV readability.
4. Identify duplicate submissions before registering new candidates.
5. Organise candidate information into structured records.
6. Use AI to assess candidate-provided evidence against defined vacancy criteria.
7. Identify missing information, conflicting details and claims requiring verification.
8. Route applications into appropriate screening queues.
9. Capture human recruiter decisions and their reasons.
10. Update candidate records and generate hiring manager reports through Gmail.


## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini AI | AI-assisted candidate screening |
| LLM Chain / Structured Output Parser | Structured screening assessments |
| n8n Forms | Candidate application and recruiter review forms |
| n8n Data Tables | Candidate records and duplicate audit records |
| Gmail | Hiring manager report delivery |
| PDF Extraction | Extracting candidate CV text |
| JavaScript | Validation, data preparation, logic and reporting |

## Workflow Architecture

The implementation is organised into four major stages within one integrated n8n workflow.

## Stage 1 – Candidate Application Intake & Registration

The candidate submits an application through the TalentBridge application form.

The workflow:
- Collects candidate details, education, experience, relevant skills, written communication response, availability, work arrangement and CV.
- Prepares and normalises the submitted information.
- Validates required fields, email format and extracted CV text.
- Checks for duplicate submissions.
- Registers new candidates in the main candidate Data Table.
- Routes duplicate submissions to a separate audit path.

## Stage 2 – AI-Assisted CV Screening

After successful registration, the workflow prepares the candidate's submitted information and extracted CV text for AI screening.

The AI screening process assesses the application against the fictional Customer Support Associate vacancy criteria.

It generates structured assessments covering:

- Education assessment.
- Experience assessment.
- Communication assessment.
- Availability assessment.
- Overall assessment.
- Strengths.
- Gaps and concerns.
- Verification flags.
- Screening queue.
- Recruiter review requirements and notes.

The results are mapped back into the existing candidate record.

## Stage 3 – Human Recruiter Review

The recruiter review form captures:

- Application reference.
- Recruiter's name.
- Recruitment decision.
- Reason for the decision.

The available recruitment decisions are:

- Shortlisted.
- Further Information required.
- Not Shortlisted.

The workflow retrieves the existing candidate record using the application reference and updates it with the recruiter's decision and review information.

Human review information is stored separately from the AI screening assessment.

## Stage 4 – Hiring Manager Reporting & Notification

After recruiter review, the workflow:

- Retrieves candidate and decision information.
- Prepares a hiring manager report.
- Calculates the decision summary.
- Formats the report email.
- Sends the report through Gmail.

## Screening Queues

The workflow organises applications into three screening queues:

| Screening Queue | Description |
|---|---|
| Meets stated criteria | Available application evidence indicates that the stated vacancy criteria are met. Recruiter review remains necessary. |
| Needs human review | Conflicting information, uncertain claims or other matters require recruiter attention. |
| Needs information | Required information is missing or insufficient for a complete assessment. |

These queues help recruiters prioritise their attention and understand the status of individual applications.

## Data Architecture

The project uses two n8n Data Tables.

## 1. TB_Candidate_Applications

The main candidate register stores:

- Candidate identity and contact details.
- Application reference.
- Submitted application information.
- Validation results.
- AI screening assessments.
- Strengths, gaps and verification flags.
- Screening queue and recruiter notes.
- Human recruiter review outcomes.

## 2. TB_Duplicate_Submissions

This table maintains records of duplicate submission attempts for tracking and audit purposes.

**Important:** Candidate screening and recruiter review updates use the application reference to update the existing candidate record rather than creating additional candidate records.

## Testing & Demonstration

The workflow was tested using fictional candidate records and different application scenarios.

| Test Scenario | Candidate / Input | Expected or Observed Behaviour |
|---|---|---|
| Normal application | Nora Okafor | Application registered and AI screening assessment generated. |
| Missing information | Chinaza Eze | Missing written communication response identified and application flagged as Needs Information. |
| Duplicate submission | Previously registered candidate | Duplicate path activated and repeat submission recorded separately. |
| Conflicting information | Daniel Chukwuemeka | Difference between application-form experience and CV evidence identified and routed for human review. |
| Unsupported claims | Michael Adebayo | Achievement claims requiring verification flagged for human review. |
| Recruiter review | Recruiter submissions | Human decision and reason captured and written to the existing candidate record. |

The project demonstration also covered the three recruiter decision outcomes and hiring manager reporting.

## Human-in-the-Loop, Fairness & Privacy

A central principle of this implementation is that AI screening does not replace human judgement.

The workflow is designed to:

- Use AI as preliminary decision support.
- Flag missing, conflicting and unsupported information rather than inventing facts.
- Keep human recruiter decisions separate from AI-generated assessments.
- Require recruiters to review evidence and document their decisions.
- Focus assessments on job-related information.
- Exclude age, gender, appearance, religion, ethnicity and other protected or irrelevant personal characteristics from screening considerations.

The demonstration uses fictional candidate records.

## Repository Contents

The repository is intended to contain the following project materials:

```text
talentbridge-recruitment-automation/
│
├── README.md
│
├── workflow/
│   └── talentbridge-recruitment-workflow.json
│
├── documentation/
│   ├── TalentBridge-Final-Capstone-Documentation.pdf
│   └── Data-Table-Setup-Instructions.pdf
│
├── presentation/
│   └── TalentBridge-Capstone-Showcase.pdf
│
├── demo/
│   └── TalentBridge-Workflow-Demonstration.mp4
│
├── test-cases/
│   ├── Fictional-Candidate-Demo-Inputs.pdf
│   └── Test-Scenarios.md
│
├── sample-data/
│   └── README.md
│
└── screenshots/
    ├── workflow-overview.png
    ├── candidate-screening.png
    ├── recruiter-review.png
    └── hiring-manager-report
```
_Only include files that have actually been added to the repository. Do not publish credentials, API keys or private candidate information._

## Installation & Setup

To reproduce the workflow in another n8n environment:

## Prerequisites

- An accessible n8n instance.
- A Google Gemini API credential.
- A Gmail credential with the required permissions.
- The required n8n Data Tables.
- The fictional candidate CVs and test inputs for demonstration.

## Setup Steps

1. Download or clone this repository.
2. Open your n8n instance.
3. Import the workflow JSON file.
4. Recreate the TB_Candidate_Applications and TB_Duplicate_Submissions Data Tables using the supplied setup instructions.
5. Configure the required Data Table nodes and field mappings.
6. Set up your own Gemini AI and Gmail credentials.
7. Verify the form triggers and other required node configurations.
8. Execute the workflow using the supplied fictional candidate test cases.

**Important:** The n8n workflow JSON export does not include Data Table structures or records, and credentials must be configured separately. Recreate these components before attempting to run the workflow.

## Known Limitations & Future Improvements

The current implementation demonstrates the core recruitment automation process using fictional candidate records and a limited number of test scenarios.

Potential improvements include:

- Stronger access controls and candidate-data protection.
- Defined data retention and deletion policies.
- Comprehensive audit logging.
- Error notifications and retry handling.
- Improved exception handling.
- Applicant acknowledgement notifications.
- More extensive testing with additional application scenarios.
- A documented process for initialising and maintaining Data Tables.

The quality of AI screening also depends on the completeness of candidate-provided information and the configured screening prompt.

## Project Demonstration

The complete project demonstration covers:

- Workflow architecture.
- Candidate application submission.
- Application validation.
- Duplicate detection.
- AI-assisted CV screening.
- Missing and conflicting information.
- Unsupported claims requiring verification.
- Human recruiter review.
- Hiring manager report generation.
- Gmail notification delivery.

See the demonstration video in the demo/ directory.

## Project Information

**Project:** TalentBridge Recruitment – CV Screening & Shortlisting Workflow
**Programme:** DSA AI Automation Cohort
**Group:** Group 152
**Implementation Platform:** n8n
**Project Type:** AI Automation / Recruitment Workflow Automation
**Project Status:** Completed Capstone Demonstration

## Acknowledgements

This project was developed as part of the DSA AI Automation Cohort.

Special appreciation to the programme instructors and everyone who contributed to the learning, collaboration, testing and implementation process.

## Final Note

TalentBridge demonstrates how AI and workflow automation can support recruitment operations by reducing repetitive administrative work, organising candidate information and making important evidence easier to review.

**The objective is not to automate human judgement, but to give recruiters a more structured and efficient process for making informed decisions.**

_Built with n8n, Gemini AI and Gmail by Group 152._
