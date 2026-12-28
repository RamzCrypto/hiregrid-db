# HireGrid DB

MongoDB data model for a job portal where companies publish vacancies, candidates apply to them, and recruiters run interviews.

- **Topic:** 11. Job portal
- **Group:** SE-2526
- **Core entities:** companies, vacancies, candidates, applications, interviews

## Team

| Name | GitHub | Role |
| --- | --- | --- |
| Ramazan Bazaraly | [RamzCrypto](https://github.com/RamzCrypto) | Leader |
| Zhassulan Tolegen | [zhhass](https://github.com/zhhass) | Member |

## Repository layout

| Path | Contents |
| --- | --- |
| [`docs/a3/`](docs/a3/) | Data modeling documents and diagrams |
| [`data/samples/`](data/samples/) | Sample JSON documents, one file per collection |

## Data modeling documents

| Step | Document |
| --- | --- |
| 1. Workload | [step1-workload.md](docs/a3/step1-workload.md) |
| 2. Entities, relationships, ERD and CRD | [step2-relationships.md](docs/a3/step2-relationships.md) |
| 3. Collections, indexes and growth checks | [step3-collections.md](docs/a3/step3-collections.md) |
| 4. Schema design patterns | [step4-patterns.md](docs/a3/step4-patterns.md) |
| 5. Queries and evaluation | [step5-evaluation.md](docs/a3/step5-evaluation.md) |

Diagrams: [conceptual ERD](docs/a3/erd.png) and [Collection Relationship Diagram](docs/a3/crd.svg).

## Sample data

| Collection | File |
| --- | --- |
| `companies` | [companies.json](data/samples/companies.json) |
| `vacancies` | [vacancies.json](data/samples/vacancies.json) |
| `candidates` | [candidates.json](data/samples/candidates.json) |
| `applications` (with embedded interviews) | [applications.json](data/samples/applications.json) |

The files are in MongoDB Extended JSON. To load one of them into a local database:

```bash
mongoimport --db hiregrid --collection companies --file data/samples/companies.json --jsonArray
```
