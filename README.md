I'm Raj Gupta, a BCA student in Nagpur, India. I build backend systems and developer tools with Python and TypeScript.

I'm open to remote engineering internships. You can reach me on [LinkedIn](https://www.linkedin.com/in/rajgupta3200).

## [RepoBuddy](https://github.com/Raj-3200/RepoBuddy)

Shows what depends on a file before you change it. RepoBuddy parses a repository, builds a dependency graph and suggests what to review.

```text
email.py
├─ notifications.py  HTTP route
├─ send_emails.py    worker
└─ helpers.py
```

Changing `email.py` affects these three files. The example is simplified from a [unit test](https://github.com/Raj-3200/RepoBuddy/blob/15d98426b5191de0dc63b776012360fb1addb840/backend/tests/test_impact_analyzer.py#L84-L108) for the [impact analyzer](https://github.com/Raj-3200/RepoBuddy/blob/main/backend/app/analysis/impact_analyzer.py).

Built with Python, FastAPI, PostgreSQL, Celery and Next.js.

## [Care Diagnostics](https://github.com/Raj-3200/care-diagnostics)

A laboratory management system. Each result is entered, then verified or rejected. Rejected results can be re-entered, and a report can't be generated until every result for the visit is verified.

In the code: [result states](https://github.com/Raj-3200/care-diagnostics/blob/572472933e9c000b6c81b76eca6a21b3ce39d7af/src/core/state-machine.ts#L197-L212), [report checks](https://github.com/Raj-3200/care-diagnostics/blob/master/src/modules/report/report.service.ts) and [database schema](https://github.com/Raj-3200/care-diagnostics/blob/master/prisma/schema.prisma).

Built with TypeScript, Express, Prisma, PostgreSQL and Next.js.
