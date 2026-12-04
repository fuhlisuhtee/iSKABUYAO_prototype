# Software Requirements Specification (SRS)

## iSKABUYAO Scholarship Management System

**Version:** 1.0 (Draft)  
**Date:** 2026-12-04  
**Client:** Bagong Cabuyao City Youth Development Council (CYDC)  
**Program:** Iskolar ng Bagong Cabuyao (IBC)

> This draft translates the system purpose and objectives in the project proposal into software requirements. Policy values not specified in the proposal are marked **TBD by CYDC** and must be confirmed before implementation.

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and quality requirements for iSKABUYAO, a web-based scholarship management system with OCR-assisted document processing. It is intended for CYDC program administrators and staff, student applicants and scholars, and authorized reviewers. It can guide system design, implementation, and acceptance evaluation.

### 1.2 System purpose

iSKABUYAO will centralize IBC application intake, applicant and scholar records, requirements submission and verification, application status monitoring, scholarship communications and schedules, community discussions, and allowance/disbursement tracking. OCR will assist with extracting selected information from uploaded requirements, while authorized staff review extracted values before they are saved as verified data.

### 1.3 Scope

The system includes the eight modules named in the proposal:

1. Scholarship Application and Management
2. Document Management and Verification
3. Analytics Dashboard
4. Disbursement Management
5. Notification and Announcement
6. Scholarship Calendar
7. Community Forum
8. User and Security Management

The system supports configuration for IBC scholarship categories, including the proposal's cited categories: Solo Parent, PWD Family, and Athletic scholarships. Existing or additional categories and their policies are configurable subject to CYDC authorization.

The proposal does not define online payment execution, automated eligibility decisions, a mobile application, or integrations with external government/school systems. These are outside the specified scope unless separately approved.

### 1.4 Definitions

- **Applicant:** A person applying for an IBC scholarship.
- **Scholar:** An applicant recognized by CYDC as an active or historical scholarship recipient.
- **Administrator:** An authorized user who configures the program and manages accounts, records, and workflows.
- **Staff/reviewer:** An authorized CYDC user who processes applications, reviews documents, or manages disbursements.
- **OCR:** Optical character recognition used to extract text or fields from document images.
- **TBD by CYDC:** A policy or operational value that must be supplied by the client.

### 1.5 User classes

| User class | Main responsibilities |
|---|---|
| Applicant/scholar | Maintain own profile, submit applications and documents, view own status and notices, use authorized forum functions |
| CYDC staff/reviewer | Review applications and extracted data, verify documents, update statuses, communicate with users, record assigned disbursement information |
| Administrator | Manage users, roles, scholarship categories, requirements, schedules, announcements, forum moderation, and system settings; access authorized reports and audit history |

Specific staff permissions shall be configurable and limited to job responsibilities.

## 2. Overall description

### 2.1 Product perspective

iSKABUYAO is a centralized web application for CYDC scholarship administration. The proposed implementation stack in the proposal is HTML, CSS, JavaScript, Blade, Tailwind CSS, PHP/Laravel, MySQL, and Python/PaddleOCR with OpenCV image processing. These are design constraints from the proposal, not user-visible functional requirements; final architecture remains subject to project design approval.

### 2.2 Operating environment

- Users access the system using a supported web browser and an internet-connected device.
- The system stores structured application, user, status, schedule, and disbursement records in a database.
- Uploaded documents are stored and processed by the system's document/OCR services.
- Supported browsers, minimum device specifications, hosting environment, and availability targets are **TBD by CYDC/project team**.

### 2.3 Constraints and assumptions

- Scholarship criteria, category-specific requirements, deadlines, review stages, status names, and allowance policies are determined by CYDC and must be configurable or confirmed.
- OCR results may be inaccurate. They are assistance for staff and shall not be treated as a final eligibility decision or verified fact without human review.
- The proposal calls for automated email notifications; sender service, delivery configuration, and failure handling must be established during deployment.
- The proposal calls for multi-factor authentication (MFA), role-based access control (RBAC), and activity logs. The MFA method and account recovery policy are **TBD by CYDC**.
- Applicable privacy, retention, consent, and records-management policies must be confirmed by CYDC before production use.

## 3. Functional requirements

“Shall” indicates a mandatory requirement for the specified system scope.

### 3.1 Accounts and security

- **FR-SEC-01:** The system shall allow users to authenticate with an individual account.
- **FR-SEC-02:** The system shall enforce role-based access for applicants/scholars, staff/reviewers, and administrators.
- **FR-SEC-03:** The system shall require MFA for roles and workflows designated by CYDC security policy. The policy and MFA method are **TBD by CYDC**.
- **FR-SEC-04:** The system shall prevent a user from viewing or changing records outside that user's authorized scope.
- **FR-SEC-05:** An administrator shall be able to create, deactivate, and assign roles to accounts, subject to authorization checks.
- **FR-SEC-06:** The system shall record security-relevant actions, including sign-in outcomes, role/account changes, application status changes, document verification decisions, and disbursement record changes.
- **FR-SEC-07:** The system shall associate each audit entry with the acting account, action, affected record, and timestamp. Audit retention duration is **TBD by CYDC**.
- **FR-SEC-08:** The system shall provide a secure account recovery process. Identity verification and recovery rules are **TBD by CYDC**.

### 3.2 Scholarship application and records management

- **FR-APP-01:** An applicant shall be able to create and maintain a personal profile with the information required by CYDC.
- **FR-APP-02:** The system shall allow an applicant to select an open scholarship category and submit an application for that category.
- **FR-APP-03:** The system shall present category-specific eligibility information, required fields, and supporting-document requirements configured by an administrator.
- **FR-APP-04:** The system shall validate required fields and required document submissions before accepting an application as submitted, while allowing CYDC-configured exceptions where applicable.
- **FR-APP-05:** The system shall assign a unique application reference and record the submission date and time.
- **FR-APP-06:** An applicant shall be able to save an incomplete application as a draft and return to edit it before submission.
- **FR-APP-07:** The system shall display the applicant's own application status and relevant staff-published remarks or requests for correction.
- **FR-APP-08:** Authorized staff shall be able to search and filter applications by category, status, barangay, school, and other fields permitted by their role.
- **FR-APP-09:** Authorized staff shall be able to view an applicant's application history and linked scholar record, where applicable.
- **FR-APP-10:** Authorized staff shall be able to change an application status using the configured workflow and record the actor, time, and reason or notes for the change.
- **FR-APP-11:** The system shall maintain the distinction between application records under review and records verified by authorized staff.
- **FR-APP-12:** CYDC shall define the status values, transitions, resubmission rules, duplicate-application policy, and final selection authority before configuration (**TBD by CYDC**).
- **FR-APP-13:** The system shall support category-specific requirements for the IBC offerings, including Solo Parent, PWD Family, and Athletic scholarships, without assuming that one category's requirements apply to another.

### 3.3 Document management and verification

- **FR-DOC-01:** Applicants shall be able to upload supporting documents against the corresponding application requirement.
- **FR-DOC-02:** The system shall associate each uploaded file with its applicant, application, requirement type, upload time, and current review state.
- **FR-DOC-03:** The system shall classify documents against configured requirement types, using applicant selection and/or automated assistance as supported by the implementation.
- **FR-DOC-04:** The system shall preprocess eligible document images before OCR, including supported image enhancement such as skew correction or binarization where appropriate.
- **FR-DOC-05:** The system shall attempt to extract configured fields from supported document types and retain the OCR output as unverified until staff review.
- **FR-DOC-06:** The system shall show the source document and extracted values together to an authorized reviewer.
- **FR-DOC-07:** An authorized reviewer shall be able to accept, correct, or reject each extracted value and record a verification outcome before extracted information is saved as verified data.
- **FR-DOC-08:** The system shall allow a reviewer to mark a document as accepted, rejected, or requiring resubmission and record a reason or note.
- **FR-DOC-09:** The system shall notify the applicant when staff request a replacement or correction, subject to configured notification preferences and delivery rules.
- **FR-DOC-10:** The system shall flag configured inconsistencies between extracted document values and application data for staff review. It shall not automatically determine ineligibility from an OCR mismatch.
- **FR-DOC-11:** The system shall restrict document viewing and downloading to authorized users and the applicant associated with the document, subject to CYDC policy.
- **FR-DOC-12:** Allowed file types, maximum size, retention period, and per-category document mappings are **TBD by CYDC**.

### 3.4 Analytics dashboard

- **FR-DASH-01:** The dashboard shall display summary counts of applicants and scholars using records accessible to the signed-in user.
- **FR-DASH-02:** Authorized users shall be able to view summaries by scholarship category and application/review status.
- **FR-DASH-03:** The dashboard shall support proposal-identified dimensions: barangay, school, and GWA range, subject to availability and access permission for the underlying data.
- **FR-DASH-04:** Dashboard results shall reflect the records and filters selected by the user and identify the applicable reporting period or current-state basis.
- **FR-DASH-05:** The system shall distinguish unverified/ongoing records from verified records in summaries where relevant.
- **FR-DASH-06:** The system shall not expose personally identifiable or sensitive applicant details in aggregate views unless the user has explicit record-level permission.
- **FR-DASH-07:** Export formats, custom metrics, and refresh-time targets are **TBD by CYDC**.

### 3.5 Disbursement management

- **FR-DIS-01:** Authorized staff shall be able to create disbursement records linked to a scholar and the applicable scholarship period or award.
- **FR-DIS-02:** A disbursement record shall capture the fields configured by CYDC, such as amount, period, date, status, and reference or notes.
- **FR-DIS-03:** Authorized staff shall be able to update a disbursement status and record the actor, timestamp, and reason or notes for material changes.
- **FR-DIS-04:** Authorized staff shall be able to search and monitor disbursements by scholar, category, period, and status, subject to permissions.
- **FR-DIS-05:** The system shall display each scholar only their own disbursement information that CYDC has made visible to them.
- **FR-DIS-06:** The system shall provide summaries of recorded disbursements for authorized administrators.
- **FR-DIS-07:** The system shall track and report records; executing bank transfers or payments is outside the proposal's defined scope.
- **FR-DIS-08:** Allowance amounts, schedules, statuses, approval rules, and reconciliation requirements are **TBD by CYDC**.

### 3.6 Notifications and announcements

- **FR-NOT-01:** Authorized staff shall be able to create, edit, publish, and expire scholarship-related announcements.
- **FR-NOT-02:** The system shall send email notifications for configured events, such as application submission, status updates, document correction requests, and upcoming deadlines.
- **FR-NOT-03:** Notification templates and event triggers shall be configurable by an authorized administrator or defined during implementation.
- **FR-NOT-04:** The system shall display relevant announcements and notification history to authenticated users.
- **FR-NOT-05:** The system shall record notification status where available (for example, queued, sent, or failed) and allow authorized staff to identify delivery failures.
- **FR-NOT-06:** Email delivery is best-effort subject to the configured email service; the system shall retain the underlying application status even if notification delivery fails.
- **FR-NOT-07:** Email provider, sender identity, retry policy, and user notification preferences are **TBD by CYDC**.

### 3.7 Scholarship calendar

- **FR-CAL-01:** Authorized staff shall be able to create, edit, publish, and remove scholarship events and deadlines.
- **FR-CAL-02:** Calendar entries shall support a title, description, start date/time, end date/time where applicable, and applicable scholarship category or audience.
- **FR-CAL-03:** Applicants and scholars shall be able to view published events relevant to them.
- **FR-CAL-04:** The system shall provide configurable reminders for relevant deadlines, using the notification module.
- **FR-CAL-05:** The system shall display dates and times in the configured local timezone; the production timezone is **TBD by CYDC**.

### 3.8 Community forum

- **FR-FOR-01:** Authenticated and authorized users shall be able to view forum discussions available to their role or audience.
- **FR-FOR-02:** Users with posting permission shall be able to create discussion posts and replies.
- **FR-FOR-03:** Authorized moderators shall be able to hide or remove content that violates CYDC forum rules and record a moderation action.
- **FR-FOR-04:** The system shall associate each post and reply with its author and timestamp.
- **FR-FOR-05:** Forum audience, moderation rules, reporting flow, and retention are **TBD by CYDC**.

## 4. External interface requirements

### 4.1 User interface

- The system shall provide browser-based interfaces appropriate to each user role.
- Forms shall identify required fields, validation errors, application progress, and document review states.
- The system shall provide accessible labels and readable status indicators; the formal accessibility target is **TBD by CYDC**.
- The system shall provide clear indication when OCR output is unverified and requires staff review.

### 4.2 Email interface

The system shall integrate with an email delivery service selected for deployment. Integration credentials and delivery configuration shall be managed outside applicant-visible pages.

### 4.3 OCR interface

The system shall submit supported document images to the configured OCR processing component, receive extracted text/fields and any available confidence indicators, and associate results with the source document. Exact fields, supported document formats, confidence thresholds, and OCR service limits are **TBD by CYDC/project team**.

## 5. Data requirements

### 5.1 Core data entities

At minimum, the system shall maintain records for users and roles, applicant profiles, scholarship categories, category requirements, applications, uploaded documents, OCR outputs, verification decisions, application status history, scholarship awards/scholar records, disbursements, announcements, calendar events, forum posts/replies, notifications, and audit events.

### 5.2 Data integrity

- Each application shall be linked to one applicant and one scholarship category.
- Each document shall be linked to an application requirement and shall retain its review state.
- Verified fields shall retain the verified value and reviewer decision; OCR output shall remain distinguishable from the verified value.
- Status, verification, and disbursement changes shall preserve history sufficient for audit.
- The system shall validate required relationships and fields before saving records.

### 5.3 Privacy and retention

CYDC shall define collection notices, consent where required, access and disclosure rules, retention periods, archival, and deletion procedures before production deployment. The system shall provide access controls and auditable handling for sensitive documents and personal information.

## 6. Non-functional requirements

The proposal identifies quality evaluation in functional suitability, usability, reliability, and security under ISO/IEC 25010. The requirements below define expected behavior; numeric service levels require CYDC approval.

### 6.1 Functional suitability

- Each implemented function shall conform to the approved workflow and role permissions.
- The system shall prevent saving an application as submitted when configured mandatory information is missing, except where an authorized exception is defined.
- OCR-derived data shall not be recorded as verified without an authorized human decision.

### 6.2 Usability and accessibility

- The interface shall use consistent navigation and terminology across modules.
- The system shall explain validation errors and document rejection/correction reasons in actionable language.
- Applicants shall be able to identify their current application status, outstanding requirements, and relevant deadlines.
- Accessibility conformance level, supported languages, and usability targets are **TBD by CYDC**.

### 6.3 Reliability and availability

- The system shall preserve successfully saved records when a user navigates away or a later operation fails.
- The system shall communicate recoverable errors without exposing stack traces, secrets, or internal configuration.
- Backup frequency, recovery point objective, recovery time objective, uptime target, and maintenance windows are **TBD by CYDC/project team**.

### 6.4 Performance and capacity

- The system shall support concurrent applicants and staff during application periods.
- Response-time targets, expected concurrent users, annual record volume, upload limits, and OCR processing-time targets are **TBD by CYDC/project team** and shall be set before acceptance testing.

### 6.5 Security

- The system shall enforce authenticated access, RBAC, and the configured MFA policy.
- Sensitive records and documents shall be available only to authorized users.
- The system shall protect data in transit and at rest using deployment-approved security controls.
- The system shall validate uploaded file type and size and handle files using security controls approved for deployment.
- Security review shall include access-control checks, audit logging, account recovery, session handling, and protection against common web application risks.

### 6.6 Maintainability and compatibility

- Scholarship categories, requirements, dates, and notification templates should be configurable without changing application code where feasible.
- Supported browser versions, deployment/hosting design, and maintenance ownership are **TBD by project team/CYDC**.

## 7. Use cases

### UC-01: Submit scholarship application

**Primary actor:** Applicant  
**Preconditions:** Applicant has an active account; the selected category is open.  
**Main flow:** Applicant signs in, selects a category, completes required information, uploads required documents, reviews the application, and submits it. The system validates configured requirements, assigns a reference, records the submission, and provides a confirmation.  
**Alternatives:** If required information is missing, the system identifies the missing items and does not mark the application submitted. If the category is closed, the system prevents submission and displays the applicable information.

### UC-02: Review documents and OCR output

**Primary actor:** Staff/reviewer  
**Preconditions:** An application and uploaded document exist; reviewer has permission.  
**Main flow:** Reviewer opens the application, views the source document and OCR output, checks extracted fields, corrects or accepts values, records verification decisions, and accepts the document or requests correction. The system saves the reviewer and decision history and notifies the applicant when configured.  
**Alternative:** If OCR fails or output is unreadable, reviewer can manually inspect the document and record an outcome; OCR failure does not itself reject the application.

### UC-03: Monitor program dashboard

**Primary actor:** Authorized CYDC user  
**Preconditions:** User is authenticated and has dashboard permission.  
**Main flow:** User opens the dashboard, selects permitted filters, and views current counts and category/status/demographic summaries. The system distinguishes verified from ongoing records where relevant.

### UC-04: Record a disbursement

**Primary actor:** Authorized staff  
**Preconditions:** A scholar/award record exists; staff has disbursement permission.  
**Main flow:** Staff selects a scholar and relevant period, enters configured disbursement details, saves the record, and the system logs the change. Authorized users can later monitor the recorded status.

### UC-05: Publish a deadline and reminder

**Primary actor:** Authorized staff  
**Preconditions:** Staff has calendar and notification permission.  
**Main flow:** Staff creates and publishes an event with its audience/category and deadline. The system displays it to the relevant users and sends configured reminders.

## 8. Acceptance criteria

The system is ready for client acceptance when the agreed test cases demonstrate that:

1. Users can perform actions allowed for their role, and unauthorized access is denied.
2. An applicant can submit an application for an open category with its configured requirements and can view its status.
3. Staff can review and update application and document states, and the system retains the corresponding history.
4. OCR extracts the agreed fields from the agreed sample documents, presents results for human review, and does not silently mark them verified.
5. Dashboard summaries can be filtered by the agreed categories and dimensions and distinguish ongoing from verified records.
6. Authorized staff can create and monitor disbursement records without representing that a bank transfer was executed.
7. Authorized staff can publish announcements and calendar events and configured email notifications are generated with delivery outcomes recorded where available.
8. Authorized users can use moderation controls for forum content.
9. MFA, permissions, and audit logging pass the security checks agreed for acceptance.
10. Quality evaluation covers the proposal's stated ISO/IEC 25010 characteristics and OCR evaluation covers field-level extraction accuracy, classification accuracy, and inconsistency detection on an agreed sample.

Numeric thresholds and sample composition for OCR accuracy, performance, availability, and ISO/IEC 25010 ratings are **TBD by CYDC/research team** and shall be documented before formal evaluation.

## 9. Open decisions for CYDC

1. Final scholarship categories, eligibility rules, required fields/documents, and application windows.
2. Application status list, transition rules, review roles, exception handling, and final approval authority.
3. Data fields for applicant, household/income information, school, barangay, GWA, and scholar monitoring.
4. OCR document types and extracted fields; acceptable accuracy thresholds; handling of low-confidence or conflicting values.
5. Allowed file formats/sizes, retention, archival, and deletion rules for uploaded documents and account records.
6. Disbursement fields, allowance schedule, status definitions, and visibility to scholars.
7. Email service, notification triggers/templates, retry policy, and user preferences.
8. MFA approach and whether MFA is mandatory for every role or only privileged users.
9. Forum audience, acceptable-use rules, moderation and reporting procedures.
10. Expected load, performance, uptime, backup/recovery targets, accessibility target, and supported browsers/languages.
11. Dashboard export needs and any additional statistics beyond the dimensions stated in the proposal.
12. Applicable privacy notices, consent, access disclosure, and record-retention policies.

## 10. Source basis

This SRS is based on the attached project proposal's proposed system title and purpose, rationale, objectives, module list, OCR and human-review description, dashboard dimensions, security measures, and evaluation objectives. Requirements that turn those statements into detailed behavior are draft elaborations for review with CYDC; TBD items are not asserted as existing policy.
