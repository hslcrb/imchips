# README and history-check policy review · 2026-12-07

Base commit: `c54f65ba7bd09163f03314268e86eeb0f2b5056e`.

## What the README review found

The README already explained browser-local processing, supported operations and the limits of static checks. Its project-document list omitted the existing Korean, English and Japanese integrated history, so this change adds that source entry without changing the product's no-build local start.

Reading AGENTS, CONTRIBUTING, GOVERNANCE, security, conduct, architecture, testing and roadmap documents established that this project prohibits GitHub Actions and requires `node scripts/check.mjs`. All 37 tracked files were obtained at the base commit and verified against their Git blob hashes.

## Observed failure and correction

The required checker failed with `GitHub Actions workflows must not be added`. The cause was the pre-existing active `.github/workflows/history-check.yml`, introduced in the historical documentation work. Both that file and `scripts/check.mjs` exactly matched the inspected main blobs. A separate untouched baseline snapshot reproduced the same failure, establishing that the README edit did not introduce it.

The workflow's original blob is `997fad0932b988d26b20645eea2b74c4887d650d`. It contained only the local history freshness command after Node setup. Preserve those exact bytes at `docs/ci/history-check.yml.txt` and remove the active path. This restores the existing policy without weakening the static checker or removing the history generator, its tests or its freshness check. The README now gives the local command and the regeneration step. The user-requested repository review covers this correction; it does not add a new CI service.

## Verification

Node.js 24.22.3 was used. Before the archive, `node scripts/check.mjs` failed both on the proposed README and on the unchanged baseline. `node scripts/build-history.mjs --test --check` already passed five parser/regeneration checks and both generated-file equality checks.

After archiving the workflow, both commands exited 0: the static checker passed its file/reference/manifest/syntax/license/no-Actions checks, and all five history checks plus both generated-file equality checks passed. The archived file retained blob `997fad0932b988d26b20645eea2b74c4887d650d`; the active workflow directory was absent, and the unchanged checker retained blob `0a4790db596a7bcb3207d26ae259834152a2a614`. The final branch manifest and raw command logs are recorded with this task's audit artifacts.

No browser image conversion, manual visual acceptance matrix, offline ZIP, PWA installation or Cloudflare deployment was rerun. Those product behaviors are unchanged; a static-check pass does not certify them. Generated history output is checked, not edited, and no images, dependency files or personal data are added.
