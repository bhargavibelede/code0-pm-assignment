# Code0 Prompt Log

Repository: https://github.com/alan2207/bulletproof-react
Tool: Code0 VS Code Extension (agent: Code-Zero, mode: "asks first")
Rule in every session: **no files were modified.**

Legend: **Verified** = I checked it myself in the editor/source. Edit anything that does not match what you really did.

---

## 1. Repository overview
**Prompt:** "I am a new developer joining this project. Give me a beginner-friendly overview of this repository. Explain: what it does, major folders, technologies, organisation, entry points, how modules connect. Mention actual file paths. Do not modify any files."
**Goal:** Understand the project quickly.
**Outcome:** Identified a monorepo with three apps (react-vite, nextjs-app, nextjs-pages), `src/` folders, entry points (`main.tsx`, `app/index.tsx`, `provider.tsx`, `router.tsx`), and a discussions data flow.
**Verified:** Folder names against VS Code Explorer (screenshots). Library versions (React 18, Next.js 14) still to confirm in `package.json`.

## 2. Authentication
**Prompt:** "Analyse how authentication is implemented in the React Vite application. Explain files responsible, login, registration, how logged-in state is determined, user storage, ProtectedRoute, what happens to unauthenticated users, how it connects to router and providers. Beginner-friendly. Do not modify files."
**Goal:** Learn the auth flow.
**Outcome:** Mapped `lib/auth.tsx` (`getUser`, `loginWithEmailAndPassword`, `registerWithEmailAndPassword`, `useUser`, `ProtectedRoute`), `/auth/me`, redirect with `redirectTo`, `AuthLoader`.
**Verified:** Opened `lib/auth.tsx`. Login schema uses `.email()`; registration schema only `min(1)` for email (summary was less precise).

## 3. Discussions API files and create journey
**Prompt:** "Inspect create-discussion.ts, get-discussion.ts, get-discussions.ts, update-discussion.ts, delete-discussion.ts. For each: what it does, endpoint, inputs, return data, who uses it. Then trace the create-discussion journey. Separate verified findings from assumptions. Do not modify files. Beginner-friendly."
**Goal:** Understand the Discussions feature end to end.
**Outcome:** Endpoints (POST/GET/PATCH/DELETE `/discussions`), hooks, cache invalidation, UI refresh through `DiscussionsList`; backend behaviour comes from MSW mock handlers.
**Verified:** [Add what you opened and checked.]

## 4. Discussion tests
**Prompt:** "Find all other tests related to the Discussions feature: viewing, updating, pagination, authorization and role restrictions, loading/empty/error states. For each: file path, user behaviour, expected result. Also inspect route-level Discussions pages. Do not modify files. Do not assume missing coverage in one file means untested elsewhere. Separate verified findings from missing or uncertain coverage."
**Goal:** Find coverage gaps.
**Outcome:** Found view/update tests, empty-state test, e2e smoke test. No dedicated tests for pagination, discussion role restrictions, loading spinner, 404 or API errors.
**Verified:** [Add.]

## 5. Comment-delete authorization
**Prompt:** "Find and inspect the authorization tests for the comment:delete policy, ADMIN deleting comments, USER deleting own comments, USER deleting others' comments. Check whether the DELETE /comments/:commentId mock enforces permissions independently. Return paths, existing and missing tests, whether enforcement is frontend-only. Do not modify files."
**Goal:** Check frontend vs API enforcement.
**Outcome:** Policy tests found only in the Next.js app; mock DELETE handler constrains USER deletes by author; failed delete returns 500.
**Verified:** Noted tests were in a different app than React Vite.

## 6. Show code with line numbers
**Prompt:** "Open and show the relevant source code with file paths and line numbers for: the DELETE /comments/:commentId handler (react-vite), canDeleteComment (nextjs-app), and the four comment authorization tests. Do not modify any files."
**Goal:** Get exact evidence.
**Outcome:** Handler lines 98-130; `canDeleteComment` lines 17-30; tests lines 67-102.
**Verified:** [Add.]

## 7. Users feature
**Prompt:** "Explore the Users feature in the React Vite application. Identify routes, list components, API files, search/filter/sort/pagination, displayed information, loading/empty/error states, related tests. Explain the user journey. Provide exact paths. Do not modify files."
**Goal:** Understand the admin Users area.
**Outcome:** `/app/users` admin-only in UI; no search, filter, sort or pagination; no dedicated tests. (Run twice; second answer was shorter and similar.)
**Verified:** [Add.]

## 8. Users mock handlers
**Prompt:** "Inspect apps/react-vite/src/testing/mocks/handlers/users.ts. Show GET /users and DELETE /users/:userId. Verify authentication, ADMIN-only access, admin self-deletion, team restriction, HTTP status codes. Include paths and line numbers. Do not modify files."
**Goal:** Check API-layer rules.
**Outcome:** GET /users lines 21-46: auth required, no ADMIN check. DELETE lines 75-103: ADMIN and same-team required, no self-delete exclusion, failures return 500.
**Verified:** [Add.]

## 9. Profile update
**Prompt:** "Inspect the Profile feature in the React Vite application (profile.tsx, update-profile.tsx, update-profile.ts and related schema files). Explain the full update journey, validation, endpoint and method, success handling, errors, refresh of user data, tests and untested scenarios. Provide file paths and line numbers. Do not modify any files."
**Goal:** Understand profile editing and its gaps.
**Outcome:** PATCH `/users/profile`; zod validation; `refetchUser()` on success; only a bio-edit e2e test; no tests for validation or API failure.
**Verified:** [Add.]

## 10. Registration team selection
**Prompt:** "Investigate the team selection experience during registration in the React Vite application. Trace creating a new team and joining an existing team: fields, switching, loading, empty and failed team loads, required fields, API payload, whether mock validates team membership, tests. Exact paths and line numbers. Separate confirmed behaviour from possible usability issues. Do not modify files."
**Goal:** Find UX gaps in registration.
**Outcome:** No loading/empty/error state for teams; label `htmlFor="airplane-mode"` does not match switch id `choose-team`; mock only checks the team exists.
**Verified:** [Add.]

## 11. Registration tests
**Prompt:** "Search the entire repository for tests related to registration and team selection in the React Vite application... For each: path, test name, behaviour verified, what remains untested. Do not modify files. Do not assume a missing test in one folder means none exists elsewhere."
**Goal:** Find test gaps.
**Outcome:** Only one React Vite registration test (team creation); nothing for joining a team, switching, or team-list states.
**Verified:** [Add.]

## 12. Verify my own product findings
**Prompt:** "Do not implement or modify any code. I am preparing a Product Management Internship assignment. 1. Do not modify files. 2. Do not implement features. 3. Verify opportunity descriptions against the source. 4. Identify inaccurate, duplicated or unsupported observations. 5. Complete truncated recommendations, especially P03. 6. Keep findings structured with file paths and line numbers. Only provide research and documentation support."
**Goal:** Fact-check my draft findings P01-P03.
**Outcome:** P01 confirmed (`pagination.tsx:168-182`); P02's two null branches merged into one issue and "blank page" claim not supported; P03 recommendation completed.
**Verified:** Kept runtime verification as a follow-up.
