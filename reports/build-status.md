# Build status

Updated December 13, 2026. Added [two blog sources](recent-update.md) and [E18 with Senja](podcast-update.md) after full reading: 247 reviewed sources, comprising 229 articles/mailbags and eighteen episodes. Six topics and three guides receive additions. All seventeen earlier transcript bodies match their reviewed hashes. The sitemap now has 217 entries; twelve previously listed mailbags remain in the collection. Existing article bodies were not refetched. Tested extraction support now handles the koan collection’s distinct layout. All 26 tests pass (23 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 247 notes and zero errors. All 172 unique transcript anchors and fifteen anchors in the new blog notes match cached official HTML. Staged/history review found zero issues. Content commit `85f6e0a` is deployed; all 325 live HTTP checks passed and all 320 content pages are present in search. Browser inspection verified all three new notes, homepage navigation, source details, backlinks, and Senja search results.

| Phase | State |
|---|---|
| Test-first ingestion and validators | Complete; 23 Python and three JavaScript tests pass |
| Pilot extraction/read/build | Complete; 12 varied sources, full-body tail and structure checks |
| Longform discovery and classification | Complete for the essay update; 277 URL records, 229 included, 48 exclusions |
| Longform capture and reading | Complete; 229 bodies, 352,167 extracted words, zero included fetch failures; two additional full rereadings in the October 25 update |
| Original source notes | Complete; 229 article/mailbag notes and eighteen podcast notes tied to source-body hashes |
| Podcast reading | Complete; eighteen of eighteen located transcripts reviewed, 403,974 extracted words including speaker labels and timestamps |
| Cross-article synthesis | Complete; 43 topics, 10 decision guides, five reading paths |
| Static site and search | Complete; MkDocs, responsive navigation, source dates, backlinks |
| Coverage, citations, links, source overlap | Complete; 247 reviewed notes, zero errors; 172 transcript and fifteen new article anchors verified |
| Pages publishing and deployed-site checks | Complete; content commit `85f6e0a`, 325 HTTP checks; browser layouts, source details, backlinks, navigation, and search verified |

Public site: [A Smart Bear — Unofficial Field Notes](https://kevindrafts.github.io/asmartbear-wiki/). Exact commands, counts, failures, tests, and deployment evidence are in the [completion report](completion.md).

## Durable checkpoints

The pilot validated complete extraction of old/new essays, mailbags, long pages, tables, diagrams, and footnotes before completing the sequential crawl. Editorial batches reached 69, 132, then 226 reviewed notes. All extracted bodies were read; notes were manually authored after reading, never from titles alone. Topic consolidation produced 43 substantive pages, followed by ten guides and five reading paths.

Final discovery corrected the initial estimates: 14 hidden mailbags, and two off-sitemap essays (`growth-asymptote`, `swot`). These two essays have future-dated source metadata (2030), retained with an explicit caveat. Twenty legacy redirect chains were checked: one included canonical alias, 19 outside the longform boundary. No canonical duplicates in the included set.

Full source HTML and bodies remain only in `/Users/mordecai/.hermes/data/jason-cohen-source-cache`. The atomic external ledger records fetch, read, review, hash, and synthesis states; public catalog exports contain metadata only. The user separately authorized weekly local Codex updates for Sundays at 3 AM America/Chicago; no repository cron or scheduled source crawl was added.

MkDocs was selected as the approved simpler established alternative to Quartz: Markdown-first, local browser search, responsive navigation, and a small reproducible build without a vendored application.
