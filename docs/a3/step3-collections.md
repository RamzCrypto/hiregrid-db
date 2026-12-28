# Step 3. Collections, Indexes and Sample Documents

The collections, field names and types follow the CRD in [Step 2](step2-relationships.md). Operation numbers refer to the ranked list in [Step 1](step1-workload.md). One field group, `companies.applicationStats`, is not in the CRD: it is added by the Computed pattern in [Step 4](step4-patterns.md).

"Req." shows whether a field is required. Inside an optional object, it means required when the object is present. The limits can be enforced with a `$jsonSchema` validator on each collection.

## companies

| Field | BSON type | Req. | Allowed values and limits |
| --- | --- | --- | --- |
| `_id` | objectId | yes | Generated |
| `name` | string | yes | 2-120 characters |
| `industry` | string | yes | 2-80 characters |
| `size` | string | yes | `1-10`, `11-50`, `51-200`, `201-500`, `501+` |
| `location` | string | yes | City, 2-80 characters |
| `website` | string | no | URL, up to 200 characters |
| `logoUrl` | string | yes | URL, up to 300 characters; a default logo is set at registration |
| `recruiters` | array of objects | yes | 1-10 items |
| `recruiters._id` | objectId | yes | Generated; target of `interviews.recruiterId` |
| `recruiters.fullName` | string | yes | 2-100 characters |
| `recruiters.email` | string | yes | Valid email, up to 120 characters, unique |
| `recruiters.position` | string | yes | 2-80 characters |
| `applicationStats` | object | no | Absent until the first nightly run |
| `applicationStats.total` | int | yes | 0 or more |
| `applicationStats.byStatus` | object | yes | One int counter (0 or more) for each application status |
| `applicationStats.computedAt` | date | yes | Time of the nightly run |

**Indexes**

| Index | Operation it serves |
| --- | --- |
| `{ _id: 1 }` (default) | 11: write and read the nightly counters of one company |
| `{ "recruiters.email": 1 }`, unique | 4, 5, 6, 8, 9: recruiter sign-in, which comes before each of these operations. Also stops one email from being used in two companies |

**Growth check.** `recruiters` is limited to 10 items of ~0.25 KB, which is ~2.5 KB. When a recruiter leaves, the item is removed; past interviews keep `recruiterName`. `applicationStats` has a fixed set of counters and does not grow.

## vacancies

| Field | BSON type | Req. | Allowed values and limits |
| --- | --- | --- | --- |
| `_id` | objectId | yes | Generated |
| `companyId` | objectId | yes | Reference to `companies._id` |
| `company` | object | yes | Snapshot of the company |
| `company.name` | string | yes | Copy of `companies.name` |
| `company.logoUrl` | string | yes | Copy of `companies.logoUrl` |
| `title` | string | yes | 3-120 characters |
| `description` | string | yes | 50-5,000 characters |
| `skills` | array of strings | yes | 1-15 unique items, up to 40 characters each |
| `location` | string | yes | City, 2-80 characters |
| `employmentType` | string | yes | `full-time`, `part-time`, `contract`, `internship` |
| `salary` | object | yes | Monthly salary range |
| `salary.min` | int | yes | 0 or more |
| `salary.max` | int | yes | Not less than `salary.min` |
| `salary.currency` | string | yes | `KZT`, `USD`, `EUR` |
| `status` | string | yes | `open`, `closed` |
| `publishedAt` | date | yes | Set when the vacancy is published |
| `closesAt` | date | yes | Later than `publishedAt` |

**Indexes**

| Index | Operation it serves |
| --- | --- |
| `{ _id: 1 }` (default) | 3: read one vacancy; 9: edit or close it |
| `{ status: 1, skills: 1, location: 1, employmentType: 1, publishedAt: -1, "salary.max": 1 }` | 2: search. The equality fields come first, then the sort field, then the salary range, so results are already in "newest first" order |
| `{ companyId: 1 }` | 9: find the vacancies of a company to manage them; 3: refresh the `company` snapshot after a rename |

**Growth check.** `skills` is limited to 15 short strings, under 1 KB. Applications are not stored here, so a popular vacancy does not grow: its 500 applications are separate documents.

## candidates

| Field | BSON type | Req. | Allowed values and limits |
| --- | --- | --- | --- |
| `_id` | objectId | yes | Generated |
| `fullName` | string | yes | 2-100 characters |
| `email` | string | yes | Valid email, up to 120 characters, unique |
| `phone` | string | yes | International format: `+` and 10-15 digits |
| `headline` | string | yes | 3-120 characters |
| `location` | string | yes | City, 2-80 characters |
| `skills` | array of strings | yes | 0-30 unique items, up to 40 characters each |
| `experience` | array of objects | yes | 0-15 items, may be empty |
| `experience.companyName` | string | yes | 2-120 characters |
| `experience.position` | string | yes | 2-100 characters |
| `experience.startDate` | date | yes | Not in the future |
| `experience.endDate` | date | no | Not earlier than `startDate`; absent for the current job |
| `experience.description` | string | no | Up to 300 characters |

**Indexes**

| Index | Operation it serves |
| --- | --- |
| `{ _id: 1 }` (default) | 10: update a profile |
| `{ email: 1 }`, unique | 10: create a profile without duplicates and find it at sign-in |

**Growth check.** `experience` is limited to 15 items of ~0.5 KB, which is ~7.5 KB; a candidate with more jobs keeps the 15 most recent. `skills` is limited to 30 short strings, under 2 KB. The list of applications is not stored in the profile.

## applications

| Field | BSON type | Req. | Allowed values and limits |
| --- | --- | --- | --- |
| `_id` | objectId | yes | Generated |
| `vacancyId` | objectId | yes | Reference to `vacancies._id` |
| `candidateId` | objectId | yes | Reference to `candidates._id` |
| `companyId` | objectId | yes | Reference to `companies._id`, same as in the vacancy |
| `vacancy` | object | yes | Snapshot at submission |
| `vacancy.title`, `vacancy.companyName` | string | yes | Copies of `vacancies.title` and `vacancies.company.name` |
| `candidate` | object | yes | Snapshot at submission |
| `candidate.fullName`, `candidate.headline` | string | yes | Copies of the same fields in `candidates` |
| `coverLetter` | string | no | Up to 2,000 characters |
| `resumeUrl` | string | yes | URL, up to 300 characters |
| `status` | string | yes | `submitted`, `in_review`, `interview`, `offer`, `hired`, `rejected`, `withdrawn` |
| `appliedAt` | date | yes | Set by the server |
| `interviews` | array of objects | yes | 0-5 items, empty at submission |
| `interviews._id` | objectId | yes | Generated |
| `interviews.recruiterId` | objectId | yes | Reference to `companies.recruiters._id` |
| `interviews.recruiterName` | string | yes | Copy of `recruiters.fullName` |
| `interviews.round` | int | yes | 1-5 |
| `interviews.format` | string | yes | `phone`, `online`, `onsite` |
| `interviews.scheduledAt` | date | yes | UTC |
| `interviews.durationMin` | int | yes | 15-240 |
| `interviews.location` | string | yes | Address, link or phone number, up to 200 characters |
| `interviews.result` | string | yes | `pending`, `passed`, `failed`, `cancelled` |
| `interviews.feedback` | string | no | Up to 300 characters, added after the interview |

**Indexes**

| Index | Operation it serves |
| --- | --- |
| `{ _id: 1 }` (default) | 5: update a status; 6: add or reschedule an interview |
| `{ vacancyId: 1, candidateId: 1 }`, unique | 1: guarantees one application per candidate and vacancy, even if the form is sent twice |
| `{ vacancyId: 1, status: 1, appliedAt: -1 }` | 4: applications of one vacancy by status, newest first |
| `{ candidateId: 1, appliedAt: -1 }` | 7: applications of one candidate |
| `{ companyId: 1, "interviews.scheduledAt": 1 }`, partial: only documents where `interviews.scheduledAt` exists | 8: upcoming interviews of one company. About 10% of applications have interviews, so the index stays small and a new application does not add an entry to it |

Operation 11 has no index of its own. It reads the whole collection once per night and nobody waits for it, while one more index would slow down every insert and status change.

**Growth check.** `interviews` is limited to 5 items of ~0.6 KB, which is ~3 KB. The limit is also part of the update, so a sixth interview is never added:

```js
db.applications.updateOne(
  { _id: ObjectId("6b1d05265e3b2f0012d70001"), "interviews.4": { $exists: false } },
  { $push: { interviews: newInterview }, $set: { status: "interview" } }
)
```

## Largest possible documents

These estimates use the limits above and count one byte per character. Cyrillic text takes two bytes per character, so the last column doubles the size.

| Collection | Average (Step 1) | Largest | Largest, Cyrillic text | Share of 16 MB |
| --- | ---: | ---: | ---: | ---: |
| `companies` | ~2 KB | ~5 KB | ~10 KB | under 0.1% |
| `vacancies` | ~3 KB | ~7 KB | ~14 KB | under 0.1% |
| `candidates` | ~4 KB | ~10 KB | ~20 KB | ~0.1% |
| `applications` | ~1.6 KB | ~6 KB | ~12 KB | under 0.1% |

Every array has a fixed limit, so no bucket or archive collection is needed. The data that grows without a limit, the applications, grows as new documents and not inside existing ones.

## Sample documents

| File | Documents | What it shows |
| --- | ---: | --- |
| [companies.json](../../data/samples/companies.json) | 2 | Companies with 2 and 3 recruiters and nightly counters |
| [vacancies.json](../../data/samples/vacancies.json) | 3 | Two open vacancies and one closed |
| [candidates.json](../../data/samples/candidates.json) | 3 | Candidates with 1-2 jobs; a current job has no `endDate` |
| [applications.json](../../data/samples/applications.json) | 3 | Applications with 2, 1 and 0 interviews |

The files use MongoDB Extended JSON and can be loaded with `mongoimport --jsonArray`. All references point to documents in these files. The counters in `companies.json` describe a full company history, so they are larger than the number of sample applications.
