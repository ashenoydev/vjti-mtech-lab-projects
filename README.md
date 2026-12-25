# VJTI M.Tech Lab Projects

A structured collection of lab experiments, coursework implementations, and projects completed during the **M.Tech** program at **Veermata Jijabai Technological Institute (VJTI)**.

All notebooks are provided in **two versions**:
- **`colab/`** — Original Google Colab notebooks (using `google.colab.drive`, `files.upload()`, and Colab-specific setup commands).
- **`local/`** — Adapted for running locally on a PC (using relative `./data` and `./outputs` paths, `kagglehub.dataset_download()`, and auto-detected CPU/GPU execution).
- **`reports/`** — Lab experiment PDFs, Power BI dashboards, evaluation plots, and metrics.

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
│   ├── Sem1_Analysis_of_Algorithms/
│   ├── Sem1_Data_Analytics/
│   ├── Sem1_Data_Visualization/
│   ├── Sem2_Big_Data_Analytics/
│   ├── Sem2_Optimization_Methods/
│   ├── Sem2_Text_Analytics/
│   ├── Sem2_Vision_Analytics/
│   └── Projects_and_Misc/
├── reports/                        # Lab reports (PDFs), plots, and metrics
├── requirements.txt                # Python dependencies for local execution
└── .gitignore                      # Excludes large model weights & checkpoints
```

---

## Subjects & Contents

### Semester 1
- **Analysis of Algorithms (`Sem1_Analysis_of_Algorithms`)**: Algorithm analysis, complexity experiments, and lab reports (`AA_P1`–`AA_P4`).
- **Data Analytics (`Sem1_Data_Analytics`)**: Exploratory data analysis, classification, clustering, and statistical modeling (`DA_P1`–`DA_P5_2`, `DV_P6`).
- **Data Visualization (`Sem1_Data_Visualization`)**: Python visualization (`DV_P1`–`DV_P3`), Power BI dashboard (`DV_P4.pbix`), and visualization reports.

### Semester 2
- **Big Data Analytics (`Sem2_Big_Data_Analytics`)**: Hadoop/MapReduce setup (`BDA_Exp1`), speech transcription & keyword spotting with Faster-Whisper (`BDA_Exp10`), and experiment reports (`BDA_Exp1`–`BDA_Exp10`).
- **Optimization Methods (`Sem2_Optimization_Methods`)**: Multi-objective optimization with NSGA-II for Football Team Selection (`OM_NSGA2_Football_Team_Selection.ipynb`), plus MATLAB implementations for GWO, NSABC, NSGA-II, and NSGA-III (`local/Sem2_Optimization_Methods/matlab/`).
- **Text Analytics (`Sem2_Text_Analytics`)**: Sentiment classification, sequence modeling, English-to-Hindi NMT (`TA_P1_3`, `TA_P3`), and NER/evaluation plots.
- **Vision Analytics (`Sem2_Vision_Analytics`)**: Image processing, CNNs/transfer learning on CIFAR-10 & Intel Image Classification, Neural Style Transfer (`VA_P4`), and DCGANs on MNIST & CelebA (`VA_P5_*`).

### Projects & Miscellaneous (`Projects_and_Misc`)
- `DL_Project_V1.ipynb`: Nighttime object detection using BDD100K, ExDark, and NightOwl datasets with Ultralytics YOLO.
- `NLP_Project.ipynb`: Text-to-SQL generation using the Spider dataset and Seq2Seq transformers.
- `Results_1.ipynb` & `Results_2.ipynb`: Rice ViT model evaluation and figure generation.
- `sst.ipynb` & `TA_P1.ipynb`: Sentiment analysis and tabular deep learning experiments.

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

> **Note on Datasets & Checkpoints**:
> - Notebooks using Kaggle datasets download them automatically via `kagglehub` (ensure your Kaggle credentials are configured if required by a dataset).
> - Trained model weights and large checkpoints (`.pth`, `.keras`, `.h5`, `ckpt-*`) are excluded from Git via `.gitignore`.
> - For vision notebooks that previously used Colab's `files.upload()`, update the `image_path` variable to point to a local image file.
