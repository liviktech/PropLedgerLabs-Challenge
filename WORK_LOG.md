# Developer Work Log

**Project:** Student Management System – Skill Test Challenge  
**Date:** 16 July 2026  
**Scope:** Frontend notice description fix + Backend student CRUD controller

---

## 1. Understanding the assignment

I started by reading `Readme.md`, focusing on:

- **Frontend challenge** (lines 57–64): Fix “Add New Notice” so the description is saved on Save.
- **Backend challenge** (lines 65–71): Complete missing student CRUD handlers in `students-controller.js`.
- **Testing instructions** (lines 156–168): Manual checks for notice form save/validation and student API CRUD/error handling.

Goal: fix both issues in a way that matches existing patterns in the codebase, then document the process here.

---

## 2. Frontend – Fix “Add New Notice” description

### Investigation

1. Located the add-notice flow under `frontend/src/domains/notice/`.
2. Traced data from UI → form state → Zod schema → API:
   - Schema (`notice-schema.ts`) expects field name **`description`**.
   - Backend notice repository also uses **`description`**.
   - Edit notice page already uses **`description`** correctly.
3. Found the mismatch:
   - `notice-form.tsx` registered the Description text field as **`content`**.
   - `add-notice-page.tsx` initialized form state with **`content: ''`** instead of **`description`**.

Because React Hook Form only submits registered fields, Save sent `content` (or omitted description), so validation/API never received a proper `description`.

### Fix applied

| File | Change |
|------|--------|
| `frontend/src/domains/notice/components/notice-form.tsx` | Changed `register('content')` → `register('description')` |
| `frontend/src/domains/notice/pages/add-notice-page.tsx` | Changed initial state `content` → `description` |

### How to verify (per Readme testing steps)

1. Open `/app/notices/add`.
2. Fill title and description, choose status/recipients, click **Save**.
3. Confirm the notice is created with the description visible on view/list.
4. Leave description empty and confirm Zod validation shows “Description is required”.

---

## 3. Backend – Complete student CRUD controller

### Investigation

1. Opened `backend/src/modules/students/students-controller.js` — all handlers were stubs (`//write your code`).
2. Confirmed service (`students-service.js`) and repository already implement:
   - List students (with filters)
   - Get student detail
   - Add student
   - Update student
   - Set student status (active/inactive)
3. Reviewed routes in `sudents-router.js` and mirrored the pattern from `staffs-controller.js`.
4. Checked frontend `student-api.ts` for expected request/response shapes:
   - `GET /students` → `{ students }`
   - Query filters: `name`, `class`, `section`, `roll` (mapped to repository’s `className`)
   - Status review uses `req.user.id` as reviewer

Note: Router exposes status change (`POST /:id/status`) rather than hard delete; service layer has no delete function. Implemented the operations that exist in the module (Create, Read list/detail, Update, Status).

### Fix applied

Implemented handlers in `students-controller.js`:

| Handler | Behavior |
|---------|----------|
| `handleGetAllStudents` | Reads query filters, maps `class` → `className`, returns `{ students }` |
| `handleAddStudent` | Passes `req.body` to `addNewStudent`, returns message |
| `handleUpdateStudent` | Merges `id` from params with body, calls `updateStudent` |
| `handleGetStudentDetail` | Loads student by `id`, returns detail JSON |
| `handleStudentStatus` | Uses `userId` (params), `reviewerId` (`req.user`), `status` (body) |

### How to verify (per Readme testing steps)

**API (Postman)**

Collection: `postman/School-Admin-Auth-Students.postman_collection.json`  
Base URL variable: `{{baseUrl}}` → `http://localhost:5000/api/v1`

Call requests in this order (scripts save tokens / IDs / dropdown names automatically):

1. **Login** — saves `accessToken`, `refreshToken`, `csrfToken`, `loggedInUserId`
2. **Get Classes** — saves `classId`, `className` (needed for create/update body)
3. **Get Sections** — saves `sectionId`, `sectionName` (needed for create/update body)
4. **Create Student** — uses `className`, `sectionName`, `gender`; generates unique `studentEmail`
5. **Get All Students** — saves `studentId` (matches `studentEmail` when present)
6. **Get Student Detail** — confirms create; refreshes fields used by update
7. **Update Student** — uses `{{studentId}}` plus dropdown vars from steps 2–3
8. **Update Student Status** — toggles active status via `{{studentStatus}}`
9. *(Optional)* **Refresh Tokens** / **Logout** — token rotation or clear session

Also confirm 404/500 handling for missing students / failed writes.

**UI end-to-end (School Admin app)**

Student create depends on class/section data that must exist first. Manual test flow that was followed:

1. Log in with demo credentials (`admin@school-admin.com`).
2. From the **Human Resource** area, create a **section**.
3. Create a **class** and link it with the new section as needed.
4. Create a **teacher** (staff) and connect the teacher with the class/section (class teacher assignment).
5. Open **Add Student** (`/app/students/add`).
6. In academic info, select the **class** and **section** created above; fill remaining required fields and save.
7. Confirm the student appears in the students list and detail view with the correct class/section.
8. Optionally filter students by that class/section and verify the list returns the new student.

---

## 4. Process summary (what I followed as a developer)

1. **Read the brief** — scope, locations, and acceptance/testing criteria.
2. **Reproduce via code path** — follow UI/API from entry point to schema/DB field names.
3. **Compare with working examples** — edit-notice form, staffs controller, student API client.
4. **Make minimal, targeted fixes** — only field binding on frontend; only empty controller methods on backend.
5. **Align with existing layers** — reuse service/repository; do not reinvent SQL or business rules.
6. **Document verification steps** — match the testing section in the Readme for handoff/demo.

---

## 5. Files changed

```
frontend/src/domains/notice/components/notice-form.tsx
frontend/src/domains/notice/pages/add-notice-page.tsx
backend/src/modules/students/students-controller.js
postman/School-Admin-Auth-Students.postman_collection.json
WORK_LOG.md  (this file)
```

---

## 6. Outcome

- Notice **description** is bound and submitted correctly on Add New Notice.
- Student controller exposes full wired CRUD-style operations consistent with the existing service, routes, and frontend API client.
