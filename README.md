# Data analyst roadmap for students and freshers in India

A practical, step-by-step path to your first data analyst job: what to learn, in what order, how long it usually takes, and how to know you are ready for the next step. Every resource linked here is free.

Not sure where you stand today? Take the free 10-minute [data analyst skill assessment](https://sikhonow.in/free-assessment) and start from the stage it points you to.

```mermaid
flowchart LR
    A[1. Excel and Sheets] --> B[2. SQL]
    B --> C[3. Statistics basics]
    C --> D[4. Power BI]
    D --> E[5. Python and pandas]
    E --> F[6. AI for analysts]
    F --> G[7. Portfolio projects]
    G --> H[8. Resume and interviews]
```

The order matters less than finishing each stage properly. Excel and SQL come first because almost every analyst job and interview tests them.

---

## Stage 1: Excel and Google Sheets (3 to 4 weeks)

**Learn:** cell references (`$A$1`), `IF`, `SUMIFS`, `COUNTIFS`, `XLOOKUP` (and `VLOOKUP`), text functions (`TRIM`, `LEFT`, `TEXT`), date functions, pivot tables, charts, conditional formatting, data validation, removing duplicates.

**You are ready when you can:** take a messy sales export, clean it, and build a one-page monthly report with a pivot table and two charts, in under an hour.

**Free resources**
- [Excel and Google Sheets formulas cheatsheet](https://github.com/SikhoNow/excel-formulas-for-data-analysts)
- [Excel skills every data analyst is tested on](https://sikhonow.in/blog/excel-skills-every-data-analyst-is-tested-on)
- [Excel and Google Sheets functions for data analysis](https://sikhonow.in/blog/excel-google-sheets-functions-for-data-analysis)
- [Excel glossary terms with examples](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/excel.md)
- [Microsoft Excel help and training](https://support.microsoft.com/en-us/excel)
- [Google Sheets function list](https://support.google.com/docs/table/25273)
- [Exceljet function guides](https://exceljet.net/functions)
- Practice project: [Excel MIS report on kirana sales](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/01-excel-kirana-sales-mis-report.md)

## Stage 2: SQL (4 to 6 weeks)

**Learn:** `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `CASE WHEN`, joins (`INNER`, `LEFT`, self join), subqueries, CTEs, window functions (`ROW_NUMBER`, `RANK`, `LAG`, running totals), date functions, `NULL` handling.

**You are ready when you can:** solve medium problems on joins and window functions without looking at hints, and explain why your query is correct.

**Free resources**
- [SQL cheatsheet with real outputs](https://github.com/SikhoNow/sql-cheatsheet-for-data-analysts)
- [30 SQL practice problems with solutions](https://github.com/SikhoNow/sql-practice-problems), or [run them in your browser](https://sikhonow.in/sql-practice)
- [Learn SQL from scratch: a 30-day plan](https://sikhonow.in/blog/learn-sql-from-scratch-30-day-plan)
- [SQL interview questions for data analysts](https://sikhonow.in/blog/sql-interview-questions-for-data-analysts)
- [SQL glossary terms with examples](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/sql.md)
- [SQLBolt interactive lessons](https://sqlbolt.com)
- [Kaggle Learn: Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) and [Advanced SQL](https://www.kaggle.com/learn/advanced-sql)
- [Mode SQL tutorial](https://mode.com/sql-tutorial)
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- Practice project: [SQL food delivery analysis](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/02-sql-food-delivery-analysis.md)

## Stage 3: Statistics basics (2 weeks, alongside SQL)

**Learn:** mean, median, mode, percentiles, standard deviation, distributions, correlation versus causation, sampling, A/B tests, cohort and retention basics.

**You are ready when you can:** explain to a manager why the median is better than the average for salaries, and what a simple A/B test result does and does not prove.

**Free resources**
- [Statistics glossary terms with examples](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/statistics.md)
- [Business metrics glossary](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/business-metrics.md)
- [Khan Academy: Statistics and probability](https://www.khanacademy.org/math/statistics-probability)
- [Seeing Theory: visual introduction to probability and statistics](https://seeing-theory.brown.edu)
- [OpenIntro Statistics (free textbook)](https://www.openintro.org/book/os/)

## Stage 4: Power BI (3 to 4 weeks)

**Learn:** Power Query for cleaning, data modeling (star schema, relationships), DAX basics (`CALCULATE`, `SUMX`, time intelligence), visuals, slicers, drill-through, publishing and sharing.

**You are ready when you can:** build a 2-page dashboard from two related tables, with correct relationships and 5 or more DAX measures you can explain.

**Free resources**
- [Power BI DAX cheatsheet](https://github.com/SikhoNow/power-bi-dax-cheatsheet)
- [Power BI for beginners: your first dashboard](https://sikhonow.in/blog/power-bi-for-beginners-first-dashboard)
- [Power BI DAX interview questions](https://sikhonow.in/blog/power-bi-dax-interview-questions-freshers)
- [Power BI glossary terms with examples](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/power-bi.md)
- [Microsoft Learn: Power BI training](https://learn.microsoft.com/en-us/training/powerplatform/power-bi)
- [DAX function reference](https://learn.microsoft.com/en-us/dax/)
- Practice projects: [HR attrition dashboard](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/03-power-bi-hr-attrition-dashboard.md), [kirana sales dashboard](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/04-power-bi-sales-dashboard-kirana.md)

## Stage 5: Python and pandas (4 to 6 weeks)

**Learn:** Python basics (variables, lists, dictionaries, loops, functions), pandas (`read_csv`, filtering, `groupby`, `merge`, `pivot_table`, handling missing values, dates), basic charts with matplotlib, Jupyter or Google Colab.

**You are ready when you can:** load a CSV, clean it, answer five business questions with pandas, and chart the results in one notebook.

**Free resources**
- [8 pandas notebooks you can run in Colab](https://github.com/SikhoNow/pandas-for-data-analysts)
- [Python for data analysis: 10 pandas examples](https://sikhonow.in/blog/python-for-data-analysis-pandas-10-examples)
- [pandas interview questions](https://sikhonow.in/blog/python-pandas-interview-questions-data-analysts)
- [Python glossary terms with examples](https://github.com/SikhoNow/data-analytics-glossary/blob/main/terms/python.md)
- [Official Python tutorial](https://docs.python.org/3/tutorial/)
- [pandas getting started](https://pandas.pydata.org/docs/getting_started/index.html)
- [Kaggle Learn: Python](https://www.kaggle.com/learn/python) and [pandas](https://www.kaggle.com/learn/pandas)
- [freeCodeCamp: Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/)
- [Google Colab](https://colab.research.google.com) (free notebooks in the browser)
- Practice project: [UPI transactions EDA with pandas](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/05-python-upi-transactions-eda.md)

## Stage 6: AI for analysts (ongoing)

**Learn:** using AI assistants to draft and debug SQL and pandas code, checking AI output against the data, automating repetitive reports, writing clear prompts, and knowing when not to trust the answer.

**You are ready when you can:** use AI to speed up a task, and then prove the result is correct with your own query or check.

**Free resources**
- [Will AI replace data analysts?](https://sikhonow.in/blog/will-ai-replace-data-analysts)
- [Agentic AI for data analysts](https://sikhonow.in/blog/agentic-ai-for-data-analysts-apis-automation-data-agent)
- Practice project: [Automated weekly report with Python and AI](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/07-python-ai-automated-weekly-report.md)

## Stage 7: Portfolio projects (3 to 4 weeks)

Build 2 or 3 projects you can explain end to end: the business question, the data, what you did, what you found and what you would do next.

- [Two portfolio projects that get interviews](https://sikhonow.in/blog/data-portfolio-two-projects-that-get-interviews)
- [8 portfolio project briefs with free datasets](https://github.com/SikhoNow/data-analyst-portfolio-projects)
- [Free synthetic practice datasets](https://github.com/SikhoNow/datasets)
- [Indian open government data](https://data.gov.in), [RBI database](https://data.rbi.org.in), [MoSPI](https://www.mospi.gov.in), [Our World in Data](https://ourworldindata.org) for real public data
- Capstone: [SQL, Python and Power BI on placement data](https://github.com/SikhoNow/data-analyst-portfolio-projects/blob/main/projects/08-data-analyst-capstone-sql-python-power-bi.md)

## Stage 8: Resume and interviews

- [100 interview questions with model answers](https://github.com/SikhoNow/data-analyst-interview-questions)
- [Data analyst resume for freshers](https://sikhonow.in/blog/data-analyst-resume-for-freshers)
- [Data analyst case study interview](https://sikhonow.in/blog/data-analyst-case-study-interview)
- [How to get your first data analyst job](https://sikhonow.in/blog/how-to-get-first-data-analyst-job)
- Practice SQL interview problems: [sikhonow.in/sql-practice](https://sikhonow.in/sql-practice), [DataLemur](https://datalemur.com), [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/)

---

## Coming from a specific background?

- [Become a data analyst after BCom](https://sikhonow.in/blog/how-to-become-data-analyst-after-bcom)
- [Data analyst after BCA or BSc](https://sikhonow.in/blog/data-analyst-after-bca-bsc)
- [Data analyst from a non-IT background](https://sikhonow.in/blog/data-analyst-from-non-it-background)
- [Data analyst vs data scientist vs business analyst](https://sikhonow.in/blog/data-analyst-vs-data-scientist-vs-business-analyst)
- [Data analyst salary in India: what public reports say](https://sikhonow.in/blog/data-analyst-salary-india-what-public-reports-say)

## How long does it take?

With 2 to 3 focused hours a day, most people need **5 to 7 months** to go from zero to job-ready with a portfolio. It can be faster with prior Excel or coding experience, and slower if you are studying alongside college. These are rough estimates, not promises: finishing each stage properly matters more than speed.

## Weekly checklist

- [ ] 5 or more SQL problems solved without hints
- [ ] One small analysis written up (even half a page)
- [ ] One concept explained to a friend or in a post
- [ ] Portfolio updated

## Contributing

Know a great free resource we missed? Open an issue or a pull request.

## License

[CC BY 4.0](LICENSE). Please credit: "Data analyst roadmap by SikhoNow (https://sikhonow.in)".

## About SikhoNow

[SikhoNow](https://sikhonow.in) teaches data analysis to Indian college students and freshers: Excel, SQL, Python, Power BI and using AI the smart way, in a live, small-batch program with real projects.

Free resources:
- [Free data analyst skill assessment](https://sikhonow.in/free-assessment): 10 minutes, AI-graded, with an honest report
- [SQL practice in the browser](https://sikhonow.in/sql-practice)
- [Portfolio projects with step-by-step guides](https://sikhonow.in/projects)
- [Free practice datasets](https://github.com/SikhoNow/datasets)
- [Data analytics glossary](https://sikhonow.in/glossary)
- [Free data tools](https://sikhonow.in/tools) and [blog](https://sikhonow.in/blog)
