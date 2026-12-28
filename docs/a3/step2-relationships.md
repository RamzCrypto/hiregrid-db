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

## Relationship decisions

Each paragraph covers three questions: how often the related data is read together with the parent, whether it is queried on its own, and how often it changes independently of the parent.

### Company - Vacancy (1 : 5-30)

A vacancy page needs only the company name and logo (operation 3), and a company profile is rarely opened together with all of its vacancies. Vacancies are queried on their own all the time: search by skill, location, salary and employment type (operation 2) is the second most important operation and runs ~60,000 times per day. They also change independently, with ~330 vacancy writes per day, while a company profile changes a few times per year. The vacancy stores `companyId` and a small `company` snapshot with the name and logo, so reading a vacancy needs no second query. If a company changes its name, only its 5-30 vacancies are updated. **Decision: reference.**

### Company - Recruiter (1 : 1-10)

Recruiters are read together with the company almost every time, for example when the company account is opened or an interviewer is chosen. They are not searched on their own across companies; the only separate lookup is by email at sign-in, which can be done on the embedded field. They change rarely, when someone joins or leaves the team, and the list is limited to 10. **Decision: embed** as `companies.recruiters[]`.

### Candidate - Work Experience (1 : 0-15)

Work experience is shown every time a full candidate profile is opened, so it is always read with the parent. No operation in the workload queries a single job entry without its candidate. It changes only when the candidate edits the profile (operation 10), in the same write as the rest of the profile. The list is limited to 15 entries of ~0.5 KB, so the document stays small. **Decision: embed** as `candidates.experience[]`.

### Vacancy - Application (1 : 0-500)

Candidates read a vacancy ~96,000 times per day and never need its applications, so the two are rarely read together. Applications are queried separately by vacancy and status (operation 4) and by candidate (operation 7). They change independently and often: ~4,400 inserts and ~6,600 status updates per day, while the vacancy itself stays the same. Embedding up to 500 applications of ~1.6 KB would add up to ~800 KB to a document that must open quickly. **Decision: reference** through `applications.vacancyId`.

### Candidate - Application (1 : 0-100)

A candidate opens their list of applications about once per active day (operation 7), but recruiters read the same applications by vacancy, without the full profile (operation 4). Applications are therefore queried on their own from both sides. Their statuses are changed by recruiters, independently of the candidate profile, and the number grows with every submission. The application stores `candidateId` and a small `candidate` snapshot with the name and headline, so a recruiter's list needs only one collection. **Decision: reference** through `applications.candidateId`.

### Application - Interview (1 : 0-5)

Interviews are read together with the application almost every time: recruiters see them in the application, and candidates see them next to the status (operation 7). There is one separate query, the list of a company's upcoming interviews (operation 8), and it works on the embedded array by filtering on `companyId` and `interviews.scheduledAt`. An interview changes rarely, ~800 writes per day in total, and usually together with the application status, so one document update saves both changes atomically. The number of rounds is limited to 5, which adds at most ~3 KB. **Decision: embed** as `applications.interviews[]`.

### Recruiter - Interview (1 : 0-200)

Interviews are not read when a recruiter's own data is read, and a recruiter's details are not needed in full when an interview is shown. Interviews are filtered by company, date and sometimes recruiter (operation 8), so they are queried separately from the recruiter. They also change independently, and their number keeps growing for as long as the recruiter works, so they cannot be stored inside the recruiter. Each interview stores `recruiterId` and `recruiterName`; the name also keeps the history readable after a recruiter leaves the company. **Decision: reference** through `applications.interviews[].recruiterId`.

### Summary

| Relationship | Decision | Where it is stored |
| --- | --- | --- |
| Company - Vacancy | Reference | `vacancies.companyId` |
| Company - Recruiter | Embed | `companies.recruiters[]`, max 10 |
| Candidate - Work Experience | Embed | `candidates.experience[]`, max 15 |
| Vacancy - Application | Reference | `applications.vacancyId` |
| Candidate - Application | Reference | `applications.candidateId` |
| Application - Interview | Embed | `applications.interviews[]`, max 5 |
| Recruiter - Interview | Reference | `applications.interviews[].recruiterId` |

## Collection Relationship Diagram

![Collection Relationship Diagram](crd.svg)

The seven entities of the ERD become four collections: `companies`, `vacancies`, `candidates` and `applications`. Four things appear only in the CRD:

- **Embedded arrays.** Recruiters, work experience and interviews have no collection of their own. Each array has a fixed limit.
- **Snapshots.** `vacancies.company`, `applications.vacancy` and `applications.candidate` hold copies of a few fields that lists and pages show. The copies in an application keep the values from the moment of submission.
- **An extra reference.** `applications.companyId` repeats the company of the vacancy, so interviews and reports can be read per company without going through `vacancies` (operations 8 and 11). One company can have up to 30 x 500 = 15,000 applications.
- **Computed counters.** `companies.applicationStats` holds the number of applications in each status. A nightly job calculates it for operation 11; the Computed pattern in [Step 4](step4-patterns.md) explains it.
