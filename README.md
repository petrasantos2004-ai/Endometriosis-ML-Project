# Endometriosis Classification and Biomarker Discovery

This repository contains a machine learning pipeline used to classify endometriosis status using transcriptomic (microarray) expression data and to identify candidate diagnostic biomarkers.

The analysis is based on the publicly available GEO dataset GSE51981.

---

## Objective

- Perform preprocessing and cleaning of raw GEO metadata and expression matrix.
- Train and evaluate multiple machine learning models to classify endometriosis vs. healthy controls.
- Perform feature selection and extract statistically relevant biomarkers.
- Validate biological relevance using SHAP explainability and gene annotation.

---

## Repository Contents

The repository includes:

- `dataset_cleaning.ipynb` – Notebook performing metadata extraction, harmonization, and dataset construction for ML.
- `ml_model_and_biomarker_analysis.ipynb` – Full ML pipeline: feature selection, model evaluation, ROC analysis, SHAP analysis, and biomarker export.
- `GSE51981_annotated_biomarkers.csv` – Ranked biomarker list with probe IDs, coefficients, statistical scores, and gene names.
- `requirements.txt` – Python dependencies required to run the project.
- `.gitignore` – Prevents large data files from being committed.

---

## Dataset Download (Required)

Due to file size limits, the raw GEO files and processed CSV files are not stored inside this repository.

They must be downloaded manually from the following storage link:

https://drive.google.com/drive/folders/1AS5nM2YGbmE2CzDFttAA8hmazs43N__O?usp=drive_link

After downloading, create a folder named `data/` in the project root and place the files inside:

data/
│
├── GSE51981_series_matrix.txt.gz (raw dataset)
├── GSE51981_ML_clean.csv (clean processed dataset)
└── GSE51981_ML_metadata.csv (processed metadata)


These files are excluded from version control via `.gitignore`.

---

## Installation

### Conda Environment (recommended)

conda env create -f environment.yml
conda activate endometriosis-ml

### Alternative (pip)
pip install -r requirements.txt


Required packages include:

- pandas
- numpy
- scikit-learn
- matplotlib
- shap
- scipy
- jupyter

---

## How to Run

1. Download and place dataset files into the `/data` directory.
2. Install dependencies.
3. Open Jupyter Notebook:

jupyter notebook


4. Run the notebooks in this order:

| Notebook | Purpose |
|----------|---------|
| `dataset_cleaning.ipynb` | Only needed if regenerating cleaned data from raw GEO file |
| `ml_model_and_biomarker_analysis.ipynb` | Full machine learning and biomarker analysis |

---

## Outputs Produced

Running the analysis generates:

- PCA plots (sample structure and covariate evaluation)
- Model results comparing Logistic Regression, SVM, and Random Forest
- ROC curves (test ROC-AUC ≈ 0.98 for best model)
- Volcano plot of ranked features
- SHAP interpretability plots
- Top biomarkers csv: `GSE51981_annotated_biomarkers.csv`

---

## Results Summary

- Classification performance was high across models.
- Logistic Regression with L2 regularization achieved best performance (ROC-AUC ≈ 0.98).
- Feature selection reduced ~54,675 genes to the top 500 predictive features.
- Top-ranked biomarkers included transcription factors (FOS, FOSB, EGR1), hormone metabolism genes (SULT1C2, FURIN), long non-coding RNAs (HCG11, LINC00883), and regulators of cell proliferation (NEDD1, EXO1).

These findings are consistent with known mechanisms of endometriosis, including hormonal dysregulation, inflammation, immune signaling, and altered cellular remodeling.

---

## References

Edgar, R., Domrachev, M., & Lash, A. E. (2002). Gene Expression Omnibus: NCBI gene expression and hybridization array data repository. *Nucleic Acids Research.*

Giudice, L. C. (2010). Endometriosis. *The New England Journal of Medicine.*

Additional gene annotations obtained from:

- NCBI Gene Database — https://www.ncbi.nlm.nih.gov/gene/
- UniProt — https://www.uniprot.org/
- Ensembl Biomart — https://www.ensembl.org/biomart/

---

## License

This project is released under the MIT License.


