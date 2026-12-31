[← Learning journal](../README.md)

# Entry 02 · From GitLab security scans to DefectDojo

**December 31, 2026** · Cloud Security & DevSecOps

In [Entry 01](01-secret-scanning.md), I used Gitleaks to find potential secrets. This time I added checks for insecure code and vulnerable dependencies. My final configuration expected four reports per run. How could I review them together without downloading each file by hand?

## What I built

I configured GitLab CI to run independent scans in parallel when runners are available. A Python job collects the reports and sends them to DefectDojo for review.

```mermaid
flowchart TD
    A[GitLab CI pipeline] --> B[Secret scanning]
    A --> C[SAST]
    A --> D[SCA]
    B --> E[Scan report artifacts]
    C --> E
    D --> E
    E --> F[Python report upload job]
    F --> G[DefectDojo]
    G --> H[Triage and remediation]
```

This diagram summarizes the workflow. The screenshot below shows a run still in progress.

![GitLab pipeline with a cache job, parallel scans and Yarn tests, and an image build](assets/02/pipeline.png)

## What each scan covers

| Check | What it examines | Example finding | Report |
| --- | --- | --- | --- |
| Gitleaks | Repository files and history available in the selected scan mode | Exposed API key | `gitleaks.json` |
| njsscan | Node.js source code | Unsafe input handling | `njsscan.sarif` |
| Semgrep | Source code across languages and frameworks | Unsafe SQL query construction | `semgrep.json` |
| Retire.js | JavaScript libraries and their versions | Dependency with a known vulnerability | `retire.json` |

**Static application security testing (SAST)** lets me examine code without running the application. I used njsscan and Semgrep. When both flag the same issue, I need to compare their evidence before counting it twice.

**Software composition analysis (SCA)** helps me check the libraries my application uses. A vulnerable package might be a direct dependency or come in through another library. Before choosing a fix, I’d check whether the application uses the affected functionality and who can reach it. I could upgrade, replace or remove the package, or document a temporary mitigation.

### Reading a finding

- **CWE** (Common Weakness Enumeration) classifies a type of weakness. For example, CWE-89 describes SQL injection.
- **CVE** (Common Vulnerabilities and Exposures) identifies a specific publicly disclosed vulnerability. A CVE ID alone tells me nothing about whether an exploit is available.
- **CVSS** (Common Vulnerability Scoring System) scores severity. I want to study it next and learn how to weigh severity alongside exposure and business impact.

## Getting reports into DefectDojo

I updated my Python uploader to select the DefectDojo parser by filename. The script reads the API token from an environment variable. I’d keep that token in a protected CI variable and out of logs.

![Python uploader selecting a parser for each of the four report filenames](assets/02/uploader.png)

This pseudocode illustrates the design. The functions are placeholders.

```python
for report in configured_reports:
    validate_report_exists(report.path)
    upload_to_defectdojo(
        path=report.path,
        scan_type=report.scan_type,
    )
```

For each upload, I’d check the file, supply the required engagement or test details and inspect the API response. I still need to test how reimport and deduplication handle recurring findings.

### Debugging the upload job

I compared the failed jobs with a successful run. The last command in each log helped me narrow down where the upload stopped.

| Screenshot | What I saw | What I learned |
| --- | --- | --- |
| 12 | Python couldn’t open `upload_reports.py`. | The runner had downloaded an artifact, but the command referenced the wrong filename. The working command used `upload-reports.py` with a hyphen. |
| 14 | Python reported a syntax error in the authorization header. | I had used shell variable syntax inside a Python f-string. Python stopped before it could send the request. |
| 13 | The job logged three successful imports and finished in 35 seconds. | Gitleaks, njsscan and Semgrep reports reached the importer. The overall pipeline still showed a warning. |

The header error taught me where the shell’s job ends. In Python I can read the variable directly from the environment. This example shows the pattern without disclosing the token.

```python
import os

token = os.environ["DEFECTDOJO_TOKEN"]
headers = {"Authorization": f"Token {token}"}
```

### What the dashboard showed

![DefectDojo dashboard showing 32 active findings across three tests](assets/02/dashboard.png)

The dashboard showed **32 active findings** across three tests. Semgrep reported 23, Gitleaks reported 9 and njsscan reported 0. DefectDojo grouped them into 15 high and 17 medium findings. This snapshot covers only those three tests. The later dependency findings appear separately.

The demo uploader set `verified` to `true`. That explains the dashboard label. I haven’t independently confirmed exploitability. In production, I’d mark findings verified only after triage.

### Following a dependency finding back to the application

Screenshots 18 and 19 show how I went from a list of findings to a specific dependency. DefectDojo reported **prototype pollution in Lodash 2.4.2** and listed `CVE-2018-16487`. The most useful clue was the affected file.

```text
node_modules/sanitize-html/node_modules/lodash/lodash.js
```

The path showed a copy of Lodash nested under `sanitize-html`. Updating a top-level Lodash dependency could leave that copy in place. I’d inspect the dependency tree and lockfile, check which application inputs reach the affected code, then test an upgrade and rescan the installed dependencies. I haven’t confirmed exploitability or verified a fix.

## How GitLab jobs share reports

Each job can run in an isolated environment. Installing a tool in one job doesn’t make it available in the next. I need to specify the image or installation steps for each job and pin versions where practical.

I used **artifacts** to pass reports between jobs. A **cache** speeds up repeated work such as downloading dependencies. The uploader needs the reports from the current run even when the cache is empty.

![GitLab YAML for Retire.js artifacts and the upload job with four dependencies](assets/02/jobs.png)

My `upload_reports` job runs in the `test` stage. It uses `needs` to wait for `gitleaks_scan`, `njsscan`, `semgrep` and `retire_sca`. It installs `requests` and calls the uploader once per report.

### Example with a separate reporting stage

This simplified YAML shows two scans and a later reporting stage. It assumes the tools, scripts and credentials are available. The filenames are illustrative.

```yaml
stages:
  - scan
  - report

sast:
  stage: scan
  script:
    - semgrep scan --config auto --json --output sast.json
  artifacts:
    when: always
    paths:
      - sast.json

sca:
  stage: scan
  script:
    - ./run-sca.sh
  artifacts:
    when: always
    paths:
      - sca.json

upload_reports:
  stage: report
  needs:
    - job: sast
      artifacts: true
    - job: sca
      artifacts: true
  script:
    - python upload_reports.py
```

With `needs`, the uploader can start once its declared dependencies succeed, even if unrelated jobs are still running. A failed required scan can prevent the uploader from starting under the default success rules.

My Retire.js job uses `allow_failure: true` and `artifacts: when: always`. GitLab can collect a report if the job produces one, even on failure. I haven’t verified that any finding blocks a release.

## How I’d triage findings

First I’d check whether the scanner completed and produced a usable report. A missing report could otherwise look like a clean scan. Then I’d assess exposure, prioritize exploitable issues and assign an owner. I’d document why I suppressed a false positive and give any accepted risk an owner and an expiry date.

To see whether centralized reporting helps, I’d track scan duration, time to triage and remediate, false-positive rate and overdue high-risk findings. I haven’t measured those outcomes yet.

## Next milestone · Continuous delivery

I created a private Amazon Elastic Container Registry (ECR) repository in `us-east-1` with mutable tags and AES-256 encryption. Publishing an image is still ahead.

![Private ECR repository settings with the account-specific URI masked](assets/02/ecr.png)

- [ ] Authenticate to ECR, build an image and publish it.
- [ ] Record the image tag and digest so I can identify the exact build.
- [ ] Scan the image and define which trusted builds can proceed to deployment.
- [ ] Record scanner versions and test release enforcement end to end.

## Screenshot guide

The original captures are from December 30, 2026. I kept the full desktop images in my private study copy because some show sensitive values.

| Capture | What I documented |
| --- | --- |
| 01 | Initial GitLab pipeline with the image build before testing |
| 02 | Cache, Yarn and Gitleaks job definitions |
| 03 | Adding Semgrep to the test stage |
| 04 | Comparing GitLab pipeline statuses |
| 05 | Saving JSON and SARIF reports as artifacts |
| 06 | Parallel tests before the image build |
| 07 | Reviewing the DefectDojo findings list |
| 08 | Gitleaks finding details with sensitive matched text |
| 09 | First Python upload job |
| 10 | Selecting parsers and preparing the import request |
| 11 | Declaring three report dependencies |
| 12 | Failed upload with a missing script path |
| 13 | Successful imports for three reports |
| 14 | Failed upload with a Python syntax error |
| 15 | DefectDojo test counts by scanner |
| 16 | Adding the Retire.js parser |
| 17 | Adding Retire.js to the upload dependencies |
| 18 | Reviewing dependency findings |
| 19 | Tracing Lodash through sanitize-html |
| 20 | Private ECR repository settings |

## Further reading

[Semgrep documentation](https://semgrep.dev/docs/) · [CWE](https://cwe.mitre.org/) · [CVE Program](https://www.cve.org/) · [GitLab CI/CD YAML reference](https://docs.gitlab.com/ci/yaml/) · [DefectDojo documentation](https://docs.defectdojo.com/)
