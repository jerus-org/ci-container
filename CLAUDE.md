# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**ci-container** builds the container images that run CircleCI jobs for
jerus-org Rust projects, published to Docker Hub as `jerusdp/ci-rust`. The
images carry the Rust stable, beta, nightly and rolling-minimum toolchains and
the cargo, security, release and WebAssembly tools the CI configs use. It has
no Rust crate of its own.

## Architecture

- `Dockerfile`: multi-stage build with base images pinned by digest. Stages:
  `installer`, the `build-*` tool stages, `base`, `audit`, `final`, `wasi` and
  `test`.
- `Makefile`: local `build`, `build-wasi`, `build-base`, `test` and `publish`
  targets; `REPO` and `ROLLING_TAG` can be overridden.
- `test.sh`: the validation the `test` stage runs against the finished image.
- `calculate-rolling-versions.sh`, `install-wasi-targets.sh`: helpers the
  Dockerfile calls.
- `.circleci/`: `config.yml` (pull-request validation), `release.yml`
  (manually triggered release and image publishing) and `update_prlog.yml`.
- `.hadolint.yaml`, `sonar-project.properties`, `renovate.json`: lint, analysis
  and dependency-update configuration.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- Generated, never edit by hand: `PRLOG.md` (pcu).

## Development commands

```bash
make test        # build the test stage and run test.sh against it
make build       # build the final image
```

CI runs the same build and test through the `test_rolling` job. A container
engine is needed for both.

## Repository-specific rules

- No Rust code: the Rust red/green and MSRV rules do not apply, but a change to
  the Dockerfile still needs `make test` to pass.
- The images are the executors other repositories' CI runs in. A change here
  reaches every pipeline that uses them, so test it before merging and never
  weaken what `test.sh` checks to get a build through.
- Docker Hub credentials come from the `docker-hub` CircleCI context. Never
  print or log them.
- Releases are workspace tags `v<VERSION>`; nextsv derives the version from the
  Conventional Commits. Never hand-edit versions.
- Run `/code-review` once per PR, on the final diff, before the commit. Report
  the findings and stop. Docs-only PRs skip it.
- File a follow-up as an issue as soon as it is found, labelled `investigate`,
  with the evidence, why it was deferred, the options and a recommendation.
- Conventional Commits, subject under 50 characters, `git commit -s`, GPG-signed.
  Commits made with Claude Code carry the `Generated-by` and `Claude-Session`
  trailers described in the shared rules. Never write the literal CI-skip token
  in a commit or PR message.

## CI/CD

CircleCI on `jerus-org/circleci-toolkit` (pinned in the `orbs:` block of each
file, bumped by Renovate).

- Pull requests (`config.yml`): commit-signature verification (reads
  `pcu.toml` from `main`), the toolkit `security` job and `test_rolling`, which
  builds and tests the rolling image; `test_rolling` is skipped on `main`.
- Release (`release.yml`, triggered manually): `calculate-versions`, an approval
  gate, `toolkit/release_prlog` (the workspace tag and `PRLOG.md`), then the
  `publish_audit`, `publish_base` and `publish_rolling` image pushes.
- `update_prlog.yml` refreshes `PRLOG.md` after a merge to `main`.
