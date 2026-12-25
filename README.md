# VJTI M.Tech Lab Projects

A structured collection of lab experiments, coursework implementations, and projects completed during the **M.Tech (AI & DS)** program at **Veermata Jijabai Technological Institute (VJTI)**.

All notebooks are provided in **two versions**:
- **`colab/`** — Original Google Colab notebooks (`google.colab.drive`, `files.upload()`, Colab-specific setup).
- **`local/`** — Adapted for running locally on a PC (relative `./data` and `./outputs` paths, `kagglehub.dataset_download()`, auto-detected CPU/GPU execution).
- **`reports/`** — Lab experiment PDFs, Power BI dashboard, evaluation plots, GIFs, and metrics JSONs.

---

## Repository Structure

```text
.
├── colab/                          # Original Google Colab notebooks
│   ├── Sem1_Analysis_of_Algorithms/
│   ├── Sem1_Data_Analytics/
│   ├── Sem1_Data_Visualization/
│   ├── Sem2_Big_Data_Analytics/
│   ├── Sem2_Optimization_Methods/
│   ├── Sem2_Text_Analytics/
│   ├── Sem2_Vision_Analytics/
│   └── Projects_and_Misc/
├── local/                          # Local PC-ready notebooks & MATLAB code
├── reports/                        # Lab reports (PDFs), plots, and metrics
├── requirements.txt                # Python dependencies for local execution
└── .gitignore                      # Excludes large model weights & checkpoints
```

---

## Detailed Project Descriptions & Outputs

### Semester 1 — Analysis of Algorithms (`Sem1_Analysis_of_Algorithms`)

| Notebook | Description | Key Outputs / Findings |
| :--- | :--- | :--- |
| `AA_P1.ipynb` | Empirical time & space complexity benchmarking of sorting and searching algorithms (Merge Sort, Heap Sort, Radix Sort, etc.). | Generated `algorithm_analysis.png` comparing asymptotic growth across input sizes. |
| `AA_P2.ipynb` | Longest Common Subsequence (LCS) & 2D image/pattern matching (`4×4` patch in `16×16` image; 8-bit and 256-bit sequence alignment). | Identified 1D offset `22` (corner `(0, 22)`) in 256-bit sequence matching. |
| `AA_P3.ipynb` | Minimum Spanning Tree (MST) performance comparison: Kruskal's vs. Prim's algorithm on sparse and dense graphs. | Kruskal's: `0.1340 ms` vs. Prim's: `0.1822 ms` on sparse graphs; Prim's outperforms on dense graphs. |
| `AA_P4.ipynb` | Algorithm analysis Experiment 4. | Completed empirical analysis & documented in `reports/Sem1_Analysis_of_Algorithms/AA_E1.pdf`–`AA_E4.pdf` & `AA_H1.pdf`–`AA_H4.pdf`. |

---

### Semester 1 — Data Analytics (`Sem1_Data_Analytics`)

| Notebook | Description | Key Outputs / Metrics |
| :--- | :--- | :--- |
| `DA_P1.ipynb` | Real Estate Price Prediction using feature correlation matrix selection and regression modeling. | **MSE:** `394,650,284.97` · **R²:** `0.9466` |
| `DA_P2.ipynb` | Breast Cancer Wisconsin diagnosis using Logistic Regression with outlier removal. | **Accuracy:** `97.37%` · **Precision:** `97.62%` · **Recall:** `95.35%` · **F1-Score:** `96.47%` |
| `DA_P3.ipynb` | Decision Tree Classifier implementation and evaluation. | **Accuracy:** `90.00%` · **Weighted Precision:** `92.22%` · **Recall:** `90.00%` · **F1-Score:** `89.79%` |
| `DA_P4.ipynb` | Classification with class distribution visualization and evaluation. | **Accuracy:** `97.58%` · **Precision:** `89.61%` · **Recall:** `92.62%` · **F1-Score:** `91.09%` |
| `DA_P5_1.ipynb` | Ensemble Learning: Decision Tree vs. Bagging Classifier comparison. | **Decision Tree:** Acc `94.74%`, F1 `93.02%` · **Bagging:** Acc `95.61%`, F1 `94.12%` |
| `DA_P5_2.ipynb` | Ensemble Learning: Baseline Decision Tree vs. Boosting on Breast Cancer dataset. | **Recall:** `97.18%` (both) · **F1-Score:** `95.83%` (Baseline) → `96.50%` (Boosting) |
| `DV_P6.ipynb` | Iris dataset classification and confusion matrix evaluation. | **Overall Accuracy:** `90.00%` · **Weighted F1:** `0.90` |

---

### Semester 1 — Data Visualization (`Sem1_Data_Visualization`)

| Artifact | Description | Key Outputs |
| :--- | :--- | :--- |
| `DV_P1.ipynb` | Exploratory Data Analysis (EDA) & outlier detection on the Kaggle Diabetes dataset. | Detected and visualized `146` outliers across clinical features. |
| `DV_P2.ipynb` | Data filtering, imputation, scaling, and categorical encoding on the Electric Vehicle Specifications (2025) dataset. | Generated raw vs. processed feature distribution & box plots. |
| `DV_P3.ipynb` | Statistical & categorical visualization on the Salary dataset. | Generated categorical distributions and correlation visuals. |
| `DV_P4.pbix` / `DV_P5*.pdf` | Power BI interactive restaurant analytics dashboard (`restaurants.xlsx`) and visualization reports. | Exported dashboard & report PDFs in `reports/Sem1_Data_Visualization/`. |

---

### Semester 2 — Big Data Analytics (`Sem2_Big_Data_Analytics`)

| Artifact | Description | Key Outputs |
| :--- | :--- | :--- |
| `BDA_Exp1.ipynb` | Single-node Apache Hadoop 3.3.6 HDFS setup, NameNode/DataNode initialization, and HDFS directory operations. | Verified `DataNode` running and HDFS `/test` directory creation. |
| `BDA_Exp10.ipynb` | Audio transcription & trigger-word spotting using **Faster-Whisper** (`base`) and **Librosa** on `data/speech.mp3`. | Detected trigger words (`manager` at `14.72s`, `27.82s`; `refund` at `18.78s`, `26.22s`); saved structured output to `reports/Sem2_Big_Data_Analytics/BDA_Exp10_transcription_output.json`. |
| `BDA_Exp1.pdf`–`BDA_Exp10.pdf` | Full lab reports covering Hadoop, MapReduce, Spark, and Big Data pipelines. | Available in `reports/Sem2_Big_Data_Analytics/`. |

---

### Semester 2 — Optimization Methods (`Sem2_Optimization_Methods`)

| Artifact | Description | Key Outputs |
| :--- | :--- | :--- |
| `OM_NSGA2_Football_Team_Selection.ipynb` | Multi-objective Football Team Selection using **NSGA-II** on FIFA player data (`data/filteredplayer20.csv`). | Selected optimal 11-player squad (Best Team Index `3`) with **Overall:** `68.09`, **Attack:** `55.79`, **Defense:** `53.07`, **GK:** `16.04`. |
| `matlab/*.zip` | MATLAB implementations of metaheuristic and multi-objective optimizers: **GWO**, **NSABC**, **NSGA-II**, and **NSGA-III**. | Benchmark results & Pareto front plots documented in `reports/Sem2_Optimization_Methods/`. |

---

### Semester 2 — Text Analytics (`Sem2_Text_Analytics`)

| Artifact | Description | Key Outputs / Metrics |
| :--- | :--- | :--- |
| `TA_P1_3.ipynb` | Movie review sentiment classification using an embedding + sequence neural network (8 epochs). | **Train Accuracy:** `98.69%` · **Test Accuracy:** `86.00%` |
| `TA_P3.ipynb` | English-to-Hindi Neural Machine Translation (Seq2Seq with Attention) trained for 10 epochs. | Training loss reduced to `1.0575` (~186 s/epoch); sample translations evaluated. |
| `Exp2_metrics/` | BiLSTM comparison: Custom Word2Vec vs. FastText embeddings. | **CustomW2V BiLSTM Best Val Acc:** `69.01%` · **FastText BiLSTM Best Val Acc:** `69.90%` |
| `Exp4_plots/` & `TA_P4.pdf` | BERT Named Entity Recognition (NER) fine-tuning and evaluation. | Training/validation curves saved in `reports/Sem2_Text_Analytics/Exp4_plots/training_metrics.png`. |

![BERT NER Training Metrics](reports/Sem2_Text_Analytics/Exp4_plots/training_metrics.png)

---

### Semester 2 — Vision Analytics (`Sem2_Vision_Analytics`)

| Artifact | Description | Key Outputs / Metrics |
| :--- | :--- | :--- |
| `VA_P1_1.ipynb` | MNIST handwritten digit classification using a PyTorch Deep Neural Network (10 epochs). | **Train Accuracy:** `99.34%` · **Test Accuracy:** `98.08%` |
| `VA_P1_2.ipynb` | Custom handwritten digit recognition pipeline evaluated on 50 real-world digit samples. | **Overall Accuracy:** `76.00%` |
| `VA_P2_1.ipynb` | Fashion-MNIST classification with a Convolutional Neural Network (CNN). | **Train Accuracy:** `90.70%` · **Test Accuracy:** `90.50%` · **Test Loss:** `0.2509` |
| `VA_P2_2.ipynb` | High-resolution image preprocessing and `28×28` downscaling utility. | Outputs `28×28` normalized NumPy arrays & PNGs. |
| `VA_P3.ipynb` | Transfer learning benchmark on **Intel Image Classification** (`ResNet18`, `MobileNetV2`, `EfficientNet-B0`). | **ResNet18:** `87.83%` val acc · **MobileNetV2:** `82.17%` val acc · **EfficientNet-B0:** `79.17%` val acc |
| `VA_P4.ipynb` | Neural Style Transfer optimizing content and style representations with VGG features. | Generates stylized output images combining arbitrary content/style pairs. |
| `VA_P5_MNIST.ipynb` & `VA_P5_CelebA.ipynb` | Deep Convolutional GAN (DCGAN) trained for 100 epochs on **MNIST** and **CelebA (64×64)**. | **MNIST (Epoch 100):** Gen Loss `0.9010`, Disc Loss `1.3230` · **CelebA (Epoch 100):** Gen Loss `2.9567`, Disc Loss `0.6153`. Evolution GIF & interpolation plots in `reports/Sem2_Vision_Analytics/VA_P5/`. |
| `VA_Practical.ipynb` | CIFAR-10 image classification using MobileNet (10 epochs, `24.05 mins`). | **Test Accuracy:** `74.00%` · Confusion matrix, learning curves, and misclassified samples in `reports/Sem2_Vision_Analytics/Practical/`. |

<p align="center">
  <img src="reports/Sem2_Vision_Analytics/Practical/learning_curves.png" width="48%" alt="CIFAR-10 Learning Curves" />
  <img src="reports/Sem2_Vision_Analytics/Practical/confusion_matrix.png" width="48%" alt="CIFAR-10 Confusion Matrix" />
</p>
<p align="center">
  <img src="reports/Sem2_Vision_Analytics/VA_P5/dcgan_training_evolution.gif" width="45%" alt="DCGAN Training Evolution" />
  <img src="reports/Sem2_Vision_Analytics/VA_P5/latent_interpolation.png" width="48%" alt="DCGAN Latent Interpolation" />
</p>

---

### Projects & Miscellaneous (`Projects_and_Misc`)

| Notebook | Description | Key Outputs / Metrics |
| :--- | :--- | :--- |
| `DL_Project_V1.ipynb` | Nighttime object detection using **Ultralytics YOLO** across BDD100K, ExDark, and NightOwl datasets (15 epochs, `25.99 mins`). | Average training loss converged to `0.7453`; evaluated on ExDark and NightOwl. |
| `NLP_Project.ipynb` | Neuro-Symbolic **Text-to-SQL** generation and query repair on the **Spider** dataset using Seq2Seq transformers & `sqlglot`. | **Raw Neural Accuracy:** `50.0%` → **Neuro-Symbolic Accuracy:** `75.0%` |
| `Results_1.ipynb` & `Results_2.ipynb` | Evaluation & publication-ready visualization suite for **Rice ViT** models. | Generates Confusion Matrix, Radar Chart, ROC Curve, Throughput Efficiency, and Accuracy/Loss curves. |
| `sst.ipynb` | Stanford Sentiment Treebank (SST) fine-grained sentiment classification with early stopping. | Early stopping at epoch 15; **Best Val Accuracy:** `38.0%` |
| `TA_P1.ipynb` | Tabular deep learning on Student Performance Predictions & Loan Eligibility datasets. | **Accuracy:** `65.04%` · **Precision:** `65.04%` · **Recall:** `100.00%` · **F1-Score:** `78.82%` |

---

## Running Locally

1. **Create and activate a virtual environment**:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter**:
   ```bash
   jupyter notebook local/
   ```

> **Notes**:
> - Notebooks using Kaggle datasets download them automatically via `kagglehub`.
> - Trained model weights and large checkpoints (`.pth`, `.keras`, `.h5`, `ckpt-*`) are excluded from Git via `.gitignore`.
> - For vision notebooks that previously used Colab's `files.upload()`, update the `image_path` variable to point to a local image file.
