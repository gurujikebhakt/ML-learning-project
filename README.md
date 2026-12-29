# ML Practice Assignment Notebooks

Ten hands-on notebooks progressing from beginner regression to intermediate time-series ML.

The notebooks contain prompts, TODOs, small hints, validation requirements, and leakage warnings—not complete solutions. Complete them in numeric order and submit each project for review before advancing.

Start with `01_insurance_regression.ipynb`.

## Dataset setup

Start Jupyter in the folder containing these notebooks. Create `data/raw/` there. Download the datasets linked in each notebook and arrange them as shown below. All paths are relative to the kernel's working directory. The data files stay local.

```text
data/raw/
├── insurance.csv
├── titanic/train.csv
├── telco/WA_Fn-UseC_-Telco-Customer-Churn.csv
├── sms/SMSSpamCollection
├── house_prices/
│   ├── train.csv
│   └── test.csv
├── fraud/creditcard.csv
├── ml-latest-small/
│   ├── ratings.csv
│   └── movies.csv
├── ag_news/
│   ├── train.parquet
│   └── test.parquet
├── fashion_mnist/
│   ├── train-images-idx3-ubyte.gz
│   ├── train-labels-idx1-ubyte.gz
│   ├── t10k-images-idx3-ubyte.gz
│   └── t10k-labels-idx1-ubyte.gz
└── finance/ohlcv.csv
```

Extract ZIP archives first. Keep the Fashion-MNIST gzip files compressed. The SMS file is tab-separated without a header. Save AG News splits as Parquet with the names above. Rename the daily price export for your chosen ticker to `ohlcv.csv` and record its source in notebook 10.

Each notebook sets `DATA_PATH` in its dataset cell. To troubleshoot a missing file, run `print(DATA_PATH.resolve(), DATA_PATH.is_file())` after that cell. The loading and modeling tasks remain exercises.
