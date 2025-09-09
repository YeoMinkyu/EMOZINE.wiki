# 🏃 Sprint 3 – UX Polish & Empty States

**Duration:** 1 week  
**Goal:** Make the app feel reliable and caring. No surprises for users.  
Focus on improving how forms and entry lists behave in “edge cases” (loading, empty, invalid input).

---

## 🎯 Sprint Goal
- Ensure forms give clear feedback during submission.  
- Show friendly empty states when no data exists.  
- Add basic client-side validation to avoid bad inputs.  
- Make UI more accessible and reduce unnecessary data refetches.

---

## 📋 Sprint Backlog

### ✅ Feature 1: Form Loading & Disabled States
- Forms show a disabled/“Saving…” state while submitting.  
- Prevent duplicate submissions.
- Add emoji labels for screen readers (e.g., `😊` → “Happy”).  
- Already implemented in: **Login, Register, CreateEntry, EditEntry**.

---

### ✅ Feature 2: Empty States
- Show helpful messages when:
  - No journal entries exist (“No entries yet. Start writing!”).  
  - Filters return no results.  
- Ensure empty states look intentional, not broken.

---

### ✅ Feature 3: Client-Side Validation & UI polish
- Add basic checks before hitting the server:
  - Required fields must not be empty.  
  - Minimum content length for entries.  
- Show clear, friendly error messages.
- Add placeholder text.
- Add CSS class for invalid state (small font for error, disable buttons).
- Show character counter in CreateEntry and EditEntry (e.g.,200 characters).
- Smooth focus to first invalid field on submit.

---

### 🚧 Feature 4: Accessibility & Performance Polish
- **Date formatting** for entries (e.g., `2025-06-01` → “June 1, 2025”).  
- Avoid unnecessary **re-fetches** by updating local state when possible.
- Polish UI/UX of Navbar
- Polish UI/UX of EntryList(or Dashboard)

---

## 📊 Sprint Metrics
- **Stories committed:** 4  
- **Target completion:** 100%  
- **Definition of Done:**  
  - All acceptance criteria met  
  - Code reviewed & merged  
  - Screenshots/GIFs added in PRs  
  - Wiki/README updated  

---

## 🚧 Risks / Dependencies
- Need to ensure validation rules match backend rules (to avoid conflicts).  
- Accessibility changes (emoji labels) may require additional testing.  

---

## 🧪 Demo Plan
At the end of Sprint 3, we should be able to demo:
1. Submitting a form → button shows “Saving…” and is disabled.  
2. A fresh user sees a friendly “No entries yet” message.  
3. Trying to save an empty or too-short entry shows a clear error.  
4. Entry list displays readable dates and emoji with labels.  

---

## 📎 Links
- [Feature 1: Form Loading States](Form-Loading-States) ✅  
- [Feature 2: Empty States](Empty-States) ✅ 
- [Feature 3: Client-Side Validation](Client-Validation) *(to be drafted)*  
- [Feature 4: Accessibility & Performance Polish](A11y-Polish) *(to be drafted)*  

---

## ✅ Sprint Retrospective (to fill after sprint)
- What went well:  
- What can improve:  
- Next actions:  