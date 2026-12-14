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
| **H.J.Res.** (joint resolution) | Continuing appropriations, CRA disapprovals, constitutional amendments | Yes, except constitutional amendments [verify — add citation] |
| **H.Con.Res.** (concurrent resolution) | Budget resolution, adjournment | No; e.g., H.Con.Res. 113 established the FY2027 congressional budget[^rcp29] (presentment point [verify — add citation]) |
| **H.Res.** (simple resolution) | House-only matters, including special rules and the rules package | No; special rules are H.Res.[^crsintro] |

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
    PR -->|Veto| OV[Override: 2/3 of those voting in each chamber]
    OV --> LAW
```

Each step above is sourced on the linked pages: introduction and referral[^crsintro];
committee reporting by majority vote[^crsintro]; suspension terms[^rules119]; special
rules and the Committee of the Whole[^crsintro]; discharge[^rules119]; resolving
differences and presidential action.[^crsintro]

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
houses ("ping-pong") rather than conference is one such path.[^crsintro] Rules Committee
Prints and structured rules as substitutes for committee text and open amendment, and
how often each occurs [verify — add citation].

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
[^rules119]: Rules of the House, 119th Congress, Rule XV. https://rules.house.gov/sites/evo-subsites/republicans-rules.house.gov/files/documents/houserules119thupdated.pdf
[^rcp29]: House Rules Committee, Rules Committee Prints list (RCP 119-37, July 2026). https://rules.house.gov/sites/evo-subsites/republicans-rules.house.gov/files/evo-media-document/rules-committee-prints_29.pdf
