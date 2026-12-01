# Leaks

What matters is how much personal data stays readable, not whether each passage gets the right type or exact bounds. `compare -question mask,sensitive -merge` scores the union of the two questions against the union of their labels, and reports characters: the share of the characters of labeled passages left unmasked (the leak), the share of masked characters that belong to a labeled passage, and the documents with no leak. Spaces, punctuation and function words (articles, prepositions, possessives) are not counted, as TAB leaves them out: an unmasked "le" before a masked "service de pneumologie" leaks nothing.

`-refine` applies what the go-anon adapter does (`recognizer.Masks`): masks cut inside a word grow to the whole word ("[[é]]crasé" is masked as "écrasé"; a sign between two letters or digits at a mask's edge, as in "rendez-vous" or "12/03/1980", counts as inside a word, a space does not) and leave out the spaces, the punctuation of sentences and the unpaired brackets at their edges, a mask that holds several names or identifiers is cut into one mask each ("06 42 18 77 05, nadia.ferrand@laposte.net"), a civility going with its name and the words between two names making a mask of their own, masks of function words alone are dropped, and masks separated only by function words and commas are joined ("magasinier sur le site de Stains" becomes one mask), except across a sentence, except for names and identifiers, which keep their own placeholder, except between masks of different special categories, or a sensitive mask and one that is not (see below), and except across a comma between items of different types, those next to the comma ("Clinique du Val de Saône, 14 rue des Tanneurs" is an organisation and an address). Masks that overlap are merged in any case.

`runs/work-ind`, int8, refined, by decoding bias:

| Test set | Bias 0 | Bias 4 | Bias 5 | Bias 6 |
| --- | --- | --- | --- | --- |
| Prose, 98 docs: leaked / masked right / docs without a leak | 15.8% / 86% / 2 | 3.0% / 68% / 49 | 2.0% / 63% / 61 | 1.3% / 58% / 73 |
| Indirect prose, 56 docs | 19.0% / 82% / 2 | 6.2% / 66% / 11 | 3.9% / 61% / 18 | 2.4% / 57% / 27 |
| Targeted prose, 20 docs | 14.2% / 80% / 1 | 5.8% / 62% / 4 | 3.4% / 57% / 9 | 2.1% / 52% / 14 |
| Unseen templates, 300 docs | 3.3% / 78% / 149 | 1.6% / 72% / 196 | 1.1% / 69% / 226 | 0.5% / 68% / 264 |

- The bias is the lever: from 0 to 6, the leak in prose falls from 16% to 1.3%, and the documents without any leak from 2 to 73 of 98.
- The cost is extra masks: at bias 5, about 40% of the masked characters belong to no labeled passage. Some are personal data the labels missed ("hospitalisé et son pronostic", the date of an accident); some are not.
- What still leaks at bias 6 (`compare -leaks`): relatives and family situation ("conjoint", "Parent isolé", "Sa femme"), some health details ("infiltration"), generic roles ("la trésorière du CSE"), and events ("une procédure d'expulsion").
- Bias 5 is a reasonable default for the go-anon adapter; 6 when every leak counts more than readability.

## Special categories after refining

A refined mask carries the special category of the sensitive passages it holds, for the adapter's users (`Found.Sensitive`, `Mask.Sensitive`): one that releases the masks of a type, for instance, keeps the sensitive ones. Joining used to lose it. "fréquente avec" and "ses enfants à la synagogue de Chalon" became one mask, and the sensitive passage "la synagogue de Chalon" (`BELIEF`) covered less than half of it, which then took no category, and the type of a place. Masks separated by function words are now joined only within the same category, none included, and a mask takes the category of the sensitive passage it overlaps most, however little of it, as long as the overlap holds a word other than a function word. Masks that overlap are still merged: the mask stays flagged, but carries one category only when it holds two, that of the passage it overlaps most. Between passages that overlap it as much, the more confident wins, then the first in the text. `Found.Sensitive` is the mask's own category; an entity that go-anon's filters add, a phone number for instance, takes the category of the passage it overlaps by the same rule.

`compare -refine`, with the `sensitive` question, reports, among the labeled sensitive passages masked, those whose mask is flagged, that is covered at least half by masks that carry a category, whatever it is, and those whose mask carries the labeled category. With `-json`, these counts are written under `categories`. `compare` keeps every passage of the model, as the recognizer at `MinConfidence` 0; `-minconfidence` drops the less confident ones, sensitive and typed ones included. `runs/work-fam-p576`, int8, bias 6, built with `make build` (`GOEXPERIMENT=simd`: a build without it decodes a few passages otherwise):

| Test set | Model's sensitive passages, before refining | Flagged, before / now | With their category, before / now | Flagged masks over no labeled sensitive passage, before / now |
| --- | --- | --- | --- | --- |
| Prose, 98 docs | 91.1% | 56.2% / 95.3% | 56.2% / 93.5% | 91 / 261 |
| Indirect prose, 56 docs | 84.1% | 60.3% / 86.6% | 55.2% / 76.3% | 35 / 109 |
| Family test, 29 docs | 89.6% | 56.2% / 93.8% | 56.2% / 93.8% | 50 / 117 |
| Targeted prose, 20 docs | 93.0% | 74.4% / 95.3% | 74.4% / 95.3% | 18 / 38 |
| Unseen templates, 300 docs | 89.2% | 78.4% / 89.2% | 76.3% / 87.1% | 45 / 168 |

- The leak and the masked characters `compare` counts are the same to the character, at bias 5 and 6. They leave function words, spaces and punctuation out: between two masks no longer joined, these are now left readable in the output.
- Joining loses up to 35 points of the categories the model found. Without joining across categories but with the former rule (a category covering at least half of the mask), 72% to 82% are flagged.
- The cost is masks flagged sensitive that hold no labeled special category: the adapter's users see more sensitive masks, the safe side for what a category protects. And more masks side by side: "elle [accompagne son fils] [à ses séances de chimiothérapie]".

## Relatives, family situation, life events

What leaked most at bias 6 was relatives, family situations and life events. 26 scenarios aimed at them (bereavement, divorce and custody, eviction, debt, domestic violence, caring for a relative, adoption: `fam-train`, `fam-test`) gave 113 training and 29 test documents, the writer asked for at least five such passages each. `runs/work-fam` adds them to `runs/work-ind`'s data.

Characters leaked overstate what leaks in long passages: in "divorce [prononcé le] 12/02/2024", the unmasked words reveal nothing once the date and "divorce" are masked. `compare` therefore also counts the exposed passages, those of which less than half the counted characters are masked.

| Bias 6, refined | work-ind: chars leaked / passages exposed | work-fam: chars leaked / passages exposed |
| --- | --- | --- |
| Family test, 29 docs (720 passages) | 5.5% / 3.6% | 4.7% / 2.4% |
| Prose, 98 docs (2,054) | 1.3% / 1.1% | 1.1% / 0.9% |
| Indirect prose, 56 docs (1,053) | 2.4% / 1.1% | 2.6% / 1.3% |
| Unseen templates, 300 docs (3,033) | 0.5% / 0.2% | 0.7% / 0.4% |

- On family data, a third fewer passages are exposed; elsewhere the differences are a few passages either way. The share of masked characters that are labeled does not move (62% on the family test, 59% in prose at bias 6). TAB is unchanged (bias 3: English quasi 0.933, French 0.923).
- What is still exposed: situations stated in a few common words ("sans logement", "en arrêt prolongé", "La pension alimentaire", "a repris un emploi salarié"), and unnamed services ("Direction des ressources humaines", "la plateforme Indemnisation").
- `runs/work-fam` became the default model of `indecis-anon`, until `runs/work-fam-p576` [replaced it](model-size.md#a-smaller-model-pruning-and-distillation).
