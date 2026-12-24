# Data sources and setup

Download the input data from the upstream providers and comply with their access, attribution and reuse terms. Original raw inputs are not redistributed with this repository. The local `.gitignore` protects downloaded files.

## PubMedQA (PQA-L)

- Official code and dataset: [pubmedqa/pubmedqa](https://github.com/pubmedqa/pubmedqa).
- Download [ori_pqal.json](https://raw.githubusercontent.com/pubmedqa/pubmedqa/master/data/ori_pqal.json) and [test_ground_truth.json](https://raw.githubusercontent.com/pubmedqa/pubmedqa/master/data/test_ground_truth.json) into this folder; both filenames are required (the notebook can retrieve the official test file if absent).
- Use the expert-labeled PQA-L subset, not PQA-A or PQA-U.
- Encoder: [microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract](https://huggingface.co/microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract). The first execution downloads model weights; they are not included here. Original notebook used revision `main`; a fixed commit hash was not recorded.

Do not commit raw article text, row-level predictions or cached embeddings.

## Original input fingerprints (SHA-256)

| File | SHA-256 |
|---|---|
| `ori_pqal.json` | `8b3276be8942ebbd77f3ddcda12c1749bf0e490045a736fd8438ee40cf37a41d` |
| `test_ground_truth.json` | `939fe566f09017d13b1ca64d2ddfee0bc2374b366048152997669cccedc44d51` |

These hashes were computed from the original submitted files. Download links were located from the original provider records; files were not re-downloaded during this packaging pass.
