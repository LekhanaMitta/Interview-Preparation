---
title: "From Simple App to Live Deployment: CineSeat"
---

[Home](index.md) | [Part 1: Theory](theory.md) | **Part 2: CineSeat**

{% raw %}

# From Simple App to Live Deployment: CineSeat

CineSeat is a Java web application. In this guide we take it from running on a laptop to running on a public URL, with every new push tested and deployed automatically.

## What we are working with

A project's `pom.xml` tells you most of what deployment needs:

| In `pom.xml` | What it means for deployment |
|---|---|
| Spring Boot 4.1.2 | Maven produces one runnable JAR with a web server inside |
| Java 21 | The build machine and the container both need Java 21 |
| PostgreSQL driver, Spring Data JPA | The app needs a PostgreSQL database |
| Flyway | Database tables are created by migration scripts when the app starts |
| Spring Security, OAuth2 resource server | Requests can be authenticated with JWT tokens, so there may be a key to configure |

The key point: **CineSeat needs a database everywhere it runs**, including on your laptop, in the test pipeline and in production.

## The full journey

```mermaid
flowchart LR
    A[Push code] --> B[GitHub Actions]
    B --> C[Build JAR]
    C --> D[Test with PostgreSQL]
    D --> E[Build Docker image]
    E --> F[Check image starts]
    F --> G[Push to Docker Hub]
    G --> H[Deploy to Render]
```

You need Git, Java 21, Maven, Docker, and accounts on GitHub, Docker Hub and Render.

## Step 1: Run it locally

```bash
git clone https://github.com/LekhanaMitta/CineSeat.git
cd CineSeat
```

Start a PostgreSQL database in Docker:

```bash
docker run -d --name cineseat-db \
  -e POSTGRES_DB=cineseat \
  -e POSTGRES_USER=cineseat \
  -e POSTGRES_PASSWORD=localpass \
  -p 5432:5432 postgres:17
```

Tell the app how to reach it, then build and run:

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/cineseat
export SPRING_DATASOURCE_USERNAME=cineseat
export SPRING_DATASOURCE_PASSWORD=localpass
export JWT_SECRET=local-only-secret-at-least-32-characters

mvn package -DskipTests
java -jar target/cineseat-0.0.1-SNAPSHOT.jar
```

On Windows, run these commands in Git Bash.

Open `http://localhost:8080`. A login page or a `401` response is fine: it means the app is running and Spring Security is protecting it.

> **About `JWT_SECRET`:** this is an example name. Check `application.properties` or `application.yml` for the setting the app really uses, and replace the name throughout this guide.

Stop the app with `Ctrl+C`, then remove the database:

```bash
docker rm -f cineseat-db
```

## Step 2: Keep settings out of the code

The same JAR should run everywhere. Only its settings should change.

Spring Boot reads environment variables automatically. `SPRING_DATASOURCE_URL` overrides `spring.datasource.url`, so no code change is needed.

| Setting | Laptop | Pipeline | Production |
|---|---|---|---|
| Database | Local container | Temporary container | Hosted PostgreSQL |
| Secrets | Throwaway values | Throwaway values | Real values, stored on the host |

Never commit real passwords or keys. If one has already been committed, change it, because it stays in the Git history.

## Step 3: Package it with Docker

Create a `Dockerfile` next to `pom.xml`:

```dockerfile
# Stage 1: build the JAR
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B package -DskipTests

# Stage 2: run it
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
USER 1001
EXPOSE 8080
CMD ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

The first stage has Maven and the source code. The final image has only Java and the JAR, so it is smaller.

Create a `.dockerignore`:

```
target
.git
.env
```

## Step 4: Run the app and database together

Create `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: cineseat
      POSTGRES_USER: cineseat
      POSTGRES_PASSWORD: localpass
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U cineseat -d cineseat"]
      interval: 5s
      retries: 10

  app:
    build: .
    depends_on:
      db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/cineseat
      SPRING_DATASOURCE_USERNAME: cineseat
      SPRING_DATASOURCE_PASSWORD: localpass
      JWT_SECRET: local-only-secret-at-least-32-characters
    ports:
      - "8080:8080"

volumes:
  db-data:
```

```bash
docker compose up --build
```

The database address is now `db`, not `localhost`. Inside a container, `localhost` means that same container.

## Step 5: Create the pipeline

Create `.github/workflows/ci-cd.yml`:

```yaml
name: CineSeat CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  pipeline:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_DB: cineseat
          POSTGRES_USER: cineseat
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U cineseat -d cineseat"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    env:
      IMAGE: ${{ secrets.DOCKERHUB_USERNAME || 'local' }}/cineseat
      SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/cineseat
      SPRING_DATASOURCE_USERNAME: cineseat
      SPRING_DATASOURCE_PASSWORD: testpass
      JWT_SECRET: test-only-secret-at-least-32-characters

    steps:
      # ---------- CI ----------
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Set up Java
        uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Build
        run: mvn -B package -DskipTests

      - name: Test
        run: mvn -B test

      - name: Build Docker image
        run: docker build -t "$IMAGE:${{ github.sha }}" -t "$IMAGE:latest" .

      - name: Check the image starts
        run: |
          docker run -d --name app --network host \
            -e SPRING_DATASOURCE_URL \
            -e SPRING_DATASOURCE_USERNAME \
            -e SPRING_DATASOURCE_PASSWORD \
            -e JWT_SECRET \
            "$IMAGE:latest"
          curl -s -o /dev/null --retry 30 --retry-delay 2 --retry-all-errors \
            http://localhost:8080/ || { docker logs app; exit 1; }

      # ---------- CD: only after a push to main ----------
      - name: Log in to Docker Hub
        if: github.event_name == 'push'
        uses: docker/login-action@v4
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Push image
        if: github.event_name == 'push'
        run: docker push --all-tags "$IMAGE"

      - name: Deploy to Render
        if: github.event_name == 'push'
        env:
          HOOK: ${{ secrets.RENDER_DEPLOY_HOOK_URL }}
          DOCKER_USER: ${{ secrets.DOCKERHUB_USERNAME }}
        run: |
          if [ -z "$HOOK" ]; then
            echo "No deploy hook yet, skipping"
            exit 0
          fi
          curl -fsS -X POST \
            "${HOOK}&imgURL=docker.io%2F${DOCKER_USER}%2Fcineseat%3A${{ github.sha }}"
```

- **`services: postgres`** starts a temporary database for the tests.
- **`github.sha`** gives each image a unique tag that points to one commit.
- **If any step fails, the rest do not run**, so broken code is not deployed.

In GitHub, open **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub access token with write permission |

Push the files. If you cloned someone else's repository, fork it and push to your fork.

```bash
git add Dockerfile .dockerignore docker-compose.yml .github
git commit -m "Add Docker and CI/CD pipeline"
git push origin main
```

Watch the **Actions** tab. When the run is green, your image is on Docker Hub. The deploy step skips itself because Render is not set up yet.

## Step 6: Create the live environment

**Create the database.** In Render, choose **New → Postgres** and select version 17 to match your tests. Note the internal hostname, database name, username and password.

**Create the app:**

1. Choose **New → Web Service**, then **Existing Image**.
2. Enter `docker.io/YOUR_DOCKERHUB_USERNAME/cineseat:latest`.
3. Choose the same region as the database.
4. Add these environment variables:

| Variable | Value |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://INTERNAL_HOSTNAME:5432/DATABASE_NAME` |
| `SPRING_DATASOURCE_USERNAME` | The database username |
| `SPRING_DATASOURCE_PASSWORD` | The database password |
| `JWT_SECRET` | A new random value, for example from `openssl rand -base64 48` |
| `SERVER_PORT` | `8080` |
| `PORT` | `8080` |

> **Common mistake:** Render shows a URL starting with `postgresql://user:password@...`. Java needs the `jdbc:postgresql://` form above, with the username and password set separately.

When the app starts, Flyway runs the migration scripts and creates the tables. Open the `onrender.com` address to check it.

**Free plan limits:** the app sleeps after 15 idle minutes, and a free database expires after 30 days. Use it for demos only. See [Render's free plan details](https://render.com/docs/free).

## Step 7: Make deployment automatic

1. In the Render service settings, copy the **Deploy Hook** URL.
2. Add it to GitHub as a secret named `RENDER_DEPLOY_HOOK_URL`.
3. Push a small change.

This time the last step tells Render to deploy the exact image that was just tested. Treat the hook URL like a password, because anyone who has it can trigger a deployment.

## Common problems

| Problem | Likely cause | Fix |
|---|---|---|
| `Connection refused` to `localhost:5432` | The app is in a container, looking for a database inside itself | Use the database's hostname |
| `Could not resolve placeholder` | A required environment variable is missing | Add the variable named in the error |
| `password authentication failed` | Wrong credentials, or an old Docker volume | Check the values; locally, `docker compose down -v` resets the database and **deletes its data** |
| Flyway `checksum mismatch` | An applied migration file was edited | Restore the file and put the change in a new migration |
| `401 Unauthorized` | Security is working | Log in, or send a valid token |
| Render cannot detect a port | The app is on a different port | Check `PORT` and `SERVER_PORT` |

## Rolling back

Deploy an earlier image by using its commit SHA as the tag. This restores the **code, not the database**: Flyway changes stay in place. Prefer migrations that still work with the previous version, such as adding a column rather than renaming one.

## Summary

1. Read `pom.xml` to learn what the app needs.
2. Run it locally with a real database.
3. Move settings into environment variables.
4. Package it with Docker.
5. Test every push against PostgreSQL.
6. Push the tested image to Docker Hub.
7. Deploy that same image automatically.

These steps suit most Spring Boot apps that use a database. What changes is mainly the settings.

{% endraw %}

---

**Previous:** [Part 1: How a CI/CD pipeline works](theory.md)