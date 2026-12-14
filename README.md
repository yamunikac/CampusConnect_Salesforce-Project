# CampusConnect 360 – Student Admissions, Scholarships & Placements Management

A Salesforce-based application designed to streamline student admissions, scholarship management, and campus placement activities across multiple campuses through centralized data management, automated workflows, and role-based access control.

## 🚀 Project Overview

CampusConnect 360 provides a centralized platform to manage the complete student admission and placement lifecycle. It automates application processing, document verification, eligibility evaluation, merit-based seat allocation, scholarship approvals, and recruitment activities.

The solution is built using Salesforce platform capabilities, combining declarative automation, Apex programming, Lightning Web Components, and analytical dashboards.

## ✨ Key Features

- **Student Admissions:** Centralized student registration and admission application tracking.
- **Document Verification:** Automated document checklist generation and verification tracking.
- **Eligibility Evaluation:** Automated eligibility checks based on configurable academic criteria.
- **Merit-Based Allocation:** Merit score calculation, applicant ranking, and campus seat allocation.
- **Scholarship Management:** Multi-level scholarship approval workflows.
- **Placement Management:** Recruitment drive management, student eligibility filtering, shortlisting, and offer tracking.
- **Role-Based Security:** Profiles, permission sets, sharing rules, and field-level security.
- **Reports & Dashboards:** Analytical reports for monitoring admission and placement performance.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Platform | Salesforce |
| Programming | Apex, JavaScript |
| Frontend | Lightning Web Components (LWC), HTML, CSS |
| Database | Salesforce Custom Objects, SOQL |
| Automation | Record-Triggered Flows, Approval Processes |
| Security | Profiles, Permission Sets, Sharing Rules |
| Analytics | Salesforce Reports & Dashboards |

## 🏗️ Salesforce Architecture

The application uses a structured data model consisting of 12 custom objects:

1. Campus
2. Program
3. Student
4. Admission Application
5. Document Type
6. Application Document
7. Interview
8. Scholarship
9. Company
10. Placement Drive
11. Drive Program
12. Job Application

Related records are connected using Lookup, Master-Detail, and Junction relationships.

## ⚙️ Key Implementations

### 1. Declarative Automation
- Four record-triggered flows for application routing, document generation, eligibility processing, and placement offer updates.
- Scheduled flow for pending admission application notifications.
- Two-tier scholarship approval process.
- Validation rules to enforce business requirements.

### 2. Apex Development
- `EligibilityEngineInvocable` – Evaluates student admission eligibility.
- `MeritAllocationService` – Calculates merit scores, ranks applicants, and manages seat allocation.
- `InterviewSharingHandler` – Manages interviewer access to assigned applications.
- Apex triggers, SOQL, DML, and asynchronous processing.

### 3. Lightning Web Components

**Application Pipeline Board**
- Displays admission applications and their current stages.
- Supports eligibility checks, document verification, and application stage updates.
- Includes loading, empty, and error states.

**Placement Drive Eligibility Portal**
- Filters students based on placement eligibility criteria.
- Supports student selection and bulk shortlisting.
- Integrates with Apex controllers for record processing.

### 4. Security & Access Management
- Role hierarchy across three campuses.
- Custom profiles and permission sets.
- Organization-Wide Defaults (OWD).
- Field-Level Security (FLS).
- Criteria-based and owner-based sharing rules.

## 📊 Reports & Dashboards

The project includes reports for:
- Admissions Funnel by Campus & Program.
- Seat Intake vs Allocated Seats Utilization.
- International vs Domestic Applications.
- Scholarship Disbursement Summary.
- Placement Drive Conversion & CTC.

## 🧪 Testing

Testing covers:
- Positive and negative scenarios.
- Validation rules and flow execution.
- Apex test classes and bulk processing.
- User access and security configurations.
- Lightning Web Component functionality.

## 🎯 Project Outcomes

- Centralizes admission, scholarship, and placement operations.
- Reduces manual administrative activities through automation.
- Improves consistency in eligibility evaluation and seat allocation.
- Provides controlled access to sensitive student information.
- Simplifies recruitment drive management and placement tracking.

## 🔮 Future Enhancements

- AI-based applicant evaluation.
- Student self-service portal.
- Chatbot integration for admission queries.
- External payment and examination system integrations.
- Dedicated mobile application.

## 🎥 Project Demonstration

[Watch CampusConnect 360 – Project Demo](https://drive.google.com/drive/folders/1uyJ8uE7KM-XCp6EOYJ7XMxDOA99aAp9v?usp=sharing)

## 👩‍💻 Developer

**Chintapanti Yamunika**

- GitHub: [@yamunikac](https://github.com/yamunikac)
- Project Repository: [CampusConnect 360](https://github.com/yamunikac/CampusConnect_Salesforce-Project)

---

*Developed as a Salesforce project at Geethanjali Institute of Science and Technology.*
