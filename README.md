<div align="center">

<img src="assets/KNN-Classifier-cover-rounded.png" alt="KNN Classifier cover" width="100%" />

# KNN Classifier

**k-Nearest Neighbours written from scratch with NumPy, telling genuine banknotes from forgeries with up to 100% test accuracy, swept over every k from 1 to 67 and written up as an auto-generated PDF report.**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/knn-classifier"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/KNN-Classifier/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**KNN Classifier** decides whether a banknote is **genuine or forged** from four numbers measured on its image. The classifier is written **from scratch**: no `fit()` from a library, just Euclidean distances, a sort and a vote. The script then tries **every k from 1 to 67**, plots accuracy against k and writes everything to a PDF report.

| | |
|---|---|
| 🗂️ **Dataset** | 1,372 banknotes · 4 features (`variance`, `skewness`, `curtosis`, `entropy`) · classes 0 / 1 (762 / 610) |
| ✂️ **Split** | Shuffled, then the first **960** rows train and the other **412** test (70 / 30) |
| 🔢 **k values** | 1 → 67, one full prediction pass per k |
| 🎯 **Accuracy** | **96.8–100%** for every k over 20 shuffles; **100%** for k = 1–10 in a sample run |
| ✅ **Checked against scikit-learn** | Same predictions as `KNeighborsClassifier` for **every odd k** (20 shuffles) |
| 📄 **Output** | `output.png` (accuracy vs k) and `KNN_Report.pdf` |

## 🔄 How It Works

```mermaid
flowchart LR
    A[BankNote_Authentication.csv<br/>1,372 rows] --> B[Shuffle rows]
    B --> C[Z-score each feature<br/>v − mean / std]
    C --> D[Split<br/>960 train · 412 test]
    D --> E{For k = 1 … 67}
    E --> F[Distance from each test note<br/>to all 960 training notes]
    F --> G[Take the k nearest<br/>and count votes]
    G --> H[Accuracy for this k]
    H --> E
    H --> I[output.png +<br/>KNN_Report.pdf]
```

1. **Normalise:** every feature becomes `(v − mean) / std`, so no feature dominates the distance.
2. **Measure:** for each test note, `euclidean_distance` is computed against all 960 training notes.
3. **Vote:** `argsort()[:k]` keeps the k closest notes and counts their classes. The majority wins.
4. **Break ties:** with an even k the vote can split evenly. The script then returns the class of the **first training row**.
5. **Score:** accuracy is correct predictions ÷ 412.

## 📊 Results

The split is random on every run, so the script was run 20 times with different shuffles:

<p align="center">
  <img src="assets/knn-accuracy.png" alt="Test accuracy for k = 1 to 67: about 99.8% for small k, falling slowly to about 98.2% at k = 67" width="100%" />
</p>

| k | 1 | 3 | 5 | **7** | 11 | 21 | 41 | 67 |
|---|---|---|---|---|---|---|---|---|
| **Mean accuracy** | 99.78% | 99.81% | 99.82% | **99.84%** | 99.61% | 98.99% | 98.85% | 98.20% |
| **Lowest of 20** | 99.51% | 99.51% | 99.51% | 99.51% | 98.54% | 98.30% | 98.30% | 96.84% |

- **Small k wins.** Genuine and forged notes form tight, well-separated groups, so the nearest few neighbours almost always agree. Larger k pulls in notes from the other group near the border.
- **No single best k.** k = 1 shared the top score in 8 of the 20 shuffles. In the others the best k was anywhere from 2 to 16.
- **Same as the library:** for every odd k, all 412 predictions match scikit-learn's `KNeighborsClassifier` on the same split. With an even k, up to 6 of 412 predictions differ because the two break ties differently.

Each k is also printed to the console and the report:

```text
k value : 7
Number of correctly classified instances : 412.0
Total number of instances : 412
Accuracy : 1.0
```

## 📄 The PDF Report

`main.py` writes `KNN_Report.pdf` on every run. It holds:

- the date, time and authors;
- the console block above for all 67 values of k;
- the accuracy curve (`output.png`);
- a **k / accuracy** table.

The committed [`KNN_Report.pdf`](KNN_Report.pdf) comes from an earlier run; yours will differ slightly because the split is random.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Python 3 |
| **Model** | k-Nearest Neighbours from scratch (Euclidean distance, majority vote) |
| **Data** | pandas (loading, shuffling), NumPy (z-score normalisation, distances) |
| **Reporting** | Matplotlib (accuracy curve), FPDF 1.7.2 (PDF report) |
| **Reference check** | scikit-learn `KNeighborsClassifier` (imported; the comparison code is commented out) |

## 📁 Project Structure

```text
KNN-Classifier
├── main.py                          # KNN_Classifier class, k = 1…67 sweep, plot, PDF report
├── BankNote_Authentication.csv      # 1,372 banknotes, 4 features + class
├── KNN_Report.pdf                   # report from an earlier run (regenerated by main.py)
├── .github/workflows/
│   └── python-package-conda.yml     # conda + flake8 + pytest template (fails, see above)
└── LICENSE.md
```

## 🚀 Getting Started

**Prerequisites:** Python 3.8 or newer.

```bash
git clone https://github.com/KhaledAshrafH/KNN-Classifier.git
cd KNN-Classifier
pip install numpy pandas matplotlib scikit-learn "fpdf==1.7.2"
python main.py
```

The full sweep (67 × 412 × 960 distances) takes about a minute. The script prints each k, shows the accuracy plot, and writes `output.png` and `KNN_Report.pdf` next to `main.py`. Pin `fpdf==1.7.2`: the report uses the classic PyFPDF API (`txt=`, `ln=`).

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Noura Ashraf Abdelnaby | [@NouraAshraff](https://github.com/NouraAshraff) |
| Samaa Khalifa Elsayed | [@SamaaKhalifa](https://github.com/SamaaKhalifa) |

## 🙏 Acknowledgments

The data is the [Banknote Authentication dataset](https://archive.ics.uci.edu/dataset/267/banknote+authentication) from the UCI Machine Learning Repository.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
