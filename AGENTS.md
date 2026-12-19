# Workspace chat workflow

## Non-blocking engineering

Explicit approval of a batch covers its scoped tickets. Do not request repeat approval for routine implementation, tests or reversible technical choices. Record blockers, skip paused projects and continue independent approved work immediately. Consolidate owner decisions. Never treat a heartbeat as delivery. Stop when no eligible work remains or limits apply. No production deployment, spending, destructive operations or expansion of scope without separate approval.

## Laravel local development — Herd first

For every Laravel project, including `examples/*`, run commands from its own directory. Check `herd links` first. On first setup use `herd link <slug> --update-env -n`; reuse matching links and never overwrite another project's alias. Verify Laravel's `APP_URL` matches the actual Herd URL. After each successful build, run tests, check the site's HTTP response, then run `herd open` to launch it in the browser. Report the Herd URL, not a localhost port. If Herd fails, report the blocker instead of silently switching to `php artisan serve` or `composer run dev`. Run Vite, queues and scheduler separately only when needed.

For any non-trivial code change in this workspace (feature, bugfix, refactor, or configuration change), use the Cursor manual at `.cursor/skills/spec-kit-openspec-superpowers/SKILL.md` before taking implementation action.

- Load its session combo and `laravel13-x-policy.md` first.
- Use Spec-Kit + Superpowers for greenfield MVP work; use OpenSpec + Superpowers for post-MVP changes. Never combine Spec-Kit and OpenSpec for one feature.
- Follow the manual's G1-G4 gates, including explicit user approval of a spec before implementation.
- Do not apply this workflow to ordinary conversation, read-only questions, or requests that do not change code.

The Cursor manual remains the source of truth; this file only makes its workflow discoverable to chat agents working from the repository root.
