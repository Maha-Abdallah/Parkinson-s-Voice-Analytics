# Parkinson-s-Voice-Analytics
GitHub repository description (201 characters): A Python-led Parkinson’s voice analytics project covering audio quality checks, acoustic feature extraction, statistical testing, ML/CNN experiments, SQLite, R checks, and a Power BI dashboard preview.
A reproducible, Python-first audio analytics project that audits voice recordings, extracts acoustic features, compares statistical patterns, evaluates classical machine-learning models and an exploratory CNN, and prepares SQL, R, and Power BI hand-offs.
Dataset and attribution
- Dataset: Parkinson’s Voice Dataset on Kaggle:https://www.kaggle.com/datasets/ucimachinelearning/parkinsons-voice-dataset?utm_source=chatgpt.com
- Kaggle uploader/publisher shown on the dataset page: UCI Machine Learning (@ucimachinelearning)
- Source folders: Healthy and Parkinsons
- Kaggle page licence: CC0: Public Domain (check the dataset page for the current licence and terms before reuse).
The source archive contains 1,134 WAV files (574 Healthy and 560 Parkinsons). A SHA-256 audit identified 567 byte-identical duplicate copies. After retaining one copy per unique hash, the analysis contains 567 unique audio contents: 287 Healthy and 280 Parkinsons. The original audio is not redistributed in this repository; download it from the Kaggle source above.
Project workflow
1. Import and audit: inventory WAV files; inspect sample rate, channels, duration, signal integrity and class-folder counts.
2. Deduplicate: calculate SHA-256 hashes and keep one file per exact audio-content hash before modelling.
3. Audio feature extraction: derive pitch, jitter, shimmer, harmonicity, RMS, zero-crossing rate, spectral descriptors and MFCC summaries.
4. Exploratory and statistical analysis: compare class-level distributions, correlations, and non-parametric tests.
5. Machine learning: compare a majority baseline, Logistic Regression, Random Forest, RBF SVM and Extra Trees.
6. Deep learning / computer vision: train an exploratory CNN on derived log-Mel spectrograms; OpenCV is used to standardize the spectrogram images.
7. Analytics hand-off: export a SQLite database and SQL queries, a base-R cross-check script, Power BI import tables, DAX measures, a theme, and a dashboard preview.
NLP is not included because the supplied data contains no transcripts or text fields. Geographic mapping and recording-date trends are not supported because location and recording-date metadata are not supplied.
Selected model results
Results below are from the project's clip-level holdout evaluation after exact-hash deduplication. Values are rounded to three decimals.
Model	Accuracy	F1-score	ROC-AUC	Average precision
Majority baseline	0.509	0.000	0.500	0.491
Logistic Regression	0.825	0.815	0.880	0.884
Random Forest	0.921	0.920	0.970	0.969
RBF SVM	0.877	0.873	0.966	0.969
Extra Trees	0.868	0.867	0.958	0.957
Mel-CNN	0.789	0.782	0.890	0.883


Interpretation warning: these are exploratory recording-level results, not clinical diagnostic performance. The dataset does not provide speaker identifiers, so the random clip-level split cannot establish speaker-independent generalization. Different recordings from the same speaker may appear in both training and test partitions. Folder labels are treated as supplied labels and are not independently verified diagnoses. Do not use these models for diagnosis, screening, or clinical decisions.
February 2026 reporting reference
February 2026 is used as a report and dashboard reference label only. The WAV files do not include recording dates, so this project does not claim that recordings were made in February 2026 and does not perform a true date-based monthly filter or time-series analysis.
Repository structure
Parkinsons_Voice_Project/
├── docs/        Research report and programming companion PDFs
├── outputs/     Audited inventory, features, metrics, statistical results,
│                figures, SQLite database and execution logs
├── powerbi/     Dashboard preview, DAX measures, theme and build guide
├── python/      Main workflow, SQL validation, dashboard and PDF scripts
├── r/           Supplementary base-R cross-check
├── sql/         SQLite analysis queries
└── requirements.txt
Reproduce the analysis
1. Download the audio data
Download the dataset from Kaggle and extract the Voice_Dataset directory so the input structure is:
data/
└── Voice_Dataset/
    ├── Healthy/
    │   └── *.wav
    └── Parkinsons/
        └── *.wav
The audio data is intentionally excluded from this repository.
2. Install dependencies
Use Python 3.10 or later and install the packages:
python -m pip install -r requirements.txt
3. Run the workflow
From the repository root:
python python/run_analysis.py \
  --data-dir data/Voice_Dataset \
  --output-dir outputs \
  --reporting-month "February 2026"

python python/create_dashboard_preview.py
python python/validate_sql.py
python python/build_pdfs.py
The analysis uses a fixed random seed (2026) for reproducibility. Running the workflow regenerates derived outputs; it does not download the source audio automatically.
Power BI preview

The Power BI folder contains the dashboard design preview, DAX measures, theme JSON and build guide. The PNG uses a dark navy theme with teal and violet accents, larger KPI cards, selector-style controls, acoustic feature views, model comparisons, spectrogram examples and a confusion matrix. The selector-style controls in the PNG are visual placeholders; this project does not include a native editable .pbix file.
Reports
- [Research Report](docs/Parkinsons_Voice_Research_Report.pdf) — dataset audit, methods, statistical analysis, model results, dashboard, limitations and recommendations.
- [Programming Companion](docs/Parkinsons_Voice_Programming_Companion.pdf) — annotated Python, SQL, R and DAX code with inputs, execution outputs, explanations/comments and recommendations.
Tools
Python (pandas, NumPy, SciPy, librosa, Parselmouth, scikit-learn, PyTorch, OpenCV), SQLite SQL, base R, and Power BI assets (CSV, DAX and theme JSON).

The R cross-check script is supplied for local execution. It was not executed in the build environment because Rscript was unavailable.
Responsible use
This is an educational data analytics project. It does not establish clinical validity, subject-independent generalization, or readiness for medical use. Any future clinical research would require appropriately consented data, verified subject-level labels, speaker-aware validation, independent external cohorts, and qualified clinical oversight.
