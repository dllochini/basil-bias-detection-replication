# BASIL Replication Scripts

This repo contains scripts to convert the raw BASIL dataset (folders `articles/` and `annotations/`) into
training-ready sentence-level and token-level datasets, perform targeted back-translation augmentation,
project spans from original -> augmented sentences (heuristic), and train BERT-based sentence and token classifiers.

## Quick steps
1. Put the BASIL folders inside `project/raw/`:
   - `project/raw/articles/`
   - `project/raw/annotations/`

2. Create a virtualenv and install requirements:
   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

3. Parse BASIL to get sentence dataset + BIO files:
   ```bash
   python scripts/parse_basil.py --raw_dir project/raw --out_dir project/processed --split_seed 42
   ```

   Output:
   - `project/processed/sentences.csv`
   - `project/processed/token_bio/` (.bio files)
   - `project/processed/splits/` (train/dev/test jsonl)

4. (Optional) Augment lexical bias sentences:
   ```bash
   python scripts/augment_backtranslate.py --in_file project/processed/sentences.csv \
       --out_file project/processed/sentences_augmented.csv --langs de fr es --target_label lex
   ```

   If you want projected spans for augmented sentences, then run the project_spans script after augmenting.

5. Train sentence classifier (BERT):
   ```bash
   python scripts/train_sentence_classifier.py --data_dir project/processed --output_dir project/models/sent_cls
   ```

6. Train token-level classifier (BERT token classification):
   ```bash
   python scripts/train_token_classifier.py --bio_dir project/processed/token_bio --output_dir project/models/token_cls
   ```

## Notes & caveats
- The scripts use heuristics to map BASIL JSON fields to `text`/`spans`. You may need to adjust key names if your JSON differs.
- Back-translation and span projection are heuristic; inspect several examples manually to ensure quality.
- Splits are done at the article level to avoid leakage (articles from same story stay in same split).