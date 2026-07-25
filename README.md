# CallNest Attendance CRM

A frontend prototype of the CallNest attendance management system, built with
React, TypeScript, Tailwind CSS, React Router, TanStack Query, Framer Motion,
React Day Picker, and Recharts.

## Run it

```bash
npm install
npm run dev
```

Open the printed local URL, then on the login screen click **Fill Super Admin**
or **Fill Employee** and use any password of 4+ characters — the mock
credential check accepts it, then the facial verification step runs.

## What's real vs. simulated in this build

This is a frontend prototype standing in for a system whose spec required
backend infrastructure (Supabase project, encrypted face descriptor storage,
a face-matching service, server-side RBAC) that can't be provisioned inside
a design/build exercise like this one. Concretely:

**Implemented for real:**
- Every screen, flow, and interaction from the spec (login → face capture →
  dashboard, employee CRUD, shift settings, calendar, reports, notifications,
  dark mode, responsive layout, RBAC-aware routing on the frontend)
- The webcam preview in `FaceCapture.tsx` uses a real `getUserMedia` call
- The attendance status/working-hours/late-minutes math in
  `services/attendanceEngine.ts` — this is the exact algorithm mirrored
  server-side in `db/schema.sql`'s `fn_compute_attendance`
- The complete Postgres schema, RLS policies, and calculation trigger in
  `src/db/schema.sql` — this is what a real Supabase backend should run

**Simulated (needs a real backend to become production-grade):**
- Face descriptor generation and match/liveness verdicts — `FaceCapture.tsx`
  captures a frame and always resolves "verified" after a delay; a real
  build sends the frame to a backend verification service and trusts only
  its response
- All data is in-memory mock data (`services/mockData.ts`), not Supabase
  queries — swapping in `@supabase/supabase-js` calls against the schema in
  `db/schema.sql` is the main integration step
- Password auth is a length check, not Supabase Auth
- CSV/Excel/PDF export buttons show a toast instead of generating files
- Audit logging, session single-active-session enforcement, and RBAC are
  modeled in the schema/RLS policies but not wired to a live backend here

## Folder structure

```
src/
  components/   ui/, dashboard/, attendance/, face/  - reusable pieces
  layouts/      AppLayout.tsx                        - sidebar + topbar shell
  pages/        auth/, admin/, employee/              - route screens
  contexts/     AuthContext, ThemeContext
  services/     mockData.ts, attendanceEngine.ts
  db/           schema.sql                            - Supabase/Postgres schema
  types/        shared TypeScript types
  constants/    theme + status metadata
```

## Wiring up the real backend

1. Create a Supabase project, run `src/db/schema.sql` in the SQL editor.
2. Replace `services/mockData.ts` reads with `@supabase/supabase-js` queries
   against the tables it defines.
3. Move `checkCredentials` in `contexts/AuthContext.tsx` to Supabase Auth
   (`signInWithPassword`), and gate the face step behind it.
4. Stand up a face-verification service (a Supabase Edge Function calling an
   external face-matching API is the common pattern) and point
   `verifyFace` / `FaceCapture`'s `onResult` at it instead of the simulated
   timeout.
5. Move login/logout attendance writes into `SECURITY DEFINER` RPC functions
   so the client never writes `attendance` rows directly — the trigger in
   `schema.sql` then computes status/hours authoritatively.
