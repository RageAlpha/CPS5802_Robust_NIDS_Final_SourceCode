# Data

Raw NetFlow v3 CSV files are intentionally not committed to GitHub because they are large external datasets.

Expected raw files when reproducing locally:
- NF-BoT-IoT-v3.csv
- NF-CSE-CIC-IDS2018-v3.csv
- NF-ToN-IoT-v3.csv
- NF-UNSW-NB15-v3.csv

Place the raw files in this `data/` directory, then run the preprocessing and experiment commands described in the root README.

Included here:
- `metadata/`: dataset metadata used for audit and reporting
- `NetFlow_v3_Features.csv`: feature reference file
- `sample_test.csv` and `sample_predictions.csv`: tiny CLI/demo samples
