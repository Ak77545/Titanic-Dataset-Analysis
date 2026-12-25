# Exploring Survival Patterns: Titanic Dataset Analysis

## About the Project
As part of my **Week 2 Real-World Dataset Analysis** task, I ran an exploratory data analysis (EDA) on the Titanic passenger dataset using Python. The goal was straightforward: take a raw, real-world CSV file, clean it up, and see what actually stood out about who was on board and who survived.

## Goals
- Load and inspect a real-world dataset using Python
- Spot and handle missing values and duplicate entries
- Filter, sort, and aggregate passenger records
- Engineer calculated columns to support deeper analysis
- Check correlations between numerical features
- Build clear visualizations to highlight survival patterns
- Export the cleaned dataset and summary tables for reuse

## Tools & Libraries
`Python` • `Pandas` • `NumPy` • `Matplotlib` • `Jupyter Notebook` • `Visual Studio Code`

## The Data
This analysis uses the Titanic dataset, which includes **891 passenger records** across **12 original columns** covering details like age, ticket fare, cabin class, gender, and survival status.

- **Dataset Source:** [datasciencedojo/datasets — titanic.csv](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv)

## Step-by-Step Workflow
1. Import the core Python libraries (`pandas`, `numpy`, `matplotlib`).
2. Load `titanic.csv` and inspect the structure, data types, and summary stats.
3. Check for and clean up any duplicate rows.
4. Impute missing values using the **median** (for numerical fields like age) and **mode** (for categorical fields like embarkation port).
5. Engineer two new columns: `FamilySize` and `SurvivalStatus`.
6. Filter and sort passenger rows to examine specific groups.
7. Group and aggregate the data to compare metrics across classes and demographics.
8. Calculate survival rates and inspect numerical correlations.
9. Create four Matplotlib charts to visualize key trends.
10. Save the cleaned dataset and class-level summaries back to CSV.

## Highlights from the Analysis
- **891 passengers** were included in the dataset, and **342 survived** (about **38.38%** overall).
- **First-class passengers** recorded the highest survival rate among the three classes.
- **Female passengers** survived at a noticeably higher rate than male passengers.
- The average recorded age was roughly **29.70 years**.
- **Ticket fare** showed a weak positive correlation with survival.

## Charts Generated
| Visualization | What It Shows |
| :--- | :--- |
| **Survival Distribution (Pie Chart)** | Overall split between passengers who survived and those who did not. |
| **Survival Rate by Class (Bar Chart)** | Side-by-side comparison of survival rates across 1st, 2nd, and 3rd class. |
| **Age Distribution (Histogram)** | Spread and frequency of recorded passenger ages. |
| **Age vs. Fare (Scatter Plot)** | Whether there is any visible relationship between age and ticket price. |

## Repository Structure
| File / Folder | Description |
| :--- | :--- |
| `titanic analysis.ipynb` | Main Jupyter notebook containing the code, outputs, and analysis |
| `titanic.csv` | Raw, original Titanic dataset |
| `cleaned_titanic.csv` | Cleaned dataset after handling missing values and adding features |
| `class_summary.csv` | Aggregated summary metrics grouped by passenger class |
| `requirements.txt` | List of Python dependencies |
| `outputs/` | Folder storing the exported charts |

## How to Run Locally
1. Clone or download this repository.
2. Open the project folder in **Visual Studio Code**.
3. Install the required libraries from the terminal:
   ```bash
   python -m pip install -r requirements.txt

  What I Took Away
Working through this dataset gave me hands-on practice with the full early-stage data workflow—from cleaning messy real-world records and handling nulls, to grouping, checking correlations, and turning raw numbers into visuals that tell a clear story.

Author: Akshaya K

B.Tech – Artificial Intelligence and Data Science
