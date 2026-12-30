[← Learning journal](../README.md)

# Entry 01 · My first CI secret scan with Gitleaks

**December 30, 2026** · Cloud Security & DevSecOps

An application can pass its functional tests while a credential sits in the source code. That gap gave me a concrete question for my first exercise. Could I catch a potential secret in CI and use the report to find and fix the problem?

## Hands-on exercise

| Step | What I did |
| --- | --- |
| Build | I created a CI pipeline and added Gitleaks to scan for potential credentials. |
| Test | I introduced secret-like test values and confirmed that the scanner flagged them. |
| Investigate | I used the locations in the report to trace the findings back to the test values. |
| Remediate | I corrected the test leaks identified in the report. |

**What I verified** — Gitleaks surfaced the test findings, and the report gave me enough information to locate them.

**What remains to document** — I still need to capture the pipeline configuration and triggers, a redacted finding, the specific fix, and a follow-up scan. I haven’t documented a clean rerun or verified that a finding blocks deployment.

### What did the scanner actually see?

These example commands illustrate the two scan modes I studied. The exact command used in my CI run is still to be documented.

```bash
# Scan the Git history available in this checkout.
gitleaks git . --redact

# Scan files in the working directory, including uncommitted changes.
gitleaks dir . --redact
```

A shallow checkout can leave older commits outside the scan. A working directory scan can also miss a value deleted from the current files but still present in history. When I document the rerun, I want to record the scan mode and checkout depth alongside the result.

### How would I handle a real credential?

I used test values in this exercise. For a live credential, I would revoke or rotate it promptly, investigate possible misuse, and check where the value appeared in Git history, reports, and CI logs. Removing it from the latest file alone would leave the credential usable.

### How would I decide whether to block a release?

I’d start by checking the finding’s location, what the credential could access, and who could have seen it. Then I’d explain the risk and the next action to the developer.

| Finding | Response I would recommend |
| --- | --- |
| Confirmed live credential | Block the release and begin the credential response described above. |
| Unclear finding | Assign an owner to investigate the context and exposure. |
| False positive | Record why the match is benign and review a narrowly scoped exception. |
| Temporary risk acceptance | Document the approver, owner, compensating controls, and review date. |

## Security throughout delivery

This exercise made **shifting left** concrete for me. CI can flag a potential leak while the developer still has the change in mind. A pre-commit check could move that feedback even earlier.

I also studied **defense in depth**. If a scanner misses a token, limited permissions can reduce what it can access, and monitoring can help the team spot misuse. These are examples of controls I’d consider across the lifecycle.

| Stage | Security question |
| --- | --- |
| Design | What data needs protection, and where does it cross a trust boundary? |
| Code review | Does the server check access to each resource? Are there hardcoded secrets? |
| Build | Which dependencies, images, and infrastructure settings are we trusting? |
| Release | Can we verify the artifact’s origin and restrict who can deploy it? |
| Operations | Which events should trigger an alert, and who will respond? |

## OWASP Top 10

I organized my study notes around the 2025 categories. I use them to guide design and review questions. Authentication and exception handling are the two areas I plan to study in more depth.

| Category | Question I’d ask during a review |
| --- | --- |
| A01 · Broken Access Control | Can one customer read another customer’s records? Where does the server enforce ownership? |
| A02 · Security Misconfiguration | Is a private S3 bucket publicly accessible, or is SSH open more broadly than necessary? |
| A03 · Software Supply Chain Failures | How do we review dependencies and protect the build pipeline? |
| A04 · Cryptographic Failures | How are encryption keys managed, and how are passwords hashed? |
| A05 · Injection | Does the application pass user input as parameters to SQL queries? |
| A06 · Insecure Design | Which misuse cases did we consider before implementation? |
| A07 · Authentication Failures | How do we protect sessions and account recovery? |
| A08 · Software or Data Integrity Failures | How do we verify that the artifact we deploy is the one we approved? |
| A09 · Security Logging and Alerting Failures | Would an unexpected privilege change reach someone who could investigate it? |
| A10 · Mishandling of Exceptional Conditions | If an authorization service times out, does the application deny access safely? |

One distinction that stuck with me was **authentication versus authorization**. Signing in establishes who I am. The application still needs to decide whether I can read a particular record.

I also studied **server-side request forgery (SSRF)** under access control. A server that fetches user-supplied URLs could unintentionally expose internal services. I’d review allowed destinations, redirect handling, and outbound network permissions together.

## Dependency caching

**Study example** · I haven’t benchmarked this GitLab CI/CD configuration. I wanted to understand how to reduce repeated downloads while keeping installs tied to the lockfile.

<details>
<summary>View the example GitLab CI job for Node.js</summary>

This example assumes a committed `package-lock.json` and a working `npm test` script.

```yaml
stages:
  - test

node_tests:
  stage: test
  image: node:24
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - .npm/
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
```

</details>

The job caches npm downloads in `.npm/` and runs `npm ci` each time. The lockfile determines the cache key. I’d keep credentials out of the cache and use job artifacts for outputs such as test reports.

To evaluate the change, I’d run the same commit under comparable runner conditions, confirm whether each job restored the cache, and compare install time and total job duration.

## Reading list

- [Gitleaks usage and scan modes](https://github.com/gitleaks/gitleaks#usage)
- [OWASP Top 10 for 2025](https://owasp.org/Top10/2025/)
- [GitLab CI/CD caching and npm examples](https://docs.gitlab.com/ci/caching/)

[← Back to the learning journal](../README.md)
