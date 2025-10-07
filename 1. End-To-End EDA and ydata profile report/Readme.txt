End-to-End Exploratory Data Analysis on Titanic Dataset

This project performs a complete Exploratory Data Analysis (EDA)on the famous Titanic dataset, including data cleaning, visualization, and automated data profiling using YData Profiling (formerly `pandas-profiling`).


## 📂 Project Structure

├── geeks4geeks.py             # Main Python script for EDA and data cleaning
├── titanic_report.html        # Auto-generated data profiling report (YData Profiling)
├── README.md                  # Project documentation

---

## 🧠 Overview

The goal of this project is to analyze the Titanic dataset and uncover key patterns related to passenger survival.
Steps performed:

1. Load and inspect the dataset.
2. Handle missing values in key columns.
3. Engineer new features (`HasCabin`).
4. Visualize and summarize key statistics.
5. Generate an automated YData Profiling report for comprehensive analysis.

---

## 🧰 Technologies Used

* Python 3
* Pandas – data manipulation
* NumPy – numerical operations
* Matplotlib & Seaborn* – data visualization
* YData Profiling – automated EDA report generation

---

## ⚙️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/rohithkkumar/titanic.csv.git
cd titanic.csv
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or manually install the main packages:

```bash
pip install pandas numpy matplotlib seaborn ydata-profiling
```

### 3. Run the script

```bash
python geeks4geeks.py
```

This will:

* Load and clean the Titanic dataset.
* Perform basic EDA.
* Generate a Titanic Profiling Report saved as `titanic_report.html`.

### 4. View the profiling report

Open the generated file:

```
titanic_report.html
```

---

## 📊 Sample Output

The YData Profiling Report provides:

* Variable statistics (counts, means, standard deviations)
* Missing values summary
* Correlation matrix
* Distribution plots
* Duplicate detection
* Data type overview

> Example output
> `Titanic Dataset Profiling Report` generated on 2025-10-07 by YData Profiling v4.17.0

---

## 📈 Insights from EDA

* ~38% of passengers survived.
* The average passenger age was ~30 years.
* Ticket fares show extreme outliers (max fare ≈ 512).
* Missing values mainly occur in `Age`, `Cabin`, and `Embarked`.
* A derived feature `HasCabin` improves data quality analysis.

---

## 🧑‍💻 Author

Rohith k Kumar
📧 Rohithkkumar434@gmail.com
🔗 https://github.com/Rohithkumar434

---

