# CLAUDE.md — maintaining the House procedure wiki

This repository is a markdown wiki on U.S. House legislative procedure. It is a
nonpartisan reference: describe what rules say and how they operate; attribute
characterizations ("critics argue…", "the majority said…") rather than adopting them.

## Sourcing policy (mandatory)

- **Do not write from general knowledge.** Every factual statement must be supported by
  an official or credible source, cited with a markdown footnote (`[^key]`) whose
  definition at the bottom of the page gives the source, its date, and a URL.
- **Acceptable sources, in order of preference:**
  1. Official text: the Constitution (constitution.congress.gov), the Rules of the House
     (rules.house.gov / Clerk / GovInfo House Manual), adopted rules resolutions,
     the Congressional Record, House Calendars, statutes, court opinions.
  2. Official House offices: Rules Committee section-by-section analyses, Office of the
     Parliamentarian (*House Practice*, *Precedents*), Office of the Historian.
  3. Congressional Research Service reports.
  4. Established news outlets (Roll Call, Punchbowl, AP, Bloomberg Government, Axios,
     The Hill, etc.) — for current events and reported plans only, always attributed.
- **Try hard to find an authoritative source** (tiers 1–3) before settling for anything
  else.
- **If you must rely on Wikipedia, a blog, an advocacy group, or another non-preferred
  source** — or on a source you could not open to confirm the statement — cite it anyway
  and tag the statement **[verify]**. Remove the tag only when a preferred source is added.
- **Do not drop unverified items.** If a statement cannot yet be tied to a source, keep
  it and tag it **[verify]**. Remove `[verify]` only when you add a citation.
- Advocacy sources may be cited without **[verify]** only as evidence of a group's own
  position, attributed as such.

## Ground rules for edits

1. **Never silently change a Congress-specific fact.** When a 120th Congress rule
   replaces a 119th rule, keep the history: `**[120th]** new text … (119th: old text)`.
2. **Keep tags accurate.** Replace `[119th]` with `[120th]` only after checking the
   adopted text.
3. **Update `as_of`** in the front matter of every page you touch, and the status banner
   in README.md.
4. Add new sources to `pages/16-sources.md` as well as to the page footnotes.

## Task: ingest the 120th Congress rules package

When the package is introduced (usually posted on rules.house.gov and docs.house.gov
shortly before opening day, with a section-by-section analysis):

1. Save the text and section-by-section into `sources/120th/` (create it).
2. Walk `pages/14-120th-congress-change-tracker.md` line by line; fill the "120th text"
   and "Adopted?" columns after the floor vote, citing the resolution section.
3. For each changed item, update the page(s) listed in the tracker's "Pages" column.
4. `grep -rn "\[119th\]" pages/` — each hit must be confirmed-carried-forward
   (retag `[120th]` with a citation) or rewritten.
5. Record the roll call number and tally on page 02, citing the House Calendar or
   Congressional Record.
6. When CRS publishes "House Rules Changes Affecting Floor/Committee Procedure in the
   120th Congress," reconcile against them.

## Checks before finishing any edit

- `grep -rn "\[verify\]" pages/` — list outstanding items in your summary.
- Every page ends with a footnote section, and every footnote reference has a definition.
- Relative links between pages still resolve; Mermaid blocks still render (page 03).
- No partisan adjectives in your own voice.
