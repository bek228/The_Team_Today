# Response to the instructor audit of Checkpoint 3

Audit: `audits/06_instructor_audit.md` (audited commit `f22bb66`). It has one finding.

| Finding | Severity | Status |
|---|---|---|
| B1 | Minor | Fixed |

## B1. `STATUS.md` is the Checkpoint 1 memo only

**Fixed.** `STATUS.md` keeps the Checkpoint 1 memo and now ends with a dated section, "Current status (updated November 28, 2026)". It says what v1 contains, what has been checked, and what is left before December 1, with an owner for each task.

## Other notes from the audit

- **Streamlit Cloud's Python version.** The audit suggests setting it to 3.12 or later, because the pinned scipy needs it. The live app already installs the full `requirements.txt`, including scipy 1.18, which needs Python 3.12 or later, and it has redeployed without errors since the Plotly update (pull request #6). So its Python version is already 3.12 or later.
