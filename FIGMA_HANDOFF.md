# HireFlow Figma Handoff Inventory

This inventory maps the verified HireFlow application states to screens/frames for transfer into the existing Figma project. Preserve its current lime accent, typography, spacing, cards, navigation, and desktop/mobile layouts. Use the fictional candidate data already in `src/App.tsx`.

## Screen and state inventory

| Frame | Layout | Contents and variants | Prototype links to verify in Figma |
|---|---|---|---|
| Desktop Review | 1440 px desktop | Existing workspace shell, statistics, combined search/filters, applicant list, profile, decision area | Sidebar Review; search and filters; select applicant; pagination; refresh; CV; decision save |
| Mobile Review | 390 px mobile | Bottom navigation, single-column list and filters, compact stats; no horizontal overflow | Open a candidate; return to list; navigate all five sections |
| Candidate Details | Desktop panel and mobile full-screen detail | Fictional contact, role, summary, experience, education, skills, status, CV actions, sticky decisions on mobile | Previous/next candidate; Open CV; back to applicants |
| CV Viewer | Desktop centered dialog and mobile full-screen dialog | Candidate-specific résumé with profile, experience, education, skills, contact, Close and Download | Preview opens matching candidate; close button, backdrop, Escape; download |
| Decision States | Candidate detail variants | Shortlist, Hold, Decline; selected state; private notes; Save; saved status badges | Select each decision; save; verify matching status and dashboard counters |
| Failed Save | Toast over candidate detail | First decision save fails; error text; saved input stays visible; normal Save is locked | Save decision to show error and Retry |
| Retry and Success | Toast and updated candidate detail | Persistent error until retry/dismissal; Retry resubmits the preserved candidate/decision/note; success toast and updated status | Retry → success; verify no duplicate action and retained note |
| Loading | Review list and detail | Six applicant skeleton rows and candidate detail skeleton; save button spinner/“Saving decision…” | Refresh → skeleton → result; decision Save → saving indicator |
| Empty | Review list | “No applicants found”, helpful text, Clear Filters | Search/filter to zero results; clear/reset restores applicants |
| Permission Denied | Workspace review view | Explanation that reviewer access is missing; Back to workspace and Request reviewer access | Settings preview → denied state → request access |
| Applicant Loading Error | Review list/detail | Applicant data error with Retry; candidate details unavailable state | Refresh failure → error → retry loading |
| Candidates | Workspace view | All fictional applicants and current status badges | Sidebar/mobile Candidates; open a person in Review |
| Jobs | Workspace view | Open roles and counts from fictional applicant data; Post a job draft response | Sidebar/mobile Jobs; Post a job action |
| Analytics | Workspace view | Total, pending, shortlisted, declined and on-hold counts derived from applicant data | Sidebar/mobile Analytics; compare values with Review statistics |
| Settings | Workspace view | Review permissions and permission-denied preview | Sidebar/mobile Settings; preview denied state; return to review |
| Candidate Comparison (optional feature) | Desktop dialog and mobile stacked dialog | Select exactly two candidates; compare experience, education, skills, and qualifications | Select two; open Compare; close; clear selection |

## Reusable component inventory

Use the same component styling and state variants for `CandidateRow`, `CVViewer`, `ToastNotification`, `ConfirmationDialog`, `LoadingSkeleton`, `ErrorMessage`, and `EmptyState`. Existing `StatusPill`, `Stat`, `Select`, and `DecisionButton` remain shared building blocks. Document hover, focus-visible, selected, disabled, loading, success, and error variants where applicable.

## Keyboard and responsive notes

- Keep a visible focus ring on interactive controls.
- CV dialog: focus Close on open; Tab and Shift+Tab wrap through dialog controls; Escape closes; focus returns to the triggering Preview button. Enter and Space activate focused buttons.
- Keep mobile Shortlist/Hold/Decline controls at least 44 px high and Save at least 44 px high.
- At mobile widths, stack Shortlist, Hold, and Decline vertically with full-width touch targets; keep Notes below them and Save below Notes.
- Mobile CV is full-screen; mobile comparison stacks the two candidates.
- Test frames at 1440 px and 390 px. Confirm the comparison and CV frames do not overflow horizontally.

## Synchronization status

This document is the handoff inventory only. No new frames or prototype connections have been created or verified in Figma during this work. Add each listed screen/state to the existing HireFlow Figma file, then verify the actual frame links and prototype interactions there.
