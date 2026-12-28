# Step 4. Schema Design Patterns

Two patterns are applied. Each one solves a problem of a specific operation from [Step 1](step1-workload.md). The "after" documents are shortened versions of the documents in `data/samples/`.

| Pattern | Where | Operation |
| --- | --- | --- |
| Extended Reference | `vacancies.company` | 3: read one vacancy with its company name and logo |
| Computed | `companies.applicationStats` | 11: count applications by status for each company |

## Pattern 1. Extended Reference

**Problem.** Operation 3 runs ~96,000 times per day and must answer in under 100 ms. With only `companyId` in the vacancy, each page view needs a second read from `companies` just to get a name and a logo.

**Before**

```json
{
  "_id": { "$oid": "6b1b88605e3b2f0012b50001" },
  "companyId": { "$oid": "696dcb445e3b2f0012a40001" },
  "title": "Backend Developer (Node.js)",
  "location": "Almaty",
  "status": "open"
}
```

**After**

```json
{
  "_id": { "$oid": "6b1b88605e3b2f0012b50001" },
  "companyId": { "$oid": "696dcb445e3b2f0012a40001" },
  "company": {
    "name": "Qadam Software",
    "logoUrl": "https://cdn.hiregrid.example/logos/qadam-software.png"
  },
  "title": "Backend Developer (Node.js)",
  "location": "Almaty",
  "status": "open"
}
```

**What improves.** Operation 3 becomes one read by `_id` in one collection, without `$lookup`. This saves ~96,000 extra reads per day. Search results (operation 2) can show the company name in the same way.

**What it costs.**

- *Duplication:* ~0.1 KB in each vacancy, about 6 MB for 60,000 vacancies.
- *Synchronization:* when a company changes its name or logo, its 5-30 vacancies must be updated too. This happens a few times per year per company. The update can be repeated safely if it fails:

```js
db.vacancies.updateMany(
  { companyId: ObjectId("696dcb445e3b2f0012a40001") },
  { $set: { "company.name": "Qadam Software",
            "company.logoUrl": "https://cdn.hiregrid.example/logos/qadam-software.png" } }
)
```

- *Consistency:* until this update finishes, some vacancies show the old name. This is acceptable for a name and a logo. Other company fields are not copied, because the vacancy page does not need them.

The snapshots `applications.vacancy` and `applications.candidate` use the same pattern for operations 4 and 7. They keep the values from the moment of submission, so they need no synchronization.

## Pattern 2. Computed

**Problem.** Operation 11 needs the number of applications in each status for 4,000 companies. One company can have up to 15,000 applications, and the collection reaches 2,400,000 documents. Counting them again every time a report is opened repeats the same work, although the result may be up to 24 hours old.

**Before**

```json
{
  "_id": { "$oid": "696dcb445e3b2f0012a40001" },
  "name": "Qadam Software",
  "industry": "Information Technology",
  "location": "Almaty"
}
```

**After**

```json
{
  "_id": { "$oid": "696dcb445e3b2f0012a40001" },
  "name": "Qadam Software",
  "industry": "Information Technology",
  "location": "Almaty",
  "applicationStats": {
    "total": 412,
    "byStatus": {
      "submitted": 96, "in_review": 71, "interview": 24, "offer": 4,
      "hired": 9, "rejected": 187, "withdrawn": 21
    },
    "computedAt": { "$date": "2026-12-27T21:00:00Z" }
  }
}
```

One nightly aggregation calculates the counters for all companies and saves them:

```js
const count = (s) => ({ $sum: { $cond: [{ $eq: ["$status", s] }, 1, 0] } });

db.applications.aggregate([
  { $group: {
      _id: "$companyId", total: { $sum: 1 },
      submitted: count("submitted"), in_review: count("in_review"),
      interview: count("interview"), offer: count("offer"), hired: count("hired"),
      rejected: count("rejected"), withdrawn: count("withdrawn") } },
  { $project: { applicationStats: {
      total: "$total",
      byStatus: { submitted: "$submitted", in_review: "$in_review",
                  interview: "$interview", offer: "$offer", hired: "$hired",
                  rejected: "$rejected", withdrawn: "$withdrawn" },
      computedAt: "$$NOW" } } },
  { $merge: { into: "companies", on: "_id",
              whenMatched: "merge", whenNotMatched: "discard" } }
])
```

**What improves.** The 4,000 separate counts of operation 11 become one pass over `applications` at night. After that, a report is one read of a ~2 KB company document instead of a count over up to 15,000 applications.

**What it costs.**

- *Freshness:* the counters can be up to 24 hours old, which Step 1 accepts. `computedAt` shows the age. Operation 4 needs fresh data, so it still reads `applications` directly.
- *Extra work:* one full scan of ~3.8 GB and up to 4,000 small updates per night, at the time of lowest traffic.
- *Duplication:* the counters repeat information that already exists in `applications`. If they are ever wrong, the next run replaces them.
- *Maintenance:* a new application status must also be added to this job.

Updating the counters on every status change was rejected. It would add a second write to operations 1 and 5, ~11,000 per day, to make a report fresher than anyone needs.

## Patterns that were not used

- **Bucket** and **Outlier** solve the problem of arrays that grow too large. All arrays in this model have a fixed limit.
- **Subset** splits a large document when only a part of it is read often. The largest document here is ~10 KB.
