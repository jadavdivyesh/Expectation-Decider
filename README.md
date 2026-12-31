<div align="center">

# -- ! Expectation Decider ! --
### *Probability Analysis of Student Performance Using Python*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Probability](https://img.shields.io/badge/Probability-Binomial%20%26%20Bayes-9C27B0?style=for-the-badge&logo=wolframmathematica&logoColor=white)](https://en.wikipedia.org/wiki/Bayes%27_theorem)

<br/>

---

## video link: https://drive.google.com/file/d/1srZCbnnFAoKcBqTeBgzTePFUaVovoi8_/view?usp=sharing

---

> *"Probability doesn't predict one student — it tells you what to expect from many."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🎲 Part A — Probability Basics & Distribution](#-part-a--probability-basics--distribution)
- [🔵 Part B — Venn Diagram & Contingency Table](#-part-b--venn-diagram--contingency-table)
- [🧮 Part C — Bayes' Theorem](#-part-c--bayes-theorem)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

**Expectation Decider** is a college probability project that analyzes the exam performance of **200 students**. A Jupyter Notebook builds a simulated dataset, then answers probability questions on it: basic and empirical probabilities, a binomial probability distribution, a Venn diagram, a contingency table with joint, marginal and conditional probabilities, and Bayes' theorem.

> The dataset is simulated for academic practice. It is **not** real institute data.

This project is designed to:
- Practice **empirical probability** from a real-looking dataset
- Build a **binomial probability distribution** for a random variable
- Use **Venn diagrams** and **contingency tables** to compare events
- Apply **conditional probability** and **Bayes' theorem**
- Turn numbers into a clear **interpretation** of what affects exam results

---

## 🎯 Problem Statement

> **Objective:** Analyze student data with probability concepts to understand how study habits and participation relate to passing the final exam.

| 📂 Column | 📄 Type | 🔍 Description |
|-----------|---------|----------------|
| study_hours | Number | Weekly study hours (2.7 to 18.0) |
| attendance | Number | Attendance percentage (44.6 to 100) |
| group_discussion | Yes / No | Whether the student joins group discussions |
| previous_test_score | Number | Score in the previous test (26 to 99) |
| final_exam_pass | Pass / Fail | Final exam result |

The dataset has **200 rows** and **no missing values**.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🎲 **Reproducible Dataset** | Generated with `numpy` and a fixed seed (`42`), saved as `students_dataset.csv` |
| 📊 **Empirical Probabilities** | P(Pass), P(Study > 10 hours), P(Attendance > 80%) |
| 📈 **Binomial Distribution** | Random variable X: students passing out of 3 |
| 🔵 **Venn Diagram** | Study > 10 hours vs Attendance > 80%, drawn with Matplotlib |
| 🧾 **Contingency Table** | Group discussion vs final result with totals |
| 🔗 **Joint, Marginal & Conditional** | Joint, marginal and conditional probabilities compared |
| 🧮 **Bayes' Theorem** | Solved with total probability, then Bayes' rule |
| 📉 **Result Chart** | Pass vs Fail bar chart |

---

## 🏗️ Project Structure

```
📦 expectation-decider/
│
├── 📄 Expectation_Decider.ipynb      ← Main notebook (dataset + all analysis)
├── 📄 students_dataset.csv           ← Generated dataset (200 students)
│
├── 🖼️ 1_probability_distribution.png ← Binomial distribution chart
├── 🖼️ 2_venn_diagram.png             ← Study hours vs attendance Venn diagram
├── 🖼️ 3_pass_fail_results.png        ← Final exam results chart
│
└── 📄 README.md                      ← Project documentation
```

---

## 🔄 Project Workflow

```
Generate Dataset (200 students, seed = 42)
      │
      ▼
┌─────────────────────────────┐
│   1. Understand the Data    │  ← Shape, missing values, summary
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   2. Empirical Probabilities│  ← P(Pass), P(A), P(B)
└────────────┬────────────────┘
             │
     ┌───────┴────────┐
     ▼                ▼
┌─────────────┐   ┌──────────────────┐
│ 3. Binomial │   │  4. Venn Diagram │
│ Distribution│   │  A and B counts  │
└──────┬──────┘   └────────┬─────────┘
       └─────────┬─────────┘
                 ▼
┌─────────────────────────────┐
│   5. Contingency Table      │  ← Joint · Marginal · Conditional
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   6. Interpret Relationship │
└────────────┬────────────────┘
             │
             ▼
   7. Bayes' Theorem → Final Summary ✅
```

---

## 🎲 Part A — Probability Basics & Distribution

### 📝 1. Empirical Probabilities

> Probability = favourable students / total students (200).

**Logic:**
```python
pass_count = (df["final_exam_pass"] == "Pass").sum()
print(f"P(Pass) = {pass_count}/{total} = {pass_count/total:.4f}")
```

| Event | Count | Probability |
|-------|-------|-------------|
| Pass | 115 | 115 / 200 = **0.5750** |
| Fail | 85 | 85 / 200 = 0.4250 |
| Study > 10 hours (A) | 83 | 83 / 200 = **0.4150** |
| Attendance > 80% (B) | 92 | 92 / 200 = **0.4600** |

---

### 🎲 2. Random Variable and Binomial Distribution

> Let **X** = number of students who pass out of 3 selected students. Model: Binomial with `n = 3` and `p = 0.575` (observed pass proportion).

**Logic:**
```python
p = pass_count / total
probs = [math.comb(3, x) * p**x * (1-p)**(3-x) for x in range(4)]
mean_x = 3 * p
variance_x = 3 * p * (1 - p)
```

| X (students passing) | Probability |
|----------------------|-------------|
| 0 | 0.0768 |
| 1 | 0.3116 |
| 2 | **0.4215** |
| 3 | 0.1901 |

**Mean = np = 1.7250** and **Variance = np(1 − p) = 0.7331**

<div align="center">

<img src="Assets/1_probability_distribution.png" alt="Probability Distribution for X out of 3 Students" width="70%"/>

</div>

---

## 🔵 Part B — Venn Diagram & Contingency Table

### 🔵 3. Venn Diagram Counts

> **A:** study hours > 10 · **B:** attendance > 80%

| Region | Students |
|--------|----------|
| A only | 46 |
| Both A and B | 37 |
| B only | 55 |
| Neither | 62 |
| **Total** | **200** |

<div align="center">

<img src="Assets/2_venn_diagram.png" alt="Venn Diagram: Study Hours and Attendance" width="70%"/>

</div>

---

### 🧾 4. Contingency Table

> Group discussion vs final exam result.

| Group Discussion | Pass | Fail | Total |
|------------------|------|------|-------|
| Yes | 45 | 25 | 70 |
| No | 70 | 60 | 130 |
| **Total** | **115** | **85** | **200** |

**Logic:**
```python
contingency = pd.crosstab(df["group_discussion"], df["final_exam_pass"])
conditional_probability = yes_pass / yes_total
```

| Probability | Formula | Value |
|-------------|---------|-------|
| **Joint** P(Discussion Yes and Pass) | 45 / 200 | **0.2250** |
| **Marginal** P(Pass) | 115 / 200 | **0.5750** |
| **Conditional** P(Pass \| Discussion Yes) | 45 / 70 | **0.6429** |

---

### 🔍 5. Relationship Interpretation

| Observation | Meaning |
|-------------|---------|
| P(Pass \| Yes) = 0.6429 is higher than P(Pass) = 0.5750 | In this sample, discussion participants pass more often, which suggests an association |
| Pass rate without discussion = 70 / 130 = 0.5385 | Lower than for participants |
| The events can happen together | They are **not mutually exclusive** |

> The difference is evidence of dependence **in this sample only**. It does not prove that group discussion causes better results.

---

## 🧮 Part C — Bayes' Theorem

### 📝 6. Values Given in the Assignment

> `P(H|P) = 0.70`, `P(H|F) = 0.40`, `P(H) = 0.60`, where H is high attendance, P is pass and F is fail.

**Step 1 — Find P(Pass) using total probability:**
```
P(H) = P(H|P)·P(P) + P(H|F)·(1 − P(P))
0.60 = 0.70·q + 0.40·(1 − q)
q = (0.60 − 0.40) / (0.70 − 0.40) = 0.6667
```

**Step 2 — Apply Bayes' theorem:**
```
P(P|H) = P(H|P)·P(P) / P(H) = (0.70 × 0.6667) / 0.60 = 0.7778
```

**Logic:**
```python
p_pass = (p_high - p_high_given_fail) / (p_high_given_pass - p_high_given_fail)
p_pass_given_high = p_high_given_pass * p_pass / p_high
```

| Result | Value |
|--------|-------|
| P(Pass) | **0.6667** |
| P(Pass \| High attendance) | **0.7778 = 77.78%** |

> These values come from the assignment, so P(Pass) = 0.6667 differs from the observed 0.5750 in the dataset.

---

### 📉 7. Final Result Chart

<div align="center">

<img src="Assets/3_pass_fail_results.png" alt="Final Examination Results" width="70%"/>

</div>

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 🐍 **Python** | 3.8+ | Core language |
| 📓 **Jupyter Notebook** | Any | Running and presenting the analysis |
| 🐼 **Pandas** | Latest | Data handling, summary and `crosstab` |
| 🔢 **NumPy** | Latest | Random dataset generation with `default_rng(42)` |
| 📊 **Matplotlib** | Latest | Bar charts and Venn diagram |
| ➗ **math** | Built-in | `math.comb` for binomial probabilities |

---

## 📈 Results & Insights

After running the notebook, the following results are produced:

- ✅ **Pass rate:** 115 of 200 students passed, so P(Pass) = **0.5750**
- 📚 **Study habits:** 41.5% study more than 10 hours; 46.0% have attendance above 80%
- 🔵 **Overlap:** 37 students meet both conditions; 62 meet neither
- 🎲 **Distribution:** with 3 students, exactly **2 passing** is the most likely outcome (0.4215)
- 🗣️ **Group discussion:** pass rate is **64.3%** for participants against **57.5%** overall
- 🧮 **Bayes:** P(Pass | High attendance) = **77.78%** using the assignment's values
- ⚠️ **Limit:** the dataset is simulated, so conclusions apply only to this sample

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Covers the core probability topics in one notebook |
| 🔄 **Reproducible** | Fixed seed gives the same dataset every time |
| 📊 **Visual** | Distribution, Venn diagram and result chart included |
| 🧮 **Step by Step** | Each formula is shown next to its code |
| 🧪 **Extensible** | Easy to add correlation, logistic regression or hypothesis tests |
| 🖥️ **Lightweight** | Needs only Python and three common libraries |
| 📖 **Readable** | Notebook sections follow the order of the assignment |
| 🛡️ **Honest Interpretation** | States clearly that association is not causation |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Divyesh Jadav

[![GitHub](https://img.shields.io/badge/GitHub-jadavdivyesh-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jadavdivyesh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/your-profile/)

> *"Every probability starts with counting — just like every analysis starts with data."*

**🎓 Role:** BCA Student | Aspiring Data Analyst \
**📍 Location:** Surat, India\
**🛠️ Skills:** Python · Pandas · Probability · Data Visualization · Jupyter Notebook

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📚 [Python Official Docs](https://docs.python.org/3/) — Official Python language reference
- 🐼 [Pandas Documentation](https://pandas.pydata.org/docs/) — DataFrames and `crosstab`
- 🔢 [NumPy Random Generator](https://numpy.org/doc/stable/reference/random/generator.html) — Reproducible random data
- 📊 [Matplotlib Documentation](https://matplotlib.org/stable/) — Charts and shapes
- 🎲 [Khan Academy — Probability](https://www.khanacademy.org/math/statistics-probability) — Probability concepts
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 29 December, 2026*

</div>
"# Expectation-Decider" 
