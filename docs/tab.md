# Indirect identification: TAB

The [Text Anonymization Benchmark](https://github.com/NorskRegnesentral/text-anonymization-benchmark) (Pilán et al. 2022, MIT) annotates 1,268 rulings of the European Court of Human Rights, in English, about 1,200 tokens each. Every mention has a type (PERSON, CODE, LOC, ORG, DEM, DATETIME, QUANTITY, MISC) and a masking decision for the person to protect: DIRECT identifier, QUASI-identifier, or nothing to mask. Quasi-identifiers are what go-anon does not cover: dates, professions, places and relatives that together single someone out.

The model has two Spans questions on one encoder: `entities` for the types, `mask` for DIRECT and QUASI. bekko a8m, windows of 512 tokens, 3 epochs on the 1,014 training rulings (about one hour), int8. Scores come from TAB's own evaluation script (`make tab-eval`): token-level recall, entity-level recall of direct and quasi-identifiers, uniform token precision.

`WithSpanBias` adds a bias towards passages at decoding, the counterpart of the loss weights the Longformer was trained with. The bias, 2, was chosen on the dev set, where it gives the Longformer's recall (0.934 against 0.935).

| Test set (127 rulings) | Recall | Direct | Quasi | Precision |
| --- | --- | --- | --- | --- |
| indecis, no bias | 0.843 | 0.984 | 0.809 | 0.909 |
| indecis, bias 2 | 0.934 | 0.992 | 0.926 | 0.768 |
| Longformer (149M parameters, 4,096 tokens, weights 10:1), from the paper | 0.919 | 1.000 | 0.916 | 0.836 |
| Presidio, from the paper | 0.707 | 0.460 | 0.758 | 0.761 |

DEM and MISC are the hardest types, as in the paper: token recall 0.67 and 0.52 with the bias.

## In French

There is no French counterpart of TAB. `make tab-translate` has Claude translate the test rulings into French, each mention of the first annotator wrapped in numbered markers that the translation keeps: the French texts carry the same decisions without being annotated again. 126 of the 127 rulings came back with all their markers. The English reference is the same 126 rulings, first annotator only.

| First annotator, 126 rulings | Recall | Direct | Quasi | Precision |
| --- | --- | --- | --- | --- |
| English, bias 2 | 0.948 | 0.992 | 0.941 | 0.765 |
| French, bias 2 | 0.875 | 0.977 | 0.884 | 0.709 |
| French, no bias | 0.701 | 0.850 | 0.703 | 0.923 |

The model never saw French annotations: the multilingual backbone carries most of the task over, and loses 6 points of quasi-identifier recall. ORG (0.85 to 0.62) and DEM (0.70 to 0.46) lose the most.

Adding 195 training rulings translated the same way (a random sample of 200, 5 lost markers three times and were left out; `runs/chain_fr200.sh`) to the 1,014 English ones:

| First annotator, 126 rulings, bias 2 | Recall | Direct | Quasi | Precision | ORG | DEM |
| --- | --- | --- | --- | --- | --- | --- |
| English, English training | 0.948 | 0.992 | 0.941 | 0.765 | 0.849 | 0.698 |
| English, + 195 French | 0.951 | 0.996 | 0.944 | 0.758 | 0.851 | 0.735 |
| French, English training | 0.875 | 0.977 | 0.884 | 0.709 | 0.615 | 0.461 |
| French, + 195 French | 0.913 | 0.985 | 0.917 | 0.720 | 0.792 | 0.519 |

ORG and DEM are token recalls. A fifth of the training set in French halves the gap with English (quasi-identifiers: 5.7 points down to 2.7) and costs English nothing. On the whole English test set (all annotators), the model scores 0.938 recall, 0.993 direct, 0.931 quasi, 0.762 precision.
