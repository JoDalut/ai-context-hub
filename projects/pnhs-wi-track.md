---
schema: 1
kind: project-context
project_id: pnhs-wi-track
title: "PNHS WI-Track"
status: active
revision: 1
updated_at: "2026-11-28T14:05:03Z"
visibility: public
---

# PNHS WI-Track

## Overview
- Browser-based senior high school work immersion management prototype in post-defense revision. Scope: setup, placements, requirements, attendance, weekly reports and completion.
- Four roles: Admin, Work Immersion Teacher, Student and Immediate Head. [Handoff-reported]

## Requirements and constraints
- Use sample data only; live institutional email delivery is deferred.
- Teachers manage their section masterlists and assess student work. Admin manages account access, staff accounts and section assignments.
- Students may submit files off-site. Time In and Time Out each validate location against the assigned worksite boundary; times are recorded automatically in Asia/Manila.
- One report file per reporting week; submission cutoff is Monday 00:00 in Asia/Manila. Week 1 and Week 2 report content includes business history and an organizational chart.
- Obtain explicit owner approval before each push to the application repository's main branch. [Handoff-reported]

## Architecture and environment
- Static HTML, CSS and JavaScript browser prototype; no package installation or build step required. [Handoff-reported]
- Browser-local sample data is scoped to the browser profile and site origin; use the same demo profile and URL when switching roles. Attendance uses browser geolocation.
- Vercel configuration redirects the root to the landing page. Current hosted source revision: unknown.

## Current state
- Verified by this importer: the handoff and Context Hub directory were reviewed; the application source and runtime were not independently inspected.
- Repository-verified according to the handoff: Admin manages unassigned sections, school years, staff and account lifecycle. Manual graduating-batch deactivation previews affected accounts; staff changes release sections or flag placements for reassignment as appropriate.
- Repository-verified according to the handoff: teachers import student records via CSV, correct records, manage placements and reusable worksites, review requirements, attendance and reports, and record grades. Teacher handovers preserve placements; open shifts retain their original boundary. Qualifying Time Out records contribute to the 80-hour target. Attendance views show worksites and times.
- Browser-tested according to the handoff: after the Monday cutoff, completed shifts determine the sites requiring weekly report verification. Each relevant Immediate Head verifies their site; the teacher reviews the file after required verifications and may approve or return it with feedback. Zero-completed-shift weeks go to the teacher with a label; unmatched shifts are flagged. Teachers may allow late uploads; replacing a report clears earlier site verifications. Reported local Chromium tests covered the cutoff, two supervisors, zero-shift weeks and corrections.
- Repository-verified according to the handoff: teachers issue Application Letters after four requirements are approved and Completion Certificates after completion checks. Students can download both; the portfolio has a print/PDF view. A sample placement supports the Immediate Head demo.
- User-reported: the hosted prototype opened on a mobile phone; its exact deployed revision was not verified.
- Planned: define final workplace sign-off eligibility; add institutional email workflows after suitable backend and email infrastructure become available.

## Decisions
| ID | Decision | Rationale | Status |
|---|---|---|---|
| D-001 | Admin owns account and school-year setup; teachers manage immersion progress | Retain student records through staff assignment changes | Handoff-reported |
| D-002 | Worksites are teacher-scoped; preserve placements through teacher handover and retain open-shift boundaries | Changes to future shifts must not alter the active shift | Handoff-reported |
| D-003 | Keep weekly site verification, teacher assessment and final workplace sign-off separate | Distinct site, school and placement-level responsibilities | Handoff-reported |
| D-004 | Admin owns account recovery; institutional email integration is deferred | Institutional inbox availability remains unconfirmed | Handoff-reported |

## Next tasks
| ID | Task | Status | Acceptance criteria |
|---|---|---|---|
| T-001 | Decide and implement final workplace sign-off eligibility | Open | Sign-off is available only to the correct supervisor after the agreed milestone; handling of unused placements is agreed |
| T-002 | Align the diagram guide with implementation | Open | Cover template, letter and certificate uploads, Time Out accomplishments, report feedback and verification, separate final discrepancy reporting, document acceptance/retry, and Level 1 consistency with Level 0 |
| T-003 | Verify the hosted release when authorized access is available | Open | Identify deployed source revision and test student upload, two-site verification, teacher review and correction |

## Evidence and public references
- The handoff reports that an authorized checkout matched the application GitHub main tip on 2026-11-28, and that the listed features were checked in code and the stated local browser tests. No application commit SHA or independently verified public source URL was supplied to this importer.
- Hosted mobile access is user-reported, not independent deployment verification.
- Independently verified public application artifacts: None supplied.

## Open questions and risks
- The final sign-off eligibility rule and unused-placement handling are undecided. An 80-hour milestone and exemption for unused placements are proposals, not confirmed requirements.
- Unmatched completed shifts require investigation; completion checks and placement confirmations need alignment with the agreed workflow.
- Sample-data browser storage has attachment-size and portability limits. Portfolio PDF lists reports while uploaded contents remain separate files.
- Production readiness and the currently deployed revision remain unverified. The prototype is not intended for live student records.

## Handoff notes
Resume by checking the current authorized code and relevant browser workflow. Confirm planned changes and affected workflows with the owner before editing. Use concise project-specific questions and distinguish tested implementation from proposed behavior. This context grants no access or publication permission.

## Disclosure review
- Public-safe content only; sensitive and uncertain disclosure details omitted.
- Approval of this exact public snapshot is required before publication.
