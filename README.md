# 📊 Student Performance Analysis

A machine learning project to analyze and predict student performance based on study habits and lifestyle factors.

---

## 📁 Project Structure

```
ML-MODELS/
├── models/
│   ├── Student_Performance.csv       # Dataset (10,000 records)
│   ├── student_performance.ipynb     # Analysis notebook
│   └── main.py                       # Main script
├── .venv/                            # Virtual environment (uv managed)
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

---

## 📊 Dataset

**File:** `Student_Performance.csv`  
**Records:** 10,000 rows × 6 columns

| Column | Type | Description |
|---|---|---|
| `Hours Studied` | int | Daily study hours (1–9) |
| `Previous Scores` | int | Scores from previous exams |
| `Extracurricular Activities` | str | Yes / No |
| `Sleep Hours` | int | Average sleep hours per day |
| `Sample Question Papers Practiced` | int | Number of practice papers done |
| `Performance Index` | float | Target variable (10–100) |

---

## ⚙️ Setup

### 1. Install `uv`

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 2. Clone & install dependencies

```bash
git clone https://github.com/your-username/ML-MODELS.git
cd ML-MODELS
uv sync
```

### 3. Run

```bash
# Notebook
uv run jupyter notebook models/student_performance.ipynb

# Script
uv run python models/main.py
```

---

## 📦 Dependencies

```toml
numpy, pandas, matplotlib, seaborn, jupyter
```

Managed via `pyproject.toml` and `uv.lock`.

---

## 🐙 Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/ML-MODELS.git
git push -u origin main
```

---

## 📄 License

MIT
