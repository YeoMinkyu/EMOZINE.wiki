# Sprint A – Feature 1: Delete Journal Entry (Refactor + Optimistic Update)

---

## 📌 Summary
- Finish Delete (confirmId refactor, optimistic update)  
- Add pagination to `/entries` (backend + frontend)  
- Add loading/disabled states on all forms  

---

## 📝 User Story
**As a** signed-in user,  
**I want** to delete any journal entry I own with a clear confirmation,  
**So that** I can remove entries I no longer want, with fast feedback and no surprises.

---

## 🗒️ Context / Notes
- We already have delete working, but we want:
  - A cleaner state model (`confirmId` instead of multiple flags).
  - **Optimistic UI**: remove the item from the list immediately after a successful `DELETE`, without a refetch.
  - Better error/401 handling and small UX polish (modal, focus, button disabling).

---

## ✅ Acceptance Criteria
- [x] Each entry shows a **Delete** button.  
- [x] Clicking **Delete** opens a confirmation modal.  
- [x] Clicking **Yes** sends `DELETE /api/entries/:id/` with JWT; on success, the entry disappears from the list without full reload.  
- [x] Clicking **No** closes the modal with no changes.  
- [x] If the server returns **401**, tokens are cleared and the user is redirected to `/login`.  
- [x] If the server returns an error (e.g., 403 or 5xx), show a clear error message and keep the item in the list.  
- [ ] Modal is keyboard accessible (focus trap not required for MVP, but Yes/No are focusable).  
- [x] Buttons are disabled while the delete request is in progress (prevents double clicks).  

---

## 🎨 Frontend Tasks
- [x] Replace `isDeletedClicked`/`deletedId` with a single `confirmId` (`null` when closed).  
- [x] Modal props: `{ isOpen, onConfirm, onCancel, children }` (keep small and reusable).  
- [x] Implement `handleDelete(id)` using **async/await**, success → `setEntries(prev => prev.filter(e => e.id !== id))`.  
- [x] Add `deleting` boolean to disable the **Yes** button during the request.  
- [x] 401 behavior: on `response.status === 401`, clear tokens, `navigate('/login')`.  
- [x] Error display (inline text or toast) on non-OK responses.  
- [ ] Unit test (optional) for `filter` logic or add a quick dev test note.  

---

## 🛠️ Backend Tasks (if needed)
- [x] Confirm `JournalEntryViewSet` already enforces ownership (e.g., `get_queryset` filters by `request.user`).  
- [x] Manually test using **Postman** `DELETE /api/entries/:id/` for:
  - Owner → 204/200  
  - Non-owner → 403 (or 404 depending on filtering strategy)  
  - No token → 401  

---

## 🔗 API / Data
- **DELETE** `/api/entries/:id/`  
  **Headers:** `Authorization: Bearer <access_token>`  
  **Response:** `204 No Content` (typical) or `200` with a body (not required)  

---

## 🚫 Non-Goals / Out of Scope
- Soft delete / undo (trash bin)  
- Batch delete  
- Accessibility focus trap (nice to have later)  

---

## ⚠️ Risks / Open Questions
- Q: Should we refetch after delete to re-sync?  
- A: Not for MVP — optimistic update is okay. Refetch later if we add pagination or server-side filters.  

---

## 🧪 Test Plan
- [ ] **Happy path**: confirm → item disappears; no navigation.  
- [ ] **Cancel path**: open modal → cancel → nothing changes.  
- [ ] **Unauthorized**: clear tokens manually and try delete → should redirect to login.  
- [ ] **Forbidden**: attempt to delete another user’s ID (via Postman) → 403/404; UI shows error.  
- [ ] **Accessibility**: tab to Yes/No, press Enter/Space to trigger.  

---

## ✅ Definition of Done
- [ ] All acceptance criteria satisfied  
- [ ] Code reviewed & PR approved  
- [ ] Screenshots/GIF of modal + optimistic update in PR  
- [ ] README updated (short note on optimistic updates in EntryList)  

---

## 🔀 Dev Plan

### Branching
```bash
git checkout -b feature/delete-confirm-optimistic

### Suggested Commit Slices
- feat(ui): replace isDeletedClicked/deletedId with confirmId
- feat(delete): add optimistic update and disable confirm button while deleting
- feat(auth): handle 401 on delete (clear tokens + redirect)
- fix(a11y): ensure modal actions are focusable
- chore: add screenshots to README/PR

### PR Checklist
- Linked to issue #<number>
- Summary of approach (state shape, optimistic update)
- Screenshots/GIF (delete flow, error state)
- Manual test notes (happy/edge cases)
- Self-reviewed (typos, dead code)