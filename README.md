# Cloud Security & DevSecOps Learning Journal

I’m learning how to build security checks into software delivery and how to investigate the issues they uncover. I use this journal to document what I built, what I learned from testing it, and what I still need to verify.

## First milestone · Secret scanning in CI

I built a continuous integration (CI) pipeline, integrated **Gitleaks**, and tested it with deliberately planted secret-like values. I traced the findings to the locations in the report and corrected the test leaks.

The biggest lesson was about scan coverage. Before I trust a scan result, I need to know which files and commits the CI runner made available to the scanner.

[Read the walkthrough and see what remains to verify →](journal/01-secret-scanning.md#hands-on-exercise)

## Journal

| Entry | Hands-on work | Topics studied |
| --- | --- | --- |
| [01 · December 30, 2026](journal/01-secret-scanning.md) | CI pipeline, Gitleaks integration, finding review and remediation | [DevSecOps fundamentals](journal/01-secret-scanning.md#security-throughout-delivery), [OWASP Top 10](journal/01-secret-scanning.md#owasp-top-10), [GitLab CI/CD caching](journal/01-secret-scanning.md#dependency-caching) |
| [02 · December 31, 2026](journal/02-application-security-scanning.md) | Semgrep, njsscan, Retire.js, [Python upload debugging](journal/02-application-security-scanning.md#debugging-the-upload-job), DefectDojo and private ECR setup | SAST, SCA, GitLab job dependencies, artifacts and [Lodash finding review](journal/02-application-security-scanning.md#following-a-dependency-finding-back-to-the-application) |

## Next steps

- [ ] Add the redacted CI configuration, a sanitized finding, and scan results before and after the fix.
- [ ] Test DefectDojo reimports and document the triage of a finding.
- [ ] Publish a container image to ECR and record its digest.
- [ ] Compare GitLab CI job times with a cold and warm npm cache.
