# AI Career Co-Pilot

**Live demo:** https://ai-career-copilot-emmy.onrender.com

AI Career Co-Pilot is a full-stack career support application for job seekers and internship applicants. It brings resume feedback, job-description matching, application tracking, interview practice, and a career-assistant interface into one responsive workspace.

> **Demo limitations:** The hosted app is a portfolio demo, not a production multi-user service. It has no sign-in or per-user data isolation, and its current JSON-file storage is not durable on the hosting setup. Do not enter real resumes, sensitive personal information, or private job-search records.

## Features

- Responsive dashboard with summary metrics and recent applications.
- Resume review and evidence-based resume-to-job-description matching.
- Optional Gemini-powered resume bullet, professional summary, and cover-letter drafts, with truth-check reminders.
- Job-match interface with clearly labelled sample listings and links to external job-search sites.
- Application tracker with create, list, update, and delete operations.
- Interview practice with STAR-style prompts and in-session notes.
- Optional Gemini-powered career assistant.
- Plan-only Career Agent checklist; it does not submit applications or perform external actions.
- Input validation, JSON error handling, a health endpoint, automated API tests, and GitHub Actions CI for Node.js 20 and 22.

## Technology

- Node.js 20+
- Express
- HTML, CSS, and browser-native JavaScript
- JSON-file persistence for local development
- Optional Google Gemini API integration

## Run locally

1. Install Node.js 20 or newer.
2. Download this repository and open the project folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env` and optionally add a Gemini API key.
5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open the local address printed by the server (port 1295 by default).

On Windows, `start-local.bat` provides a guided setup and startup flow. See [LOCAL-SETUP.md](LOCAL-SETUP.md) for details.

## Configuration

See [`.env.example`](.env.example).

| Variable | Purpose |
| --- | --- |
| `PORT` | Local server port; defaults to `1295`. |
| `NODE_ENV` | Set to `test` to prevent the HTTP server from auto-starting in tests. |
| `DATA_DIR` | Directory used for local JSON persistence. |
| `GEMINI_API_KEY` | Optional server-side Gemini API key. Never expose it in browser code or commit it. |
| `GEMINI_MODEL` | Optional Gemini model name; defaults to `gemini-2.5-flash`. |

## Tests and checks

Run the automated tests and JavaScript syntax checks:

```bash
npm test
npm run check
```

GitHub Actions runs these checks on Node.js 20 and 22 for pushes and pull requests targeting `main`.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Health and AI configuration status |
| GET | `/api/dashboard` | Dashboard metrics and recent applications |
| GET | `/api/applications` | List tracked applications |
| POST | `/api/applications` | Create an application |
| PATCH | `/api/applications/:id` | Update an application status |
| DELETE | `/api/applications/:id` | Delete an application |
| POST | `/api/resume/analyze` | Analyze resume text |
| POST | `/api/resume/match` | Compare resume evidence with a job description |
| POST | `/api/resume/tailor` | Draft evidence-grounded application materials; Gemini key required |
| GET | `/api/jobs` | Return sample job listings |
| POST | `/api/assistant` | Gemini-powered career assistant; key required |
| POST | `/api/agent/plan` | Return a plan-only career task checklist |

## Architecture

```text
Browser UI (public/)
  └── JSON API
      └── Express server (server.js)
          ├── Validation and error handling
          ├── Optional server-side Gemini integration
          └── Store adapter (src/store.js)
              └── Local JSON data (data/)
```

The JSON store is intended for local development and limited single-instance demos. It is not suitable for concurrent multi-user production or ephemeral hosting. Use a managed database before supporting real user accounts or persistent shared data.

## Security and production readiness

The server includes baseline HTTP security headers, request validation, normalized JSON errors, and basic in-memory rate limiting for AI endpoints. These controls do not replace authentication, authorization, distributed rate limiting, or a full security review.

Authentication, per-user data ownership, a managed database, durable backups, monitoring, and a complete privacy/legal review are not implemented. Do not use the hosted demo to store real sensitive job-search data. Keep all API keys in the hosting provider's secret settings and never commit `.env`.

See [SECURITY.md](SECURITY.md) and [Security and Quality](docs/wiki/security-quality.md).

## Data honesty

Job cards are sample listings, not verified live vacancies. Without `GEMINI_API_KEY`, resume review uses a clearly labelled rules-based fallback, and Gemini-only features report that the AI service is not configured. Resume matching is guidance, not an ATS score or a hiring prediction.

## Documentation

- [Project Wiki](docs/WIKI.md)
- [Architecture](docs/wiki/architecture.md)
- [Career Agent](docs/wiki/career-agent.md)
- [Security and Quality](docs/SECURITY-QUALITY.md)
- [Deployment Guide](DEPLOYMENT.md)
- [Local Setup](LOCAL-SETUP.md)

## Roadmap

- Add secure authentication and per-user data ownership.
- Replace JSON persistence with a managed relational database.
- Integrate a verified job-data source with attribution and freshness checks.
- Add distributed abuse controls and production monitoring.
- Expand tests for provider failures, persistence failures, and deployed-host behavior.

## License

MIT. See [LICENSE](LICENSE).
