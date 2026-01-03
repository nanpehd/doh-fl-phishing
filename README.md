# Federated Learning for Zero-Day Phishing Detection in DNS-over-HTTPS Traffic

**A Comparative Analysis of Centralized and Federated Neural Networks**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-1.x-orange)](https://pytorch.org/)
[![Flower](https://img.shields.io/badge/Flower-FL%20Framework-green)](https://flower.dev/)

## 📋 Overview

This repository contains the complete implementation of my MSc Cyber Security dissertation research comparing centralized and federated neural networks for detecting zero-day phishing attacks in DNS-over-HTTPS (DoH) traffic.

### Key Findings

- **Deployment Gap Identified**: 47.87 percentage point performance gap between controlled laboratory conditions (97.87% accuracy) and realistic production scenarios (50.00% accuracy)
- **Bias Amplification Proven**: Federated Learning amplifies distributional bias (100% FPR) compared to centralized training (67% FPR) under identical conditions
- **Solution Demonstrated**: FL achieves statistical parity with centralized benchmarks (p > 0.05) when mandatory 1:1 class balancing is enforced

## 🎯 Research Objectives

**RO1**: Establish centralized baseline performance under ideal IID conditions  
**RO2**: Diagnose temporal distribution characteristics through forensic analysis  
**RO3**: Quantify whether FL amplifies distributional bias relative to centralized training  
**RO4**: Measure the deployment gap between realistic vs. controlled conditions  
**RO5**: Determine if FL can achieve parity with centralized benchmarks when data balancing is enforced

## 📊 Dataset

**Source**: CIRA-CIC-DoHBrw-2020 Dataset  
**Total Samples**: 269,643 (215,714 Training / 53,929 Testing)  
**Class Distribution**: 195,907 Malicious (91%) vs. 19,807 Benign (9%)  
**Features**: 33 behavioral features (flow statistics, packet timings, byte distributions)

### Download Dataset

The dataset can be obtained from:
- **Official Source**: [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/dohbrw-2020.html)
- Place the following files in the project root:
  - `l2-benign.csv`
  - `l2-malicious.csv`

> **Note**: Due to GitHub file size limits (100 MB), the raw CSV files are not included in this repository. Download instructions are provided above.

## 🏗️ Project Structure

```
doh-fl-phishing/
├── 01_eda.ipynb                      # Main experimental notebook
├── balanced_training_data.xlsx       # Processed balanced dataset
├── central_lr_model.pkl             # Trained centralized Logistic Regression model
├── feature_names.pkl                # Feature column names
├── fedavg_global_model.pt           # Trained Federated Learning model
├── scaler.pkl                       # Data scaler for normalization
├── fedavg_test_metrics.txt          # Evaluation metrics
├── fedavg_test_report.png           # Classification report visualization
├── Final_Thesis_Comparison.png      # Results comparison chart
├── pr_fedavg_test.png              # Precision-Recall curve
├── roc_fedavg_test.png             # ROC curve
├── final_distribution_analysis.xlsx # Dataset distribution analysis
├── reports/                         # Research documentation
│   └── Final_Research_Report.docx
├── README.md                        # This file
├── requirements.txt                 # Python dependencies
└── .gitignore                       # Git ignore rules
```

## 🔬 Experiments Conducted

### Preliminary Centralized Analysis (Logistic Regression)

| Experiment | Objective | Result |
|------------|-----------|--------|
| **Experiment A** | Gold Standard Baseline (IID) | 97.29% accuracy - validates feature quality |
| **Experiment B** | Feature Engineering Validation | Temporal features negligible (+0.0002%) |
| **Experiment C** | Zero-Day Trap (Non-IID Discovery) | 98.24% accuracy but ROC-AUC undefined - exposes temporal clustering |
| **Experiment D** | Forensic Injection Test | 67% False Positive Rate - quantifies centralized bias baseline |

### Federated Learning Experiments (SimpleNN)

| Experiment | Objective | Result |
|------------|-----------|--------|
| **Experiment 1** | Forensic Injection (FL vs Centralized) | 100% FPR (FL) vs 67% FPR (Centralized) - **FL amplifies bias** |
| **Experiment 2** | Realistic Deployment Simulation | 50.00% accuracy - **catastrophic failure** under production conditions |
| **Experiment 3** | Controlled Laboratory Conditions | 97.87% accuracy - **achieves parity** with centralized when balanced |
| **Experiment 4** | Pathological Stress Test | 85-87% accuracy under extreme label segregation - failure is distributional, not architectural |

## 🧠 Model Architectures

### Centralized Baseline
- **Model**: Logistic Regression with L2 regularization
- **Purpose**: Validate features and diagnose temporal bias before neural network complexity

### Federated Neural Network (SimpleNN)
```python
Linear(33, 64) → ReLU → Linear(64, 32) → Dropout(0.2) → Linear(32, 1) → Sigmoid
```
- **Framework**: Flower Federated Learning
- **Aggregation**: FedAvg and FedProx
- **Clients**: 5-10 clients depending on experiment phase

## 🚀 Getting Started

### Prerequisites

```bash
python >= 3.8
pip >= 21.0
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/nanpehd/doh-fl-phishing.git
cd doh-fl-phishing
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Download the dataset** (see Dataset section above)

4. **Run the analysis**
```bash
jupyter notebook 01_eda.ipynb
```

## 📦 Dependencies

Key libraries used:
- `pandas` - Data manipulation
- `numpy` - Numerical computing
- `scikit-learn` - Machine learning utilities
- `pytorch` - Deep learning framework
- `flwr` (Flower) - Federated learning framework
- `matplotlib`, `seaborn` - Visualization
- `imbalanced-learn` - Handling class imbalance

See `requirements.txt` for complete list.

## 📈 Results Summary

| Metric | Centralized (IID) | FL Controlled | FL Realistic | Deployment Gap |
|--------|-------------------|---------------|--------------|----------------|
| **Accuracy** | 97.63% | 97.87% | 50.00% | **47.87 pp** |
| **Precision** | 0.98 | 0.97 | 0.50 | - |
| **F1-Score** | 0.9855 | 0.98 | 0.50 | - |
| **ROC-AUC** | 0.9559 | 0.98 | undefined | - |

### Statistical Significance
- Centralized vs. FL Controlled: **NOT significant** (p > 0.05) - FL achieves parity
- FL Controlled vs. FL Realistic: **HIGHLY significant** (p < 0.001) - deployment gap is real

## 💡 Key Contributions

1. **Forensic Analysis**: Systematic characterization of temporal class skew (91% malicious concentration)
2. **Bias Amplification Proof**: Novel forensic injection methodology demonstrating FL amplifies bias
3. **Deployment Gap Quantification**: Empirical measurement of 47.87 percentage point performance gap
4. **Viability Pathway**: FL achieves parity when mandatory 1:1 class balancing is enforced
5. **Deployment Guidelines**: Evidence-based recommendations for practitioners

## ⚠️ Deployment Recommendations

Organizations deploying FL for phishing detection must:

1. **Conduct pre-deployment data audits** - Networks with >80% single-class data require balancing
2. **Enforce mandatory 40-60% class parity** through undersampling at each client
3. **Use temporal windowing** with stratified sampling to avoid attack-wave clustering
4. **Include anchor clients** with balanced data to stabilize aggregation
5. **Implement drift detection** for continuous monitoring and trigger re-balancing

## 🔮 Future Work

- **Automated Dynamic Balancing**: Implement Dynamic Reservoir Sampling for live data streams
- **Advanced Drift-Aware Algorithms**: Test FedDyn and SCAFFOLD for heterogeneous data
- **Continual Learning Integration**: Enable learning new attack signatures without catastrophic forgetting
- **Hardware-in-the-Loop Deployment**: Validate on edge hardware (Raspberry Pi, NVIDIA Jetson)

## 📚 Citation

If you use this work in your research, please cite:

```bibtex
@mastersthesis{datukun2025federated,
  title={A Comparative Analysis of Centralized and Federated Neural Networks for Zero-Day Phishing Detection: Quantifying the Deployment Gap on Non-IID Network Traffic},
  author={Datukun, Nanpeh Agabus},
  year={2025},
  school={University of the West of England, Bristol},
  type={MSc Dissertation},
  note={MSc Cyber Security}
}
```

## 📄 License

This project is part of academic research conducted at the University of the West of England (UWE Bristol).

## 👤 Author

**Nanpeh Agabus Datukun**  
MSc Cyber Security Student  
University of the West of England (UWE Bristol)  
Student ID: 24071936

## 🙏 Acknowledgments

- University of the West of England, Bristol
- Canadian Institute for Cybersecurity (CIC) for the CIRA-CIC-DoHBrw-2020 dataset
- Flower Federated Learning Framework

---

**Keywords**: Federated Learning, Phishing Detection, DNS-over-HTTPS, Non-IID Data, Deployment Gap, Bias Amplification, Neural Networks, Cybersecurity
