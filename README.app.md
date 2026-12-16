# School app for Sri Sarguru
School app, payroll first: [school-app](school-app/)
Requirements work for a school-owned app at Sri Sarguru Matriculation School, Theethipalayam, Coimbatore. Payroll comes first and goes live in January 2027. Nothing in this folder is code. It is everything that was settled before the build started.

The school website, the first project for the same school, is documented at the root of this repository.

## The situation

The school has about 500 students, 44 staff and 3 vans. Its office runs on a paid school ERP, paper registers, the biometric device's own software and Excel.

Salary is where the time goes. Once a month the office prints the punch report from the biometric device and applies the leave, late and permission rules by hand. It takes about a day. Excel rounding makes the totals disagree by a few paise, and staff advances are recorded only in the request letters.

## What was done, in order

1. **How the school runs.** One diagram of the school year, in seven phases, with a column for each role: parents, office, Principal, outside parties, teachers, Coordinator, Correspondent. Reviewed and corrected before anything else was designed.
2. **The rules.** Two rounds of written questions to the school turned the salary rules into 28 numbered rules: start time, late cuts, permission, casual leave, loss of pay, rounding, advances.
3. **Screens.** Designed before the requirements, then walked through. That walkthrough raised 24 questions for the Correspondent, and the answers changed the screens. Version 4 is the one here.
4. **Requirements.** Written against the agreed screens. Each screen has numbered markers and a table saying what every element does, who can use it and what messages it shows.
5. **Test scenarios.** Written before the build, so the school agrees in advance what "working" means. Each scenario names the requirement it proves and who at the school checks it.

## How the project is run

- **One person.** The product owner does the discovery, analysis, design, planning and, with AI, the build. The school's Correspondent approves; the Principal and the Coordinator review.
- **Roadmap.** Five milestones, one after another: Payroll (January 2027), Launch (June 2027), Progress, Money and Timetable (March 2028). Anything that needs the school to buy or set something up first waits for a second phase.
- **Sprints.** Two weeks each, from 14 December 2026, with a backlog built from the requirement IDs.
- **Biometric attendance.** The device's software runs on one office computer and only gives a printed report. Agreed with the school: a small program on that computer sends the punches to the app every day, with a file import the Principal approves as the fallback.
- **Accounts and cost.** A managed, well-documented stack that a builder without a coding background can run, with the database, hosting and email in the school's name from day one.

## What's in this folder

| File | What it is |
| --- | --- |
| [docs/Sarguru-Screens-v4.pdf](docs/Sarguru-Screens-v4.pdf) | 22 screens: 15 for payroll and staff, 7 for the modules that follow |
| [docs/Sarguru-Payroll-FRD-v1.2-public.pdf](docs/Sarguru-Payroll-FRD-v1.2-public.pdf) | Functional requirements, public edition (59 pages): the business flow, roles and access, 72 payroll requirements screen by screen, 28 pay rules, non-functional requirements, go-live plan and a decision log |
| [docs/Sarguru-Payroll-Test-Scenarios-v1.0.pdf](docs/Sarguru-Payroll-Test-Scenarios-v1.0.pdf) | 115 test scenarios across 10 sections, mapped back to the requirements |

## How payroll works in the new app

Four steps, each owned by one role:

1. **Prepare** (Coordinator). The month is worked out from daily attendance. Only the exceptions are left: a missed punch, a long absence, a code not linked to anyone.
2. **Principal checks.** Late, permission and school-duty cases are decided here, with a reason.
3. **Correspondent approves.** On a computer or a phone, with a one-time code. Approval locks the month.
4. **Pay.** Bank file and cash list, and a PDF payslip emailed to every staff member.

Every change records who made it and when.

## Where it stands

- Screens v4, FRD v1.2 and test scenarios v1.0 are dated 15 December 2026 and are with the school for sign-off.
- The build follows. Before payroll goes live, December 2026 is run through the new app and compared with the salary the office actually paid.
- The other modules (students, fees, attendance, notices, compliance, the parent app) follow, milestone by milestone.

## Sample data

Every staff name, salary, student and amount in these documents is invented. Real figures are used only inside the school's own system.

## How AI was used

Claude drafted most of the documents and generated the screens from written specifications. The questions put to the school, what went into scope, what stayed out and every decision in the decision log were made by the product owner and the school.
