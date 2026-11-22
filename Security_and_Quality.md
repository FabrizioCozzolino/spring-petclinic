# Secret Scanning, Vulnerability Management & Code Quality Report

## 1. Tool Integration in the CI/CD Pipeline

To strengthen software dependability across secrets, third-party dependencies, and source code quality, **GitGuardian**, **Snyk**, and **SonarQube Cloud** were integrated into the `security-checks` job of `.github/workflows/ci.yml` on the `FabrizioCozzolino/spring-petclinic` repository (upgraded from Spring Boot `4.1.0` to `4.1.3`, Java 21, Maven):

- **Authentication & Secret Management**: API credentials were generated on each platform and stored securely as encrypted GitHub Actions repository secrets (`GITGUARDIAN_API_KEY`, `SNYK_TOKEN`, and `SONAR_TOKEN`).
- **GitGuardian Secret Scanning (`GitGuardian/ggshield-action@v1`)**: Configured with `fetch-depth: 0` to scan full commit history and diffs on every push and pull request to `main` for exposed credentials, tokens, and private keys.
- **Snyk Vulnerability Scanning (`snyk/actions/maven@master`)**: Executed against the Maven dependency graph (`pom.xml`) with `--severity-threshold=high` to detect known CVEs in direct and transitive libraries.
- **SonarQube Cloud Analysis (`SonarSource/sonarqube-scan-action@v4`)**: Configured via `sonar-project.properties` (`sonar.organization=fabriziocozzolino`, `sonar.projectKey=FabrizioCozzolino_spring-petclinic`) after `./mvnw test-compile` and wired to JaCoCo XML (`target/site/jacoco/jacoco.xml`) and Surefire reports (`target/surefire-reports`) from `build-and-test`. Automatic Analysis was disabled on SonarQube Cloud to prevent conflicts with CI-driven scans.

---

## 2. Security Findings & Remediation

| Tool | Scope | Initial Findings | Remediation & Current Status |
| :--- | :--- | :--- | :--- |
| **GitGuardian** | Commit history & workspace | **0** secret incidents | Clean history verified; API keys isolated in GitHub Secrets. |
| **Snyk** | `pom.xml`, `build.gradle`, `Dockerfile`, `k8s/*.yml` | **8** Critical, **27** High, **59** Medium, **21** Low (8 Critical, 25 High in `pom.xml`) | Upgraded `spring-boot-starter-parent` from `4.1.0` to **`4.1.3`**, remediating all **8 Critical** CVEs (`spring-webmvc`, `tomcat-embed-core`, `jackson-databind`). |
| **SonarQube Cloud** | Static code, workflows & IaC | **29** Security issues (Rating **D**); **0** Security Hotspots (Rating **A**) | Triaged: 13 workflow SHA/permission rules, 10 Spring MVC entity form-binding rules, and 6 IaC hardening hints; zero exploitable flaws. |

- **Secret Detection**: GitGuardian confirmed zero leaked secrets across the repository history, complementing GitHub Secret Scanning and Push Protection.
- **Dependency & IaC Vulnerabilities**: Snyk scanned 5 repository targets (`pom.xml`, `build.gradle`, `Dockerfile`, `k8s/db.yml`, `k8s/petclinic.yml`). All 8 Critical issues (`CWE-94`, `CWE-284`, `CWE-444`, `CWE-863`, `CWE-502`) stemmed from transitive dependencies in Spring Boot `4.1.0` and were resolved by upgrading to **`4.1.3`**. `Dockerfile` and Kubernetes manifests reported 0 Critical/High issues (only Medium/Low hardening recommendations).
- **Static Security Rules**: SonarQube Cloud reported 0 Security Hotspots (Rating **A**) and 29 static findings across GitHub Actions YAML rules, Kubernetes/Dockerfile hardening, and upstream Spring MVC `@Entity` form bindings, none representing exploitable injection or credential exposure paths.

---

## 3. Code Quality Metrics (SonarQube Cloud)

SonarQube Cloud analyzed **~14,000 lines of code** (`src/main/java` and `src/test/java`), combining static inspection with JaCoCo coverage data:

- **Coverage & Duplications**: **79.1%** overall code coverage imported from JaCoCo (`target/site/jacoco/jacoco.xml`) and **0.0%** duplicated lines across the codebase.
- **Reliability**: **46** Medium issues (Rating **C**), mainly minor robustness and exception-handling improvements in upstream sample classes.
- **Maintainability**: **13** issues (Rating **A**, technical debt ratio < 5.0%), confirming a clean, modular Spring MVC architecture.
- **Quality Gate Status**: Marked as *Failed* on 1 default New Code condition (79.1% overall coverage vs. the default 80.0% New Code threshold), while the Maven JaCoCo build gate (`Line >= 80%`, `Branch >= 75%` on core application packages) passed cleanly.

---

## 4. Lessons Learned

Integrating specialized tools for secret scanning, dependency vulnerability management, and continuous code quality inspection alongside existing unit, coverage, and mutation gates provides defense-in-depth across the software lifecycle:

1. **Shift-Left Secret Prevention**: Running `ggshield` automatically in CI prevents accidental credential leaks before artifacts are packaged or deployed, reducing revocation and incident-response risk.
2. **Actionable Vulnerability Remediation**: Snyk pinpointed exact upgrade paths (`4.1.0` -> `4.1.3`) to eliminate all Critical transitive CVEs while auditing `Dockerfile` and Kubernetes manifests alongside application code.
3. **Unified Quality & Security Visibility**: Combining JaCoCo/PITest verification with SonarQube Cloud metrics makes technical debt, reliability risks, and security posture measurable on every commit.