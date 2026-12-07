# Health Insurance Management System

A Salesforce-based application designed to manage patient information, insurance policies, hospital details and health insurance pre-authorization requests.

## Project Overview

The Health Insurance Management System provides a centralized platform for managing health insurance pre-authorization workflows using Salesforce declarative features.

## Key Features

- Patient information management
- Insurance policy management
- Hospital information management
- Pre-authorization request tracking
- Validation rules for policy dates and approved amounts
- Automatic request status assignment
- Automated submission and approval email notifications
- Salesforce reports and interactive dashboard

## Technology Stack

- Salesforce Developer Edition
- Salesforce Lightning Experience
- Custom Objects and Fields
- Lookup Relationships
- Validation Rules
- Record-Triggered Flows
- Salesforce Email Actions
- Reports and Dashboards

## Custom Objects

1. Patient
2. Insurance Policy
3. Hospital
4. Pre-Authorization

## Automation

- **Set Default Request Status:** Automatically assigns Submitted to new requests when the status is blank.
- **Send Submission Email:** Sends an email when a request is submitted.
- **Send Approval Email:** Sends an email when a request is approved.

## Reports and Dashboard

- Pre-Authorization Summary Report
- Pre-Authorization Status Report
- Health Insurance Management Dashboard

## Project Documentation

Detailed project documentation is available in the `documentation` folder.

## Project Architecture

The application follows a Salesforce-based architecture consisting of a Lightning user interface, custom objects, validation rules, record-triggered flows, email notifications and reporting components.

## Testing

The project was tested for:
- Default request status assignment
- Policy date validation
- Approved amount validation
- Submission email notification
- Approval email notification
- Rejected request status update

## Future Enhancements

- Automated reviewer assignment
- Rejection email notifications
- Document management
- External insurance provider integration
- Advanced analytics and reporting

## Disclaimer

This project is developed for educational and demonstration purposes. All sample patient information is fictional.

---

**Developed as a Salesforce project.**
