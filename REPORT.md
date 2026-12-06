# PathBridge Wichita: keeping a language model's numbers traceable under a competition clock

*Technical report · Shane Waldrop · December 2026*

## Summary

PathBridge Wichita turns a competition brief and a live JSON API into four published web pages inside a timed block: a business case with a dashboard, a working prototype, an outreach campaign and a hub that links them. It was built for the National AI Prompt Championship (NAIPC); an earlier version took first place in the Oracle (business case) track at the championship's Wichita regional on April 18, 2026.

The design rests on one division of labor. Python fetches the data and computes every figure; the language model writes the prose and cites figures by id instead of typing them. Each built page then counts the numbers a reader sees and states where each one comes from. When the organizers change the data mid-day, the pipeline compares the new data with its morning snapshot, record by record, and every page updates from that one list of changes.

On a full rerun of the Wichita challenge on December 2, 2026, the first block took 10 min 51 s and the curveball update 9 min 15 s. Every marked figure on the three track pages was found in its registry, with none missing. Section 5 lists what the checks still miss.

## 1. The setting

At the championship, teams receive a brief and a JSON API of civic data for one city. The Wichita challenge, "No Wrong Door", asked for a 90-day, $500,000 pilot to help people find the right door into Wichita's homeless services, with $100,000 of it reserved for marketing, trust-building and adoption. The brief names six people the design must serve, among them Maya, 19, who has just left foster care, Denise, a mother of two, and Jordan, a case manager.

The championship has three tracks: the Oracle (a business case), the Architect (a working prototype) and the Muse (an outreach campaign). This pipeline enters all three from the same data. Teams build in a timed block; at a set hour the organizers announce a "curveball" and change the API's data, and the pages must be updated in a shorter second block. Judges score the published pages.

## 2. The problem

Language models write fluent analysis, and they also invent, round and misquote numbers. In a business case that judges score, a wrong number costs more than a missing one, and under a clock nobody can check every figure by hand. The question this pipeline answers is whether every number a reader sees can be traced to its origin (the data, a computation, an outside source or a labeled assumption) automatically, while the pages are being built against a deadline.

## 3. Design: Python counts, the model writes

**Data.** Python fetches every endpoint, keeps the raw payloads and, in the first block, saves a snapshot of all of them. Nothing a model writes is used as a data source.

**The registry.** Every figure a page shows lives in a registry with its value, unit, kind, source or formula, assumption, time window and cohort. There are four kinds, from strongest to weakest: MEASURED (read from the data), DERIVED (computed by Python), EXTERNAL (from an outside source) and MODELED (the model's own estimate). A computed figure takes the kind of its weakest input.

**Citing instead of typing.** The model does not type a figure that Python holds. It writes a token such as `[[es_free_beds]]`, and Python puts in the registered value in the form the page shows. A number the model proposes itself must be written as `[[model:<number>|<what it is>]]`; it is registered as MODELED and shown with that label. Quotes and comparisons have their own tokens, and Python resolves each token or refuses it.

**Checking the built page.** After rendering, an integrity check reads each page the way a person would and classifies every number it finds, for example as from the data, from the curveball announcement, computed by Python, from an outside source, an assumption, not a quantity, or without a source. The page prints the result. A second check maps each deliverable the brief asks for to the page sections that answer it, and holds each of the brief's requirements to a written condition.

**Ranking without the model.** Where the prototype recommends (which shelter bed, program, front door or home suits a given person), a deterministic engine ranks the options from a published table. Gates exclude options and never score them; an option whose gate the data cannot decide is kept out of the ranking and listed "to confirm". Factors score by one of four published forms (yes or no, ratio, inverse, match), and the displayed score is exactly the sum of its displayed parts. Every outcome keeps a trace of the gate, the field and the values that decided it. The model may explain a ranking in prose; its sentences are checked against the trace, and it cannot change the order.

**The curveball as a diff.** In the second block the pipeline fetches every endpoint again and compares each with the morning snapshot, record by record, into one list of changes. Each track updates from that list instead of starting over. For the Oracle and the Muse, the model is shown its first-block work item by item and answers, one line per item, which to keep, replace, remove or add; Python then recomputes every figure of the Oracle's financial model from the new data.

**Working to a clock.** Each block has a deadline (by default an hour for the first and 15 minutes for the second), and every model call must end by it, less the time reserved for the tracks still to run. Each call's output and time budget comes from a table measured on earlier live calls. Replies stream in and are journaled as they arrive. The deliverables and the curveball updates are written as JSON Lines, one object per line, so a reply cut short by the clock or by its token budget still yields every complete line.

**No key on any page.** Each page has a chat assistant. The page sends only a context id and the conversation to a small Cloudflare Worker, which holds the API key as a secret, fetches the page's context file from the page's own site, and refuses it unless the file's SHA-256 equals the id.

## 4. Results

**At the regional.** An earlier version of this pipeline took first place in the Oracle track at the National AI Prompt Championship's Wichita regional on April 18, 2026.

**A full rerun.** On December 2, 2026 the version in this repository ran the Wichita challenge again on the recorded challenge data, replayed locally, with live calls to Claude (claude-opus-5-5). The first block took 10 min 51 s with six model calls, and the second took 9 min 15 s with three. Every call finished normally, and none used more output than planned. The largest, the Oracle's main analysis, used 38,867 of its 64,871 planned output tokens in 349 s of a planned 586 s. One short call, the Architect's explanation of its rankings, took 22 s against a plan of 17 s, still inside its block.

**What the curveball changed.** The diff found 10 changed records in the shelter inventory and, in the system status, 3 alerts added, 1 removed and 1 changed, with the system's status going from "strained" to "emergency"; five endpoints were unchanged. Free beds across the ten facilities fell from 55 to 43, and in the four emergency-type shelters from 17 to 8. The Oracle's update reviewed 104 of its first-block items: 70 kept, 32 updated, 1 updated in part and 1 not applied (the first-block version stands, and the page says so), and it added 7. The Muse's update reviewed 29: 13 kept and 16 updated, with 5 added, 3 of them crisis posts.

**Coverage.** All 21 deliverables the brief asks for map to page sections (9 on the Oracle, 6 on the Architect, 6 on the Muse), and each of the brief's six named people has a section built for them. Of the brief's 33 requirements, 24 meet their written conditions, 5 need a person's review and 4 fail (Section 5).

**Where the numbers come from.** Every marked figure on the Oracle page (1,011), the Architect page (112) and the Muse page (164) was found in its registry, with none missing. Each page also prints its own count of the numbers a reader sees:

- Oracle: of 290 quantities in the model's prose, 188 come from the data, the brief or Python's computation and 5 from outside sources; 89 are the model's own labeled assumptions, and 8 have no link.
- Architect: of 269 numbers, 99 come from the data, 10 from the curveball announcement and 50 from Python's computation; 91 are the program's own design, and 19 are not quantities.
- Muse: of 443 numbers, 106 come from the data, 1 from the announcement and 100 from Python's computation; 45 are the writer's assumptions, 3 the program's design and 2 a scenario's starting point; for 10 the sources disagree, for 31 no source was found, and 145 are not quantities.
- Hub: of 88 numbers, 12 come from the data, 1 from the announcement and 66 from Python's computation; 7 are the writer's assumptions, and 2 are not quantities.

The live pages are listed in the [README](README.md#see-it-live).

## 5. Limitations

- **Two calls can write one number.** Two of the Muse page's deliverable cards give costs that differ from the page's own budget split: the youth outreach kit ($30,000 on its card, $25,000 in the split) and the anti-stigma campaign ($20,000 and $15,000). Two model calls write the same quantity, and nothing yet compares them.
- **Some numbers have no source.** The Muse page reports 31 numbers with no source found and 10 where sources disagree. The page shows them; the pipeline does not resolve them.
- **The requirement checks are mechanical.** Each written condition checks the page's structure or words: that a section exists, a table's columns, the languages present, or named words in one sentence. Four fail: the Oracle's prioritization names Maya and Denise but in no sentence with the needs they state (Maya's ID, health coverage and school; the doors Denise is choosing between), and the Architect's case-manager dashboard neither names Jordan nor mentions the doors, phone calls or spreadsheets of Jordan's quote. A condition can also pass a sentence that uses the right words without meeting the need.
- **Assumptions are labeled, not verified.** The model's own assumptions (89 of the Oracle's 290 quantities) are labeled on the page, but nothing checks them against outside data.
- **Recorded data.** Apart from the regional itself, the pipeline has been measured only on recorded data from the challenges it was developed against (Wichita, Kansas City and Chicago).
- **The full test suites are private.** The acceptance and regression suites ran in a separate build environment; this repository holds each harness's local tests.

## 6. How it was built

The pipeline was built by Shane Waldrop working with Claude (Anthropic) in iterative build-and-test rounds between September and December 2026. Each round began from what the last live run showed, fixed each fault at its cause, and was tested on recorded data before a live run on the author's machine, whose records were then read against what the round expected. The code is about 42,500 lines: the four harnesses and the pipeline in Python, three shared modules (the registry with its integrity check, the requirements contract with its coverage check, and the ranking engine, with a JavaScript copy of the engine for the browser), the four page templates and the Worker.

## 7. Next steps

- Compare every quantity that two calls write; the Muse's cost mismatch is the first case.
- Check labeled assumptions against an outside source where one exists.
- Measure the pipeline on unseen briefs with a sealed curveball.
