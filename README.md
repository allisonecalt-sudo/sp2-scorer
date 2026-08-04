# SP2 tool (internal)

A private clinical scoring aid for the Sensory Profile 2 parent questionnaire + open interview questions,
used by one occupational therapist. **Passcode-gated.**

- **No assessment items live in this repo.** The questionnaire items are stored in a private Supabase
  database and load only after the correct passcode (via a `SECURITY DEFINER` function). This page is a shell.
- **No patient data lives here or is readable publicly.** Responses are written to a write-only table;
  only the owner (with the service key) can read them. Identifiers are initials/codes, never full names.
- `noindex` — not for public distribution.

Single self-contained `index.html`. Scores the 4 Dunn quadrants + 9 scales against the official child-form bands.
