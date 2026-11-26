# Mathematics & Advanced Statistics Practical Project (Set A)

A Python-based statistical analysis and linear algebra project evaluating a synthetic dataset of 5,000 student records (`students_scores.csv`).

## Project Overview

This repository contains the theoretical concepts, data generation script, statistical computations, visualizations, and vector operations required for the Mathematics & Advanced Statistics practical examination.

### Project Structure

- `students_scores.csv` — Synthetic dataset containing 5,000 student records (`Student_ID`, `Age`, `Math_Score`, `Science_Score`, `English_Score`, `Hours_Studied`, `Pass_Fail`).
- `practical_analysis.ipynb` — Jupyter Notebook implementing Steps 1 to 4 of the practical assignment.
- `Practical_Report.pdf` — Final submission report containing Part A theory answers, Part B execution outputs/plots, and key analytical insights.
- `README.md` — Documentation and setup guide for the project.

---

## Features & Analysis Steps

1. **Synthetic Data Generation:** Generates 5,000 student records with realistic correlations between study hours and subject scores.
2. **Step 1 — Central Tendency & Dispersion:**
   - Computes Mean (`66.85`), Median (`66.90`), and Mode (`100.00`) for `Math_Score`.
   - Computes Range (`84.30`), Variance (`229.89`), and Standard Deviation (`15.16`) for `Science_Score`.
3. **Step 2 — Probability Basics:**
   - Calculates overall pass probability `P(Pass = 1)` (`94.62%`).
   - Builds a contingency table comparing `Pass_Fail` against `Hours_Studied > 5`.
   - Computes conditional probability `P(Pass | Hours_Studied > 5)` (`99.62%`).
4. **Step 3 — Distribution & Visualization:**
   - Plots a Histogram overlaid with a Normal Distribution curve for `Math_Score`.
   - Evaluates Skewness (`-0.0245`) and Kurtosis (`-0.4533`) for `Science_Score`.
   - Generates a Q-Q Plot for `English_Score` to assess normality.
5. **Step 4 — Linear Algebra Mini Task:**
   - Represents the first 5 students' `Math_Score` and `Science_Score` values as vectors.
   - Computes Dot Product (`19303.75`), L1 Norm (`302.00`), L2 Norm (`136.02`), and the angle between the two vectors (`8.49°`).

---

## Tech Stack & Dependencies

- **Python 3.8+**
- **NumPy** — Vector operations and synthetic data generation
- **Pandas** — Data manipulation and contingency tables
- **Matplotlib** — Histograms and probability visualizations
- **SciPy** — Normal PDF fitting and Q-Q probability plots
- **Jupyter Notebook** — Interactive execution environment

---

## How to Run

1. **Install required libraries:**
   ```bash
   pip install numpy pandas matplotlib scipy jupyter
   ```

2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

3. **Execute the Notebook:**
   - Open `practical_analysis.ipynb`.
   - Run all cells sequentially (`Cell -> Run All`).
   - Running the first cell will automatically generate `students_scores.csv` in the working directory and display all statistical metrics and charts.

---

## Key Analytical Insights

- **Impact of Study Hours:** Students studying more than 5 hours achieve a **99.62%** pass rate compared to the overall pass rate of **94.62%**.
- **Balanced Distribution:** The near-identical mean (`66.85`) and median (`66.90`) for `Math_Score`, alongside near-zero skewness (`-0.0245`) for `Science_Score`, confirm an approximately normal distribution.
- **Subject Alignment:** A small angle (`8.49°`) between the Math and Science score vectors indicates strong positive alignment in student performance across both subjects.