# Step 1. Workload Evaluation

## System description

HireGrid is a regional job portal used by two groups: recruiters who work for registered companies, and candidates who look for a job. Candidates mostly search open vacancies, read vacancy pages and send applications. Recruiters publish vacancies, review the applications they receive, move them through hiring stages and schedule interviews. The business depends on two things: an application must never be lost once it is submitted, and search must stay fast, because candidates leave a slow portal. Recruiters also need current application statuses so that two people on the same team do not contact the same candidate twice.

## Data volume

The portal is assumed to have been running for one year. The figures below are planning assumptions. The base inputs are listed first, and every other number is calculated from them.

### Base inputs

| Input | Today | In 1 year | Reasoning |
| --- | ---: | ---: | --- |
| Registered companies | 2,000 | 4,000 | Small and medium employers in one region; about 5-6 new companies per day |
| Vacancies per company (open and closed) | 10 | 15 | A typical company has 5-30; the average grows because closed vacancies are kept |
| Applications per vacancy | 40 | 40 | Most vacancies receive 10-100; the portal closes a vacancy at 500 |
| Registered candidates per vacancy | 2.5 | 2 | Vacancy history accumulates faster than new candidates register |
| Applications that reach an interview | 10% | 10% | About 4 of 40 applicants are invited |
| Interview rounds per invited applicant | 1.5 | 1.5 | Half of the invited applicants have a second round; the limit is 5 |

### Documents per entity

| Entity | Today | In 1 year | Size of one document | Calculation |
| --- | ---: | ---: | ---: | --- |
| `companies` | 2,000 | 4,000 | ~2 KB | Base input. Profile text of ~1.2 KB plus 3 recruiters of ~0.25 KB each |
| `vacancies` | 20,000 | 60,000 | ~3 KB | 2,000 x 10 today; 4,000 x 15 in 1 year. Most of the size is the description |
| `candidates` | 50,000 | 120,000 | ~4 KB | 20,000 x 2.5 today; 60,000 x 2 in 1 year. Profile of ~2 KB plus 4 jobs of ~0.5 KB each |
| `applications` | 800,000 | 2,400,000 | ~1.6 KB | 20,000 x 40 today; 60,000 x 40 in 1 year. Includes a short cover letter and, on average, ~0.1 KB of interviews |
| `interviews` | 120,000 | 360,000 | ~0.6 KB | 800,000 x 10% x 1.5 today; 2,400,000 x 10% x 1.5 in 1 year |

Interviews are counted here as separate items. In Step 2 they are embedded in `applications`, so their size is already included in the application size.

### Total data size

| Collection | Today | In 1 year |
| --- | ---: | ---: |
| `companies` | 4 MB | 8 MB |
| `vacancies` | 60 MB | 180 MB |
| `candidates` | 200 MB | 480 MB |
| `applications` (with interviews) | 1,280 MB | 3,840 MB |
| **Total, without indexes** | **~1.5 GB** | **~4.5 GB** |

`applications` holds about 85% of the data, so it is the collection that drives the design.

## Operations, ranked by importance

Frequencies describe the load expected in 1 year. They use these activity assumptions:

- 10% of 120,000 candidates are active on a given day: 12,000 candidates.
- There are 3 recruiters per company, so 12,000 in total, and 50% are active on a given day: 6,000 recruiters.
- New data per day is the yearly growth divided by 365. For example, applications grow by 1,600,000 per year, which is about 4,400 per day.
- Peak traffic is about 5 times the daily average.

| Rank | Operation | Type | Frequency | How it was estimated | Requirement |
| ---: | --- | --- | --- | --- | --- |
| 1 | Insert an application for a vacancy, once per candidate and vacancy | Write | ~4,400/day (~180/hour, peak ~900/hour) | 1,600,000 new applications / 365 | Durable write, no loss |
| 2 | Find open vacancies by skill, location, salary and employment type, newest first | Read | ~60,000/day (~0.7/second, peak ~3.5/second) | 12,000 candidates x 5 searches | Fast response, under 200 ms |
| 3 | Read one vacancy with its company name and logo | Read | ~96,000/day (~1.1/second, peak ~5.5/second) | 12,000 candidates x 8 vacancies | Fast response, under 100 ms |
| 4 | List the applications of one vacancy by status, newest first | Read | ~24,000/day (~1,000/hour) | 6,000 recruiters x 4 lists | Fresh data |
| 5 | Update the status of one application | Write | ~6,600/day (~275/hour) | 4,400 applications x 1.5 status changes | Durable write, no loss |
| 6 | Add or reschedule an interview for one application | Write | ~800/day (~33/hour) | 240,000 new interviews / 365 = ~660, plus 20% rescheduled | Durable write, no loss |
| 7 | List one candidate's applications with current statuses and interviews | Read | ~12,000/day (~500/hour) | 12,000 candidates x 1 | Fresh data |
| 8 | List one company's upcoming interviews by date | Read | ~6,000/day (~250/hour) | 6,000 recruiters x 1 | Fresh data |
| 9 | Insert, edit or close a vacancy | Write | ~330/day (~14/hour) | 40,000 new vacancies / 365 = ~110, x 3 writes each | Durable write, no loss |
| 10 | Create or update a candidate profile with work experience | Write | ~800/day (~33/hour) | ~190 registrations plus 5% of 12,000 active candidates | Durable write, no loss |
| 11 | Count applications by status for each company | Read | ~4,000/day, in one nightly run | 4,000 companies x 1 report | Data up to 24 hours old is acceptable |

### Why this order

- **Rank 1** comes first although it is not the most frequent operation. A lost application harms both the candidate and the company, and it cannot be recovered.
- **Ranks 2-3** carry most of the traffic. If they are slow, candidates leave before they apply.
- **Ranks 4-6** are the daily work of recruiters, who are the paying side of the portal.
- **Ranks 7-10** are needed every day, but a short delay does not stop hiring.
- **Rank 11** is a background report that nobody waits for.

### What the workload means for the model

- Reads outnumber writes by about 16 to 1 (~202,000 reads and ~12,900 writes per day), so the most frequent reads should need only one collection.
- Applications are written and read independently of vacancies and candidates, and their number keeps growing, so they need their own collection.
