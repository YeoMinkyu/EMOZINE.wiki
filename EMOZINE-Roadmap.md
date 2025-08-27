# EMOZINE Roadmap (Next ~2 Months)

## ✅ 0) Project Foundation (Sprint 0) — *done*
- Repo layout: `/backend` (Django/DRF) + `/frontend` (React)
- README, Issue/PR templates, CORS, basic lint/format

## ✅ 1) Auth & Access (Sprint 1) — *done*
- JWT (SimpleJWT), register/login
- Protected routes, NavBar state

## ✅ 2) Journal Core CRUD (Sprint 2) — *done*
- Create / List / Edit / Delete
- Optimistic delete, loading/error basics

---

## 3) UX Polish & Empty States (Sprint 3)
- Improve empty states, form validation
- Disable buttons while submitting
- Better date formatting; emoji labels (a11y)
- Reduce unnecessary refetches (derive UI from state)

## 4) Quality, Testing & Safety (Sprint 4)
- **Backend tests (pytest):** serializer, permissions, CRUD
- **Frontend tests (RTL):** login, protected route, form submit
- Backend validation: content/length, allowed emoji
- DRF throttling, better logs, client error boundary

## 5) Persistence & Query (Sprint 5)
- Move to **Postgres** (dev + docker-compose)
- **Pagination** (DRF & React UI)
- Filters: emoji + date range

## 6) Docker & Deploy (Sprint 6)
- Dockerize backend + frontend
- Deploy (Render/Railway/Fly.io) + managed Postgres
- Env separation (dev/staging/prod), `DEBUG=False`, HTTPS, health check

## 7) TypeScript & Reliability (Sprint 7)
- Introduce **TypeScript** to 1–2 pages (EntryList, Login)
- Add lightweight types; fix ESLint/TS issues
- Global 401 interceptor (logout + toast)

## 8) Product Polish & Insights (Sprint 8)
- “Mood over time” chart
- Basic analytics (entries/week, mood distribution)
- Export data (CSV/JSON)

## 9) Team Habits (continuous)
- Real Issues (user story + AC) → Branch → PR → Review → Merge
- Changelog / release notes, mini design docs
- Screenshots/GIFs on PRs for UX changes

⸻

## 🔧 Tiny checklist you’ll reuse
	•	Issue with user story + AC
	•	Branch feature/<name>
	•	Commit early/often (present-tense)
	•	PR with summary, screenshots/GIFs, test notes
	•	Review & merge → tag release
