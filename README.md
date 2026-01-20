# TOPSIS Implementation

This repository contains my complete implementation of the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method, developed as part of an academic assignment.

The project includes:
- A **command-line Python program**
- A **published PyPI package**
- A **step-by-step Jupyter Notebook explanation**
- A **simple web interface** (for demonstration)

All implementations use the **same core TOPSIS logic**, written in a clear and student-friendly manner.

---

## About TOPSIS

TOPSIS is a multi-criteria decision-making technique used to rank alternatives based on their distance from an ideal best and an ideal worst solution.

In simple terms:
- The best alternative should be **closest to the ideal solution**
- And **farthest from the worst solution**

This method is widely used in decision analysis, ranking problems, and optimization scenarios.

---

## PyPI Package

The TOPSIS implementation is published on PyPI and can be installed using pip.

🔗 **PyPI Link:**  
https://pypi.org/project/Topsis-Jivitesh-102303229/0.1.0/

### Installation

```bash
pip install Topsis-Jivitesh-102303229
````

### Command Line Usage

```bash
topsis data.xlsx "1,1,1,2,1" "+,+,-,+,+" output.csv
```

### Input Format

* CSV or Excel file
* First column: alternative names
* Remaining columns: numeric criteria values
* Weights and impacts must be comma-separated
* `+` indicates benefit criteria
* `-` indicates cost criteria

### Output

The output file contains:

* **Topsis Score**
* **Rank** (Rank 1 indicates the best alternative)

---

## Jupyter Notebook Explanation

The folder contains a Jupyter Notebook that explains the TOPSIS implementation **step by step**.

The notebook:

* Uses the **same logic** as the CLI program
* Shows intermediate matrices (normalization, weighted matrix, distances)
* Is intended for understanding, explanation, and viva purposes

This notebook is not a separate implementation — it directly mirrors the Python script logic.

---

## Web Application (Demonstration)

![Form](form.png)

![ResultSent](resultsent.png)

---

## Technologies Used

* Python 3
* NumPy
* Pandas
* Flask
* Jupyter Notebook

---

## Author

Name: **Jivitesh Singh Ahluwalia**

Roll Number: **102303229**
