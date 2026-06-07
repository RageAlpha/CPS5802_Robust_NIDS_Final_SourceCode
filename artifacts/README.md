# Artifacts

This folder includes small reproducibility artifacts and configuration files.

Large trained model binaries are intentionally omitted from the GitHub submission folder to keep the repository lightweight and avoid committing files that should be regenerated. In particular, `artifacts/best_model.joblib` is not included here.

To regenerate the full model artifacts after placing the raw v3 datasets in `data/`, run from the repository root:

```bash
python experiments/prepare_data.py
python experiments/run_baseline.py --no-gpu
```

After regeneration, `predict.py` can be used as the CLI prototype.

Included examples:
- `training_config.json`
- `strategy_config.json`
- `strategy5_config.json`
- `class_mapping.json`
- `label_encoder.joblib`
- `preprocessor.joblib`
