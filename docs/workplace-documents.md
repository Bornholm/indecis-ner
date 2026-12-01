# Workplace documents

[`GUIDELINES.md`](../GUIDELINES.md) adapts TAB's rules to French workplace documents: every natural person is protected, and a third Spans question, `sensitive`, flags the special categories of articles 9 and 10 GDPR (health, union, beliefs, politics, origin, sexuality, offences). `synth` writes documents labeled by construction from templates (`synth/templates`), reusing go-anon's value generators for identities, organisations, addresses and identifiers: payslip, employment contract, prescription, sick note, absence email, disciplinary letter, appraisal, staff representative's email, and, kept for testing only, fitness certificate and work certificate.

`runs/work-a8m` trains the three questions on TAB, its 195 French rulings and 2,000 synthetic documents (`-task work`, about 1h45). Masking, int8, any decision (`compare -question mask -merge`):

| Synthetic test, 200 documents | Exact recall | Precision | Lenient recall |
| --- | --- | --- | --- |
| Templates seen in training, TAB model | 0.569 | 0.344 | 0.918 |
| Templates seen in training, work model | 0.999 | 0.998 | 1.000 |
| Templates never seen, TAB model | 0.527 | 0.310 | 0.880 |
| Templates never seen, work model | 0.850 | 0.514 | 0.985 |

- On seen templates the model has learned the templates: that score measures memory, not generalization.
- On the two unseen templates, nearly every passage to mask is touched (0.985). Most exact misses are conventions, not leaks: "Mme Martin Chloé (Née Marchand)" masked as two passages, a company name masked without its legal form, a home address marked QUASI where the guidelines say DIRECT. The lost precision is partly masks the guidelines do not ask for (the employer's address and SIRET, "Médecin du travail"), partly noise (a lone "(", "Apte").
- Special categories do not generalize: on unseen templates, HEALTH recall is 0.27 for 0.08 precision. The template lists are too small for the model to learn what a health datum is rather than which ones exist.
- TAB is not hurt: at a bias of 3 (the synthetic dev set changed the calibration), English test recall 0.931, quasi 0.922, precision 0.785; French quasi 0.909, precision 0.738, as without the synthetic documents.

## Documents in prose

Templates give structure, not language. `prose` has Claude Sonnet write documents in prose (emails, appraisal and meeting reports, letters, notes, chat threads), its labels inline with markers ⟦TYPE/MASK/SENSITIVE⟧…⟦/⟧ following `GUIDELINES.md`, from a scenario (`synth/scenarios.tsv`) and a cast drawn by go-anon's generators so that names do not repeat. Pi (minimax) then checks the labels. The 10 test scenarios are genres absent from the 40 training ones: accident inquiry, harassment report, settlement agreement, testimony for an employment tribunal, social aid committee...

388 of 400 training documents and 98 of 100 test documents came back with well-formed markers (a second pass retried the malformed ones). Pi changed no masking decision on 240 and 56 of them; its remarks are in `data/prose/*_review.jsonl`.

`runs/work-prose` adds the 388 training documents to `runs/work-a8m`'s data. Masking, any decision, int8, on the 98 test documents. Lenient: a passage counts as found if a mask overlaps it, and a mask counts as right if it overlaps a labeled passage.

| Prose test, 98 documents, bias 2 | Lenient recall | Lenient precision | Exact recall | Exact precision |
| --- | --- | --- | --- | --- |
| work-a8m (TAB, templates) | 0.875 | 0.696 | 0.657 | 0.481 |
| work-prose (+ prose) | 0.957 | 0.782 | 0.745 | 0.574 |

On the 56 documents Pi agreed with, the scores are the same within a point.

| Special categories, prose test | Labeled | Lenient recall | Lenient precision |
| --- | --- | --- | --- |
| HEALTH, work-a8m | 132 | 0.765 | 0.349 |
| HEALTH, work-prose | 132 | 0.712 | 0.717 |
| UNION, work-prose | 17 | 0.706 | 0.923 |
| BELIEF, work-prose | 23 | 0 | - |

- Prose training documents lift recall on unseen genres from 0.875 to 0.957, with fewer extra masks.
- Health data are found about as often but far more precisely. Beliefs are never found: the training data hold too few of them (77 template passages).
- Exact bounds stay hard in prose: is the passage "asthme" or "trois crises d'asthme sévères en un mois"? Masking needs the overlap, which is why lenient scores are the ones to read here.
- Nothing is lost elsewhere: unseen templates 0.977 lenient recall (0.994 before), TAB at bias 3 English quasi 0.929 and French 0.920, precision 0.761 and 0.709.

## Rarer special categories

Beliefs, politics, origin, sexuality and offences were missing or nearly. They now have value lists (`synth/lists`), three training templates (absence request, discrimination report, candidate summary), sections in two others, and a test-only template (confidential HR note); and 20 prose scenarios aimed at them, 4 of them for testing (`cat-train`, `cat-test` in `synth/scenarios.tsv`): 77 training and 20 test documents. A generator bug fixed on the way glued units to numbers ("3mois"); the synthetic corpus was regenerated (`data/synth2`).

`runs/work-cat` trains on everything. Special categories, lenient recall / lenient precision:

| | Targeted prose test (20 docs) | General prose test (98 docs) | Unseen templates (300 docs) |
| --- | --- | --- | --- |
| BELIEF | 0.18 / 0.40 (11) | 0.83 / 0.86 (23) | 0.90 / 0.98 (86) |
| POLITICS | 0.71 / 0.71 (7) | - | 1.00 / 1.00 (42) |
| ORIGIN | 0.25 / 1.00 (12) | - | 1.00 / 1.00 (29) |
| SEXUALITY | - | - | 1.00 / 1.00 (21) |
| OFFENCE | 0.80 / 0.90 (10) | - | 1.00 / 0.96 (51) |
| HEALTH | - | 0.76 / 0.70 (132) | 0.40 / 0.45 (53) |
| UNION | 1.00 / 1.00 (5) | 0.71 / 0.93 (17) | - |

Labeled passages in parentheses. `runs/work-prose` found none of BELIEF, POLITICS, ORIGIN, SEXUALITY and OFFENCE on any of these sets.

- The unseen templates draw their values from the same lists as the training templates: perfect scores there say the model recognizes the listed phrasings, not that it generalizes. The targeted prose test is the honest one, and it is small: 7 to 12 passages per category.
- Offences and politics carry over to new prose; beliefs and origin barely do (0.18 and 0.25 recall). Beliefs did carry over to the general prose test (0.83), where they are stated the way the lists state them.
- Masking and TAB are unchanged: general prose test 0.962 lenient recall for 0.762 precision, unseen templates 0.988, TAB at bias 3 English quasi 0.929, French 0.920.

## Words never seen in training

A test that reuses the training vocabulary measures word recognition. `lexicon` records, from all the training data, the words that signal each special category: a stem (first six letters, without accents) that occurs at least twice in the category's passages, with at least 30% of its occurrences in the training text inside them ("mosquée" signals beliefs, "chaque" or "midi" do not). `compare -novel` then scores only the test passages that contain none of these words, and ignores the others along with what the model finds on them.

Measured that way, `runs/work-cat` found **none** of the novel passages of the targeted prose test: its scores came from the words.

So 150 more training documents were written with indirect phrasings (fasting, a pilgrimage, a prison term, leafleting, a husband in a wedding photo: scenarios `ind-train`, 144 kept), the lexicon was rebuilt over all the training data, and 60 test documents (`ind-test`, 56 kept) were written with its 100 most frequent signalling words forbidden. Of their 244 sensitive passages, 114 contain no signalling word. `runs/work-ind` adds the indirect training documents. Lenient recall / precision:

| `ind-test` | work-cat, all | work-ind, all | work-cat, novel | work-ind, novel |
| --- | --- | --- | --- | --- |
| BELIEF | 0.08 / 1.00 (49) | 0.33 / 1.00 | 0 (35) | 0.26 / 1.00 |
| OFFENCE | 0.07 / 1.00 (28) | 0.39 / 0.83 | 0 (13) | 0.08 / 0.25 |
| ORIGIN | 0 (13) | 0.08 / 1.00 | 0 (12) | 0.08 / 1.00 |
| POLITICS | 0.13 / 1.00 (15) | 0.13 / 0.67 | 0 (13) | 0 |
| SEXUALITY | 0 (14) | 0.36 / 0.55 | 0 (10) | 0.20 / 0.29 |
| HEALTH | 0.41 / 0.89 (69) | 0.86 / 0.83 | 0 (10) | 0.20 / 0.14 |
| UNION | 0.46 / 0.97 (56) | 0.91 / 0.95 | 0.24 / 0.83 (21) | 0.95 / 0.88 |

- Indirect training documents help, but classifying a special category from words never seen with it stays out of reach: 0 to 26% recall on novel passages, union membership excepted.
- The passages are masked all the same. A mask overlaps 91% of the sensitive passages of `ind-test` and 78% of the novel ones (work-ind, bias 2): the model sees personal data there, and fails to say which special category it falls under.
- Masking and TAB are unchanged: `ind-test` 0.956 lenient recall, general prose test 0.959, TAB at bias 3 English quasi 0.933, French 0.922.
