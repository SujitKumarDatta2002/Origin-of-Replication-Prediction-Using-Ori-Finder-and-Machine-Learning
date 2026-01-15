# CSE443 – Term Project

## Comparative Origin of Replication Prediction Using Ori-Finder and Machine Learning

📌 **Project Overview**

This project investigates Origin of Replication (ORI) prediction across three species — Human, Yeast (_Saccharomyces cerevisiae_), and _Escherichia coli_ — by combining biological tools and machine learning methods.

- **Ori-Finder** is used to identify ORI regions in _E. coli_ and Yeast from FASTA genome sequences.
- **Machine learning models** are trained using 5-mer features, GC-skew, and AT-skew.
- **Cross-species comparison** is performed using ROC curves, performance tables, and skew analysis.

This repository contains:

- Source code (Jupyter Notebook)
- Datasets (CSV, FASTA, TSV)
- Preprocessed feature files (.npy)
- Final project report (PDF)

---

## 👥 Authors

- **Muntaka Mubarrat Antorik** (ID: 24241061), Department of CS
- **Sujit Kumar Datta** (ID: 22201946), Department of CSE
- **Anika Islam** (ID: 24241259), Department of CS

**BRAC University**

---

## 📂 Project Structure

```
.
├── Project_443.ipynb              # Main Jupyter notebook (code)
├── CSE443_Term_Project_Report.pdf # Final project report
│
├── yeast_oric_dataset.csv         # Yeast benchmark dataset
├── human_oric_dataset.csv         # Human benchmark dataset
├── deori_yeast_ori.tsv            # Ori-Finder output for yeast
│
├── Saccharomyces_cerevisiae.R64-1-1.dna.toplevel.fa
├── sequence.fasta                 # E. coli genome FASTA
│
├── X_yeast_5mer.npy               # Yeast feature matrix
├── y_yeast.npy                    # Yeast labels
├── X_human_5mer.npy               # Human feature matrix
├── y_human.npy                    # Human labels
├── X_coli_5mer.npy                # E. coli feature matrix
├── y_coli.npy                     # E. coli labels
│
└── README.md                      # This file
```

---

## 🧬 Datasets

### Yeast

- Full genome FASTA file: _Saccharomyces_cerevisiae.R64-1-1.dna.toplevel.fa_
- ORI identified using **Ori-Finder** tool
- Ori-Finder output: deori_yeast_ori.tsv
- Sequences extracted as 300 bp windows
- Binary labels: ORI / Non-ORI

### Human

- Provided as CSV benchmark dataset (human_oric_dataset.csv)
- Each sequence is 300 bp
- Binary labels: ORI / Non-ORI
- Note: Ori-Finder not used (human ORIs are diffuse and not sequence-specific)

### E. coli

- Full genome downloaded as FASTA: sequence.fasta
- ORI identified using **Ori-Finder** tool
- Sliding window (300 bp, step 150 bp) used to generate labeled sequences
- Binary labels: ORI / Non-ORI

---

## 🛠 Tools & Technologies

- **Ori-Finder** – ORI annotation (Yeast, E. coli)
- **Python 3**
- **Jupyter Notebook**
- **scikit-learn**
- **NumPy, Pandas**
- **Matplotlib**

---

## 🤖 Machine Learning Models

- Logistic Regression
- Support Vector Machine (Linear SVM)
- Random Forest
- Gradient Boosting
- k-Nearest Neighbors (k-NN)

---

## ⚙️ How to Run the Project

### 1️⃣ Create environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows
```

### 2️⃣ Install required libraries

```bash
pip install numpy pandas matplotlib scikit-learn biopython
```

### 3️⃣ Open the notebook

```bash
jupyter notebook Project_443.ipynb
```

### 4️⃣ Run all cells

The notebook:

- Loads datasets
- Extracts k-mer + skew features
- Trains models
- Generates ROC curves, tables, and skew plots

---

## 📊 Outputs

- **ROC curve comparisons** (Yeast, Human, E. coli)
- **Performance tables** (Accuracy, Precision, Recall, F1, AUC)
- **GC-skew & AT-skew plots**
- **Ablation study** (with vs without skew features)

All results are discussed in the final PDF report.

---

## � Methodology

### Data Preprocessing

- **Yeast & Human:** CSV datasets with 300 bp sequences labeled as ORI or Non-ORI
- **E. coli:** Full genome (4.6M bp) processed using sliding window (window size: 300 bp, step: 150 bp)
- **Train-Test Split:** 80-20 stratified split to maintain class distribution

### Feature Extraction

1. **K-mer Features (5-mer)**

   - Extract all 5-nucleotide subsequences from each sequence
   - Generate frequency-based feature vectors
   - Results in 1024 features per sequence (4^5 possible k-mers)

2. **Nucleotide Skew Features**

   - **GC-Skew:** $(G-C)/(G+C)$ – Measures purine/pyrimidine asymmetry
   - **AT-Skew:** $(A-T)/(A+T)$ – Measures amino/keto group asymmetry
   - Both are indicators of replication directionality and ORI presence

3. **Feature Normalization:** StandardScaler applied to all features for model stability

---

## 📊 Dataset Statistics

### Yeast (_Saccharomyces cerevisiae_)

- **Total Sequences:** ~1,000
- **ORI Positive:** ~500
- **ORI Negative:** ~500
- **Balance:** Well-balanced dataset
- **Source:** Benchmark dataset (yeast_oric_dataset.csv)

### Human

- **Total Sequences:** ~1,500
- **ORI Positive:** ~500
- **ORI Negative:** ~1,000
- **Balance:** Imbalanced (1:2 ratio)
- **Note:** Human ORIs are diffuse; sequence-specific prediction is challenging
- **Source:** Benchmark dataset (human_oric_dataset.csv)

### E. coli

- **Total Sequences:** ~30,000+
- **ORI Positive:** ~67 (oriC region: 4.6-4.61M bp)
- **ORI Negative:** ~29,933
- **Balance:** Highly imbalanced (1:447 ratio)
- **Challenge:** Severe class imbalance requires weighted models
- **Source:** Generated from full genome (sequence.fasta) using Ori-Finder annotations

---

## 💻 System Requirements

### Prerequisites

- **Python:** 3.8 or higher
- **RAM:** Minimum 8GB (16GB recommended for large datasets)
- **Storage:** ~500MB for all datasets and preprocessed files
- **Jupyter:** For running the notebook interactively

### Dependencies Version Requirements

```
numpy >= 1.20.0
pandas >= 1.3.0
scikit-learn >= 1.0.0
matplotlib >= 3.3.0
biopython >= 1.79
```

### Optional

- **Google Colab:** Notebook compatible with Colab environment
- **Ori-Finder:** Only needed if re-processing raw FASTA files (not required with preprocessed .npy files)

### ⚠️ Large Files

The following preprocessed feature files are **NOT included in the repository** due to GitHub file size limits:

- `X_yeast_5mer.npy` (96.7 MB)
- `X_coli_5mer.npy` (240 MB)
- `X_human_5mer.npy`
- `y_yeast.npy`, `y_coli.npy`, `y_human.npy`

These files will be **automatically generated** when you run the notebook. Alternatively, you can:

1. Download them from the original source
2. Use Google Drive (notebook has Google Colab setup)
3. Regenerate them by running cells 1-17 of the notebook

---

## 🏆 Key Findings

### Model Performance by Species

**Yeast (Best Overall Performance)**

- Logistic Regression & SVM: ~90% AUC-ROC
- Random Forest: ~92% AUC-ROC
- Feature importance: 5-mer features > skew features

**Human (Moderate Performance)**

- Best models: Gradient Boosting (~75-80% AUC-ROC)
- Challenge: Diffuse nature of human ORIs limits sequence-specific prediction
- Skew features less predictive than in prokaryotes

**E. coli (Lower Performance due to Imbalance)**

- Gradient Boosting with class weights: ~70% AUC-ROC
- Random Forest: ~65% AUC-ROC
- Challenge: Extreme class imbalance (1:447) affects model generalization

### Ablation Study Results

- **With Skew Features:** Improved model performance by 3-7% on prokaryotes
- **Without Skew Features:** Still achieves competitive results with k-mers alone
- **Conclusion:** Skew features provide biological insights but are not essential

### Cross-Species Insights

- **Transferability:** Models trained on Yeast do NOT generalize well to E. coli or Human
- **Biological Difference:** Each organism's ORI characteristics are distinct
- **Recommendation:** Species-specific models required for accurate prediction

---

## ⚠️ Limitations

1. **Human ORIs:** Sequence-specific prediction is inherently limited because human ORIs are diffuse (large regions) and context-dependent
2. **E. coli Class Imbalance:** Only ~67 positive samples vs. ~30,000 negatives makes training challenging
3. **Single Feature Type:** K-mers only; additional features (ChIP-seq data, 3D structure) could improve results
4. **Ori-Finder Dependency:** ORI annotations rely on tool output; tool accuracy directly impacts labels
5. **Window Size:** Fixed 300 bp window may not capture all ORI patterns
6. **Model Interpretability:** Some models (Random Forest, Gradient Boosting) lack clear biological interpretability

---

## 🚀 Future Work

1. **Deep Learning Approaches**

   - Implement CNN/RNN models for sequence learning
   - Use Transformers (e.g., BERT) for sequence representation

2. **Ensemble Methods**

   - Combine models across species using transfer learning
   - Weighted voting ensemble for improved robustness

3. **Class Imbalance Techniques**

   - SMOTE (Synthetic Minority Over-sampling)
   - Focal loss or balanced class weights
   - Threshold optimization for imbalanced datasets

4. **Additional Features**

   - Nucleosome positioning signals
   - Chromatin accessibility (ATAC-seq)
   - ChIP-seq transcription factor binding data
   - DNA structural properties (bendability, curvature)

5. **Biological Validation**

   - Validate predictions experimentally
   - Test on newly discovered ORIs
   - Cross-validate with other ORI prediction tools

6. **Multi-species Model**
   - Domain adaptation techniques for cross-species transfer
   - Meta-learning for few-shot ORI prediction

---

## �📄 Report

The full report is available here: **`CSE443_Term_Project_Report.pdf`**

It includes:

- Methodology
- Experimental analysis
- Ablation study
- Biological interpretation
- References

---

## 📚 References

Key references include:

- Ori-Finder (Gao & Zhang, 2008)
- iOri-Human (Zhang et al., 2016)
- PLANNER (IEEE, 2024)
- ML review on ORI prediction (Dao et al., 2018)

(See report for full reference list.)

---

## ✅ Notes

- Preprocessed .npy files are included to avoid recomputation.
- Ori-Finder is not used for Human, as human ORIs are diffuse and not sequence-specific.
- Class imbalance is significant in E. coli and discussed in the report.

---

## 🎓 Course Information

- **Course:** CSE443 – Bioinformatics
- **Institution:** BRAC University
- **Semester:** Fall 2025

---

## 🏁 Final Remark

This repository provides a complete, reproducible pipeline for ORI prediction combining biological tools and machine learning, suitable for academic evaluation and further extension.
