# Step 2. Entities, Relationships, ERD and CRD

Volumes and operation ranks in this document come from [Step 1](step1-workload.md). Averages written as "10 / 15" mean today / in 1 year.

## Entities

| Entity | Main attributes |
| --- | --- |
| Company | name, industry, size, location, website, logo |
| Recruiter | full name, email, position |
| Vacancy | title, description, required skills, location, employment type, salary range, status, publication and closing dates |
| Candidate | full name, email, phone, headline, location, skills |
| Work Experience | company name, position, start and end dates, description |
| Application | cover letter, resume link, status, submission date |
| Interview | round, format, scheduled time, duration, location or link, result, feedback |

Company, Vacancy, Candidate, Application and Interview are the core entities. Recruiter and Work Experience are supporting entities that depend on a company and a candidate.

## Conceptual ERD

![Conceptual ERD](erd.png)

| Relationship | Cardinality | Average |
| --- | --- | --- |
| Company publishes Vacancy | 1 company : 5-30 vacancies | 10 / 15 |
| Company employs Recruiter | 1 company : 1-10 recruiters | 3 / 3 |
| Candidate has Work Experience | 1 candidate : 0-15 work experiences | 4 / 4 |
| Vacancy receives Application | 1 vacancy : 0-500 applications | 40 / 40 |
| Candidate submits Application | 1 candidate : 0-100 applications | 16 / 20 |
| Application leads to Interview | 1 application : 0-5 interviews | 0.15 / 0.15 |
| Recruiter conducts Interview | 1 recruiter : 0-200 interviews | 20 / 30 |

The averages follow from Step 1. For example, 2,400,000 applications / 120,000 candidates = 20, and 360,000 interviews / 12,000 recruiters = 30.
