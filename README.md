# PubMedQA: TF-IDF vs Frozen BiomedBERT

**Özlem Molu | CENG 599 — Generative AI for Interdisciplinary Research | İzmir Institute of Technology (Fall 2026–2027)**

## Research question

Can frozen biomedical Transformer embeddings outperform traditional TF-IDF representations when classifying answers to PubMedQA questions as yes, no or maybe?

The project first demonstrates the mechanics of scaled dot-product attention, bidirectional and causal masking, and multi-head attention using illustrative randomly initialized weights. It then compares TF-IDF features with a frozen BiomedBERT encoder on the expert-annotated PQA-L subset (1,000 questions). Inputs include question and context; the long-answer field is excluded to prevent leakage.

## Methods

- Official 500-example development / 500-example held-out test split.
- Majority baseline; TF-IDF + logistic regression; frozen BiomedBERT + logistic regression.
- Five-fold development-set grid search, same classification family, seed 42.
- Macro-F1, accuracy, class-specific performance, computational cost, truncation and paired bootstrap analysis.

## Recorded test results

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Majority | 0.552 | 0.2371 |
| TF-IDF + LR | 0.556 | 0.3848 |
| Frozen BiomedBERT + LR | 0.580 | 0.4176 |

BiomedBERT improved the recorded Macro-F1 by about 0.033, but the paired bootstrap 95% confidence interval (−0.0180, 0.0827) included zero. Both classifiers struggled with scientific uncertainty, particularly the minority maybe class. These findings illustrate that a pretrained representation is not automatically a decisive improvement over a simple baseline.

![Bootstrap comparison](results/figures/paired_bootstrap.png)

[Attention illustration](results/figures/scaled_dot_product_attention.png) · [TF-IDF confusion matrix](results/figures/tfidf_confusion.png) · [BiomedBERT confusion matrix](results/figures/biomedbert_confusion.png)

**Study-specific limits:** The encoder is frozen and only one pretrained model was evaluated. Randomly initialized attention demonstrations do not represent learned biological importance. A later model revision or dependency change may affect reproducibility.

## Repository structure

```text
data/          # sources, download instructions and fingerprints (inputs excluded)
notebooks/     # pubmedqa_attention_and_classification.ipynb
results/       # recorded aggregate metrics and figures
requirements.txt
README.md
```

## Data and running the project

See [data/README.md](data/README.md) for exact dataset and model references, download links, expected filenames and original file hashes.
The recorded environment used Python 3.13.11, Windows and CPU-based PyTorch. The provided requirements retain the original recorded pins; install them in an isolated environment. Compatibility with every newer platform is not verified.

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open the notebook from `notebooks/`, restart the kernel and run cells in order. Input files are discovered in the project's `data/` directory, and regenerated outputs are written under `local_outputs/` (ignored by Git).

## Reproducibility and limitations

These are recorded results from the original course research experiments. Running the notebooks repeats an already evaluated partition and does not create a new independent test. The portfolio preparation did not retrain the models or re-run the entire benchmark. This is an educational research project, not a clinically validated decision system.

The saved notebook outputs were cleared to avoid distributing raw data, identifiers, article text, predictions and transient execution logs. The `results/` directory contains selected original aggregate results and figures; generated outputs are kept separate. Do not commit locally generated row-level data, raw model responses, or credentials.

## AI assistance disclosure

ChatGPT Plus (OpenAI) and OpenCode (Big Pickle) were used in the original work for code development, debugging, experimental workflow organization, and report drafting/editing. Numerical results came from the recorded experiments on real datasets. AI assistance was also used to prepare this portfolio edition.

## References

- Jin et al. (2019). PubMedQA: A Dataset for Biomedical Research Question Answering. [ACL Anthology](https://aclanthology.org/D19-1259/).
- [BiomedBERT model documentation](https://huggingface.co/microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract).
