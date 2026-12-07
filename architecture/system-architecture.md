# System Architecture

## Health Insurance Management System

### Architecture Components

1. Users
   - Administrator
   - Hospital Staff
   - Reviewer

2. Presentation Layer
   - Salesforce Lightning Experience
   - Health Insurance Management App

3. Data Layer
   - Patient
   - Insurance Policy
   - Hospital
   - Pre-Authorization

4. Business Logic Layer
   - Validation Rules
   - Record-Triggered Flows
   - Email Notifications

5. Reporting Layer
   - Pre-Authorization Summary Report
   - Pre-Authorization Status Report
   - Health Insurance Management Dashboard

### Workflow

Users → Salesforce Application → Custom Objects
→ Validation and Automation → Email Notifications
→ Reports and Dashboard
