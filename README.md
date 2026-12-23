# Data Professional Survey Dashboard (Power BI)

A two-page Power BI dashboard built from the "Data Professional Survey" (630 responses). I started from Alex The Analyst's "Power BI in Under 3 Hours" guided project, then extended it with my own data cleaning, a new analysis page and written insights.

![Page 1](dashboard-page1.png)
![Page 2](dashboard-page2.png)

## Key findings

- 630 respondents, average age 29.9. 41% live in the US and 12% in India.
- Python is the favorite language of 67%, R of 16% and SQL of 8%.
- Average salary: Data Scientists 94k USD, Data Analysts 55k, Business Analysts 49k.
- Work/life balance scores 5.7 out of 10 for happiness, salary only 4.3.
- 32% found breaking into data difficult or very difficult; 26% found it easy.
- 59% (372 of 630) switched careers into data. About 37% of switchers rated breaking in as difficult or very difficult, against about 25% of non-switchers. Once in, switchers earn about the same (about 55k vs 53k USD).
- Masters holders average about 61k USD against 49k for Bachelors (PhD excluded, only 5 respondents).

## What I added beyond the tutorial

- **Language (Clean):** grouped every answer that mentions SQL, so SQL shows up as its own bar instead of being hidden inside "Other".
- **Job Title (Clean):** gave Business Analyst its own category instead of leaving it inside "Other".
- **Country (Clean):** extracted the real country from free-text "Other" answers, merged spelling variants, and set blanks to "Unknown" (84 distinct countries). The map-style treemap shows the top countries.
- **Date fix:** the Date Taken column is in US format, so I parsed it with the English (United States) locale to remove 126 load errors.
- **Page 2, "Career Switchers":** a new page comparing career switchers with non-switchers on difficulty and salary, plus salary by education and a job title slicer.
- **Key insights text boxes** on both pages, checked against the underlying data.
- Clear chart titles, with the sample size noted where it is small (PhD n=5).

## Tools

Power BI Desktop, Power Query (M), Excel.

## Files

- `First_Project.pbix`: the dashboard.
- dashboard-page1.png and dashboard-page2.png: screenshots of both pages.

## Data and credit

The dataset and the guided project come from [Alex The Analyst](https://github.com/AlexTheAnalyst) (YouTube: "Power BI in Under 3 Hours"). The raw data is not included here; please get it from the original repository. Salaries in the survey are given as bands, so charts use the band midpoint.

## Limitations

- Survey data is self-reported and not a random sample, so results describe these respondents only.
- Salary is a band midpoint, not an exact figure.
- Some groups are small (for example PhD, n=5), so treat those numbers with care.
