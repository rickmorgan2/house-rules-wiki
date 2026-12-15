---
title: Bill lifecycle — the big picture
stability: stable
as_of: 2026-12-14
---

# 03 — Bill lifecycle: the big picture

## Types of measures

| Form | Used for | Goes to President? |
|---|---|---|
| **H.R.** (bill) | Most legislation | Yes[^crsintro] |
| **H.J.Res.** (joint resolution) | Continuing appropriations, CRA disapprovals, constitutional amendments | Yes, except constitutional amendments, which go to the Archivist for submission to the states[^holam][^nara] |
| **H.Con.Res.** (concurrent resolution) | Budget resolution, adjournment | No — concurrent resolutions are not presented to the President[^holam]; the budget resolution is not submitted to the President[^crs48284] (e.g., H.Con.Res. 113, the FY2027 budget resolution, adopted by the House 216–214 on July 22, 2026[^roll26n281][^rcp37]) |
| **H.Res.** (simple resolution) | House-only matters, including special rules and the rules package | No[^holam]; special rules are H.Res.[^crsintro] |

## The path

```mermaid
flowchart TD
    A[Introduction: hopper or electronic submission] --> B[Referral by the Speaker on the Parliamentarian's advice]
    B --> C[Committee: hearings, markup, vote to report]
    C -->|Reported| D{How does it reach the floor?}
    C -->|Not reported| DP[Discharge petition: majority of the House signs]
    DP --> D
    D -->|Suspension| S[40 min debate, no floor amendments, 2/3 of those voting]
    D -->|Special rule| R[Rules Committee H.Res. adopted by the House]
    R --> CW[Committee of the Whole: amendments]
    CW --> F[Motion to recommit, passage]
    S --> SEN[Other chamber]
    F --> SEN
    SEN --> RES{Identical text?}
    RES -->|No| AB[Amendments between the houses or conference]
    AB --> RES
    RES -->|Yes| PR[Presentment to the President]
    PR -->|Sign, or 10 days excl. Sundays with Congress in session| LAW[Law]
    PR -->|Unsigned, adjournment prevents return| PV[Pocket veto - not law]
    PR -->|Veto| OV[Override: 2/3 of those voting in each chamber]
    OV --> LAW
```

Each step above is sourced on the linked pages: introduction and referral[^crsintro];
committee reporting by majority vote[^crsintro]; suspension terms[^rules119]; special
rules and the Committee of the Whole[^crsintro]; discharge[^rules119]; resolving
differences and presidential action[^crsintro]; pocket vetoes.[^crsveto]

## Where measures stop

- **Committee chairs** have the primary agenda-setting authority in each committee and
  identify which bills get formal attention; committees do not formally consider most
  referred bills.[^crsintro]
- Being on a calendar doesn't guarantee floor consideration; many reported bills never
  reach the floor in a Congress.[^crsintro]
- The **Senate** generally requires cloture — three-fifths of Senators, usually 60 — to
  limit debate on most legislation.[^crsintro]
- **Vetoes**: successful overrides are rare, so Congress typically must accommodate the
  President's position earlier.[^crsintro]

## Regular order vs. practice

CRS notes the process "is rarely predictable" and many bills don't follow the textbook
sequence.[^crsintro] Resolving House–Senate differences through amendments between the
houses ("ping-pong") rather than conference is one such path.[^crsintro]

Most special rules now restrict amendments. The Rules Committee reported that in the 117th
Congress it granted no open or modified-open rules, 59 structured rules, and 89 closed
rules; in the 118th, no open rules, one modified-open rule, 83 structured rules, and 115
closed rules.[^hrpt117709][^hrpt118979] A Rules Committee Print often supplies the text
made in order — e.g., RCP 119-33 (June 11, 2026) showed the FY2027 NDAA (H.R. 8800) as
ordered reported by the Armed Services Committee.[^rcp33] See
[page 06](06-rules-committee-and-special-rules.md).

## Page map

| Step | Page |
|---|---|
| Introduction & referral | [04](04-introduction-and-referral.md) |
| Committees | [05](05-committees.md) |
| Rules Committee | [06](06-rules-committee-and-special-rules.md) |
| Floor | [07](07-floor-procedure.md) |
| Bypassing leadership | [08](08-discharge-and-bypass-routes.md) |
| Money bills | [09](09-budget-and-appropriations.md) |
| Senate & President | [10](10-bicameral-resolution-and-enactment.md) |

[^crsintro]: CRS, R42843, *Introduction to the Legislative Process in the U.S. Congress* (updated Nov. 19, 2025). https://www.everycrsreport.com/reports/R42843.html
[^holam]: *How Our Laws Are Made*, H. Doc. 110-49, revised and updated by John V. Sullivan, Parliamentarian (2007), Part IV ("Forms of Congressional Action"). https://www.govinfo.gov/content/pkg/CDOC-110hdoc49/pdf/CDOC-110hdoc49.pdf
[^nara]: National Archives, Office of the Federal Register, "Constitutional Amendment Process" (accessed Dec. 14, 2026). https://www.archives.gov/federal-register/constitution
[^crs48284]: CRS, R48284, *The Congressional Budget Resolution: Frequently Asked Questions* (updated Aug. 11, 2026). https://www.everycrsreport.com/reports/R48284.html
[^roll26n281]: Clerk of the House, Roll Call 281, 119th Cong., 2d sess. (H.Con.Res. 113, July 22, 2026). https://clerk.house.gov/evs/2026/roll281.xml
[^rcp37]: House Rules Committee, Rules Committee Print 119-37 (July 17, 2026), text of the FY2027 budget resolution (H.Con.Res. 113) as ordered reported by the Budget Committee. https://rules.house.gov/bill-text/rules-committee-print-119-37
[^rules119]: Rules of the House, 119th Congress (Jan. 16, 2025), Rule XV, cl. 1–2. https://rules.house.gov/sites/evo-subsites/republicans-rules.house.gov/files/documents/houserules119thupdated.pdf
[^crsveto]: CRS, RS22188, *Regular Vetoes and Pocket Vetoes: In Brief* (updated July 18, 2019). https://www.everycrsreport.com/reports/RS22188.html
[^hrpt117709]: H. Rept. 117-709, *Survey of Activities of the House Committee on Rules for the 117th Congress* (Jan. 3, 2023). https://www.govinfo.gov/content/pkg/CRPT-117hrpt709/html/CRPT-117hrpt709.htm
[^hrpt118979]: H. Rept. 118-979, *Survey of Activities of the House Committee on Rules for the 118th Congress* (Jan. 3, 2025). https://www.govinfo.gov/content/pkg/CRPT-118hrpt979/html/CRPT-118hrpt979.htm
[^rcp33]: House Rules Committee, Rules Committee Print 119-33 (June 11, 2026), text of H.R. 8800 as ordered reported by the Committee on Armed Services. https://rules.house.gov/bill-text/rules-committee-print-119-33
