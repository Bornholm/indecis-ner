# indecis-ner

Can an [indecis](https://github.com/Bornholm/indecis) model replace the CRF of [go-anon](https://github.com/Bornholm/go-anon)? This project trains a `spans` model on go-anon's French WikiNER corpus and runs both engines on the same raw texts.

```bash
make data      # WikiNER from go-anon, deduplicated
make train     # about 1.5 hours on a laptop, all cores
make compare compare-docs
```

`make data` reads WikiNER from a go-anon checkout next to this one (`GOANON`, `../go-anon` by default). The trained `runs/work-fam-p576` model, the default of `indecis-anon` and of [indecis-caviardage](https://github.com/Bornholm/indecis-caviardage), is attached to the GitHub releases (from v0.2.0; v0.1.0 holds `runs/work-fam`).

## Results in short

Each line is detailed, with its test set and its limits, in the page it links to.

| Measure | Result | Details |
| --- | --- | --- |
| Named entities, 367 French sentences absent from training | F1 0.810 against 0.797 for the CRF, PER 0.921 against 0.919, 4.4 ms per sentence against 8.0 ms | [Named entities](docs/named-entities.md) |
| TAB, 127 rulings in English, bias 2 | Recall 0.934, direct identifiers 0.992, quasi-identifiers 0.926, precision 0.768 | [TAB](docs/tab.md) |
| TAB translated into French, `work-fam-p576`, bias 3 | Recall 0.921, precision 0.681 | [Model size](docs/model-size.md#a-smaller-model-pruning-and-distillation) |
| French workplace prose, 98 documents, `work-fam-p576`, bias 6 | 17 passages exposed of 2,054, 1.1% of the characters leaked | [Model size](docs/model-size.md#a-smaller-model-pruning-and-distillation), [Leaks](docs/leaks.md#leaks) |
| Relatives, family situation, life events, 29 documents, same model and bias | 16 passages exposed of 720, 4.7% of the characters leaked | [Model size](docs/model-size.md#a-smaller-model-pruning-and-distillation), [Leaks](docs/leaks.md#relatives-family-situation-life-events) |
| Special category given to a passage with no word seen in training | 0 to 26% recall by category, 95% for union membership | [Workplace documents](docs/workplace-documents.md#words-never-seen-in-training) |

## Documentation

- [Named entities](docs/named-entities.md): the clean test set, and indecis against go-anon's CRF on PER, LOC, ORG and MISC.
- [Indirect identification: TAB](docs/tab.md): direct and quasi-identifiers on rulings of the European Court of Human Rights, in English and in French.
- [Workplace documents](docs/workplace-documents.md): the synthetic French corpus (templates, prose), the special categories of articles 9 and 10 GDPR, and the test on words never seen in training.
- [Leaks](docs/leaks.md): how much personal data stays readable by decoding bias, how the masks are refined, special categories after refining, relatives and life events.
- [Model size](docs/model-size.md): the a25m backbone, and the pruned and distilled model.
- [`GUIDELINES.md`](GUIDELINES.md): the annotation rules of the workplace documents.

## Models

The first five runs each train on the data of the one above, plus what their line says. The last two change the model, not the data.

| Run | What it adds | Described in |
| --- | --- | --- |
| `runs/work-a8m` | The three questions (`entities`, `mask`, `sensitive`) on TAB, 195 rulings translated into French and 2,000 synthetic documents | [Workplace documents](docs/workplace-documents.md) |
| `runs/work-prose` | 388 documents in prose | [Documents in prose](docs/workplace-documents.md#documents-in-prose) |
| `runs/work-cat` | 77 documents for the rarer special categories | [Rarer special categories](docs/workplace-documents.md#rarer-special-categories) |
| `runs/work-ind` | 144 documents with indirect phrasings | [Words never seen in training](docs/workplace-documents.md#words-never-seen-in-training) |
| `runs/work-fam` | 113 documents on relatives, family situation and life events | [Relatives, family situation, life events](docs/leaks.md#relatives-family-situation-life-events) |
| `runs/work-ind-a25m` | No data: `work-ind` on a backbone of 13 layers instead of 4 | [A larger backbone](docs/model-size.md#a-larger-backbone-a25m) |
| `runs/work-fam-p576` | No data: `work-fam` with half of its MLP neurons, distilled. The default model | [A smaller model](docs/model-size.md#a-smaller-model-pruning-and-distillation) |

## Using it in go-anon

go-anon's anonymizer takes any `anonymizer.Recognizer`. `recognizer.New` wraps an indecis model and applies go-anon's filters after it, as its own recognizer does after the CRF:

```go
m, _ := indecis.Load("runs/a8m-group", indecis.WithInt8())
r := recognizer.New(m, []string{"entities"},
	ner.RegexEntityFilter(ner.BuiltinRegexPatterns),
	ner.RegexEntityFilter(ner.SecretPatterns()))
r.Raw = true
anon := anonymizer.New(r, anonymizer.Config{Strategy: anonymizer.TagReplace, ConsistentMap: true})
```

`TestAnonymizeWithIndecis` runs it with strict verification and checks the round trip.

To mask personal and sensitive data rather than named entities, load a masking model with a bias and give the adapter the two mask questions; it joins and refines their passages and types each mask from the `entities` question (`TestMaskWithIndecis`):

```go
m, _ := indecis.Load("runs/work-ind", indecis.WithInt8(),
	indecis.WithSpanBias("mask", 5), indecis.WithSpanBias("sensitive", 5))
r := recognizer.New(m, []string{"mask", "sensitive"}, ner.RegexEntityFilter(ner.BuiltinRegexPatterns))
```

## Trying it on real documents

`indecis-anon` is go-anon's `anon-doc` with an indecis masking model in place of the CRF: the same formats (DOCX, ODT, PDF with OCR, CSV/TSV, plain text), the same verification, fail-closed mode and cleaning of hidden surfaces, go-anon's regular expressions for identifiers and secrets. go-anon itself is not modified.

```bash
make build
bin/indecis-anon -model runs/work-fam-p576 -bias 5 -strict -input note.docx -output note_anon.docx
```

`-bias` sets how far it masks (see [Leaks](docs/leaks.md)): 5 by default, 6 when leaks matter more than readability. Not carried over from anon-doc: the hash strategy and the encrypted mapping store, internal to go-anon's commands (`-save-mapping-insecure` writes the mapping in clear).

## Status

Depends on indecis v0.11.0. The weights of `runs/work-fam-p576` are 276 MB (bf16 embedding table), go-anon's French CRF 278 MB.
