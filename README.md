# SciBERT Framework for Claim Typing and Claim–Evidence Verification

Code, annotations and result files accompanying the manuscript
"Identifying Unsubstantiated Claims: A SciBERT-Based Approach to Claim Typing
and Claim–Evidence Verification in Scientific Literature".

The repository fine-tunes SciBERT for two tasks:
1. **Claim typing** (Method / Background / Result), trained on SciCite and evaluated in-domain and on a
   manually annotated ground truth of 17 papers, with continued fine-tuning on claims from 7 further papers.
2. **Claim–evidence verification** (SUPPORT / CONTRADICT / NEI), trained on pairs built from SciFact,
   plus a retrieve-then-verify pipeline evaluated with the official SciFact evaluator.

## Setup
```bash
python -m venv venv
venv\Scripts\activate          # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
```
Tested with Python 3.10.11 on Windows 11. Fine-tuning used Google Colab GPUs; evaluation scripts run on CPU.

## Data
- **SciCite**: https://github.com/allenai/scicite (prepared by `scripts/prepare_scicite_data.py`).
- **SciFact**: https://github.com/allenai/scifact — download the data into `data/scifact/data/`.
- **Annotations** (`data/annotations/`): sentences from the 17 evaluation papers (`ground_truth.csv`;
  columns: text, is_claim, claim_type, paper_name, confidence) and the 666 claims from the 7 fine-tuning
  papers (`ground_truth_finetune.csv`), plus the re-annotation files used for the agreement analysis.
  The sentence text is included for research reproducibility; copyright in the quoted sentences remains
  with the original authors and publishers.
- **Source papers**: PDFs are included where their licenses permit redistribution, in `data/raw/`
  (evaluation papers) and `data/raw_finetune/` (fine-tuning papers). Licenses are listed in
  `data/raw/README.md`.
- **Trained models** are saved to `models/`. [Checkpoints are available at URL / on request.]

## Reproducing the results
Run all commands from the repository root.

| Step | Command | Produces |
|---|---|---|
| Prepare typing data | `python scripts/prepare_scicite_data.py` | SciCite CSVs |
| Prepare verifier data | `python scripts/prepare_scifact_verifier_data.py` | verifier pair CSVs |
| Train typing model | `python training/train_claim_detector.py` | `models/claim_detector` |
| Continued fine-tuning | `python training/finetune_claim_detector.py` | `models/claim_detector_finetuned` |
| Train verifier | `python training/train_verifier.py` | `models/verifier` |
| In-domain typing | `python scripts/evaluate_bert_typing.py` | Section 5.1.1 |
| Out-of-domain typing | `python scripts/evaluate_bert_typing_ground_truth.py` | Sections 5.1.2–5.1.4 |
| Simple baselines | `python scripts/baseline_and_bm25.py` | Appendix F |
| Leave-one-paper-out | `python scripts/lopo_typing.py` | `sensitivity_lopo/` |
| NEI cap sweep | `python scripts/sweep_nei_cap.py` | `sensitivity_nei_cap/` |
| Retrieval depth | `python scripts/sweep_retrieval_topk.py` | `sensitivity_topk/` |
| Retriever vs oracle | `python scripts/oracle_bm25_verifier.py` | `sensitivity_retrieval/` |
| Pipeline predictions | `python scripts/generate_pipeline_predictions.py` | `data/annotations/pipeline_predictions_dev.jsonl` |
| Error-analysis dumps | `python scripts/dump_predictions.py` | `error_analysis/` |
| Annotation agreement | `python scripts/compute_intra_annotator_kappa.py` | Section 5.1.7, Appendix J |
| Figures | `python scripts/generate/figure*.py` | `figures/` |


## Demo app
After training (or downloading) the models into `models/`:
```bash
streamlit run app.py
```

## Repository layout
- `training/` – model training and fine-tuning scripts
- `scripts/` – data preparation, evaluation, sensitivity analyses, figures
- `src/models/` – model wrappers for claim typing and verification
- `data/annotations/` – labels, verifier pairs, intermediate prediction files
- `data/raw/`, `data/raw_finetune/` – source papers (where licenses permit)
- `sensitivity_*/`, `error_analysis/` – result files cited in the manuscript


## Citation

If you use this code or the annotations, please cite:

> Aljaddoaa, A. M., & Almustafa, M. M. (2026). Identifying Unsubstantiated Claims: A SciBERT-Based
> Approach to Claim Typing and Claim–Evidence Verification in Scientific Literature.

Please also cite the underlying datasets where relevant: Cohan et al. (2019) for SciCite and
Wadden et al. (2020) for SciFact.

## License & Contributions

Code is released under the MIT License -- see `LICENSE`. The source papers in `data/raw/` and
`data/raw_finetune/` keep their own licenses (see `data/raw/README.md`).

This repository accompanies a manuscript that is under review. External contributions are not actively
sought during review, but issues and questions are welcome via the repository's Issues tab.