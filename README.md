<p align="center"><img src="docs/assets/cover.svg" alt="School Diplomacy Clubs: technology to connect schools and follow each step" width="100%"></p>

# School Diplomacy Clubs · SDC Portal

English | [Português](README.pt-BR.md)

**Education management that turns cultural exchange into an operation people can follow.**

The SDC Portal brings together student follow-up, document status and teaching support tools for the team coordinating School Diplomacy Clubs at IEMA, in Maranhão, Brazil. It connects **Diego Vitor Lopes Gonçalves Souza**'s experience in education management with building software for a real institutional need.

[Explore the demo](#try-it) · [Case study](docs/CASE_STUDY.md) · [Architecture](docs/ARCHITECTURE.md) · [Code status](docs/RECOVERY.md) · [Short summary](docs/README.en.md)

> **Repository status:** the 24 files of Apps Script version 18 have been imported, including the interface labelled 2.2. Institutional settings were removed from the public code, the demo is isolated and 9 local tests pass. This copy needs configuration and acceptance testing before any new deployment. [Setup guide](docs/SETUP.md).

## The problem

Coordinating clubs in different schools means answering simple questions with scattered data: who is still in the programme? Which document has arrived? Which signature has been checked? Which school needs follow-up?

The portal organises this information in one interface and separates **registration**, **document receipt** and **human validation**. This keeps a received file from being treated as an automatically approved authorisation.

## The solution in three areas

| Management | Documents | Teaching support |
| --- | --- | --- |
| Indicators and search by school, ID and CEFR level | Triage, link to the student and signature check | Status reports and structured lesson plans |
| Consolidated view of student continuity | Human decisions with a reason and an audit trail in the described backend | Google Docs integration planned in the interface |

### What you can explore here

- Dashboard with a circular chart and four document statuses.
- Search across 24 **entirely fictional** participants in three demo schools.
- Combined filters by school, CEFR level and ID.
- Navigation through the modules, with reviewed triage and signature examples.
- Report and lesson plan forms, with generation disabled in the demo.

The engine and interface of the B1 pilot are included in the server code. It is not a CEFR certification. The lesson plan generator described in the project history uses structured templates and does not depend on paid AI.

## Try it

**Without installing anything:** download the project and open `demo/index.html` in a browser. The file is self-contained, makes no calls to Google and changes no spreadsheets.

**For development:** use Node.js 22 or newer. The package has no npm dependencies.

```sh
npm run build:demo
npm run check
npm test
```

`src/Portal.html` is the interface recovered for Apps Script. `demo/index.html` is generated from it with a local adapter. Do not copy the demo adapter into the institutional environment.

## Architecture of the institutional system

```mermaid
flowchart TD
  A[HTML and JavaScript interface] --> B[Google Apps Script]
  B --> C[Google Sheets: records and statuses]
  B --> D[Google Drive: documents]
  B --> E[Google Docs: reports and plans]
```

The interface uses `google.script.run` to call server functions. The server includes per-account authorisation, concurrency control and auditing. Local tests cover authorisation and selected contracts; real permissions and writes must be accepted in a test copy.

## Decisions that matter

1. **Receiving is not validating.** The workflow separates linking a document from checking a signature.
2. **Explicit human review.** Approvals ask for a reason and confirmation; the server must check authorisation and status again.
3. **Accessible to the team.** The architecture builds on Sheets, Drive and Docs, which the institution already uses.
4. **Reproducible portfolio.** The demo uses synthetic data and blocks every write operation.

## Structure

| Path | Contents |
| --- | --- |
| `apps-script/` | 19 original modules, new configuration, Index and manifest |
| `archive/v18/` | Three historical interfaces, not deployed |
| `src/Portal.html` | Snapshot used for the local demo |
| `demo/` | Fictional adapter and generated demo |
| `docs/` | Case study, architecture, contracts, recovery and short English summary (mostly in Portuguese) |
| `scripts/` | Demo build and static checks |
| `tests/` | Consistency of the examples and blocking of operations |
| `.github/workflows/` | Automated checks for future pushes and PRs |

## Next steps

- [x] Recover interface 2.2 and identify its origin.
- [x] Create an isolated demo and portfolio documentation.
- [x] Add the 24 files of version 18: `.gs`, HTML files and manifest.
- [ ] Validate the full project in an acceptance spreadsheet.
- [ ] Improve the panel of pending items by school and the list of authorised participants.

See [RECOVERY.md](docs/RECOVERY.md) for the completion criteria and known limitations. The checks in this package are not integration tests with Google Workspace.

## Author and context

**Diego Vitor Lopes Gonçalves Souza** · Education, software development and process automation.

Presented in the context of work at IEMA's English Language Unit. This portfolio repository is not an official application channel for the programme. It contains no real records, consent forms, student contacts or credentials. Authorisation to redistribute the institutional code and the final licence are still to be defined; no third-party licence is assumed.
