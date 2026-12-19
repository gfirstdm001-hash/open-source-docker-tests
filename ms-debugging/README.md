# Fail-to-Pass Bug Reproduction (`vercel/ms`)

* **Repository:** `vercel/ms` (4,500+ stars)
* **Environment:** `node:24-slim` Docker container with `pnpm`
* **Bug Scenario:** Introduced both a conversion and TypeScript unit type definition bug in `src/index.ts` affecting milisecond calculations and causing type errors
* **Verification Workflow:**
  1. **Before Fix (`ms-bugs`):** `pnpm test` executed in Docker → **FAILED** (`87 failed, 80 passed, 167 total`).
  2. **After Fix (`ms-fixed`):** Restored correct logic in `src/index.ts`, rebuilt container, and ran `pnpm test` → **PASSED** (`167 passed, 167 total`).
