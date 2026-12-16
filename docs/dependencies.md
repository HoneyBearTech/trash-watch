# Dependencies and vulnerability management

How trash-watch chooses, obtains, tracks and updates what it's built from, and what happens when one of
those dependencies has a vulnerability.

trash-watch is deliberately small: at runtime it needs Python, git and one Python package, PyYAML. The rest
are the tools its checks and tests use and the GitHub Actions in its workflows.

## Choosing a dependency

A new dependency must:

- be open source under an OSI-approved license compatible with MIT and with redistribution in an image (see
  "Licenses" below);
- be actively maintained (releases in the last year, security issues answered) and widely used;
- be worth it: the standard library is preferred, and nothing is added for what a few lines of code can do.
  A runtime dependency in particular needs a reason in the pull request that adds it.

## Obtaining dependencies

All dependencies are fetched by standard tooling from their official registries, pinned so that a build
always gets the same bytes:

| Dependency | Declared in | Pinned by | Fetched by |
| --- | --- | --- | --- |
| Base image (`python:3.15-slim`, which brings Python and Debian) | [`Dockerfile`](../Dockerfile) | version tag and multi-arch digest | Docker / BuildKit |
| git, ca-certificates | [`Dockerfile`](../Dockerfile) | the base image's Debian release | apt |
| PyYAML (runtime) | [`requirements.in`](../requirements.in) → [`requirements.txt`](../requirements.txt) | exact version and SHA-256 hashes (`pip-compile --generate-hashes`) | `pip install --require-hashes --no-deps` |
| Check and test tools (pytest, coverage, Hypothesis, ruff, yamllint, PyYAML) | [`requirements-dev.in`](../requirements-dev.in) → [`requirements-dev.txt`](../requirements-dev.txt) | exact version and SHA-256 hashes | `pip install --require-hashes --no-deps` |
| Atheris (coverage-guided fuzzing, Linux x86_64 only) | [`requirements-fuzz.in`](../requirements-fuzz.in) → [`requirements-fuzz.txt`](../requirements-fuzz.txt) | exact version and SHA-256 hashes | `pip install --require-hashes --no-deps` in [`fuzz.yml`](../.github/workflows/fuzz.yml) |
| Linters and scanners used only by CI (actionlint, hadolint, gitleaks, Trivy) | [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) | version tag and digest | Docker |
| GitHub Actions | [`.github/workflows/`](../.github/workflows/) | full commit SHA (version in a comment) | GitHub Actions |
| Images of the GitLab copy's pipeline (Python, Docker CLI, git, gitleaks, actionlint, hadolint) | [`.gitlab-ci.yml`](../.gitlab-ci.yml) | version tag and digest | GitLab Runner (Docker executor) |

**Known exception: PyYAML on Python 3.15.** PyYAML 6.0.3 publishes wheels only up to cp314, so on the 3.15
base image pip builds it from the sdist. The sdist and PyYAML itself are still checked against the hashes in
`requirements.txt`, but pip installs the build dependencies (setuptools, Cython) in an isolated environment
without pins or hashes, so those two aren't "the same bytes" on every build. The maintainer accepted this
rather than stay on 3.14. It ends when PyYAML publishes cp315 wheels: regenerate `requirements.txt` then, and
the image installs from a wheel again. Released images carry an SBOM listing every package in them ([verifying-releases.md](verifying-releases.md)).

**Known exception: the fuzz workflow stays on Python 3.14.** Atheris 3.1.0, its newest release, publishes
wheels only for cp312 to cp314, so [`fuzz.yml`](../.github/workflows/fuzz.yml) can't move to 3.15 yet.
[`renovate.json`](../renovate.json) holds that one `python-version` below 3.15 (the CI workflow, the
Dockerfile and `.gitlab-ci.yml` still move). The rule goes once Atheris publishes cp315 wheels.

To update a pinned Python dependency, edit the `.in` file if needed and run
`pip-compile --generate-hashes --strip-extras <file>.in` (pip-tools).

## Tracking dependencies

- **Renovate** ([`renovate.json`](../renovate.json)) checks weekly (all of Monday, Central time: it runs only every few
  hours, so a shorter window can pass without a run) for new versions of the base image, the Python packages and the
  GitHub Actions, and opens a pull request for each. Dependabot alerts are on.
- **Dependency review** ([`.github/workflows/dependency-review.yml`](../.github/workflows/dependency-review.yml))
  blocks a pull request that adds or changes a dependency with a known vulnerability of moderate severity or
  higher, or with a license outside the allowlist.
- **Renovate merges its updates itself.** Every update (patch, minor and major, to the Python packages, the
  GitHub Actions and the base image, including a new Python minor such as 3.15 to 3.16) is squash-merged once
  every required check has passed (CI with the image build and start, CodeQL, dependency review). A new
  version is proposed only after it is 3 days old; security fixes and image rebuilds (a new digest under the
  same tag) don't wait. Nothing skips a check, and a failing update stays open for the maintainer. The one
  exception is the fuzz workflow's Python version (see above), which stays below 3.15.
- A merged update reaches users only in the next release; the maintainer's own deployment runs a released
  image pinned by digest.
- The images in `.gitlab-ci.yml` are tracked by Renovate (the `gitlabci` manager) and merge automatically like
  the rest. Only CI images named inside shell commands in `run:` steps, if any, aren't seen by Renovate; they're
  bumped by hand at least every quarter.

## Policy for vulnerabilities in dependencies

Known vulnerabilities are found by:

- the weekly **image scan** ([`.github/workflows/scan.yml`](../.github/workflows/scan.yml)): Trivy scans the
  image built from `main` and the latest published release for HIGH and CRITICAL vulnerabilities that have a
  fix available, and reports each as a
  [code scanning alert](https://github.com/HoneyBearTech/trash-watch/security/code-scanning);
- **Dependabot alerts** for the Python packages and the Actions, and **dependency review** on pull requests;
- the base image's own advisories (Debian and the Python image).

The image applies Debian's security updates when it's built, and removes pip once PyYAML is installed, so
neither waits for the Python image to be rebuilt.

Each finding is triaged within 14 days:

1. **If a fixed release exists**, bump to it (a Renovate pull request usually already does) and merge. A
   fix for an exploitable critical or high-severity vulnerability goes out in a patch release within 30
   days; others go out with the next release.
2. **If upstream hasn't released a fix**, assess whether the vulnerable code is reachable in trash-watch
   (no listening ports; inputs are a read-only config, the guides JSON and HTTP status codes). If it is
   exploitable, mitigate it where possible and say so in the release notes; otherwise record the reason
   when dismissing the alert. Either way, it's fixed by a bump when upstream ships one.
3. **If a dependency is abandoned** and keeps accumulating vulnerabilities, replace it.

### Current findings

As of 6 October 2026: the first image scan found 11 HIGH-severity vulnerabilities with fixes in the 0.1.0
image: OpenSSL (CVE-2026-75804, CVE-2026-84782) and PCRE2 (CVE-2026-103111) from the base image's Debian
packages, and urllib3, msgpack and setuptools' `pkg_resources` vendored inside pip. Assessment: OpenSSL is
reachable (git and the notifications make TLS connections), so the fix ships in a patch release; pip's
vendored packages never run in trash-watch. The image built from `main` has none: it applies Debian's
security updates at build time and no longer contains pip.

## Licenses

Every dependency must be under an OSI-approved open source license that allows redistribution in an image
(MIT, Apache-2.0, BSD, ISC, PSF, MPL-2.0 and similar); dependency review enforces the list. yamllint
(GPL-3.0) is allowed as a development tool only: it is never shipped in the image. trash-watch's own files
are MIT-licensed.

## Policy for findings from static analysis (SAST)

CodeQL analyses the Python code and the workflows on every pull request and weekly, and ruff runs the
bandit security rules in CI. A CodeQL finding of medium severity or higher is fixed before the next release,
or, if it is a false positive, dismissed in code scanning with a written reason. A ruff finding fails CI; a
deliberate exception is a per-line `noqa` with the reason next to it.

## Published vulnerabilities

Vulnerabilities in trash-watch itself are published as GitHub security advisories, as described in
[SECURITY.md](../SECURITY.md#published-vulnerabilities).
