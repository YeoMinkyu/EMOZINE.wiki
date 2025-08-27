# Sprint 3 – Feature 1: Form Loading & Disabled States

---

## 📌 Summary
- Add clear loading/disabled states to all forms.  
- Prevent duplicate submissions and accidental double clicks.  
- Improve user confidence with inline feedback.

---

## 📝 User Story
**As a** user filling in a form,  
**I want** the submit button to show a clear “Saving…” or disabled state,  
**So that** I know the app is working and I don’t accidentally submit twice.

---

## 🗒️ Context / Notes
- Before: forms didn’t always show clear feedback while submitting.  
- Now: every form should give immediate visual confirmation.  
- This feature was chosen early to polish the core UX.

---

## ✅ Acceptance Criteria
- [x] Login form: shows `Signing in…`, button disabled while request in flight.  
- [x] Register form: shows `Registering…`, button disabled.  
- [x] CreateEntry form: shows `Saving…`, button disabled.  
- [x] EditEntry form: shows `Updating…`, button disabled.  
- [ ] Errors still appear clearly if request fails.  
- [ ] No form allows duplicate requests when user double-clicks.  

---

## 🎨 Frontend Tasks
- [x] Add `loading` state boolean to each form.  
- [x] Wrap `handleSubmit` logic with `setLoading(true/false)`.  
- [x] Disable submit button when `loading === true`.  
- [x] Change button text to match action (`Saving…`, `Registering…`, etc.).  
- [ ] Ensure error messages are shown inline with `role="alert"`.  

---

## 🛠️ Backend Tasks (if needed)
- [x] None required — backend already handles duplicate requests safely.  

---

## 🔗 API / Data
- No new endpoints. Existing:  
  - `POST /api/token/` (login)  
  - `POST /api/register/` (register)  
  - `POST /api/entries/` (create)  
  - `PUT /api/entries/:id/` (edit)  

---

## 🚫 Non-Goals / Out of Scope
- Full spinner/loader animations (future polish).  
- Field-level validation (separate feature).  

---

## ⚠️ Risks / Open Questions
- What wording is clearest for users? (“Saving…” vs “Please wait”).  
- Consistency across all forms (make sure wording style is aligned).  

---

## 🧪 Test Plan
- [ ] Click submit once → button shows loading state, no duplicate requests.  
- [ ] Spam click submit quickly → only 1 request sent.  
- [ ] Server error → error shown clearly, button resets.  
- [ ] Network offline → error shown, button resets.  
- [ ] Success → form redirects as expected, button re-enabled.  

---

## ✅ Definition of Done
- [ ] All acceptance criteria met.  
- [ ] PR reviewed & approved.  
- [ ] Screenshots/GIF of loading states in PR.  
- [ ] README/Docs updated with UX polish note.  

---

## 🔀 Dev Plan

### Branching
```bash
git checkout -b feature/form-loading-states