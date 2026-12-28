# Exploratory Data Analysis: Data Job Market & Skills (India & Global)

This project is an Exploratory Data Analysis (EDA) focused on helping job seekers who are upskilling themselves in Python for data roles. Using a dataset of over **785,741 job postings**, this analysis explores job role demand, geographic distribution, top hiring companies, trending skills over time, and salary distributions.

## Questions to Answer
1. What are the most demanded skills for the top 3 most popular job roles?
2. How are in-demand skills trending for Data Analysts?
3. How well do jobs and skills pay for Data Analysts?
4. What is the most optimal skill to learn for Data Analysts? *(High Demand AND High Paying)*

*(Note: While the initial project plan mentions focusing on US data roles, the notebooks also include a deep dive into the **Indian Data Analyst job market**.)*

## Dataset & Tools Used
* **Dataset:** [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs) loaded via the Hugging Face `datasets` library (785,741 rows × 17 columns)
* **Libraries:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`, `ast`, `datasets`
* **Data Cleaning:**
  * Converted `job_posted_date` to datetime objects.
  * Parsed stringified lists in `job_skills` into Python lists using `ast.literal_eval`.
  * Extracted posting months (`job_posted_month`) for time-series trend analysis.
  * Filtered out missing values in `salary_year_avg` for salary analysis.

## Key Analyses & Notebooks

### 1. General EDA & Job Opportunities Overview
* **Top Data Roles:** Visualized the total count of job postings by `job_title_short` over one year.
* **Top 20 Countries:** Ranked countries by total data job postings.
* **Top 20 Companies:** Identified the leading companies hiring for data roles globally and specifically for Data Analysts in India.
* **Job Opportunities (Pie Charts):** Examined the proportion of postings offering:
  * Work from Home (`job_work_from_home`)
  * Health Insurance (`job_health_insurance`)
  * Degree Requirements (`job_no_degree_mention`)

### 2. Trending Skills for Data Analysts in India
* **Methodology:**
  1. Filtered the dataset for `Data Analyst` roles in `India`.
  2. Exploded the `job_skills` column and grouped postings by month (`job_posted_month`).
  3. Created a pivot table aggregating monthly skill counts across **151 unique skills**.
  4. Sorted skills by total annual demand and plotted the **top 5 trending skills** in a line chart.
* **Top 5 Most Demanded Skills (India):**
  1. **SQL**
  2. **Excel**
  3. **Python**
  4. **Tableau**
  5. **Power BI**
  *(Followed by R, SAS, PowerPoint, Azure, and AWS.)*

### 3. Job Salary Distribution by Title (India)
* Analyzed the median yearly salary (`salary_year_avg`) for the **top 6 data job titles** in India and visualized the spread using Seaborn boxplots:

| Job Title | Median Yearly Salary |
| :--- | :--- |
| **Senior Data Engineer** | $147,500 |
| **Data Engineer** | $147,500 |
| **Data Scientist** | $114,008 |
| **Data Analyst** | $100,500 |
| **Software Engineer** | $79,200 |
| **Machine Learning Engineer** | $79,200 |

## Project Deliverables
1. **Jupyter Notebooks:** Well-documented code notebooks with visualizations and explanations covering general EDA, trending skills, and salary distributions.
2. **README.md:** Project summary and key findings.
3. **Sharing:** Published on GitHub and LinkedIn.

## Notes / Known Issues to Fix
* In the **Indian DA Job Opportunities** pie chart cell, passing `labels=['True', 'False']` threw a `ValueError` when a filtered column only contained a single unique value.
* In the **Salary Distribution** notebook, `df['job_skills'].apply(lambda x: ast.literal_eval if pd.notna else x)` is missing parentheses and arguments (`ast.literal_eval(x) if pd.notna(x) else x`).
* In the **Top 20 Companies** bar charts, the plot titles say *"Top 20 countries"* instead of *"Top 20 companies"*.
* In the **Salary Boxplot**, the `xlabel` and `ylabel` are swapped relative to the `x` and `y` axes.