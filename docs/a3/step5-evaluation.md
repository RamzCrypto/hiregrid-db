# Step 5. Queries and Evaluation

## Queries for the three most important operations

The queries use the ids and values from `data/samples/` and run in `mongosh`.

### Operation 1. Insert an application

The candidate and the vacancy are read first, to check that the vacancy is open and to fill the snapshots. Then the application is inserted.

```js
const candidate = db.candidates.findOne(
  { _id: ObjectId("6afdc2535e3b2f0012c60003") }, { fullName: 1, headline: 1 });
const vacancy = db.vacancies.findOne(
  { _id: ObjectId("6b1b88605e3b2f0012b50001"), status: "open" },
  { companyId: 1, title: 1, "company.name": 1 });

db.applications.insertOne(
  {
    vacancyId: vacancy._id,
    candidateId: candidate._id,
    companyId: vacancy.companyId,
    vacancy: { title: vacancy.title, companyName: vacancy.company.name },
    candidate: { fullName: candidate.fullName, headline: candidate.headline },
    coverLetter: "During my internship I maintained a Node.js API for an online store.",
    resumeUrl: "https://files.hiregrid.example/resumes/madina-kairatova.pdf",
    status: "submitted",
    appliedAt: new Date(),
    interviews: []
  },
  { writeConcern: { w: "majority", j: true } }
)
```

`w: "majority"` with `j: true` confirms the write only after most replica set members have saved it to the journal, which meets the "no loss" requirement. If the candidate sends the form twice, the unique index `{ vacancyId, candidateId }` rejects the second insert with error 11000.

### Operation 2. Search open vacancies

```js
db.vacancies.find(
  {
    status: "open",
    skills: "MongoDB",
    location: "Almaty",
    employmentType: "full-time",
    "salary.max": { $gte: 700000 },
    "salary.currency": "KZT"
  },
  { title: 1, company: 1, location: 1, salary: 1, publishedAt: 1 }
).sort({ publishedAt: -1 }).limit(20)
```

The search index returns the matches in the required order, so there is no sort in memory. The company name and logo come from the snapshot. With the sample data the query returns "Backend Developer (Node.js)".

### Operation 3. Read one vacancy with its company name and logo

```js
db.vacancies.findOne(
  { _id: ObjectId("6b1b88605e3b2f0012b50001") },
  { companyId: 0 }
)
```

This is one read by `_id`. Without the snapshot, the same page would need a join:

```js
db.vacancies.aggregate([
  { $match: { _id: ObjectId("6b1b88605e3b2f0012b50001") } },
  { $lookup: { from: "companies", localField: "companyId", foreignField: "_id",
               pipeline: [{ $project: { _id: 0, name: 1, logoUrl: 1 } }], as: "company" } },
  { $unwind: "$company" }
])
```

## Comparison with a relational design

A normalized relational schema of the same system needs about ten tables: `companies`, `recruiters`, `vacancies`, `candidates`, `work_experiences`, `applications`, `interviews`, `skills`, `vacancy_skills` and `candidate_skills`.

| Aspect | Relational design | This model |
| --- | --- | --- |
| Structure | ~10 tables, each fact stored once | 4 collections, some facts copied |
| Operation 2, search | Joins `vacancies`, `vacancy_skills`, `skills` and `companies` | One query, one index |
| Operation 3, vacancy page | Join of `vacancies` and `companies` | One read by `_id` |
| Operation 6, interview and status | Transaction over two tables | One atomic `updateOne` |
| Operation 8, upcoming interviews | Simple: a filter on `interviews` with a join | Harder: `$unwind` of an embedded array |
| Company rename | One row | One company and 5-30 vacancies |
| Integrity of references | Foreign keys, checked by the database | Checked by the application |
| New report nobody planned for | Easy with joins | May need `$lookup` or a new index |

The relational design is better at integrity and unplanned queries. This workload is known in advance and has ~16 reads for each write, so faster planned reads are worth more here.

## From the ERD to the CRD

Seven entities became four collections. An entity got its own collection when it is queried on its own or grows without a small limit.

- **Company, Vacancy, Candidate** are each opened and edited on their own (operations 3, 9 and 10), and vacancies are also searched (operation 2).
- **Application** links a vacancy and a candidate, is read from both sides (operations 4 and 7) and is by far the largest data set. Embedding it in either parent would make that parent large and the other read slow.
- **Recruiter** and **Work Experience** are read with their parent and have limits of 10 and 15, so they are embedded.
- **Interview** is a core entity in the ERD but not a collection. It is read and changed together with its application, and there are at most 5 of them. The only query across applications is operation 8, and one index covers that need.

## Critical evaluation

**Strengths**

- *Single-document reads.* Operations 2, 3, 4 and 7 each read one collection. Together they are ~192,000 of ~202,000 reads per day.
- *Atomic updates.* An interview and the new application status are saved in one update, so they never disagree. No operation in the top ten needs a multi-document transaction.
- *Predictable size.* Every array has a limit, and the largest document is far below 16 MB.

**Accepted weaknesses**

- *Duplicated data.* Company names, vacancy titles and candidate names are stored more than once. A company rename must also update its vacancies.
- *Old values in applications.* If a candidate changes the headline, earlier applications keep the old one. This is intended, but recruiters should know it. If a candidate asks to delete personal data, the copies must be removed as well.
- *No foreign keys.* The application code must check references. For example, `interviews.recruiterId` points inside an array, and the database does not check that the recruiter exists.
- *No strict limit of 500 applications.* The insert and the check of the vacancy are two steps, so a few applications may arrive just after the limit is reached. This is harmless, because they are separate documents.
- *Search depends on its filters.* The index works best when skill, location and employment type are all given. If one is missing, MongoDB examines more index entries and may sort in memory. If real traffic shows this often, a second index should be added.

## Chosen approach

MongoDB describes three ways to model data: the simpler model, the most performant model, and a bit of both. **We chose a bit of both.**

- *The simpler model* would embed as much as possible. It does not fit, because applications grow to 2,400,000 documents and are read from two sides.
- *The most performant model* would add more copies, more precomputed fields and possibly sharding. With ~4.5 GB of data, a peak of ~5.5 vacancy reads per second and a small team, this would add synchronization work without a visible gain.
- *A bit of both* keeps the structure simple, with four collections and limited arrays, and adds an optimization only where Step 1 shows a need: the company snapshot for operation 3 and the nightly counters for operation 11.

If the portal grows by about ten times, the first thing to review is `applications`: old applications could move to an archive collection, and the collection could be sharded by `vacancyId`.
