# Capstone Project Register: draft content

Draft of 03/12/2026, written to be copied into the faculty's *Capstone Project Register* form. Section numbers match the form. Fields in `[brackets]` are for the team to fill in. Background and open points for the team: [README.md](./README.md).

---

**Class:** `[class]`  **Duration time:** from `[mm/yyyy]` to `[mm/yyyy]`
**Profession:** Software Engineer  **Specialty:** SE
**Kinds of person make registers:** Students

## 1. Register information for supervisor (if have)

| No. | Full name | Phone | E-mail | Title |
| --- | --- | --- | --- | --- |
| Supervisor | `[to be confirmed]` | | | |

## 2. Register information for students

| No. | Full name | Student code | Phone | E-mail | Role in Group |
| --- | --- | --- | --- | --- | --- |
| 1 | `[Dan, full name]` | | | | Leader |
| 2 | `[Ken, full name]` | | | | |
| 3 | `[Fon, full name]` | | | | |
| 4 | `[Khang, full name]` | | | | |

## 3. Register content of Capstone Project

### 3.1. Capstone Project name

**3.1.1. English:** Development of a Combat Sports Platform for Amateur Tournament Operations, Fight Camp Preparation and Cross-Club Fighter Safety Tracking

**3.1.2. Vietnamese:** Xây dựng nền tảng quản lý giải đấu võ thuật đối kháng nghiệp dư, chuẩn bị thi đấu và theo dõi an toàn võ sĩ liên câu lạc bộ

### 3.2. Main proposal content (including result and product)

#### a) Context

Amateur and semi-professional combat sports such as MMA, boxing and kickboxing are organized in Vietnam by clubs, federations, universities and local promotions. A fighter is prepared by a club and competes in events run by a different organizer. Each event sets its own details on top of the national rules. For MMA, the 2021 rules of the Vietnam MMA Federation (VMMAF) fix weight classes and weigh-in timing, but leave pre-fight and post-fight medical checks to the regulations of each event (Article 8) and do not define post-knockout suspensions.

An event passes through many hands: clubs register fighters, the organizer collects documents and checks eligibility, pairs fighters, runs the official weigh-in, collects medical clearances, schedules the bout order, records judges' scores and results, and issues medical suspensions after knockouts. Today this work is spread across paper forms, spreadsheets, online forms and chat groups. Entries are re-typed several times, weigh-in and scoring records are hard to audit, and results reach clubs and fighters late.

The bigger problem is fighter safety across organizations. A suspension after a knockout is recorded only by the event that issued it. Because clubs and organizers do not share records, the next organizer cannot easily check whether a fighter is still suspended, how many bouts the fighter has had, or whether the fighter was knocked out recently. We found no shared, public suspension registry for amateur MMA in Vietnam. On the club side, coaches track rapid weight loss, medical documents and training load with separate tools, although sports-science guidance recommends strict limits on acute weight loss before a weigh-in (Reale, 2018, GSSI Sports Science Exchange #183).

These records are health data. Under the Law on Personal Data Protection (Law No. 91/2025/QH15) and Decree 356/2025/ND-CP, they are sensitive personal data, so sharing them between clubs and organizers needs recorded consent and should expose only what each party needs.

#### b) Proposed Solutions

The project proposes a web and mobile platform that connects clubs, fighters, tournament organizers and event officials around one shared fighter record. A fighter has one identity across clubs and events; results and suspensions issued at any event follow that identity, and organizers see only the eligibility status they need, with the fighter's consent.

The system is organized into the following module groups:

- Platform Administration, Organizations and Rulesets
- Fighter Identity, Shared Fighter Record and Consent
- Club Management
- Fight Camp Preparation
- Tournament and Event Management
- Registration, Eligibility Checking and Fees
- Matchmaking and Brackets
- Fight Week Operations: Official Weigh-in, Pre-fight Medical, Bout Order
- Live Bout Operations: Judging, Scoring and Results
- Post-fight Medical and Shared Suspensions
- Notifications, Communication and Reporting

Supporting applications and integrations:

- Public Event Portal (event pages, fight cards, live results, public fighter records)
- Mobile Application for fighters, coaches and event officials, with offline weigh-in and scoring
- Payment gateway integration for registration fees, e-mail and push notifications

#### c) Functional Requirements

**1. System Administrator**

Users, Organizations and Access

- Manage users, roles and permissions; isolate data between organizations.
- Review and approve club and organizer accounts.
- View audit trails of weigh-ins, scores, results, suspensions and consent changes.
- Handle data-subject requests: export a fighter's data, record consent withdrawal.

Rulesets

- Manage a ruleset library per sport: weight classes (kg), weigh-in timing and allowance, required documents, round format, and suspension rules by result type.
- Version rulesets and mark each rule as verified from a public source or entered by the user.

System Configuration

- Configure notification templates, document numbering, payment settings and system parameters.

**2. Club Manager**

- Manage the club profile and verification documents.
- Manage coaches and staff of the club.
- Manage the fighter roster: invite fighters, link an existing fighter identity with the fighter's consent, handle transfers between clubs.
- View a readiness board of all fighters: eligible, in camp, suspended, awaiting clearance.
- Pay registration fees for the club's entries and view receipts.

**3. Coach**

Fight Camp Preparation

- Create bouts with an event, weigh-in date, fight date and weight limit; follow the camp countdown.
- Track daily weight against a reference curve with warnings when the cut becomes unsafe.
- Manage the medical document checklist of each bout; block fight week until documents are complete and valid.
- Plan training sessions; block sessions above the intensity a suspended fighter is allowed; follow graded return to training.
- Prepare opponent analysis and round-by-round plans.

Tournament Entry

- Browse open events and their published rules.
- Register fighters to divisions and attach the documents each event requires.
- Accept or decline match offers from organizers.
- A confirmed match creates the bout and fight camp automatically, using the event's ruleset and dates.
- View weigh-in schedule, bout order, results and suspensions issued by the event.

**4. Fighter**

- Manage profile and a digital fighter card with a QR code.
- Manage consent: what the club and organizers may see, with history and withdrawal.
- Log weight daily from the phone and follow the camp schedule.
- Confirm or decline event entries made by the coach.
- View fight record, active suspensions and return-to-training steps.

**5. Tournament Organizer**

Event Setup

- Create events with venue, one or more days, sports and ruleset; add event-specific rules and publish them as the event charter.
- Define divisions by weight class, gender, age group and experience level.
- Set registration window, fees, capacity and required documents.

Registration and Eligibility

- Review entries with an automatic eligibility check: age, weight class, active suspension, required documents valid through the fight date, minimum days since the last bout.
- Approve or reject entries with a reason; manage withdrawals and replacements.

Matchmaking and Brackets

- Get suggested pairings within a division based on weight, experience, record and age, excluding fighters of the same club and fighters with active suspensions; adjust and send match offers.
- Generate single-elimination brackets with seeding and byes for tournament-format divisions.
- Arrange the fight card and bout order.

Fight Week and Event Day

- Schedule weigh-in sessions and assign officials (weigh-in officers, physicians, referees, judges) to sessions and bouts.
- Handle missed weight: catchweight agreement, disqualification or replacement opponent.
- Monitor weigh-in progress and bout status live.

Results and Reporting

- Confirm and publish results, brackets and suspensions.
- Export participant lists, results and suspension reports (PDF, Excel).

**6. Weigh-in Officer**

- Check fighters in by scanning their QR card.
- Record official weight, attempts and optional hydration test; the system compares with the division limit and allowance.
- Work offline at the venue and synchronize when the connection returns.

**7. Ringside Physician**

- Record the pre-fight medical check; an unfit result blocks the bout.
- Record the post-fight check: injuries, loss of consciousness, head trauma.
- Issue suspensions with the number of days suggested by the ruleset; clear a fighter after examination.
- Suspensions issued at any event are added to the shared fighter record.

**8. Referee and Judge**

- Judges enter round scores (10-point must system) on a phone or tablet; the system computes the decision (unanimous, split, majority, draw).
- Referees record the finish method, round, time, fouls and point deductions.
- Submitted scores are locked; corrections need organizer approval and are kept in the audit trail.

**9. Public Visitor**

- View public events, fight cards, brackets and live results.
- View public fighter and club pages: fight record only, no health data.

**10. All Authenticated Users**

- Receive notifications in the app, by e-mail and by mobile push: entry status, match offers, weigh-in reminders, results, suspensions, expiring documents.
- Use the system in Vietnamese or English.

#### d) Non-Functional Requirements

Performance

- Common web operations respond within 3 seconds under normal load.
- Live results reach the public portal within 5 seconds of confirmation.
- An event day with 300 concurrent public viewers and 30 officials works without noticeable slowdown (verified by load testing).

Security and Privacy

- Secure authentication; role-based authorization with data isolation between organizations.
- Consent is recorded with time and content version and can be withdrawn; organizers see eligibility status, not medical details.
- Weigh-ins, scores, results and suspensions are kept in an append-only audit trail.
- Sensitive fields are protected at rest; secrets are kept out of source control.

Reliability and Data Integrity

- Weigh-in and scoring keep working offline and synchronize without duplicates; conflicts are shown to the organizer.
- Automated daily backups.
- Logs and error monitoring for operations.

Usability

- Mobile-first screens for fighters and officials, usable on a 390 px wide phone.
- Clear validation, status and error messages, in Vietnamese and English.

Maintainability

- Automated unit, integration and end-to-end tests run in continuous integration.
- REST API documented with OpenAPI.

#### e) Theory and Practice

- Students apply a software development process and UML 2.0 to model the system.
- Documents: User Requirements, Software Requirement Specification (SRS), Architecture Design, Detail Design, System Implementation and Testing Document, Installation Guide, source code and deployable software packages.

Applied theory

- Software Engineering, Software Architecture (modular monolith with background workers)
- Database Design for multi-organization systems
- RESTful API Design, real-time communication (WebSocket)
- Offline-first mobile data synchronization
- Authentication and Authorization
- Constraint-based matchmaking and bracket seeding
- Personal data protection and privacy by design
- Software Testing, Continuous Integration and Continuous Delivery

Technologies

- Backend: NestJS (TypeScript), Drizzle ORM, BullMQ
- Web: Next.js, React, Tailwind CSS
- Mobile: React Native, Expo
- Database and cache: PostgreSQL, Redis
- Real-time: WebSocket (Socket.IO)
- Third-party services: PayOS (payment), e-mail service, Firebase Cloud Messaging
- Testing: Jest, Vitest, Playwright
- Deployment: Docker, Docker Compose, GitHub Actions, Vercel, Render

#### f) Products (Expected Deliverables)

1. Web application for clubs and coaches: club and roster management, fight camp preparation, event entry.
2. Web application for tournament organizers: events, divisions, registration review, matchmaking, brackets, fight-week operations, results and reports.
3. Public event portal: events, fight cards, brackets, live results, public fighter records.
4. Mobile application: fighter (weight log, consent, record), weigh-in officer (QR check-in, offline weigh-in), judge and referee (scoring), coach (bout order, results).
5. Administration console: users, organizations, rulesets, audit trails.
6. Deployment and documentation: CI/CD pipeline, backup and monitoring setup, automated tests, project documents listed in (e).

#### g) Proposed Tasks

- Work Package 1: Requirements analysis, domain research and system architecture
- Work Package 2: Platform foundation: organizations, fighter identity, consent, rulesets, CI/CD
- Work Package 3: Club management and integration with fight camp preparation
- Work Package 4: Events, registration, eligibility checking and payment
- Work Package 5: Matchmaking, brackets and fight card
- Work Package 6: Fight week and event day: weigh-in, medical checks, judging, results, real-time updates
- Work Package 7: Shared fighter record and suspensions
- Work Package 8: Mobile application with offline synchronization
- Work Package 9: Public portal, notifications and reporting
- Work Package 10: Testing, hardening, deployment and handover

## 4. Other comments

Part of the team built a single-club fight camp prototype in the WDP301 course (Fall 2026): bouts, weight tracking, a medical document checklist, post-fight suspensions and training restrictions for one club. This capstone reuses that prototype as the Fight Camp Preparation module. Organizations and the shared fighter record, tournament management, registration and eligibility, matchmaking and brackets, weigh-in and judging operations, the mobile application and the public portal are new work. The SRS will mark which requirements are reused and which are new.
