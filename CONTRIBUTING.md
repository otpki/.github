# Contributing to OTPKI

Thanks for your interest in contributing. This guide applies to OTPKI
repositories that do not have their own `CONTRIBUTING.md` — check the
repository first and follow its local guide when one exists.

## Before you start

- For bugs, file an issue with a minimal reproduction. For features, open an
  issue to discuss the approach before writing code. Substantial API or
  behavior changes are easier to land when the design is agreed first.
- Do not file suspected vulnerabilities as public issues. See
  [SECURITY.md](https://github.com/otpki/.github/blob/main/SECURITY.md).
- Most repositories use the issue templates and pull request template provided
  by this organization. Filling them out completely is the fastest way to a
  review.

## Development conventions

- Go repositories pin their toolchain in `go.mod` and their dev tools in
  `.aqua.yaml` where present. A `Justfile` provides the standard entry points:
  `just format`, `just lint`, `just test`, and `just check`. Run `just check`
  (or the closest equivalent) before opening a PR — CI enforces it.
- Keep changes focused. One PR should do one thing.
- Add or update tests for changed behavior. Cryptographic changes should cite
  specifications or include test vectors.
- Update docs and examples when behavior visible to users changes.
- Preserve existing copyright, license, and attribution notices, especially in
  forked repositories.

## Pull requests

- Fill in the PR template: what changed, why, and how it was verified.
- Keep the working tree clean. CI fails if generation, formatting, or
  `go mod tidy` leaves changes.
- Comment `/fast-forward` on your own PR to fast-forward merge it once checks
  are green, where that workflow is enabled.

## License

Unless a repository states otherwise, contributions are licensed under the
repository's license (Apache-2.0 for OTPKI-authored projects, upstream license
terms preserved in forks).

## Addendum: AI-Assisted Contributions

We allow the responsible use of generative AI tools and coding agents (e.g., Claude, Cursor, GitHub Copilot, Codex) provided every contribution meets our quality, security, and licensing standards.

### 1. Human Accountability & Understanding
- **Human-in-the-loop required:** A human contributor must review, understand, test, and take full responsibility for every line submitted.
- **No autonomous submissions:** Pull requests or issues opened automatically by an unreviewed agent will be closed without review.
- **Explainability:** If you cannot explain what your code does and how it interacts with the rest of the codebase without consulting an AI session, do not submit it.

### 2. Licensing & Provenance
- **License compatibility:** You are responsible for ensuring that any AI-assisted code you submit can be legally contributed under this project's license (and Developer Certificate of Origin / CLA, if applicable).
- **No restricted outputs:** Do not use AI tools whose terms of service conflict with open-source licensing or restrict redistribution.

### 3. Disclosure Requirements
You must disclose AI usage whenever an AI tool **materially contributes** to your submission (e.g., generating functions, test suites, refactoring logic, or drafting architecture). Routine IDE autocomplete, spell-checking, or using AI strictly to read/explain existing code does not require disclosure.

- **In your Pull Request description:** Include a brief **AI Disclosure** note stating:
  - Which tool(s) and model(s) were used.
  - Which parts of the PR were AI-assisted vs. written manually.
  - How you verified and tested the output.
- **Commit trailers:** 
  - *Disallow co-author tags:* Do **not** list AI tools in `Co-authored-by:` commit trailers, as AI tools cannot hold copyright or sign off on contributions.

### 4. Prohibited Uses
- **Low-effort "slop" PRs:** Submitting unverified, bloated, or hallucinated code/bug reports will result in immediate closure and potential repository bans.
- **AI-generated issue/PR replies:** Do not paste unedited LLM walls of text into review threads.
