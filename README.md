# Abdullah Ghani

Data & AI engineering student at ECE Paris and apprentice Data & AI Engineer at Danone Research, with a first year of medical school behind me (PCEM1). I work on medical AI, and mostly on one question: how far is a good benchmark score from a model you can trust? Each repository below reports its limits next to its numbers.

## Trust and evaluation of medical AI

- [pathology-foundation-model-probe](https://github.com/AbdGhni/pathology-foundation-model-probe): frozen Phikon (Owkin) and H-optimus-0 (Bioptimus) vs ImageNet features on colorectal histology. With 45 labelled patches, Phikon (90.1% balanced accuracy) matches ImageNet features trained on 2,700 (88.9%). Bioptimus's H-optimus-0, added under the same protocol, is below Phikon at 45 labels (88.7%) but ahead from 225 (94.8% vs 93.5% at 2,700), mostly on cancer-associated stroma.
- [medical-ai-reliability](https://github.com/AbdGhni/medical-ai-reliability): calibration and conformal prediction on MedMNIST. A "90% coverage" guarantee falls to 76% under a validation/test shift, and covers melanoma only 79% of the time while the average looks fine.
- [polyp-segmentation-kvasir](https://github.com/AbdGhni/polyp-segmentation-kvasir): U-Net polyp segmentation, Dice 0.88 on Kvasir-SEG and 0.80 on another dataset (CVC-ClinicDB). Uncertain images often fail, but the worst failures are small polyps missed with confidence, which the uncertainty score does not flag.
- [readmission-fairness-audit](https://github.com/AbdGhni/readmission-fairness-audit): who a 30-day readmission model fails. The clear gap is age (AUROC 0.61 for patients 80+ vs 0.71 for 40-59), and group-specific thresholds made fairness worse.
- [icu-survival-support2](https://github.com/AbdGhni/icu-survival-support2): survival models vs physicians and the 1995 SUPPORT prognostic model. They match the published model; an apparent win came from a variable measured after the prediction time.

## Clinical data engineering

- [synthea-omop-duckdb](https://github.com/AbdGhni/synthea-omop-duckdb): Synthea to OMOP CDM v5.4-shaped tables with DuckDB, domain routing and 45 data quality checks.
- [omop-concept-mapping-benchmark](https://github.com/AbdGhni/omop-concept-mapping-benchmark): mapping clinical terms to standard OMOP concepts. TF-IDF, MiniLM, SapBERT and a hybrid are statistically tied on clean text (94.5-95.5% top-1); typos and abbreviations separate them.
- [healthlake](https://github.com/AbdGhni/healthlake): local healthcare analytics platform on synthetic data (FHIR R4, PostgreSQL, dbt, Airflow, FastAPI).
- [MedMLOps](https://github.com/AbdGhni/MedMLOps): reproducible MLOps lifecycle on synthetic healthcare data (MLflow, DVC, monitoring, rollback).

## Medical imaging and signals

- [dbt-limited-angle-reconstruction](https://github.com/AbdGhni/dbt-limited-angle-reconstruction): limited-angle breast tomosynthesis, deep-learning artefact reduction with calibrated uncertainty (synthetic phantoms).
- [diabetic-retinopathy-efficientnet](https://github.com/AbdGhni/diabetic-retinopathy-efficientnet): 5-grade diabetic retinopathy (EfficientNet-B3, APTOS 2019), quadratic weighted kappa 0.858 on validation.
- [brain-tumor-mri](https://github.com/AbdGhni/brain-tumor-mri): 4-class brain tumour MRI classification (EfficientNetV2-S), 95.4% accuracy on 1,600 test images; glioma recall 83.8%.
- [ich-head-ct](https://github.com/AbdGhni/ich-head-ct), [pneumonia-xray-resnet50](https://github.com/AbdGhni/pneumonia-xray-resnet50), [ecg-arrhythmia](https://github.com/AbdGhni/ecg-arrhythmia), [heart-sound-classifier](https://github.com/AbdGhni/heart-sound-classifier): smaller baselines on CT, chest X-ray, ECG and phonocardiograms.

All projects use public or synthetic data. They are research prototypes, not medical devices.

## Tools

Python, PyTorch, TensorFlow/Keras, scikit-learn, scikit-survival, SQL, DuckDB, Databricks, Azure, Gradio, Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/abdullah-ghani-165637302/)
