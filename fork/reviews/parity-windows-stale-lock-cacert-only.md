# Review: `parity/windows-stale-lock` and `parity/cacert-only` (rustic_core)

Author model: Anthropic Claude. Reviewers, independent: xAI Grok and OpenAI Codex.
(Google Gemini was asked first; its run returned no answer, "provider_continuation_invalid".)

Change: on Windows a lock of this host whose process no longer runs is stale, like restic
`unlock`; `http-cacert` makes the given PEM bundle the only trusted roots, like restic `--cacert`.

| # | Reviewer | Finding | Decision |
|---|---|---|---|
| 1 | Grok | `tasklist /FO CSV` rows split on `,`: a comma in an image name moved the PID column, a live lock looked stale | **fixed** (d1c7bfb): fields split on `","`, which a Windows file name cannot hold; test with a comma in the name and in the memory column |
| 2 | Codex (blocker) | any successful `tasklist` answer without the PID counted as proof of exit; empty or unexpected output could remove a live lock | **fixed** (6edb022): the full list is read, and a process counts as gone only when the same list shows this very process; otherwise it counts as running |
| 3 | Grok, Codex | the cacert test shows the client builds, not that the platform roots are dropped; a merge would pass too | **open**: needs a loopback TLS test (server chains from a bundled CA and from a platform-only CA). Both reviewers checked reqwest 0.13.4: `tls_certs_only` builds the rustls root store from the given certificates only |
| 4 | Codex | `SystemRoot` from the environment picks the `tasklist.exe` that decides | **kept**: whoever sets this process's environment also sets the repository, password and PATH; a trusted-API lookup needs unsafe code, which the crate forbids |
| 5 | Grok, Codex | one malformed certificate refuses the whole bundle; restic skips it if another parses | **kept**: stricter than restic, fails closed |
| 6 | Grok | restic's `OpenProcess` fails for another user's process and removes its lock; tasklist lists it and keeps the lock | **kept**: the cautious direction; documented in PARITY.md |
| 7 | Grok | on Unix the PID of the reaped child may be reused before the check | **kept**: same limit as restic |

Tests: `cargo test -p rustic_core --lib lockfile` 6 passed (Windows), `cargo test -p rustic_backend --lib cacert` 1 passed.
