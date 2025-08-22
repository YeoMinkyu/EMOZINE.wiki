# EMOZINE Roadmap (Brief)

## 0) Project foundation (Sprint 0) 
	•	Repo layout: /backend (Django/DRF) + /frontend (React)
	•	Basic README, git branching, Issue templates, PR template
	•	Env setup: .env, settings split, CORS, Prettier/ESLint, Black

## 1) Auth & Access (Sprint 1)
	•	Backend: JWT (SimpleJWT), register/login endpoints, IsAuthenticated, per-user queryset
	•	Frontend: Login/Register pages, token storage, protected routes, NavBar login/logout state
	•	UX: Redirects on success/expired token
	•	Tests: Manual happy/edge cases; Postman collection

## 2) Journal Core CRUD (Sprint 2)
	•	Backend: JournalEntry model, serializer, ModelViewSet, ownership checks
	•	Frontend: CreateEntry, EntryList, EditEntry, Delete with confirm modal
	•	State: loading/error UX, optimistic updates on delete
	•	Tests: “Owner only” enforced; 401 flow

## 3) UX polish & Empty states (Sprint 3)
	•	Empty states, error toasts, form validation, disable buttons while submitting
	•	Date formatting, emoji accessibility (labels), basic CSS layout
	•	Performance: avoid unnecessary refetch; derive UI from state

## 4) Quality & Safety (Sprint 4)
	•	Backend validation: length limits, allowed emojis
	•	Security: rate limiting (DRF throttling), CSRF awareness (for future session auth), secure settings for prod
	•	Logging: server logs for 4xx/5xx; client error boundary
	•	Tests: unit tests for serializers/permissions; integration tests for endpoints

## 5) Persistence & Search (Sprint 5)
	•	Filters: by date range, emoji
	•	Pagination in list API and UI
	•	(Optional) Full‑text search (Postgres search_vector) later

## 6) Observability & Deploy (Sprint 6)
	•	Dockerize backend + frontend
	•	Simple deploy: Render/Fly.io/Heroku (or Railway) + managed Postgres
	•	Environment separation (dev/staging/prod), prod settings (DEBUG=False), HTTPS
	•	Monitoring: health check endpoint; uptime check

## 7) Product polish (Sprint 7)
	•	“Mood over time” chart (line/bar), entry detail page
	•	Edit history (optional), soft delete (trash bin) (optional)
	•	Keyboard shortcuts, autosave draft (optional)

## 8) Data & Insights (Sprint 8)
	•	Basic analytics: count entries/week, mood distribution
	•	Export data (JSON/CSV) for user ownership

## 9) Team habits (continuous)
	•	Real Issues (user stories + acceptance criteria)
	•	Feature branches → PRs → review checklist
	•	Changelog / release notes
	•	Lightweight design docs for bigger changes

⸻

## 🎯 What to showcase for interviews (Netherlands focus)
	•	Security & Ownership: per‑user data, 401 handling, permissions
	•	Reliability: error/empty/loading states, optimistic UI
	•	DX/Team habits: Issues, PRs, code review, README with architecture diagram
	•	Deploy link: working demo + seeded test user
	•	Story: why EMOZINE matters (mental health, journaling), how your design supports privacy and gentle UX

⸻

## 🔜 Suggested next 2 sprints (concrete)

### Sprint A (1 week)
	•	Finish Delete (confirmId refactor, optimistic update)
	•	Add pagination to /entries (backend + frontend)
	•	Add loading/disabled states on all forms

### Sprint B (1 week)
	•	Filters: by emoji + date range
	•	Error toasts + global 401 interceptor (logout + message)
	•	README: system diagram + API table

⸻

## 🔧 Tiny checklist you’ll reuse
	•	Issue with user story + AC
	•	Branch feature/<name>
	•	Commit early/often (present-tense)
	•	PR with summary, screenshots/GIFs, test notes
	•	Review & merge → tag release
