# Completion and publication verification

## October 17 incremental update

Added one reviewed essay and refreshed two source reviews after checking current homepage, RSS, and sitemap discovery. The collection now contains 227 notes; topic, guide, and reading-path counts are unchanged. See the [update report](recent-update.md) for scope and qualifications. All 22 tests passed (19 Python, three JavaScript), the strict build passed, and the complete coverage/cache audit reported zero errors for 227 notes. Browser checks verified the new note's source date, original-source link, backlinks, search result for `OKRs`, and mobile layout and navigation at 390 × 844. The content update was published in commit `495e2ba`; [deployment 39057570993](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/39057570993) succeeded. The live-site audit passed all 303 HTTP checks (298 content pages and five assets), found all 298 pages in search, and reported zero errors. Live browser search for `OKRs` opened the new note with the correct date and source link. The evidence below the October section records the original September release.

Commands for this update:

```sh
node --test tests/search.test.cjs
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m scripts.finalize_site
.venv/bin/python -m scripts.build_site
.venv/bin/mkdocs build --strict
.venv/bin/python -m scripts.validate --require-complete --cache-audit
.venv/bin/python -m scripts.review_git --cache-audit
git diff --cached --check
.venv/bin/python -m scripts.check_deployment
```

Staged-file and existing-history audits reported zero findings. The final verification-report refresh is published through the same validated Pages workflow.

The deployment checker now derives its expected article count from the catalog, so it can reject the old 226-note homepage after this update.

## September 30 original release

**Complete — September 30, 2026.** The wiki is built, committed, pushed, and publicly deployed at [kevindrafts.github.io/asmartbear-wiki](https://kevindrafts.github.io/asmartbear-wiki/). There are no known included-source, editorial coverage, build, or deployment blockers.

## Delivered counts

| Deliverable | Verified count |
|---|---:|
| Classified discovery records | 274 |
| Included canonical sources | 226 |
| Essays / mailbags | 212 / 14 |
| Complete bodies fetched and read | 226 |
| Extracted source words, external cache only | 343,448 |
| Reviewed original article notes | 226 |
| Cross-article topic pages | 43 |
| Practical decision guides | 10 |
| Stage-based reading paths | 5 |
| Explicit exclusions | 48 |
| Included fetch failures / unread bodies / pending reviews | 0 / 0 / 0 |
| Duplicate included canonical URLs | 0 |
| Deployed content pages, excluding the custom 404 page | 296 |

The site provides source-linked Markdown, visible source dates, topic collections, backlinks, responsive navigation, client-side search, an unofficial disclaimer, attribution, and separate editorial licensing with third-party exclusions. The external ledger is resumable; public catalog exports contain metadata and hashes only. Official workshops are linked, not reproduced. No scheduled updates are configured.

## Tests and audits

The final local verification commands were:

```sh
node --test tests/search.test.cjs
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m scripts.finalize_site
.venv/bin/python -m scripts.build_site
.venv/bin/mkdocs build --strict
.venv/bin/python -m scripts.validate --require-complete --cache-audit
.venv/bin/python -m scripts.review_git --cache-audit
git diff --cached --check
.venv/bin/python -m scripts.check_deployment
```

**22 tests passed: 19 Python and three JavaScript.** Ingestion and validator tests were written before implementation; hardening and search regression tests were also observed failing before their implementation. GitHub Actions independently ran the tests, complete-corpus validator, and strict build successfully.

Coverage, note hashes and dates, canonical uniqueness, citations, synthesis references, local links and anchors, and homepage reachability passed with zero errors. All 226 reviewed hashes match the external bodies read. Source-overlap checks across editorial Markdown, rendered HTML, search entries, staged files, and existing Git blobs reported zero findings. Raw-capture and recognizable credential-pattern scans also reported zero findings. Full source articles never entered Git or the public build. See [editorial audit](editorial-audit.md) for the scope and limitations of these checks.

The deployed-site audit made **301 HTTP checks: all 296 content pages plus five search/style assets returned HTTP 200; zero failures**. It also confirmed all 296 pages were represented in the search index. Machine-readable results are stored in repository files `reports/audit-results.json`, `reports/git-audit-results.json`, and `reports/deployment-audit.json`.

## Browser acceptance

Chrome testing covered desktop and 390 × 844 mobile layouts, collapsed and expanded navigation, search input/paste, typing during search initialization, distinct page results, guide-to-note navigation, original-source links, source dates, and backlinks. A hidden mailbag note was opened from public search. No console errors were observed in the checked search flow.

Every required founder question was tested independently against the deployed site:

| Query | Verified useful result |
|---|---|
| How should I price this? | [Pricing guide](../wiki/guides/price-product.md) |
| How do I select an ICP? | [Customer-selection guide](../wiki/guides/select-customer.md) |
| What should version one include? | [First-version guide](../wiki/guides/first-version.md) |
| Why has growth stalled? | [Growth diagnosis](../wiki/guides/stalled-growth.md) |
| When should I hire? | [Hiring and management guide](../wiki/guides/hire-and-manage.md) |

Browser testing found and resolved reserved-frontmatter rendering, early search initialization, question-mark parsing, and stale browser caching of the search asset. These were repaired and retested before completion.

## Publication evidence

Repository: [kevindrafts/asmartbear-wiki](https://github.com/kevindrafts/asmartbear-wiki), public, branch `main`.

```sh
gh api --method POST repos/kevindrafts/asmartbear-wiki/pages -f build_type=workflow
git commit -m 'Build complete source-linked A Smart Bear wiki'
git push origin main
gh run watch 36734638622 --repo kevindrafts/asmartbear-wiki --exit-status --interval 10
gh run view 36735375705 --repo kevindrafts/asmartbear-wiki --json status,conclusion,url
gh run view 36735658976 --repo kevindrafts/asmartbear-wiki --json status,conclusion,url
```

- Initial complete-content commit: `3b355e6`; [deployment 36734638622](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/36734638622) succeeded.
- Search regression fix: `1761c53`; [deployment 36735375705](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/36735375705) succeeded, including all 22 tests.
- Browser asset versioning: `4203f14`; [deployment 36735658976](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/36735658976) succeeded. All five founder questions passed on this public release.
- This final report and build-status update are published through the same validated workflow. Deployment runs remain visible in [Actions](https://github.com/kevindrafts/asmartbear-wiki/actions).

## Qualifications, not unresolved coverage failures

The publicly reachable off-sitemap essays `growth-asymptote` and `swot` carry anomalous 2030 source dates, preserved with explicit caveats. The `price-low` source omits amounts in its question; the note does not reconstruct them. Nineteen legacy destinations remain deliberately outside longform scope; one additional legacy URL aliases an included article. All 20 checked legacy chains ended in HTTP 200. Robots-excluded JSON and `/ref/` endpoints were never requested.

All bodies, footnotes, extracted table cells, alt text, and captions were read. Diagram meaning and source conflicts are preserved in original commentary; not every decorative image received pixel-level inspection. Multiple articles by one author are not independent corroboration, and third-party research cited by that author was not imported as another corpus. See [coverage](coverage.md) for the complete boundary and exclusion ledger.

## October 17 podcast batch

The counts above describe the original September release. Following the [October essay update](recent-update.md), this batch adds five reviewed Smart Bear Live conversations (episodes 2, 3, 5, 8, and 9). Coverage at that point was **232 notes: 227 articles and mailbags plus five episodes**, with 43 topics, 10 guides, and five paths. Full reading covered 140,079 extracted transcript words including speaker labels and timestamps. Nine transcripts were located; four remain outside this reviewed batch. See [podcast update](podcast-update.md).

The verification commands in the earlier test section were rerun for this batch through the strict build and cache audit. **25 tests passed: 22 Python and three JavaScript.** New synthetic tests cover podcast catalog separation, participant metadata, official transcript URLs, review status, and source identity across timestamps. The full validator reported zero errors. All 22 unique cited timestamps exist in the cached official HTML.

Local browser checks covered the podcast index, E08 source links and dates, search for PainPointy and opening its result, and mobile navigation at 390 × 844. The index and episode note fit the mobile viewport without horizontal page overflow. Transcript wording, speaker labels, and time alignment were not verified against audio; known E05 inconsistencies are documented.

Staged/history review passed with zero findings. Content commit `f18a4ac` was deployed by [run 39059148772](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/39059148772), which independently passed all tests, the validator, and strict build. The deployed-site audit passed **310 HTTP checks: 305 content pages plus five assets**; all 305 content pages are indexed. The live podcast index and a DevriX search leading to E09 were verified in the browser, including source dates, transcript/audio links, and backlinks.

```sh
git commit -m 'Add five reviewed Smart Bear Live conversations and wiki connections'
git push origin main
gh run watch 39059148772 --repo kevindrafts/asmartbear-wiki --exit-status --interval 15
.venv/bin/python -m scripts.check_deployment
```

This evidence update is published through the same validated workflow. Current audit JSON files record the combined article and podcast collection. No source payloads entered Git, the site, or its search index. No scheduled updates were created.

## October 17 podcast completion follow-up

The follow-up adds episodes 1, 4, 6, and 7 after complete reading of 105,088 additional extracted words. Current coverage is **236 notes: 227 articles and mailbags plus all nine listed Smart Bear Live episodes**, totaling 245,167 podcast words including labels and timestamps. Nine topic pages and three guides gain source-linked synthesis. The official episode list was rechecked and still listed nine episodes. See [podcast update](podcast-update.md) for reading and transcript limitations.

All 25 tests, the strict build, and the complete-corpus/cache audit pass with 236 notes and zero errors. All 41 unique cited transcript anchors match the official cached HTML, including 19 for the new episodes. Complete-container extraction checks passed for all four transcripts. Content commit `c29a362` was pushed to `main` and published by [deployment 39063781826](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/39063781826), which independently passed all tests, validation, and the strict build. Staged/history review reported zero findings. The live audit passed **314 HTTP checks: 309 content pages and five assets**, with all 309 pages present in search and zero errors. Browser inspection verified the nine-episode index and E04 note, including publication date, primary-source links, and backlinks. The browser retained an earlier search index immediately after deployment; a direct check confirmed the public index contains the new notes (the asset has a ten-minute cache lifetime). No successful browser search for the new episodes is claimed for this check. The earlier no-schedule statements describe their historical batches; the user has since authorized a weekly Sunday 3 AM America/Chicago task in the local Codex app.


## October 18 weekly update

Added E10 after reading the complete 17,272-word official transcript. Coverage is 237 reviewed sources (227 articles/mailbags and ten podcast episodes). The nine earlier transcripts match their reviewed body hashes. The blog homepage, feed, and sitemap revealed no new article candidates or changed sitemap timestamps; unchanged article bodies were not fetched again. Four topic pages and one guide receive original synthesis. See [podcast update](podcast-update.md) for source links, qualifications, and the external-only capture boundary.

All 25 tests pass (22 Python and three JavaScript). The strict build and complete-corpus/cache validator pass with 237 notes and zero errors. All 51 unique transcript anchors match the cached official HTML, including ten for E10. Content commit `4c46101` was pushed to `main` and published by [deployment 39110088345](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/39110088345), which independently passed tests, validation, and the strict build. Staged/history review reported zero findings. The deployed-site audit passed **315 HTTP checks: 310 content pages plus five assets**, with every content page present in search and zero errors. Browser inspection verified the E10 note, publication date, primary-source links, attribution, backlinks, and readable desktop layout; searching for Mindstamp returned E10 and its connected pages. The final evidence refresh uses the same validated publishing workflow.


## October 25 weekly update

Added E11 (Userlist with Mariya Delano), published October 24, after complete reading of its 15,986-word official transcript. Reread 3,997 words across revised delegation and target-market articles and refreshed their notes, metadata, and review hashes. Six topics and three guides were updated. Coverage is 238 reviewed sources: 227 articles/mailbags and eleven episodes. The ten earlier transcripts are unchanged; blog discovery found no additional article candidates. See [article update log](recent-update.md) and [podcast update](podcast-update.md) for source links and scope qualifications.

All 25 tests pass (22 Python and three JavaScript). The strict build and complete-corpus/cache validator pass with 238 notes and zero errors. All 62 unique transcript anchors match the newly fetched official HTML, including eleven for E11. Staged/history review reported zero findings. Content commit `4d447b7` was pushed to `main` and published by [deployment 40175418115](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/40175418115), which independently passed tests, validation, and the strict build. The deployed-site audit passed **316 HTTP checks: 311 content pages plus five assets**, with all 311 pages present in search and zero errors. Targeted HTTP checks verified the three updated notes' source dates, new commentary, primary-source links, and backlinks; the public search index contains E11 and Userlist. Browser automation was unavailable for this run, so no browser interaction or visual inspection is claimed. The final evidence refresh uses the same validated publishing workflow.


## November 1 weekly update

Added E12 (Post Bridge with Tibo Louis-Lucas), published November 1, after complete reading of its 17,752-word official transcript. Updated four topics and two guides. Coverage is 239 reviewed sources: 227 articles/mailbags and twelve episodes. All eleven earlier transcripts match their reviewed hashes. Homepage, RSS, and sitemap discovery found no new articles or changed timestamps; article bodies were not refetched. See [podcast update](podcast-update.md) and [article update log](recent-update.md) for sources and scope.

All 25 tests pass (22 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 239 notes and zero errors. Staged/history review reported zero findings. Content commit `449f200` was pushed to `main` and published by [deployment 41291565494](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/41291565494), which independently passed tests, validation, and the strict build. The deployed-site audit passed **317 HTTP checks: 312 content pages plus five assets**, with every content page present in search and zero errors. Targeted HTTP checks verified E12's source date, participant attribution, commentary, primary-source link, topic links, and backlinks; the public search index contains E12 and Post Bridge. The final evidence refresh uses the same validated publishing workflow. All 77 unique transcript anchors match current cached official HTML, including fifteen for E12. Browser automation was unavailable for this run, so no browser interaction or visual inspection is claimed. Deployed HTML and search were verified by HTTP.


## November 8 weekly update

Added E13 (Nusii with Ruben Gamez), published November 8, after complete reading of its 14,182-word official transcript. Updated four topics and two guides. Coverage is 240 reviewed sources: 227 articles/mailbags and thirteen episodes. All twelve earlier transcript bodies match their reviewed hashes. Homepage, RSS, and sitemap discovery found no new articles or changed timestamps; article bodies were not refetched. See [podcast update](podcast-update.md) and [article update log](recent-update.md) for sources and scope.

All 25 tests pass (22 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 240 notes and zero errors. Staged/history review reported zero findings. Content commit `596d74d` was pushed to `main` and published by [deployment 42465752970](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/42465752970), which independently passed tests, validation, and the strict build. The deployed-site audit passed **318 HTTP checks: 313 content pages plus five assets**, with every content page present in search and zero errors. Targeted HTTP checks verified E13's source date, participant attribution, commentary, primary-source link, topic links, and backlinks; the public search index contains E13 and Nusii. The final evidence refresh uses the same validated publishing workflow. All 90 unique transcript anchors match current cached official HTML, including thirteen for E13. Browser automation was unavailable for this run, so no browser interaction or visual inspection is claimed. Deployed HTML and search were verified by HTTP.


## November 15 weekly update

Added E14 (Hatchbox with Ben Orenstein), published November 15, after complete reading of its 15,927-word official transcript. Updated four topics and two guides. Coverage is 241 reviewed sources: 227 articles/mailbags and fourteen episodes. All thirteen earlier transcript bodies match their reviewed hashes. Homepage, RSS, and sitemap discovery found no new articles or changed timestamps; article bodies were not refetched. See [podcast update](podcast-update.md) and [article update log](recent-update.md) for sources and scope.

All 25 tests pass (22 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 241 notes and zero errors. Staged/history review reported zero findings. Content commit `ccc32d9` was pushed to `main` and published by [deployment 43697738039](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/43697738039), which independently passed tests, validation, and the strict build. The deployed-site audit passed **319 HTTP checks: 314 content pages plus five assets**, with every content page present in search and zero errors. Targeted HTTP checks verified E14's source date, participant attribution, commentary, primary-source link, topic links, and backlinks; the public search index contains E14 and Hatchbox. The final evidence refresh uses the same validated publishing workflow. All 105 unique transcript anchors match current cached official HTML, including fifteen for E14. Browser automation was unavailable for this run, so no browser interaction or visual inspection is claimed. Deployed HTML and search were verified by HTTP.


## November 22 weekly update

Added E15 (AttractWell with Sam Horn), published November 22, after complete reading of its 14,753-word official transcript. Updated four topics and two guides. Coverage is 242 reviewed sources: 227 articles/mailbags and fifteen episodes. All fourteen earlier transcript bodies match their reviewed hashes. Homepage, RSS, and sitemap discovery found no new articles or changed timestamps; article bodies were not refetched. See [podcast update](podcast-update.md) and [article update log](recent-update.md) for sources and scope.

All 25 tests pass (22 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 242 notes and zero errors. All 120 unique transcript anchors match current cached official HTML, including fifteen for E15. Staged/history review reported zero findings. Content commit `f557b59` was pushed to `main` and published by [deployment 45005957740](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/45005957740), which independently passed tests, validation, and the strict build. The deployed-site audit passed **320 HTTP checks: 315 content pages plus five assets**, with every content page present in search and zero errors. Browser inspection verified E15's readable desktop layout, source date, participant attribution, primary-source link, related topics, and backlinks. Searching for AttractWell returned E15 and the related pages. The final evidence refresh uses the same validated publishing workflow.


## November 29 weekly update

Added E16 (ZenMaid with Mark Abbott), published November 29, after complete reading of its 19,396-word official transcript. Updated four topics and two guides. Coverage is 243 reviewed sources: 227 articles/mailbags and sixteen episodes. All fifteen earlier transcript bodies match their reviewed hashes. Homepage, RSS, and sitemap discovery found no new articles or changed timestamps; article bodies were not refetched. See [podcast update](podcast-update.md) and [article update log](recent-update.md) for sources and scope.

All 25 tests pass (22 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 243 notes and zero errors. All 139 unique transcript anchors match current cached official HTML, including nineteen for E16. Staged/history review reported zero findings. Content commit `76e0cd4` was pushed to `main` and published by [deployment 46245762031](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/46245762031), which independently passed tests, validation, and the strict build. The deployed-site audit passed **321 HTTP checks: 316 content pages plus five assets**, with every content page present in search and zero errors. Browser inspection verified E16's readable desktop layout, source date, participant attribution, primary-source link, related topics, and backlinks. Searching for ZenMaid returned E16 and the related pages. The final evidence refresh uses the same validated publishing workflow.


## December 6 weekly update

Added E17 (Content Snare with David Cristello), published December 6, after complete reading of its 23,497-word official transcript. Updated four topics and two guides. Coverage is 244 reviewed sources: 227 articles/mailbags and seventeen episodes. All sixteen earlier transcript bodies match their reviewed hashes. Homepage, RSS, and sitemap discovery found no new articles or changed timestamps; article bodies were not refetched. See [podcast update](podcast-update.md) and [article update log](recent-update.md) for sources and scope.

All 25 tests pass (22 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 244 notes and zero errors. All 156 unique transcript anchors match current cached official HTML, including seventeen for E17. Staged/history review reported zero findings. Content commit `c87c4b4` was pushed to `main` and published by [deployment 47631490357](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/47631490357), which independently passed tests, validation, and the strict build. The deployed-site audit passed **322 HTTP checks: 317 content pages plus five assets**, with every content page present in search and zero errors. Browser inspection verified E17’s readable desktop layout, source date, participant attribution, primary-source link, related topics, and backlinks. Searching for Content Snare returned E17 and the related pages. The final evidence refresh uses the same validated publishing workflow.

The first validation caught a title-apostrophe mismatch between note metadata and the official catalog title. The metadata was corrected and the complete audit rerun successfully.


## December 13 weekly update

Added two fully read articles—exit strategy (2,839 words) and all 131 founder koans (4,513 words)—plus E18 with Senja (20,042 words). Six topics and three guides receive additions. Coverage is 247 reviewed sources: 229 articles/mailbags and eighteen episodes. All seventeen earlier transcripts are unchanged. The current sitemap has 217 entries; twelve formerly listed mailbags remain in the reviewed collection. Existing article bodies were not refetched. See [article updates](recent-update.md) and [podcast updates](podcast-update.md) for sources, qualifications, and reading evidence.

Added tested support for the distinct koan page structure after the standard extractor correctly rejected it. The synthetic regression test was observed failing before implementation; no source payload entered fixtures or the repository.

All 26 tests pass (23 Python and three JavaScript). The strict site build and complete-corpus, citation, link, and source-cache audits pass with 247 notes and zero errors. All 172 unique transcript anchors and fifteen anchors in the new blog notes match cached official HTML. Staged/history review reported zero findings. Content commit `85f6e0a` was pushed to `main` and published by [deployment 49090960341](https://github.com/kevindrafts/asmartbear-wiki/actions/runs/49090960341), which independently passed all 26 tests, validation, and the strict build. The deployed-site audit passed **325 HTTP checks: 320 content pages plus five assets**, with all 320 pages present in search and zero errors. Browser inspection verified readable desktop layouts, source dates and links, and backlinks on all three new notes; E18 participant attribution and homepage links were correct. Searching for Senja returned E18 and related pages. The final evidence refresh uses the same validated publishing workflow.
