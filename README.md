# CampusFind

**Campus lost and found** · Team 08 · Software Engineering Lab

CampusFind helps students and faculty report missing belongings, find possible matches and arrange a verified return. Visitors can use a QR tag to contact the owner without seeing their private details.

This repository documents the proposed system and the team's Git workflow. It contains requirements and acceptance criteria for 20 features mapped to 33 Trello cards. There is no application to install or run.

[Read the feature guide](PROJECT_FEATURES.md) · [Browse individual specifications](features/) · [Review merged pull requests](https://github.com/mirzafahim14/project-simulator-team08/pulls?q=is%3Apr+is%3Amerged)

## How an item gets back to its owner

Suppose a student leaves a backpack in the library.

1. **Report.** The student records when and where the backpack went missing. A faculty member who finds it submits a description and photo.
2. **Match.** The student can search the reports. CampusFind also sends an alert when a found item matches the lost report.
3. **Claim.** The student submits evidence of ownership. A security officer reviews the claim and records where the backpack is stored.
4. **Return.** The student presents a one-time password (OTP). After verification, the officer records the handover date and time.

## Feature directory

Select a feature to open its specification. The last column lists the Trello cards grouped under that feature.

| ID | Feature | Trello cards |
| --- | --- | --- |
| F01 | [Student Registration](features/F01-registration.txt) | T-1 |
| F02 | [Role-Based Login](features/F02-login.txt) | T-2, T-12, T-20, T-27 |
| F03 | [Account Management](features/F03-accounts.txt) | T-28 |
| F04 | [Report Moderation](features/F04-moderation.txt) | T-29 |
| F05 | [Security Settings](features/F05-permissions.txt) | T-31 |
| F06 | [Lost Item Reporting](features/F06-lost.txt) | T-3, T-13 |
| F07 | [Found Item Reporting](features/F07-found.txt) | T-4, T-14 |
| F08 | [Item Search](features/F08-search.txt) | T-5, T-15 |
| F09 | [Report Monitoring](features/F09-monitoring.txt) | T-16, T-17 |
| F10 | [Complaint Handling](features/F10-complaint.txt) | T-19, T-30 |
| F11 | [Smart Matching and Alerts](features/F11-matching.txt) | T-6, T-7 |
| F12 | [Personal QR Generation](features/F12-personal-qr.txt) | T-8 |
| F13 | [Visitor Scan and Notification](features/F13-visitor.txt) | T-32, T-33 |
| F14 | [Claim Submission](features/F14-claim.txt) | T-9 |
| F15 | [Recovery Status](features/F15-status.txt) | T-11 |
| F16 | [Ownership Review](features/F16-ownership.txt) | T-21, T-22 |
| F17 | [OTP Verification](features/F17-otp.txt) | T-10, T-23 |
| F18 | [Item Custody](features/F18-custody.txt) | T-24 |
| F19 | [Item Handover](features/F19-handover.txt) | T-25 |
| F20 | [Handover Records](features/F20-history.txt) | T-18, T-26 |

## Team responsibilities

| Member | Features | Responsibility |
| --- | --- | --- |
| Mirza Fahim Abdullah | F01–F05 | Repository setup and integration lead, accounts, access and moderation |
| Saif | F06–F10 | Lost and found reports, search, monitoring and complaints |
| Zayed | F11–F15 | Matching, QR tags, visitor messages, claims and recovery tracking |
| Mehedi | F16–F20 | Ownership review, OTP verification, custody and handover records |

## Git workflow

1. **Feature branch** — Start from `dev` and name the branch after the feature, such as `F2/login`. Update its specification and the feature guide together.
2. **Development** — Open a pull request into `dev`. Include the feature ID and related Trello cards so reviewers can trace each change.
3. **Staging** — Compare `dev` with `stage`. Check filenames, documentation links and acceptance criteria before merging.
4. **Main** — Merge the reviewed documentation from `stage` into `main`.

The initial set of 20 feature documents was integrated in [staging PR #33](https://github.com/mirzafahim14/project-simulator-team08/pull/33) and published to the default branch in [PR #34](https://github.com/mirzafahim14/project-simulator-team08/pull/34).
