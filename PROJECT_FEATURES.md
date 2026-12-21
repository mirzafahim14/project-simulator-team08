# CampusFind Feature Guide

Team 08 documents 20 features across 33 Trello cards. Each section links to the corresponding feature file. A dash indicates that the original index did not specify a priority.

## F01 - Student Registration

- **Assigned member:** Mirza Fahim Abdullah
- **Trello cards:** T-1
- **Priority:** High
- **Documentation:** [F01-registration.txt](features/F01-registration.txt)

### Description

Students register with a student ID, university email address and password.

### Acceptance Criteria

- Require all mandatory fields and a valid email format.
- Reject duplicate registrations and mismatched passwords.
- Create the account when all checks pass.

## F02 - Role-Based Login

- **Assigned member:** Mirza Fahim Abdullah
- **Trello cards:** T-2, T-12, T-20, T-27 · [Student login](https://trello.com/c/x2Xq2te3) · [Faculty login](https://trello.com/c/c320Q1ua) · [Security login](https://trello.com/c/24PUnihV) · [Admin login](https://trello.com/c/vC1NjPLC)
- **Priority:** High
- **Documentation:** [F02-login.txt](features/F02-login.txt)

### Description

Students, faculty members, security officers and administrators sign in to their respective dashboards.

### Acceptance Criteria

- Validate credentials and reject invalid sign-ins.
- Open the dashboard for the authenticated role and block access to unauthorized functions.

## F03 - Account Management

- **Assigned member:** Mirza Fahim Abdullah
- **Trello cards:** T-28 · [View card](https://trello.com/c/aguPwbz3)
- **Priority:** High
- **Documentation:** [F03-accounts.txt](features/F03-accounts.txt)

### Description

Administrators manage registered accounts and control access to CampusFind.

### Acceptance Criteria

- Allow administrators to view, create, update and delete accounts.
- Support account activation and deactivation.
- Prevent unauthorized users from managing accounts.

## F04 - Report Moderation

- **Assigned member:** Mirza Fahim Abdullah
- **Trello cards:** T-29 · [View card](https://trello.com/c/svHQZ81M)
- **Priority:** Medium
- **Documentation:** [F04-moderation.txt](features/F04-moderation.txt)

### Description

Administrators review lost and found reports and remove inappropriate submissions.

### Acceptance Criteria

- Show reported items and their details for review.
- Require confirmation before removal and retain the report if cancelled.
- Prevent unauthorized removal.

## F05 - Security Settings

- **Assigned member:** Mirza Fahim Abdullah
- **Trello cards:** T-31 · [View card](https://trello.com/c/SuRG4vFk)
- **Priority:** —
- **Documentation:** [F05-permissions.txt](features/F05-permissions.txt)

### Description

Authorized administrators manage permissions and monitor sign-in activity.

### Acceptance Criteria

- Allow administrators to review login activity and update role permissions.
- Apply permission changes and restrict access to sensitive user information.

## F06 - Lost Item Reporting

- **Assigned member:** Saif
- **Trello cards:** T-3, T-13
- **Priority:** —
- **Documentation:** [F06-lost.txt](features/F06-lost.txt)

### Description

Students and faculty members report missing items.

### Acceptance Criteria

- Allow both roles to submit a lost item report.
- Record the date and location with the report.

## F07 - Found Item Reporting

- **Assigned member:** Saif
- **Trello cards:** T-4, T-14
- **Priority:** —
- **Documentation:** [F07-found.txt](features/F07-found.txt)

### Description

Students and faculty members report items they find.

### Acceptance Criteria

- Record the date, location and description of the found item.
- Attach the submitted photo to the correct report.

## F08 - Item Search

- **Assigned member:** Saif
- **Trello cards:** T-5, T-15
- **Priority:** —
- **Documentation:** [F08-search.txt](features/F08-search.txt)

### Description

Students and faculty members search lost and found reports.

### Acceptance Criteria

- Return reports that match the search keywords.
- Allow users to filter results by category, date and location.

## F09 - Report Monitoring

- **Assigned member:** Saif
- **Trello cards:** T-16, T-17
- **Priority:** —
- **Documentation:** [F09-monitoring.txt](features/F09-monitoring.txt)

### Description

Administrators track the status of submitted lost and found reports.

### Acceptance Criteria

- Display submitted reports and open individual report details.
- Show the current status of each report.

## F10 - Complaint Handling

- **Assigned member:** Saif
- **Trello cards:** T-19, T-30
- **Priority:** —
- **Documentation:** [F10-complaint.txt](features/F10-complaint.txt)

### Description

Students and faculty members submit complaints about lost and found reports. Administrators review and manage them.

### Acceptance Criteria

- Associate each complaint with the relevant report.
- Make submitted complaints available to administrators for review.

## F11 - Smart Matching and Alerts

- **Assigned member:** Zayed
- **Trello cards:** T-6, T-7
- **Priority:** —
- **Documentation:** [F11-matching.txt](features/F11-matching.txt)

### Description

CampusFind compares found item reports with items reported lost.

### Acceptance Criteria

- Identify a matching found item report.
- Alert the student who submitted the corresponding lost item report.

## F12 - Personal QR Generation

- **Assigned member:** Zayed
- **Trello cards:** T-8
- **Priority:** —
- **Documentation:** [F12-personal-qr.txt](features/F12-personal-qr.txt)

### Description

Students generate a personal QR code for their belongings.

### Acceptance Criteria

- Generate a QR code for the requesting student.
- Allow the student to download the generated code.

## F13 - Visitor Scan and Notification

- **Assigned member:** Zayed
- **Trello cards:** T-32, T-33
- **Priority:** —
- **Documentation:** [F13-visitor.txt](features/F13-visitor.txt)

### Description

Visitors scan a tag to contact the owner without seeing private details.

### Acceptance Criteria

- Open the contact option when a visitor scans the tag.
- Deliver the message to the owner without exposing private details.

## F14 - Claim Submission

- **Assigned member:** Zayed
- **Trello cards:** T-9
- **Priority:** —
- **Documentation:** [F14-claim.txt](features/F14-claim.txt)

### Description

Students submit ownership evidence to claim a found item.

### Acceptance Criteria

- Allow the student to select the relevant found item.
- Associate submitted evidence with the claim for review.

## F15 - Recovery Status

- **Assigned member:** Zayed
- **Trello cards:** T-11
- **Priority:** —
- **Documentation:** [F15-status.txt](features/F15-status.txt)

### Description

Students track their own recovery requests.

### Acceptance Criteria

- Display the current status of each request.
- Limit the student view to requests that belong to that student.

## F16 - Ownership Review

- **Assigned member:** Mehedi
- **Trello cards:** T-21, T-22 · [View card](https://trello.com/c/1o3qA5aw)
- **Priority:** —
- **Documentation:** [F16-ownership.txt](features/F16-ownership.txt)

### Description

Officers assess ownership evidence for pending claims.

### Acceptance Criteria

- Display pending claims and their supporting evidence.
- Allow officers to verify or reject the ownership evidence.

## F17 - OTP Verification

- **Assigned member:** Mehedi
- **Trello cards:** T-10, T-23 · [View card](https://trello.com/c/0SYzGYeP)
- **Priority:** —
- **Documentation:** [F17-otp.txt](features/F17-otp.txt)

### Description

Students present a one-time password (OTP) to an officer before collecting an item.

### Acceptance Criteria

- Allow the officer to verify the presented OTP.
- Require successful verification before releasing the item.

## F18 - Item Custody

- **Assigned member:** Mehedi
- **Trello cards:** T-24 · [View card](https://trello.com/c/fc4LYNcu)
- **Priority:** —
- **Documentation:** [F18-custody.txt](features/F18-custody.txt)

### Description

Security officers record recovered items and their storage locations.

### Acceptance Criteria

- Create a custody record for each recovered item.
- Associate the storage location with the correct item.

## F19 - Item Handover

- **Assigned member:** Mehedi
- **Trello cards:** T-25 · [View card](https://trello.com/c/lFW8hhPQ)
- **Priority:** —
- **Documentation:** [F19-handover.txt](features/F19-handover.txt)

### Description

Officers document the return of an item after OTP verification.

### Acceptance Criteria

- Require OTP verification before completing the handover.
- Record the date and time of the handover.

## F20 - Handover Records

- **Assigned member:** Mehedi
- **Trello cards:** T-18, T-26 · [View card](https://trello.com/c/gH4j98u2)
- **Priority:** —
- **Documentation:** [F20-history.txt](features/F20-history.txt)

### Description

Staff and security officers review completed item returns.

### Acceptance Criteria

- Make completed handovers available to both roles.
- Show the recorded return details for the selected handover.
