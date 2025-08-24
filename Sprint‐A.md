# 🏃 Sprint A – Improving Entry Management & UX

**Duration:** 1 week  
**Goal:** Improve journal entry management and user experience by finishing Delete refactor, adding pagination, and polishing form interactions.

---

## 🎯 Sprint Goal
- Provide users with a smoother, more reliable way to manage journal entries.  
- Ensure all forms give clear feedback during interactions.  
- Lay the groundwork for scalable entry browsing (pagination).

---

## 📋 Sprint Backlog

### [Feature 1: Delete Journal Entry (Refactor + Optimistic Update)](Delete-Entry-Refactor)
- ✅ Cleaner state model (`confirmId`) instead of multiple flags.  
- ✅ Optimistic UI: remove entries immediately on delete.  
- 🔲 Add better error handling (401, server errors).  
- 🔲 UX polish (modal focus, button disabling).  

---

### [Feature 2: Pagination for Journal Entries](Pagination-Entries)
- Implement pagination in backend (`JournalEntryViewSet` with DRF pagination).  
- Update frontend `EntryList` to support next/previous page navigation.  
- Show page info (e.g., “Page 1 of X”).  
- Handle empty states gracefully.  

---

### [Feature 3: Loading & Disabled States on Forms](Form-Loading-States)
- Add `loading` boolean to CreateEntry, EditEntry, Register, and Login forms.  
- Disable submit buttons while requests are in flight.  
- Show inline “Loading…” or spinner feedback.  
- Prevent duplicate submissions / double clicks.  

---

## 📊 Sprint Metrics
- **Stories committed:** 3  
- **Target completion:** 100%  
- **Definition of Done:**  
  - All acceptance criteria met  
  - Code reviewed & merged  
  - Screenshots/GIFs added in PRs  
  - Docs/README updated  

---

## 🚧 Risks / Dependencies
- Pagination may require adjustments in backend filters.  
- Need to ensure token expiration handling works across Delete + Pagination flows.  

---

## 🧪 Demo Plan
At the end of Sprint A, we should be able to demo:
1. A user deleting an entry with confirmation → entry disappears immediately.  
2. A user browsing through multiple pages of entries via pagination controls.  
3. A user seeing clear loading/disabled button states in forms (Login, Register, Create, Edit).  

---

## 📎 Links
- [Feature 1: Delete Refactor & Optimistic UI](Delete-Entry-Refactor)  
- [Feature 2: Pagination](Pagination-Entries) *(to be drafted)*  
- [Feature 3: Form Loading States](Form-Loading-States) *(to be drafted)*  

---

## ✅ Sprint Retrospective (to fill after sprint)
- What went well:  
- What can improve:  
- Next actions:  