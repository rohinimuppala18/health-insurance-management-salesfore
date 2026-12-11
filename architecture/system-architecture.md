# System Architecture – Health Insurance Management System

## 1. Architecture Overview

The Health Insurance Management System is developed on the Salesforce platform. It uses Salesforce custom objects for data storage, automation tools for workflow management, Apex for business logic, and Lightning Web Components for the user interface.

## 2. Architecture Components

### User Interface Layer
- Salesforce Lightning Experience
- Health Insurance Management App
- Lightning Web Components
- Screen Flow for pre-authorization submission

### Business Logic Layer
- Record-Triggered Flows
- Approval Process
- Apex Trigger
- Apex Handler Class
- Validation Rules

### Data Layer
- Patient
- Insurance Policy
- Hospital
- Pre-Authorization

### Security Layer
- Permission Sets
- Field-Level Security
- Organization-Wide Defaults
- Field History Tracking

### Reporting Layer
- Pre-Authorization Summary Report
- Pre-Authorization Status Report
- Health Insurance Management Dashboard

## 3. Request Processing Workflow

1. User selects patient, insurance policy, and hospital.
2. User enters diagnosis, requested amount, and admission date.
3. Screen Flow creates a Pre-Authorization record.
4. Record-Triggered Flow assigns the default Submitted status when required.
5. Submission email notification is sent.
6. Submitted requests can enter the approval process.
7. Apex validates the admission date against the insurance policy period.
8. Reviewer evaluates the request and updates its status.
9. Approval email notification is sent when the request is approved.
10. Reports and dashboards display request information.

## 4. Data Relationships

- One Patient can be associated with multiple Insurance Policies.
- Pre-Authorization references a Patient.
- Pre-Authorization references an Insurance Policy.
- Pre-Authorization references a Hospital.
- Pre-Authorization can be assigned to a Salesforce User as reviewer.

## 5. Technologies Used

- Salesforce CRM
- Apex
- Salesforce Flows
- Approval Processes
- Lightning Web Components
- JavaScript
- HTML
- Salesforce Reports and Dashboards
- Visual Studio Code
- Salesforce CLI
- Git and GitHub

## 6. Conclusion

The architecture combines Salesforce data management, automation, business logic, security, and reporting capabilities to support a structured hospital pre-authorization workflow.

→ Reports and Dashboard
