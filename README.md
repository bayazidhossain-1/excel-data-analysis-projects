# Excel Data Analysis Projects — Data Jobs, Salaries & Skills

**By Bayazid Hossain | Guided project completed through Luke Barousse’s Excel for Data Analytics course**

This repository documents my completion of Project 2: an Excel analysis of data job postings, salary patterns and requested skills. I followed Luke Barousse’s lessons to practise preparing data with Power Query, working with the Excel Data Model and Power Pivot, and building interactive reports with PivotTables, DAX measures, charts and slicers.

**Project attribution:** This is a guided course project. The dataset, project concept and instructional workflow come from Luke Barousse’s course materials. My work here is the implementation completed while following his lessons, together with screenshots of my workbook and this project documentation.

[Download the Excel workbook](projects/Project_2_Analysis.xlsx) · [View the original course repository](https://github.com/lukebarousse/Excel_Data_Analytics_Course) · [Watch the course](https://www.youtube.com/watch?v=pCJ15nGFgVg)

## Project objectives

The analysis explores four questions:

1. How does the number of requested skills relate to median salary across job roles?
2. How do salaries differ between US and non-US job postings?
3. Which skills appear most frequently within a selected role and country?
4. How do median salaries and posting frequency compare for selected skills?

The purpose is to practise an Excel analysis workflow and interpret the results within the selected filters.

## Dataset

The project uses the data jobs dataset supplied through Luke Barousse’s course, described in the course materials as job posting data from 2023. It includes job titles, countries, employers, posting dates, salary information and lists of requested skills.

The workbook’s preparation queries use fields including `job_title_short`, `job_country`, `salary_year_avg`, `salary_hour_avg`, `job_posted_date` and `job_skills`. A generated `job_id` connects job records with their individual skill entries.

The source data is course-provided; I did not collect it independently. The original source workbook is not included in this repository. Refer to the [course repository](https://github.com/lukebarousse/Excel_Data_Analytics_Course) for the original materials and dataset access.

## Excel skills practised

| Feature | Application in this project |
|---|---|
| Power Query | Importing, cleaning and reshaping the source data |
| Excel Data Model and Power Pivot | Working with related job and skill tables |
| DAX measures | Supporting salary, skills-per-job and skill-frequency analysis |
| PivotTables | Summarising results by role, country and skill |
| Charts | Comparing salaries, skill demand and relationships between metrics |
| Slicers | Interactively filtering reports by job title and country |

## Data preparation and modelling

### Job and salary query: `data_jobs_salary`

Following the course workflow, the query imports the source Excel sheet, promotes headers and assigns data types. It also:

- Removes the `via ` prefix from the job source field.
- Separates the posting timestamp into useful date and month fields.
- Creates `salary_hour_adjusted` by multiplying hourly pay by 2,080.
- Adds a `job_id` index beginning at 10,001.

The hourly adjustment assumes 40 hours per week for 52 weeks. It is a derived annual equivalent, rather than a separately reported annual salary. The presence of this field does not mean every salary measure uses it.

### Skills query: `data_jobs_skills`

This query references `data_jobs_salary`, retains the job identifier and skills list, removes list punctuation, splits the skills and unpivots them into individual entries. It trims whitespace and standardises labels such as SQL, AWS, SAS, NoSQL, Power BI and GCP.

Separating skill entries from job records allows analysis at both levels. A job can request several skills, so skill rows should not be interpreted as separate job postings.

## Workbook guide

| Worksheet | Purpose |
|---|---|
| `Salary_Vs_Skills` | Compares median salary and skills per job across roles, with a scatter chart |
| `Skill_Salary_Analysis` | Compares median salary and skill likelihood for selected skills |
| `Salary_Analysis` | Compares median salary, US median salary and non-US median salary by role |
| `Skill_Job_Analysis` | Shows skill likelihood within the selected job and country context |

### Reading the metrics

- **Median Salary:** The middle salary value in the relevant selection, rather than the arithmetic mean. Salary charts are labelled in USD.
- **Skills Per Job:** The average number of skill entries associated with job postings in the selected context.
- **Skill Likelihood:** The displayed percentage of postings associated with a particular skill in the selected context. One posting can mention multiple skills, so percentages across skills need not total 100%.
- **US / Non-US Median Salary:** Salary comparisons for the geographic groups defined by the workbook’s measures.

A salary associated with a skill describes postings mentioning that skill. It does not measure the additional pay caused by learning that skill.

## Analysis and findings

The screenshots below capture different slicer selections. They are examples from my workbook, rather than a single common population. The workbook may open with a different saved selection; match the country and job title filters before comparing results.

### 1. Requested skills and salary — United States

![Salary versus skills for US job postings](screenshots/salary-vs-skills-us.webp)

The scatter chart shows an upward overall pattern across job roles: roles with more requested skills often have higher median salaries. The saved US results include:

| Job role | Median salary (USD) | Skills per job |
|---|---:|---:|
| Business Analyst | $90,000 | 3.33 |
| Data Analyst | $90,000 | 3.60 |
| Data Engineer | $125,000 | 6.91 |
| Senior Data Engineer | $150,000 | 8.26 |
| Senior Data Scientist | $155,000 | 5.23 |

Senior Data Engineer combines a relatively high median salary with the highest skills-per-job figure among the displayed roles. Senior Data Scientist has a higher median salary with fewer requested skills, showing that skill count alone does not explain salary differences.

**Interpretation:** The chart shows an association between role-level summaries. Seniority, specialisation and other differences between roles may also influence pay; this comparison does not establish causation.

### 2. US and non-US salary comparisons

The `Salary_Analysis` worksheet provides separate US and non-US salary measures. Selected values from the saved PivotTable are:

| Job role | US median salary (USD) | Non-US median salary (USD) |
|---|---:|---:|
| Business Analyst | $90,000 | $75,000 |
| Cloud Engineer | $115,000 | $89,100 |
| Data Engineer | $125,000 | $123,500 |
| Data Scientist | $130,000 | $119,550 |
| Senior Data Analyst | $110,000 | $111,175 |
| Senior Data Engineer | $150,000 | $147,500 |

The size and direction of the difference vary by role. US salaries are higher for several listed roles, while the saved Senior Data Analyst comparison is slightly higher outside the US.

**Interpretation:** Non-US postings combine multiple countries. These comparisons do not adjust for cost of living, taxes, benefits or differences in the mix of jobs represented.

### 3. Skill demand — Data Analyst, Australia

![Skill likelihood for Data Analyst postings in Australia](screenshots/skill-demand-australia.webp)

With **Data Analyst** and **Australia** selected, SQL has the largest displayed share, at approximately 78%. Excel and Python follow at approximately 56% each. Snowflake, R, Power BI and Tableau each appear at approximately 33% in this view.

**Interpretation:** This filtered example highlights SQL alongside spreadsheet and programming skills. These rounded percentages describe the selected dataset subset; they should not be treated as estimates of the entire Australian labour market. Check the underlying posting counts before drawing broader conclusions.

### 4. Salary and frequency by skill — United Kingdom

![Skill salary and likelihood comparison for UK job postings](screenshots/skill-salary-uk.webp)

In the **United Kingdom** screenshot, Spark has the highest displayed median salary among the ten shown skills, while Python and SQL have much higher posting frequency than several of the higher-salary skills. GCP, AWS, Azure and Power BI also appear toward the higher end of the salary comparison.

**Interpretation:** Salary and frequency answer different questions. A skill may be associated with relatively high-paying postings while appearing in fewer of them. The chart supports comparing both dimensions, rather than choosing skills solely by the tallest salary bar. The ten displayed skills and their order can change with the report filters.

## How to use the project

1. Download the repository ZIP and extract it, or clone the repository.
2. Open [`projects/Project_2_Analysis.xlsx`](projects/Project_2_Analysis.xlsx). The repository copy has been renamed for a simpler file path; its workbook contents are unchanged.
3. Use desktop Excel for Windows with Power Pivot support to work with the full Data Model workflow. The screenshots provide a way to review the analysis without opening Excel. Mac and web Excel may not support all model editing or refresh features used here.
4. Open one of the four analysis sheets and select a job title and country using the slicers. Clear the slicer filters when you want to broaden the selection.
5. Read salary and skill results together with the active filters. Screenshots are static and will not change when you interact with the workbook.

### Refreshing the data

The Power Query source references a local workbook path from the development environment. To refresh on another computer, obtain the original source data from the course materials and update the source location in the `data_jobs_salary` query through Power Query. Keep the expected source sheet and column structure, then refresh the queries and PivotTables.

The saved workbook results can be reviewed without replacing the source path. Changing the source data or filter selections may produce results different from the screenshots.

## Repository contents

| File or folder | Contents |
|---|---|
| `README.md` | Project overview, methods, findings and acknowledgements |
| `projects/Project_2_Analysis.xlsx` | Completed course workbook, including its embedded Data Model |
| `screenshots/salary-vs-skills-us.webp` | US salary and skills comparison |
| `screenshots/skill-demand-australia.webp` | Australian Data Analyst skill demand example |
| `screenshots/skill-salary-uk.webp` | UK salary and skill likelihood example |

## Limitations

- The course data is historical and does not describe current hiring conditions.
- Job postings describe advertised requirements and pay, rather than verified salaries of employed professionals.
- Salary results reflect records with relevant salary information; missing salary data can affect representativeness.
- Small country-and-role selections can produce unstable percentages and medians.
- Skills overlap within postings, and role-level comparisons do not isolate the effect of individual skills.
- Salary and skill measures respond to filters. Results from different selections should not be compared as though they share the same population.

## Learning outcomes

Following this project helped me practise moving from a source spreadsheet to related analysis tables, preparing repeatable transformations, using model-based measures and presenting results through interactive Excel reports. It also reinforced the importance of stating filter context and distinguishing an observed association from a causal conclusion.

## Acknowledgements

Thank you to **Luke Barousse** for the Excel for Data Analytics course, the datasets provided through it, and the Project 2 lessons that guided this work.

- [Luke Barousse’s original Excel course repository](https://github.com/lukebarousse/Excel_Data_Analytics_Course)
- [Excel for Data Analytics — Full Course for Beginners](https://www.youtube.com/watch?v=pCJ15nGFgVg)

**Completed by:** Bayazid Hossain, following Luke Barousse’s lessons and datasets. This repository presents my course practice and does not claim independent authorship of the original dataset or project design. Original course materials remain subject to their applicable terms.
