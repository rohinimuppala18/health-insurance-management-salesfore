
# Health Insurance Management System

### A Salesforce-Based Application

**Simplifying Hospital Pre-Authorization Management**


## Project Overview

The **Health Insurance Management System** is a Salesforce-based application designed to simplify and manage hospital pre-authorization requests.

The system provides a centralized platform to manage patient details, insurance policies, hospital information, and pre-authorization requests.

It uses Salesforce automation, Apex programming, Lightning Web Components (LWC), and reporting tools to improve request tracking, approval management, and operational efficiency.

## Objectives

- Centralize patient, hospital, and insurance policy information.
- Simplify hospital pre-authorization request submission.
- Automate request status updates and notifications.
- Support reviewers through controlled record access.
- Validate important business rules.
- Monitor requests through Salesforce reports and dashboards.

## Key Features

### 1. Patient Management
- Maintain patient information.
- Store contact details and demographic information.
- Associate patients with insurance policies.

### 2. Insurance Policy Management
- Maintain insurance policy details.
- Store policy start and end dates.
- Calculate policy duration automatically.
- Maintain the sum insured amount.

### 3. Hospital Management
- Maintain hospital details.
- Store hospital contact information.
- Associate hospitals with pre-authorization requests.

### 4. Pre-Authorization Management
- Create and submit pre-authorization requests.
- Associate requests with patients, policies, and hospitals.
- Record diagnosis and requested amounts.
- Track request status.

### 5. Approval Management
- Configure an approval process for submitted requests.
- Assign requests for review.
- Maintain reviewer comments and approval history.

### 6. Salesforce Automation
- Automatically set the default request status.
- Send submission confirmation emails.
- Send approval notification emails.
- Provide a guided request submission process.

### 7. Security Management
- Configure reviewer permission sets.
- Apply field-level security.
- Restrict default record visibility.
- Track changes to important fields.

### 8. Apex Programming
- Implement reusable Apex handler logic.
- Use Apex triggers for record validation.
- Validate admission dates against insurance policy periods.

### 9. Reports and Dashboards
- Generate pre-authorization summary reports.
- Analyze request statuses.
- Visualize requested amounts.
- Monitor overall request statistics.

---

## Technology Stack

| Category | Technologies |
|---|---|
| CRM Platform | Salesforce |
| Programming | Apex, JavaScript |
| Frontend | Lightning Web Components, HTML |
| Automation | Salesforce Flow, Approval Processes |
| Database | Salesforce Custom Objects |
| Security | Permission Sets, Field-Level Security |
| Development IDE | Visual Studio Code |
| CLI | Salesforce CLI |
| Version Control | Git and GitHub |
| Analytics | Salesforce Reports and Dashboards |

---

## Salesforce Data Model

The application uses four primary custom objects.

| Object | Purpose |
|---|---|
| Patient | Stores patient information |
| Insurance Policy | Stores insurance policy details |
| Hospital | Stores hospital information |
| Pre-Authorization | Stores and tracks pre-authorization requests |

### Object Relationships

- Insurance Policy is associated with Patient.
- Pre-Authorization is associated with Patient.
- Pre-Authorization is associated with Insurance Policy.
- Pre-Authorization is associated with Hospital.
- Pre-Authorization includes an Assigned Reviewer lookup to Salesforce User.

---

## Request Status Lifecycle

The application supports the following request statuses:

1. Draft
2. Submitted
3. Under Review
4. Approved
5. Rejected
6. Additional Information Required

A submitted request can enter the configured approval process for reviewer evaluation.

---

## Automation and Business Logic

### Salesforce Flows

- **Set Default Request Status:** Automatically assigns Submitted when a new request has no status.
- **Send Submission Email:** Sends an email confirmation after submission.
- **Send Approval Email:** Sends an email notification when a request is approved.
- **Submit Pre-Authorization Request:** Provides a guided screen flow to collect request details and create records.

### Approval Process

A Salesforce approval process is configured for submitted pre-authorization requests. It supports reviewer evaluation and approval tracking.

### Validation Rules

- Prevents Approved Amount from exceeding Requested Amount.
- Ensures the policy end date is later than the start date.
- Requires a positive Approved Amount when the request status is Approved.

### Apex Logic

The Apex trigger and handler validate that the admission date falls within the associated insurance policy period.

---

## Lightning Web Components

The project includes a custom Lightning Web Component:

**Pre-Authorization Dashboard**

The component:
- Retrieves recent pre-authorization records using an Apex controller.
- Displays request numbers and statuses.
- Displays requested amounts.
- Includes loading, empty, and error states.

---

## Reports and Analytics

The project includes the following reports:

1. **Pre-Authorization Summary Report**
2. **Pre-Authorization Status Report**

The Salesforce dashboard includes:

- Pre-Authorization Requests by Status – Donut Chart.
- Requested Amount by Status – Bar Chart.
- Total Pre-Authorization Requests – Metric.

---

## Application Screenshots

Screenshots of the implemented Salesforce application and its features will be added below.

### Application Home
![Application Home](screenshots/application-home.png)

### Data Model – Schema Builder
![Data Model](screenshots/data-model.png)

### Pre-Authorization Record
![Pre-Authorization](screenshots/pre-authorization.png)

### Automation – Screen Flow
![Screen Flow](screenshots/screen-flow.png)

### Apex Validation
![Apex Validation](screenshots/apex-validation.png)

### Lightning Web Component
![LWC Dashboard](screenshots/lwc-dashboard.png)

### Reports and Analytics
![Salesforce Dashboard](screenshots/dashboard.png)

---

## Project Repository Structure

```text
health-insurance-management-salesfore/
│
├── assets/
│   └── project-logo.png
│
├── architecture/
│   └── system-architecture.md
│
├── documentation/
│   └── project-report.pdf
│
├── screenshots/
│   ├── application-home.png
│   ├── data-model.png
│   ├── pre-authorization.png
│   ├── screen-flow.png
│   ├── apex-validation.png
│   ├── lwc-dashboard.png
│   └── dashboard.png
│
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           ├── triggers/
│           └── lwc/
│
└── README.md
```

*Note: Keep the screenshot and documentation filenames consistent with the files actually uploaded to the repository.*

---

## Future Enhancements

- Integration with external insurance provider systems.
- Automated reviewer assignment.
- Advanced notification and escalation mechanisms.
- Document upload and verification.
- Advanced analytics and dynamic dashboards.
- Comprehensive Apex test coverage and bulk processing.
- Enhanced security and access management.

---

## Learning Outcomes

Through this project, we gained practical experience in:

- Salesforce custom object creation and relationships.
- Salesforce Lightning application configuration.
- Record-triggered and screen flows.
- Approval processes and email automation.
- Apex classes and triggers.
- Lightning Web Components.
- Permission sets and field-level security.
- Salesforce reports and dashboards.
- Git and GitHub version control.

---

## Conclusion

The Health Insurance Management System demonstrates how Salesforce CRM capabilities can be used to organize hospital pre-authorization workflows.

By combining custom objects, automation, approval processes, Apex programming, Lightning Web Components, and analytics, the application provides a structured approach to managing and monitoring pre-authorization requests.

---

## Author

**Rohini Muppala**

Information Technology

Vignana Bharathi Institute of Technology

