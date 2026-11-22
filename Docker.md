# Containerization & Docker Report

## 1. Overview

This report documents the containerization setup for **Spring PetClinic** (`FabrizioCozzolino/spring-petclinic`), covering single-container hygiene, multi-container orchestration via Docker Compose, and automated multi-architecture image publishing to **DockerHub** (`fabriziocozzolino/spring-petclinic`) through GitHub Actions.

---

## 2. Dockerfile & Container Hygiene

```dockerfile
FROM eclipse-temurin:21-jre-jammy
ENV SERVER_PORT=8080
WORKDIR /app
COPY target/spring-petclinic-*.jar app.jar
RUN useradd -m -u 1001 petclinicuser && chown -R petclinicuser:petclinicuser /app
USER petclinicuser
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

### Anti-Patterns Avoided & Security Best Practices

- **Pinned Base Image (No `:latest`)**: Uses `eclipse-temurin:21-jre-jammy` (JRE-only slim runtime) to ensure reproducible builds and minimize the OS/package attack surface.
- **No Hardcoded Secrets**: Database credentials are injected externally at runtime via environment variables and `.env` (excluded via `.gitignore`), never baked into image layers.
- **Least-Privilege Execution (`USER`)**: Switches from `root` to an unprivileged dedicated user (`petclinicuser`, UID `1001`), mitigating container breakout and privilege-escalation risks.
- **`COPY` Instead of `ADD`**: Avoids implicit archive unpacking or remote URL fetching side effects.
- **Exec-Form `CMD`**: Uses JSON array syntax (`["java", "-jar", "app.jar"]`) so the JVM runs as `PID 1` and handles `SIGTERM` signals cleanly for graceful shutdown.
- **Minimal Build Context (`.dockerignore`)**: Excludes `.git`, `src`, `target/surefire-reports`, and local IDE files so only the compiled JAR enters the Docker build context.

---

## 3. Multi-Container Orchestration (`docker-compose.yml`)

```yaml
services:
  db:
    image: mysql:8.0.36
    container_name: petclinic-db
    restart: on-failure
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s

  web:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: petclinic-web
    restart: on-failure
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: mysql
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/${MYSQL_DATABASE}?useSSL=false&allowPublicKeyRetrieval=true
      SPRING_DATASOURCE_USERNAME: ${MYSQL_USER}
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8080/actuator/health || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 30s

volumes:
  db_data:
```

### Dependability Mechanisms

- **Data Durability**: The named volume `db_data` decouples database persistence from container lifecycle, preserving records across `docker compose down` and container restarts.
- **Health-Gated Startup Ordering**: `depends_on` with `condition: service_healthy` prevents `petclinic-web` from failing connection pool initialization before MySQL is ready to accept queries.
- **Application Readiness Probe**: `/actuator/health` verifies that Spring Boot, Hibernate, and the database connection pool are operational.
- **Automatic Fault Recovery**: `restart: on-failure` automatically recovers crashed containers without manual intervention.

---

## 4. Automated DockerHub Publishing (`docker-build.yml`)

- **Gated CI Trigger (`workflow_run`)**: Triggered only upon `completed` runs of `Java CI Pipeline` on `main` with `if: github.event.workflow_run.conclusion == 'success'`, guaranteeing that unverified or failing builds are never published to DockerHub.
- **Encrypted Registry Credentials**: Authenticates against DockerHub via `docker/login-action` using encrypted repository secrets (`DOCKER_USERNAME` and `DOCKER_PASSWORD` Personal Access Token).
- **Multi-Architecture Builds (`Buildx`)**: Builds and pushes multi-platform manifests (`linux/amd64`, `linux/arm64`) to `fabriziocozzolino/spring-petclinic`, ensuring compatibility across x86_64 cloud nodes and ARM64 hosts.
- **Two-Layer Build Caching**: Combines Maven dependency caching (`~/.m2`) with GitHub Actions Buildx layer caching (`cache-from: type=gha`, `cache-to: type=gha,mode=max`) to reduce build times.
- **Deterministic Tagging & OCI Metadata**: Uses `docker/metadata-action` to attach OCI labels and publish both `latest` and commit-SHA tags for full traceability.