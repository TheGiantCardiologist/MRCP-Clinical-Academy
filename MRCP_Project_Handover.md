# MRCP Clinical Academy | Project handover and independent review

**25 December 2026 · Part 1, Part 2 Written and PACES · Educational drafts**

The application is intended to take a doctor from understanding a mechanism to interpreting clinical evidence and then examining and presenting a patient. The same material should support different tasks at each stage. A visual field example might ask for pathway localisation in Part 1, interpretation of additional investigations in Part 2, and a demonstration of confrontation followed by a concise presentation in PACES.

**The most important review decision is which build to open.** The combined app holds the PACES experience and an older written course. Fourteen newer Part 1 readers and the Part 2 v11 reader live alongside it. Reviewing only the combined home page will miss most of the written teaching. The launch page is a directory for this review. It does not synchronise progress or combine the banks.

## 1. Open the review

Extract the entire archive first. Start with [START_HERE.html](START_HERE.html) in a fresh browser profile. For a consistent test origin, run the following from the directory containing that file and visit [the local review desk](http://127.0.0.1:8765/START_HERE.html).

```sh
python -m http.server 8765 --bind 127.0.0.1
```

Use a fixed port for repeat visits. Export trial progress before switching profiles, file locations or origins. Keep the master audio, transcripts and scripts in place. The standalone readers can also be opened directly. Browser policies on local files can change how embedded frames, downloads and storage behave. Record which method you used.

| Review target | Preferred entry | What it contains |
|---|---|---|
| Part 1 teaching | [Specialty folders](part1/specialties/) and [lesson index](Lesson_index.csv) | 14 readers, 327 indexed lessons, subject-specific diagrams and laboratories |
| Part 1 assessment | [Focused authoring data](master/content/part1/) and [comparison](Part1_bank_comparison.csv) | 869 distinct focused IDs, with differences from the generated bank |
| Part 2 Written | [v11 reader](part2/v11/MRCP_Part2_v11.html) and [course data](part2/v11/content/course.json) | 12 of 16 subject drafts, 234 lessons, 468 worked cases, 936 recall prompts, 288 questions, 46 lab environments and 244 starting states |
| PACES | [Master](master/dist/index.html) → PACES, [case index](PACES_index.csv) | 70 encounters, 210 questions with model responses, recordings and scripts |
| Visual benchmark | [Eye examination](part2/v11/Ophthalmoscopy_Review.html) and [visual standard](part2/v11/MRCP_Clinical_Visual_Standard.md) | Photographic inspection, simulated optics, field testing and the intended standard for future clinical evidence |
| Historical comparison | [Part 2 v7](part2/v7/) and [alternate renal branch](part2/alternate-renal-v3-2/) | Retained for comparison only. Never sum these with v11 |

Use [PROJECT_SPEC.md](PROJECT_SPEC.md) and [QUALITY_STANDARD.md](QUALITY_STANDARD.md) for product intent. The local specialty handovers explain their individual limitations. Earlier dates, task lists, working paths and references to other chats inside those documents describe the original builds. This document sets the order for the current review.

## 2. First review session

1. **Start with an observable learning task.** In Part 1 cardiology, find a bundle branch block lesson, record a bookmark and note, then open the linked Vector Lab. Check the initial rhythm, lead and activation sequence. Switch theme, leave the model and verify the lesson and note survive. Repeat with a lesson offering reference anatomy only.
2. **Test a calculation.** In respiratory medicine, try a ventilation–perfusion example and change one variable at a time. Test zero flow, reset, missing input and a unit change. Check whether text, plot, units and bounds agree. Revisit the lesson after reload.
3. **Follow an investigation into a decision.** In Part 2 Neurology open lesson 01, then 16 and 18. Inspect the field encounter, place measurement cursors and compare the post-exercise trace. Commit to an answer before revealing labels. Record whether any title, caption or default selection gives away the diagnosis.
4. **Compare tutor and timed behaviour.** Answer one item, leave an item blank, resume a timed session after reload, submit and inspect the explanations. Record any early answer disclosure and whether timing survives interruption. Change the sitting and check the coverage display.
5. **Rehearse PACES-001 with a partner.** One reviewer should see only candidate instructions. The partner should use the findings and marking prompts. Compare the presentation, audio chapters, timed captions and additional history. Repeat with a communication case and a consultation to test the different clocks.
6. **Try recovery.** Export synthetic progress, import into a clean profile, and compare IDs, notes, completion, bookmarks and assessment state. Test a damaged copy separately. A safe failure should leave existing progress intact.

## 3. Shared educational and interface design

The cardiology reader with its integrated H27 lab sets the minimum standard for depth and interaction. The later ophthalmology prototype sets the standard for examining clinical evidence. Both are needed. A polished anatomical model can explain a mechanism without establishing that a learner can recognise the real sign.

| Area | Design requirement | How to judge it |
|---|---|---|
| Navigation | Course → specialty → topic → lesson → relevant visual state → return | Restore the originating lesson and scroll position. Deep links and browser Back should agree. An unsupported state should be clearly identified |
| Teaching | Objectives, mechanism, discriminating clinical features, investigation limits, a comparison, worked reasoning, retrieval and common pitfalls | The learner can explain why the nearest alternative fails. Do not score a recall reveal as an unseen assessment |
| Reading | Search, subject filters, related lessons, readable tables, enlarged diagrams and print where supported | Check long labels, narrow displays, keyboard focus, zoom and answers in print. Record differences between readers |
| Appearance | Light, Dark and System with retained preference | Check embedded controls as well as text. White diagram canvases and dark signal plots may retain deliberate palettes. Never rely solely on colour |
| Models | Choose rotatable anatomy, motion, measured plots or functional 2D according to the task | Test pause, step, replay, reset, labels, reference comparison and return where offered. Check that leaving stops background animation |
| Assessment | Commit before feedback, explain every alternative, preserve the identifying clinical cue | Test option rotation, hidden feedback, keyboard use, blank answers, interrupted timers and final review |
| Learner record | Local completion, notes, bookmarks and assessment history with backup where implemented | Distinguish shared appearance from exam-specific state. Test export, restoration, invalid imports and duplicate IDs |
| Accessibility | A meaningful alternative to movement, sound, colour and pointer-only input | Test focus order, focus return, reduced motion, 200% zoom, captions, touch targets and screen-reader names |

These are acceptance criteria across the product. Feature parity remains to be demonstrated. For example, the standalone readers offer later appearance and visual controls that the older master may lack.

## 4. Part 1 | Teaching and visual design

The [lesson index](Lesson_index.csv) gives every saved lesson ID, title and entry file. The 327 Part 1 rows come from the specialty coverage tables. Most later lessons follow three objectives, four teaching sections, a five-row comparison, two worked examples, four recall prompts, pitfalls, scoped references and links. Earlier layouts vary. Preserve depth and reasoning when unifying presentation.

| Specialty | Lessons | What to inspect in the visual environment |
|---|---:|---|
| Cardiology | 32 | 32 diagrams, physiology exercises, H27 heart, vectors, conduction, close-ups, scar, VT, VF, ectopy and selected channelopathies. Check exact and reference-only routes separately |
| Clinical pharmacology | 20 | 12 environments covering drug journey, exposure, elimination, loading, maintenance, receptors and interaction. Inspect concentration units and assumptions |
| Clinical sciences | 24 | 14 environments linking transport, cell processes, anatomy, metabolism, fluids and inference. Test whether changing inputs changes the explanation as well as the plot |
| Dermatology | 20 | Ten Skin Lab environments link layers, barrier, turnover, vascular change and tissue separation to morphology. Ask what remains impossible to assess without photographs |
| Endocrinology | 30 | 13 functional scenes and 60 configurations. Trace feedback, receptor effects and dynamic testing from baseline through perturbation |
| Gastroenterology and hepatology | 32 | Nine scenes and 40 presets. Follow anatomy, localisation, digestion and portal circulation. Distinguish a functional diagram from endoscopic or histological evidence |
| Geriatric medicine | 12 | Eight environments including reserve, frailty, comprehensive assessment, cognition and discharge planning. Check that changes in function and support influence decisions |
| Medical ophthalmology | 20 | Nine environments covering optics, afferent responses, pathways, surface, aqueous flow, retina, motility, systemic disease and synthesis. The Part 1 diagrams predate the photographic benchmark |
| Neurology | 32 | Eleven environments and 59 presets. Test lesion side, pathway crossing and examination findings. Compare the later Part 2 investigation controls |
| Oncology | 16 | Ten environments and 17 contexts. Inspect staging, selection, treatment effects, immune mechanisms and emergency patterns. Preserve uncertainty and time dependence |
| Palliative medicine | 17 | Nine environments including pain, exposure, breathlessness, gut, cognition, reserve, comfort and planning. Separate illustrative models from prescribing instructions |
| Psychiatry | 18 | Eleven environments including assessment, mood, psychosis, trauma, dependence, sleep, development and planning. Inspect language, capacity and jurisdiction assumptions |
| Renal medicine | 30 | Twelve foundation lessons plus 18 disease lessons. Six foundation and seven disease environments, 44 presets. Test filtration, transport, concentration, electrolytes and acid–base units |
| Respiratory medicine | 24 | Seven scenes and 25 presets. Rotate anatomy, compare mechanics and spirometry, vary gas exchange and regional flow, examine pleura and check blood gas inputs |

**Outstanding coverage.** Infectious diseases, haematology and rheumatology have question material in the focused source. No equivalent standalone reader was located for these three. Audit objectives against the target syllabus before calling any subject complete. A subject heading or a question count alone cannot establish teaching coverage.

### Cardiology integration

Read [Vector Lab integration](part1/specialties/cardiology/Vector_Lab_Integration.md). The source retains the original H27 HTML and the adapted version in the vector-lab directory. The native Three.js renderer, BodyParts3D-derived anatomy, cutaways, conduction overlays, ECG clock and microscopic views have their own provenance. H27 is the embedded baseline. Later ECGCodex builds are outside this handover.

Review the lesson mapping in `content/vector_lesson_links.json` inside cardiology. Guided comparison is limited to sinus rhythm, RBBB and LBBB. A normal reference view must remain labelled as such. Check child-frame initialisation, sender validation, the `mrcp-vector-theme` message, orbit and wall controls, synchronisation, touch interaction, GPU fallback and return from full-screen mode. Check the retained attribution before redistributing a modified viewer.

### Written bank and paper assembly

The generated [summary](master/dist/part1-summary.json) records 819 Part 1 questions including 789 focused items and 30 earlier questions. The combined written JSON contains another 30 older Part 2 items. The five focused source JSON files contain 869 unique IDs with five options each. Comparing these IDs against the built written JSON gives the following result.

| Audit result | Count | Review action |
|---|---:|---|
| Focused IDs missing from the build | 80 | Reconcile 44 respiratory, 35 rheumatology and one renal item before regenerating |
| Shared IDs with changed stems | 22 | Compare answer, rationale, objective and eligibility of prior saved attempts |
| Shared IDs with matching stems | 767 | Compare remaining fields. Matching wording does not establish identical keys or explanations |

[Part1_bank_comparison.csv](Part1_bank_comparison.csv) contains both stems for each focused ID. Existing questions use a single best answer, one close competitor, two plausible alternatives and one clearly weaker related option. The [authoring contract](master/content/part1/CONTRACT.md) specifies aligned explanations, a discriminator, objective, difficulty and source keys. Earlier planning also described six options. Retain the five-option implementation for review and record the format decision before any conversion.

The intended ten 100-question practice papers would form five pairs. The generated summary records **zero ready papers**. Even if all 869 focused questions survived review, that pool alone would be 131 short of 1,000 distinct slots. This is a lower bound before exclusions, blueprint balancing or reserving questions for unseen tests. Check the earlier 30 separately for overlaps. Do not count worked examples, recall prompts or repeated variants as new questions.

## 5. Part 2 Written | Clinical reasoning and assessment

The current checkpoint is **0.11.0-review, 23 December 2026**. Its course JSON is the most useful first file for an agent. It contains lessons, questions, specialty allocations, module definitions, references and review limits. Each lesson has objectives, sections, comparison data, cases, recall, lab routing and references. Each question links to a lesson and stores options, answer, discriminator, sources and any visual requirement.

### What is available

Each review module has 24 original five-option questions. The last two numerical columns reproduce the allocations stored in this reader for sittings through 2027.2 and from 2027.3. They are planning data and require confirmation against the examination authority before release. Neither column represents the number of questions actually authored.

| Specialty | Lessons | Investigation environments or outstanding work | Earlier | Revised |
|---|---:|---|---:|---:|
| Cardiology | 18 | ECG, haemodynamics, shunts | 19 | 20 |
| Respiratory | 16 | Gas exchange, lung function, pleura | 19 | 20 |
| Renal | 20 | Filtration, nephron, renal chemistry, urine patterns | 19 | 20 |
| Gastroenterology and hepatology | 20 | Biliary system, chemistry, gut wall, portal circulation | 19 | 20 |
| Endocrinology and diabetes | 20 | Dynamic testing, hormonal axes, metabolism, mineral and gonadal physiology | 19 | 20 |
| Haematology | 20 | Blood film, blood results, haemostasis, marrow | 9 | 10 |
| Infectious diseases | 20 | Diagnostic calculations, host, pathogenesis, microbiology | 19 | 16 |
| Clinical pharmacology | 20 | Kinetics, medication risk, receptors, trial interpretation | 18 | 12 |
| Dermatology | 20 | Skin depth, immune mechanisms, morphology and reasoning | 9 | 10 |
| Geriatric medicine | 20 | Cognition, mobility, planning, physiological reserve | 9 | 10 |
| Medical ophthalmology | 20 | Fields, pupils, retina and ocular surface | 3 | 4 |
| Neurology | 20 | Acute presentations, eye examination, motor studies and repetitive stimulation | 17 | 16 |
| Oncology | — | Planned next | 6 | 6 |
| Palliative and end-of-life care | — | Planned | 3 | 4 |
| Psychiatry | — | Planned | 3 | 2 |
| Rheumatology | — | Planned | 9 | 10 |

The tutor and timed modes draw on the same material. A 24-item timed block runs for 43 minutes and 12 seconds. Prior tutor exposure matters when interpreting a result. Keep marks formative and show unavailable coverage honestly. A complete mock needs a separate, unseen pool and an explicit sampling policy. Test that an active assessment cannot accidentally be replaced and verify what happens after sleep, expiry and a second browser tab.

### Neurology and clinical evidence

The latest addition comprises P2-NU01–20 and P2-NU-Q01–24. [Neurophysiology.html](part2/v11/Neurophysiology.html) contains ten synthetic studies with cursors, gain, labels, reference overlays and feedback. Check measurement units, cursor order, offset, invalid readings and whether gain affects only presentation. Eleven acute encounters use staged fictional findings and reports. The package does not supply corresponding original patient scans, gait videos or eye movement recordings.

The photographic viewer contains five credited images, simulated optics and confrontation. In the field example, test each eye separately and compare the side of missed targets with the explanatory pathway. Review the distinction between patient experience, retinal appearance and the schematic field summary. Formal instrument perimetry is outstanding. Check the image credits even when the viewer is opened from a lesson or exported.

### Extending the reader

Freeze the v11 course, app, shell and labs as a matched set before adding Oncology. The current authoring pipeline takes frozen v10 inputs and adds Neurology. Running it after hand-editing the generated course can discard changes. Inspect [README](part2/v11/README.md), then review `author.py`, `lessons.txt`, `compare.txt`, `items.txt`, `refs.json`, `acute.txt`, `neurolabs.js` and `controller.js`. In the unrotated author input the first choice is correct. Verify the final answer index and each explanation after rotation. Compare the alternate renal branch by objective, source and clinical decision before adopting anything from it.

## 6. PACES | Encounter design, timing and media

Use the PACES library in the master. The [case data](master/dist/cases.json) and [additional history and marking material](master/content/expansion/paces-enrichment.json) each cover 70 IDs. The latter is separate from the original audio. Review both before deciding whether information is absent from a case or simply unavailable in a particular view.

| Cases | Group | Station mapping in this build | Clock in this build |
|---|---|---|---|
| 001–012 | Cardiovascular | 3 | 6 minutes examination, 4 minutes of discussion |
| 013–024 | Respiratory | 1 | 6 + 4 minutes |
| 025–036 | Neurological | 3 | 6 + 4 minutes |
| 037–046 | Abdominal | 4 | 6 + 4 minutes |
| 047–060 | Consultation | 2 or 5 | 15 minutes interaction, warning at minute 13, then 5 minutes discussion |
| 061–070 | Communication | 1 or 4 | 10 minutes conversation. Three additional teaching questions sit outside the encounter |

These timings document software behaviour. Review the mapping and any future changes against the regulations for the target sitting. A case recording compresses teaching into a short rehearsal and does not set the station duration.

### Four ways to use one case

- **Learn.** Read the referral or instruction, plan a systematic examination and identify the targeted manoeuvres. Compare supplied positive findings and relevant negatives. Present a coherent impression, prioritise alternatives, select investigations and explain management and follow-up.
- **Candidate.** Start with the task and the clock. Check that the case title, search result, navigation, labels and audio controls do not disclose the answer before an attempt. The candidate should be able to pause for a real examination and return for questioning.
- **Partner or examiner.** Use the role brief, patient concern, findings, examiner anchors, checklists and skill ratings. Distinguish what the candidate must ask, demonstrate or volunteer. Inspect the additional history, focused technique, critical errors, differential reasoning and follow-up for contradictions or premature disclosure.
- **Audio and script.** Compare examiner, candidate and narrator roles, pause cues, transcript and three exemplar answers. Test play, seek, download and reading without sound. Flag mispronounced abbreviations, units, eponyms and drug names with a timestamp.

[The case index](PACES_index.csv) links each ID to its MP3, readable Markdown and timed WebVTT file. The full set runs approximately **136 minutes 28 seconds**. The voices are synthetic. The stock roles in the original build are awb, slt and rms. The audio records the original core scenarios. Changes to later history should not be inferred from an unchanged recording. The consolidated [script book](PACES_70_Cases_and_Audio_Scripts.md) is useful for editorial review. Resolve discrepancies against the per-case source and its associated recording.

### Further work

Test PACES-001, PACES-013, PACES-025, PACES-037, PACES-047 and PACES-061 as a minimum cross-section. Then inspect all cases for unsafe omissions, believable findings, patient concerns and marking consistency. Determine whether each extra history item appears at the right point in the interaction. Build a change log tying case version, script version and audio checksum together. Preserve the original recordings during review.

Prioritise examination technique and actual evidence of signs. Future teaching could pair a manoeuvre with a normal comparator, an abnormal finding and an explanation. Examples include synchronised pulse and auscultation, respiratory movement, eye movements, tremor, gait and coordination. These are proposed assets. The spoken rehearsals do not contain a clinical sound library. Skill ratings remain formative.

## 7. Visual and media specification across courses

A learner should first encounter the evidence without labels. Allow inspection, record the finding, then reveal the reference comparison and mechanism. Tutorials can permit free exploration. Assessment views must preserve an unprompted first attempt. Keep the underlying image accessible after revealing feedback.

| Evidence | Required behaviour and review criteria |
|---|---|
| Ophthalmoscopy | Select an eye, align, focus and pan within a restricted view. Keep disc, vessels and fovea registered. Distinguish a limited examination from a normal result |
| Visual fields and pupils | Preserve laterality, fixation and separate eye responses. Provide reference and challenge states. Keep simulated patient responses distinct from testing the user |
| OCT and radiology | Where source series exist, retain acquisition line, slice order, plane, scale, orientation and sequence. Only provide windowing where the source supports it |
| ECG, echocardiography and heart sounds | Preserve calibration, lead identity, labels and cycle timing. Check synchronisation during pause, slow replay and restart |
| Skin, joints and general signs | Require suitable lighting, colour, distribution, scale, wider context and representative variation in skin tone and age |
| Blood films, urine and tissue | Document stain, specimen, magnification and sampling limits. Use several fields when one view is insufficient |
| Neurological movement | Show examiner position and direction of movement. Offer normal comparison, replay and slow motion with reliable laterality |
| Communication and function | Use acted or consented material. Avoid cueing a diagnosis by appearance. Assess observed behaviour and the response to the patient's concern |

For each future asset record origin, creator, permission or licence, attribution, permitted adaptations, consent status where applicable, orientation, intended lesson, clinical reviewer and review date. Preserve the supplied credits for the cardiac model, renderer and photographs. No additional redistribution licence is granted by this package. Reference books, third-party question collections, personal progress exports, credentials and hosting configuration are excluded.

## 8. Architecture, progress and integration

The master is a static HTML, CSS and JavaScript application. Inspect [index.html](master/dist/index.html), [app.js](master/dist/app.js), [part1.js](master/dist/part1.js) and the generated data bundle. Human-readable JSON provides a convenient audit surface. Browser behaviour must also be checked against the data actually loaded at runtime. Editing a JSON export alone may leave the embedded copy unchanged.

| Component | Persistence | Migration requirement |
|---|---|---|
| Master | `clinical-academy.mrcp.v1` | Preserve schema, bookmarks, reviewed cases, checks, ratings, notes, answers, lessons and quiz state. Inspect the Part 1 extensions before changing paper handling |
| Part 1 readers | Individual subject keys such as `mrcp-p1-cardiology-v1`, `mrcp-p1-gastro-v1` and `mrcp-p1-endocrine-v1` | Discover the actual keys from each reader. Do not derive every key from the folder name |
| Part 2 | `mrcp-p2-v1` | Preserve lesson position, completion, notes, bookmarks, answers, sitting and one active assessment |
| Shared theme | `mrcp-ui-theme-v1` | Retain the preference and compute the effective palette independently of educational records |

**Proposed integration order**

1. Take read-only snapshots of the hosted source, standalone inputs and generated outputs. Compare paths, IDs, content and checksums. Preserve the previous build for rollback.
2. Establish a crosswalk of exam, specialty, record type, stable ID and content revision. In particular, distinguish the same objective at different examination levels. Resolve the 22 changed stems before attaching previous scores to revised material.
3. Create a reversible import with dry-run counts. Preserve unknown IDs in an export, report conflicts, and test both duplicate imports and interrupted writes. Never silently replace a newer note with an older backup.
4. Integrate one vertical section first. Cardiology exercises the reader, embedded renderer, theme bridge, assessment, backup and return route. Compare with respiratory and renal workflows before generalising.
5. Attach the Part 2 reader with its own assessment session and sitting selection. Retain the 244 starting states and add regression cases for invalid routes and expired timers.
6. Integrate the PACES enrichment by case ID. Test role separation before exposing partner-only material. Version scripts and recordings independently.
7. Retire duplicate navigation only when a learner can start, leave, resume and restore all three sections. Keep a tested rollback until the migration has been verified.

## 9. Reproduction and verification

Work in a disposable copy. Historical scripts may write generated files, create archives or reference earlier Windows directories. Read the relevant README before running them. The initial review needs no rebuild, cloud account or installation of the application.

### Current checks

- The 18 December migration inventory matched all 843 original entries before packaging. The review export adds v11 and review materials, omits internal project administration and hosting configuration, and removes internal file or site identifiers from selected text. Use the new manifest for this export. Older hashes refer to earlier inputs.
- All 14 Part 1 coverage tables were indexed. Sixteen Node verification scripts completed successfully in disposable copies, including the cardiology reader and bridge and both renal checks.
- Part 2 v11 passed all 15 static check groups under Node 24.24.0. These include earlier content retention, keys and links, both allocations, laboratory routing and figure consistency. The prior Edge report in [browser-results.json](part2/v11/browser-results.json) records earlier browser work. The current environment lacked the Chromium executable, so no fresh browser rendering, WebGL, accessibility or physical device result is claimed.
- Each of the 70 MP3s matched its case SHA-256. Each case has three question/answer entries and a corresponding WebVTT header. File integrity cannot establish intelligibility, caption alignment or clinical validity.

Run the included inventory check from the extracted root with `python verify_review.py`. Inspect [Part 1 test records](Part1_checks.txt) and [Part 2 static results](part2/v11/static-results.json). For selected repeat checks use these commands in a copy.

```sh
(cd part1/specialties/cardiology && node scripts/verify_reader.cjs && node scripts/verify_vector_bridge.cjs)
(cd part1/specialties/medical-ophthalmology && node verify.cjs)
(cd part2/v11 && node verify.cjs)
```

For the full v11 rebuild use the documented Python 3.13 and Node 26 environment, with Edge or a compatible Chromium executable configured through CHROME. In `part2/v11`, the documented sequence is `python author.py`, `python build.py`, `node verify.cjs`, `node browser-check.cjs`, `python check_exports.py`, then `python package.py`. Compare regenerated IDs, question keys and lab states before accepting output. The master has separate [build scripts](master/scripts/) and an earlier [README](master/README.md). Resolve source drift before regenerating the master. Do not replace existing audio during a review.

### Hosting and distribution

The connected MRCP Clinical Academy Site reported version 1, updated 30 November 2026. The preserved master comes from the later a1bdac5 source export. No parity between the live site and the review set is assumed. The later standalone readers were prepared independently. The owner can inspect the MRCP Clinical Academy project in Sites and compare its current version with the master before integration. This review requires no dashboard credentials. No deployment, domain change or payment setup forms part of this export.

For a GitHub review, use the repository or a pinned commit with read-only access. Download the complete package and extract it if the agent sees only an archive. GitHub's source preview is suitable for reading files. Use the local launch page for interaction. If only this Markdown is available, the reviewer can assess the design brief but cannot verify implementation. Record the commit or archive digest in the report. Do not send the owner's login or tokens to another reviewer.

## 10. Brief for the reviewing AI agent

> Review MRCP Clinical Academy as an independent UK postgraduate education product. Work read-only in an isolated copy. Start with MRCP_Project_Handover.md and run the provided integrity check. Identify the exact version and files inspected. Use the specialty readers for Part 1, v11 for Part 2 and the master plus enrichment for PACES. Inspect source and generated behaviour separately. Treat historical reports as evidence of earlier work only. Do not deploy, change repository settings, regenerate media or use real learner data.
>
> Reproduce the Part 1 ID and stem comparison. Check answer keys, distractor logic, clinical discriminators, duplicated decisions and source traceability. Audit Part 2 sitting allocations, coverage, item exposure, timing and investigation controls. Trace PACES from candidate instruction through partner history, signs, presentation, marking, audio and follow-up. Test failed imports, keyboard navigation, touch layouts, reduced motion, zoom and restoration after reload. Report unsupported claims and missing evidence explicitly. For any proposed clinical correction provide a current primary UK source, access date and exact section for clinician adjudication.
>
> Return an executive summary, reproducible issue register, coverage matrix, clinical review queue and ordered remediation plan. Distinguish defects directly observed from inferred risks and untested features. Do not assign a clinical approval, exam pass probability or release date.

## 11. What the reviewer should return

| Field | Required detail |
|---|---|
| Identity | Finding ID, course, specialty, record ID, file and function or visible control |
| Evidence | Version, platform, viewport, initial state, precise steps, expected and actual behaviour, screenshot or timestamp if useful |
| Impact | Who is affected, how often and whether a learner could acquire a wrong clinical rule or lose progress |
| Priority | Critical for a potentially harmful teaching error, answer exposure compromising an assessment or data loss. High for broken core learning or inaccessible tasks. Medium for substantial friction. Low for polish |
| Resolution | Smallest proposed correction, owner, relevant source, regression test and remaining uncertainty |

Separate clinical review from engineering and editorial findings. A useful first report identifies the five problems most likely to change a learner's decision, demonstrates one complete journey in each course and lists the parts the reviewer could not run. A successful static check should never close a clinical finding.

**Release decisions still open** include the final Part 1 option convention, independent question reservation, remaining specialty work, visual evidence acquisition, prescribing and clinical review, psychometric evaluation, accessibility and device tests, media rights, progress migration and commercial distribution. The Windows installer, licensing and payment system are outside the supplied review build. USMLE is a separate project.
