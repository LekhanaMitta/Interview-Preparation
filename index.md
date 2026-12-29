---
title: How a CI/CD Pipeline Works
---
{% raw %}

# How a CI/CD Pipeline Works: Java, JavaScript and Python

You push code to GitHub, and a few minutes later it is running in production. A CI/CD pipeline does the work in between.

This article follows one commit through that pipeline, then shows how the steps look in Java, JavaScript and Python.

## What is CI/CD?

CI/CD is a series of automated steps that takes code from commit to production.

| Term | Meaning | What it does |
|---|---|---|
| **CI** | Continuous Integration | Builds and tests every change |
| **CD** | Continuous Delivery | Packages every passing change so it is ready to release; a person approves the release |
| **CD** | Continuous Deployment | Releases every passing change automatically |

The pipeline in this article uses continuous deployment.

## The pipeline at a glance

```mermaid
flowchart LR
    A[Code commit] --> B[GitHub Actions]
    B --> C[Build]
    C --> D[Test]
    D -->|pass| E[Docker image]
    D -->|fail| X[Pipeline stops]
    E --> F[Push to Docker Hub]
    F --> G[Deploy to Kubernetes]
    G --> H[Running container]
```

## Step 1: Push the code

```bash
git add .
git commit -m "Add new feature"
git push origin main
```

## Step 2: GitHub Actions starts

GitHub Actions is GitHub's automation service. It reads workflow files stored in `.github/workflows/` and runs the steps you define.

- **Workflow:** the whole automated process, written in YAML
- **Trigger:** the event that starts it, such as a push
- **Job:** a group of steps that run on the same machine
- **Step:** a single command or a reusable action
- **Runner:** the temporary machine that runs a job

## Step 3: CI, build and test

**Build** turns source code into something that can run. **Test** checks that it behaves correctly. If either fails, the pipeline stops and nothing is deployed.

This is the part that differs most between languages:

| | Java | JavaScript (Node.js) | Python |
|---|---|---|---|
| **Build tool** | Maven | npm | pip |
| **Dependency file** | `pom.xml` | `package.json`, `package-lock.json` | `requirements.txt` |
| **Build command** | `mvn package -DskipTests` | `npm ci`, `npm run build` | `pip install -r requirements.txt` |
| **Build result** | A `.jar` file | Installed packages, sometimes a `dist/` folder | Installed packages |
| **Test command** | `mvn test` | `npm test` | `pytest` |

- **Java is compiled.** Maven resolves dependencies, converts `.java` files to `.class` files and packages them into a JAR.
- **JavaScript often needs no compilation.** A build step is common with TypeScript or front-end frameworks such as React.
- **Python usually has no separate compile step.** For most apps, "build" means installing dependencies.

## Step 4: CD, package and deploy

**1. Build a Docker image.** The image contains the app, its runtime and its dependencies, so it runs consistently on a laptop, server or cloud.

```bash
docker build -t user/app:1.0 .
```

**2. Push it to Docker Hub**, a registry that stores images.

```bash
docker push user/app:1.0
```

**3. Deploy it.** You tell Kubernetes which image to run. It pulls the image, starts the containers and replaces them if they fail.

```bash
kubectl apply -f deploy.yml
```

> **Image vs container:** an image is the packaged template. A container is a running instance of it. You can start one yourself with `docker run -p 8080:8080 user/app:1.0`.

## The complete workflow

Save this as `.github/workflows/ci-cd.yml`. This is the Java version. For the other stacks, only the `ci` job's setup, build and test steps change.

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      # --- Language-specific steps start ---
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
      # --- Language-specific steps end ---

  cd:
    needs: ci
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    env:
      IMAGE: ${{ secrets.DOCKERHUB_USERNAME }}/myapp:${{ github.sha }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Log in to Docker Hub
        uses: docker/login-action@v4
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Package
        run: docker build -t "$IMAGE" .

      - name: Push to Docker Hub
        run: docker push "$IMAGE"

      - name: Configure cluster access
        env:
          KUBE_CONFIG: ${{ secrets.KUBE_CONFIG }}
        run: |
          mkdir -p ~/.kube
          echo "$KUBE_CONFIG" > ~/.kube/config
          chmod 600 ~/.kube/config

      - name: Deploy
        run: |
          sed -i "s|IMAGE_PLACEHOLDER|$IMAGE|" deploy.yml
          kubectl apply -f deploy.yml
          kubectl rollout status deployment/myapp --timeout=120s
```

Three details matter here:

- **`needs: ci`** makes the `cd` job wait for CI to pass.
- **`if: github.event_name == 'push'`** means pull requests are tested but not deployed.
- **`github.sha`** gives every image a unique tag, so you can trace it to a commit and Kubernetes can see that the version changed.

### Secrets to add

In your repository, go to **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub access token, not your password |
| `KUBE_CONFIG` | The kubeconfig file contents for your cluster |

The cluster must be reachable from GitHub's runners. Never commit these values to the repository.

## Java

The workflow above already contains the Java steps. Add this `Dockerfile`:

```dockerfile
# Stage 1: build the JAR
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -B package -DskipTests

# Stage 2: run it on a smaller image
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

This assumes Maven produces one executable JAR, as a typical Spring Boot project does.

## JavaScript (Node.js)

Replace the language-specific steps with:

```yaml
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '24'
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build --if-present

      - name: Test
        run: npm test
```

`npm ci` installs the exact versions in `package-lock.json`, which makes builds repeatable.

`Dockerfile`, for a server that runs without a build step:

```dockerfile
FROM node:24-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 8080
CMD ["node", "server.js"]
```

Add a `.dockerignore` file containing `node_modules` and `.git`.

## Python

Replace the language-specific steps with:

```yaml
      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: '3.13'
          cache: pip

      - name: Install dependencies
        run: pip install -r requirements.txt pytest

      - name: Test
        run: python -m pytest
```

`Dockerfile`, for a Flask app with `gunicorn` listed in `requirements.txt`:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

Here `app:app` means the `app` object inside `app.py`. Add a `.dockerignore` file containing `.venv`, `__pycache__` and `.git`.

## The Kubernetes file

This `deploy.yml` works for all three stacks, as long as the app listens on port 8080:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: IMAGE_PLACEHOLDER
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
```

- The **Deployment** keeps two copies of the app running.
- The **Service** gives them one stable address inside the cluster. To accept traffic from the internet, add an Ingress or a `LoadBalancer` Service.
- A private Docker Hub repository also needs an `imagePullSecret`.

## What happens when something fails?

| Failure | Result |
|---|---|
| Code does not build | CI stops; nothing is packaged |
| A test fails | CI stops; nothing is packaged |
| Image build or push fails | CD stops; the old version keeps running |
| New containers fail to start | The rollout check fails; Kubernetes normally keeps old containers running |

To return to the previous version:

```bash
kubectl rollout undo deployment/myapp
```

## Summary

1. A developer pushes code.
2. GitHub Actions starts the workflow.
3. **CI** builds the app and runs the tests.
4. **CD** packages the app as a Docker image and pushes it to Docker Hub.
5. Kubernetes pulls the image and runs it as containers.

The language changes how you build and test. After the app is in a Docker image, the rest of the pipeline is almost the same for every stack.

{% endraw %}

<script type="module">
import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
mermaid.initialize({ startOnLoad: false });
await mermaid.run({ querySelector: '.language-mermaid' });
</script>