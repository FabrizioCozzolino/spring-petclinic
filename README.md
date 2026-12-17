# SOFTWARE DEPENDABILITY PROJECT - FABRIZIO COZZOLINO

[![Java CI Pipeline](https://github.com/FabrizioCozzolino/spring-petclinic/actions/workflows/ci.yml/badge.svg)](https://github.com/FabrizioCozzolino/spring-petclinic/actions/workflows/ci.yml)
[![Code Coverage](https://codecov.io/gh/FabrizioCozzolino/spring-petclinic/branch/main/graph/badge.svg)](https://codecov.io/gh/FabrizioCozzolino/spring-petclinic)
[![Mutation Score](https://img.shields.io/badge/PITest%20Mutation%20Score-88%25-brightgreen)](Mutation.md)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=FabrizioCozzolino_spring-petclinic&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=FabrizioCozzolino_spring-petclinic)

## Software Dependability Reports

- [Lab 1: CI/CD Pipeline Documentation](CICD.md)
- [Lab 2a: Containerization & Docker Report](Docker.md)
- [Lab 2b: Orchestration (Kubernetes)](Orchestration.md)
- [Lab 3: Unit Testing Report (JUnit 6 & Mockito 5)](Testing.md)
- [Lab 4a: Code Coverage Report (JaCoCo)](Coverage.md)
- [Lab 4b: Mutation Testing Report (PITest)](Mutation.md)
- [Lab 5: Formal Verification (JML/OpenJML)](Verification.md)
- [Lab 6: Microbenchmarking Report (JMH, JU2JMH & AMBER)](Benchmarking.md)
- [Lab 7: Code Security and Analysis Strategy](Security.md)
- [Lab 8: Secret Scanning, Vulnerability Management & Code Quality](Security_and_Quality.md)

## Testing, Code Coverage & Mutation Analysis

Unit tests are implemented using **JUnit 6.1.3** and **Mockito 5.24.0** following the **FIRST** principles (Fast, Independent, Repeatable, Self-validating, Thorough), with automated quality gates enforced via **JaCoCo 0.8.15** and **PITest 1.17.4**:

- Run unit tests and enforce JaCoCo quality gates (`Line >= 80%`, `Branch >= 75%`, `Class = 100%`):

  ```bash
  mvnw clean verify -Dtest="!*IntegrationTests"
  ```
  
