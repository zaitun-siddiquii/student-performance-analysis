# Student Performance Analysis

An exploratory data analysis project examining academic performance across secondary and high school classes using Python, Pandas, NumPy, and Matplotlib.

## Project Overview

The analysis explores student marks across subjects and academic years. It focuses on data quality, subject-level performance, class-level differences, and the distribution of overall scores.

The notebook covers:
- Dataset inspection and data cleaning.
- Missing-value analysis and subject availability across classes.
- Average scores and the proportion of scores below 40 by subject.
- Overall performance categories based on a five-subject average.
- Performance comparisons across classes and academic years.
- Visualizations of the main findings.

## Dataset

**Student Grade Dataset (2018–2023)** — collected from secondary and high schools in Halabja, covering academic years 2018–2019 to 2022–2023.

- [Dataset record on Zenodo](https://zenodo.org/records/16623461)
- License: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
- The Zenodo description reports 16,824 records and 20 attributes. The downloaded CSV contains 16,823 rows.

Download `StudentGradesDataset.csv` from Zenodo and place it in the `data/` directory before running the notebook. The raw CSV is not included in this repository.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Methodology

The original `School Name` column was excluded because its values were corrupted and unreadable. Academic-year labels were standardized, and the original `Physic` column name was corrected to `physics` for consistency.

A record-level core average was calculated from five subjects: Religion, Kurdish, Arabic, English, and Math. A record was included in this calculation only when all five subject scores were available. The five subjects were given equal weight.

Performance bands were defined for this project to summarize the core average. The below-40 threshold was also used as an exploratory indicator; it should not be interpreted as an official pass/fail rule. Missing subject scores were not replaced with zero or imputed.

## Key Findings

The core-average analysis included **15,891 complete records**.

- The overall core average was **62.52**, with a median of **60.00**.
- **50.30%** of complete records fell in the Good, Very Good, or Excellent categories defined for this analysis. **23.24%** fell in the Low or Below Average categories.
- Class 9 had the highest mean core average (**66.11**), while Class 10 had the lowest (**56.18**). In Class 10, **39.16%** of included records were in the Low or Below Average categories.
- Religion had the highest subject mean (**73.74**). Economics (**52.08**), Geography (**52.13**), Sociology (**52.48**), and History (**52.96**) had the lowest subject means in the available records.
- Physics had the largest share of available scores below 40 (**22.06%**), followed by Sociology (**21.81%**).

Subject availability differs across classes, and the number of observations varies by subject. These figures should therefore be interpreted in the context of the available records rather than as direct measures of subject difficulty.

## Limitations

- The downloaded CSV contains one fewer row than the 16,824 entries reported in the dataset description.
- Subject scores are not available for every class or every record. The core-average analysis uses only records with all five core-subject scores.
- The dataset's serial numbers are repeated across records, including some repeated serial-number and academic-year combinations. They were not treated as reliable unique student identifiers.
- Class and academic-year comparisons describe groups of records; they do not establish individual student progress over time.
- Performance categories and the below-40 threshold are analysis choices, not official grading criteria.

## Project Structure

```text
student-performance-analysis/
├── data/
│   └── StudentGradesDataset.csv   # Download separately from Zenodo
├── outputs/
│   └── charts/                    # Generated visualizations
└── student_performance_analysis.ipynb
```

## Running the Notebook

Install the required libraries:

```bash
python -m pip install numpy pandas matplotlib jupyter
```

Open `student_performance_analysis.ipynb` in Jupyter Notebook or VS Code and run the cells in order. Make sure the dataset is available at `data/StudentGradesDataset.csv`.

## Data Attribution

Bashdar Abdalrahman Mohammed and Hiwa Omer Hassan, *Student Grade Dataset (2018–2023)*, Zenodo (2025). https://doi.org/10.5281/zenodo.16623461

The dataset is distributed under the Creative Commons Attribution 4.0 International license (CC BY 4.0).
