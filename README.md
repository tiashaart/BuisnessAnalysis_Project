# BA_Project

# University Internship Management System (UIMS)
### Business Analysis Case Study | Portfolio Project

## 1. Project Overview

The **University Internship Management System (UIMS)** is a self-initiated Business Analysis portfolio project that explores how a centralized digital system could improve the management of university internship activities.

The proposed system aims to connect students, companies, university coordinators, and supervisors through a structured internship management process.

This project demonstrates the application of Business Analysis techniques, including stakeholder analysis, business process modelling, requirements engineering, user story development, UML modelling, wireframing, and test planning.

**Project Role:** Business Analyst — Requirements Analysis & Process Design

**Project Domain:** Higher Education / Internship Management

**Project Type:** Self-Initiated Portfolio Case Study

## 2. Business Problem

Internship management may involve several stakeholders and multiple stages, from finding internship opportunities to final evaluation.

Potential challenges in a manual or fragmented process include:

- Internship opportunities being shared through different channels.
- Manual internship application processes.
- Delays in application reviews and approvals.
- Difficulties coordinating supervisor assignments.
- Limited visibility into student internship progress.
- Reports and evaluation records being maintained separately.

These challenges are assumptions used to frame the portfolio case study. They have not been established as findings from a specific university and would require validation through stakeholder interviews and research.

## 3. Proposed Solution

UIMS proposes a centralized platform to manage the internship lifecycle.

The proposed system supports:

- Student registration and login.
- Internship opportunity search.
- Online internship applications.
- Application status tracking.
- Company application reviews.
- University internship approvals.
- Supervisor assignment.
- Internship task and progress tracking.
- Report submission and review.
- Student evaluation.
- Internship completion tracking.
- Administrative management and reporting.

## 4. Project Objectives

| ID | Business Objective |
|---|---|
| BO-01 | Centralize internship opportunities. |
| BO-02 | Simplify the application process. |
| BO-03 | Improve application status tracking. |
| BO-04 | Support university approval workflows. |
| BO-05 | Support supervisor assignment. |
| BO-06 | Improve internship progress monitoring. |
| BO-07 | Centralize internship reports. |
| BO-08 | Support structured student evaluation. |
| BO-09 | Improve internship management reporting. |

## 5. Stakeholder Analysis

The proposed system involves six primary stakeholder groups.

| Stakeholder | Main Responsibilities |
|---|---|
| Student | Search and apply for internships, track applications, submit reports. |
| Company | Publish opportunities and review applications. |
| Company Supervisor | Monitor workplace activities and provide feedback. |
| University Coordinator | Manage placements, approvals and supervisor assignments. |
| University Supervisor | Monitor academic progress and evaluate students. |
| System Administrator | Manage users, roles and system configuration. |

## 6. Internship Management Workflow

### Proposed TO-BE Process

```text
Student Login
     |
     v
Search Internship
     |
     v
View Internship Details
     |
     v
Submit Application
     |
     v
Company Reviews Application
     |
     v
Selection Decision
     |
     v
University Approval
     |
     v
Supervisor Assignment
     |
     v
Internship Begins
     |
     v
Tasks and Progress Updates
     |
     v
Report Submission
     |
     v
Supervisor Review
     |
     v
Student Evaluation
     |
     v
Internship Completion
```

## 7. Business Analysis Deliverables

This project includes the following planned and documented Business Analysis artifacts:

| Area | Deliverables |
|---|---|
| Project Overview | Project overview, business problem and objectives |
| BRD | Business Requirements Document |
| Stakeholder Analysis | Stakeholder register and Power–Interest Matrix |
| Process Analysis | AS-IS and TO-BE process models |
| Requirements Engineering | Business, functional and non-functional requirements |
| Business Rules | Business rules and constraints |
| Prioritization | MoSCoW prioritization |
| User Stories | User stories and acceptance criteria |
| Use Cases | Use Case Diagram and specifications |
| UML Modelling | Activity, Sequence and Class Diagrams |
| Wireframing | UIMS interface wireframes |
| Traceability | Requirements Traceability Matrix (RTM) |
| Testing | Test scenarios and UAT planning |
| Risk Analysis | Risk register, assumptions and constraints |
| KPI and Reporting | KPI definitions and dashboard requirements |

## 8. Requirements Engineering

Requirements are organized into three main categories.

### Business Requirements
Describe the business objectives and expected improvements.

### Functional Requirements
Describe what the proposed system should do, including:

- User authentication.
- Internship search.
- Application submission.
- Application tracking.
- Opportunity management.
- Approval management.
- Supervisor assignment.
- Progress reporting.
- Report submission.
- Evaluation management.

### Non-Functional Requirements
Describe expected system quality attributes, including:

- Security.
- Usability.
- Performance.
- Reliability.
- Availability.
- Data privacy.
- Maintainability.

Any proposed numerical targets are design objectives, not measured system performance.

## 9. User Story Example

**User Story: Student Application Submission**

As a student, I want to submit an internship application online so that I can apply for available internship opportunities without relying on manual paperwork.

**Acceptance Criteria**

- Given that the student is logged in,
- When the student completes the required application information and submits it,
- Then the system should save the application and display its current status.

## 10. UML and Process Modelling

The project uses UML and business process modelling to communicate system behaviour and structure.

| Diagram | Purpose |
|---|---|
| Activity Diagram | Represents workflows and decision points. |
| Sequence Diagram | Illustrates interactions between actors and system components. |
| Class Diagram | Represents the proposed system's entities and relationships. |
| Use Case Diagram | Shows actors and their interactions with the system. |
| AS-IS Process | Illustrates the assumed existing process. |
| TO-BE Process | Illustrates the proposed improved process. |

## 11. Wireframe Design

The proposed interface includes the following screens:

1. Login
2. Student Dashboard
3. Internship Search
4. Internship Details
5. Application Form
6. Application Tracking
7. Progress Tracking
8. Supervisor Dashboard
9. Report Submission
10. Evaluation

These wireframes translate the documented requirements into proposed user interface concepts.

## 12. Requirements Traceability and Testing

A Requirements Traceability Matrix (RTM) is used to connect business requirements with functional requirements, user stories, use cases, wireframes and test scenarios.

Test planning covers:

- Positive test scenarios.
- Negative test scenarios.
- Input validation.
- Authentication and authorization.
- Data persistence.
- Usability.
- User Acceptance Testing (UAT).

**Note:** Test scenarios represent planned validation activities. They should not be interpreted as executed tests unless results are recorded.

## 13. Key Performance Indicators

The proposed system may use the following KPIs:

| KPI | Purpose |
|---|---|
| Internship Placement Rate | Measures the proportion of eligible students placed in internships. |
| Internship Completion Rate | Measures successful internship completion. |
| Application Processing Time | Measures the time taken to process applications. |
| Pending Applications | Tracks applications awaiting decisions. |
| Pending Reports | Tracks reports awaiting review. |

## 14. Project Folder Structure

```text
UIMS_Business_Analyst_Case_Study/
│
├── 00_Project_Overview/
├── 01_BRD/
├── 02_Stakeholder_Analysis/
├── 03_Process_Analysis/
├── 04_Requirements/
├── 05_User_Stories/
├── 06_Use_Cases/
├── 07_UML_Diagrams/
├── 08_Wireframes/
├── 09_Requirements_Traceability/
├── 10_Testing/
├── 11_Risk_and_Assumptions/
├── 12_KPI_and_Reporting/
├── 13_Final_Case_Study/
│
└── README.md
```

## 15. Tools and Techniques

The project uses or plans to use the following tools and techniques:

**Tools**
- Microsoft Word — BRD and documentation.
- Microsoft Excel — requirements, stakeholder analysis and RTM.
- Figma — wireframes and interface design.
- Draw.io — process modelling and UML diagrams.
- GitHub — project documentation and version control.

**Business Analysis Techniques**
- Stakeholder Analysis.
- AS-IS and TO-BE Analysis.
- Requirements Elicitation and Documentation.
- MoSCoW Prioritization.
- User Stories and Acceptance Criteria.
- UML Modelling.
- Requirements Traceability.
- Test Scenario Planning.
- KPI Definition.

## 16. Key Learning Outcomes

Through this project, I aim to demonstrate and strengthen my ability to:

- Understand and analyse business problems.
- Identify stakeholders and their requirements.
- Model existing and proposed business processes.
- Translate business needs into structured requirements.
- Develop user stories and acceptance criteria.
- Communicate system behaviour using UML.
- Connect requirements with wireframes and test scenarios.
- Maintain requirements traceability throughout a project.

## 17. Limitations and Future Improvements

This is a proposed Business Analysis case study, not a verified implementation of a university system.

Potential future improvements include:

- Conducting stakeholder interviews.
- Validating assumptions with university representatives.
- Refining requirements based on stakeholder feedback.
- Developing a functional software prototype.
- Conducting usability testing.
- Validating proposed KPIs using real operational data.

## 18. Disclaimer

This project is independently developed for learning and portfolio demonstration purposes.

The business challenges, workflows and requirements represent a proposed scenario. They do not claim to describe the verified operations of a specific university.

---

## Author

Fathima Shahida
**Business Analyst Portfolio Project**

Interested in Business Analysis, Requirements Engineering, Process Modelling and Information Systems.

**Feedback and suggestions are welcome!**
