# CI/CD Pipeline — Spring Boot + Docker + AWS EC2 + GitHub Actions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="CI/CD Playground: a pulse moves through build, image, push and deploy.">
  </picture>
</p>

![Java](https://img.shields.io/badge/Java-21-0B1F3A?logo=openjdk&logoColor=4AA3FF)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.1-0B1F3A?logo=springboot&logoColor=4AA3FF)
![Docker](https://img.shields.io/badge/Docker-0B1F3A?logo=docker&logoColor=4AA3FF)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0B1F3A?logo=githubactions&logoColor=9AE6B4)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-0B1F3A?logo=amazonec2&logoColor=9AE6B4)


A complete, self-built CI/CD pipeline that takes a Spring Boot application from a `git push` to a live, running container on an AWS EC2 instance — fully automated with GitHub Actions.

The app is a one-endpoint Spring Boot service (`GET /api/welcome`, port 8081). It exists to be deployed: the interesting part is the pipeline around it.

> **Heads up:** the workflow file in this repository (`.github/workflows/deploy.yml`) builds the image with plain `docker build`. The Buildx `linux/arm64` build shown in section 4 is the fix for mistake 9 in section 7 (an ARM64 EC2 host cannot run an x86 image). Use the section 4 version when you deploy to an ARM64 host such as `t4g.nano`.

## Run it locally

```bash
./mvnw clean package -DskipTests
docker build -t spring-boot-app .
docker run -p 8081:8081 spring-boot-app
curl http://localhost:8081/api/welcome      # Welcome to Spring Boot!
```


---

## 1. Architecture Overview

The full pipeline is broken into three views below — a high-level overview, then a zoomed-in look at each of the two automated stages. Splitting it this way keeps every box readable instead of cramming 11+ steps into one unreadable row.

### 1.1 High-level flow

```mermaid
flowchart TD
    A["👤 Developer<br/>pushes code"] --> B["⚙️ CI pipeline<br/>build & push image"]
    B --> C["🚀 CD pipeline<br/>deploy to EC2"]
    C --> D["✅ Live app<br/>running on :8081"]

    style A fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    style B fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style C fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style D fill:#EAF3DE,stroke:#3B6D11,color:#173404
```

### 1.2 CI stage detail — from `git push` to a pushed image

```mermaid
flowchart TD
    A["Checkout<br/>get repo code"] --> B["Build JAR<br/>./mvnw clean package"]
    B --> C["Build image<br/>docker buildx, linux/arm64"]
    C --> D["Push image<br/>to Docker Hub"]

    style A fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style B fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style C fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style D fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

### 1.3 CD stage detail — from a fresh image to a running container

```mermaid
flowchart TD
    A["SSH connect<br/>into EC2"] --> B["Clean up<br/>docker stop && rm"]
    B --> C["Pull image<br/>from Docker Hub"]
    C --> D["Run container<br/>-p 8081:8081"]

    style A fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style B fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style C fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style D fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

## 2. Component Breakdown

| Layer | Tool | Purpose |
|---|---|---|
| Source control | GitHub | Hosts code, triggers automation on push |
| CI orchestration | GitHub Actions | Runs build/test/push steps in a hosted runner |
| Build | Maven (`mvnw`) | Compiles Spring Boot app into a runnable JAR |
| Containerization | Docker | Packages JAR + JRE into a portable image |
| Image registry | Docker Hub | Stores and versions built images |
| Compute | AWS EC2 (Ubuntu, ARM64/Graviton `t4g.nano`) | Hosts the running container |
| Remote execution | `appleboy/ssh-action` | Lets GitHub Actions SSH into EC2 and run deploy commands |
| Networking | AWS Security Group | Opens ports 22 (SSH) and 8081 (app) to the internet |

## 3. Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 4. GitHub Actions Workflow (`.github/workflows/deploy.yml`)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: Build with Maven (JAR)
        run: |
          ./mvnw clean package -DskipTests

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/arm64
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/spring-boot-app:latest

      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            docker stop spring-boot-app || true
            docker rm spring-boot-app || true
            docker pull ${{ secrets.DOCKERHUB_USERNAME }}/spring-boot-app:latest
            docker run -d -p 8081:8081 --name spring-boot-app ${{ secrets.DOCKERHUB_USERNAME }}/spring-boot-app:latest
```

## 5. Required GitHub Secrets

| Secret | Value | Notes |
|---|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username | e.g. `nayeemshaik29` |
| `DOCKERHUB_TOKEN` | Docker Hub Personal Access Token | **Must be scoped "Read & Write"**, not "Read-only" |
| `EC2_HOST` | Public IP of EC2 instance | e.g. `34.235.116.97` |
| `EC2_USER` | SSH login user | `ubuntu` for Ubuntu AMIs, `ec2-user` for Amazon Linux |
| `EC2_SSH_KEY` | Full contents of the `.pem` private key | Include the `-----BEGIN...` and `-----END...` lines exactly |

## 6. Manual Command Reference (what the pipeline automates)

**Local build & containerize:**
```bash
./mvnw clean package -DskipTests
docker build -t spring-boot-app .
docker tag spring-boot-app:latest <username>/spring-boot-app:latest
docker push <username>/spring-boot-app:latest
```

**On the EC2 instance (manual deploy, before automation):**
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
newgrp docker

docker pull <username>/spring-boot-app:latest
docker run -d -p 8081:8081 --name spring-boot-app <username>/spring-boot-app:latest
docker ps
docker logs spring-boot-app
```

**Redeploy after a code fix:**
```bash
docker stop spring-boot-app
docker rm spring-boot-app
docker pull <username>/spring-boot-app:latest
docker run -d -p 8081:8081 --name spring-boot-app <username>/spring-boot-app:latest
```

## 7. Common Mistakes Observed (and Fixes)

| # | Mistake | Symptom | Fix |
|---|---|---|---|
| 1 | Ran `docker build` from the wrong directory | `failed to read dockerfile: no such file or directory` | `cd` into the folder containing the `Dockerfile` before building, or point `-f path/to/Dockerfile` |
| 2 | Added user to `docker` group but didn't refresh session | `permission denied while trying to connect to the docker API` | Run `newgrp docker`, or fully log out/reconnect SSH |
| 3 | Tagged/pushed image using someone else's Docker Hub username | `push access denied ... insufficient_scope: authorization failed` | Always tag with **your own** Docker Hub username: `docker tag image <you>/image` |
| 4 | Docker Hub access token generated with default "Read-only" (Public Repo Read-only) scope | `unauthorized: access token has insufficient scopes` during `docker push` in Actions | Explicitly select **"Read & Write"** permission when generating the token |
| 5 | `@RequestMapping` on class with no `@GetMapping`/`@PostMapping` on the method | `404 Not Found` even though the app is reachable | Add an explicit HTTP-method annotation (`@GetMapping`) on the handler method |
| 6 | GitHub Actions YAML step had `run:` over-indented under `name:` | Workflow fails to parse / step doesn't run | Keep `run:` at the same indentation level as `uses:` (2 spaces under the `- name:` line) |
| 7 | Workflow assumed a `spring-boot-app/` subfolder (`cd spring-boot-app`) that didn't exist in the repo | `cd: spring-boot-app: No such file or directory` | Confirm actual repo layout on GitHub before referencing subfolder paths in the workflow |
| 8 | Pushed local commits to a GitHub repo whose remote history diverged | `! [rejected] main -> main (fetch first)` | `git pull origin main --allow-unrelated-histories`, then push again |
| 9 | Built Docker image on GitHub Actions' x86_64 runner, deployed to an ARM64 (Graviton `t4g.nano`) EC2 instance | Container status `Exited (255)`; logs show `exec format error` | Use `docker/setup-buildx-action` + `docker/build-push-action` with `platforms: linux/arm64` to build for the target architecture explicitly |
| 10 | Assumed EC2 SSH username is always `ec2-user` | SSH connection fails / wrong user | Amazon Linux → `ec2-user`; Ubuntu AMIs → `ubuntu` (check the AMI name to confirm) |
| 11 | Security Group didn't allow inbound traffic on the app's port | Browser can't reach the app even though `curl localhost:PORT` works on the instance itself | Add an inbound rule: Custom TCP, the app's port, source `0.0.0.0/0` (or restrict to a specific IP) |

## 8. End-to-End Flow (Sequence View)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub Repo
    participant GA as GitHub Actions Runner
    participant DH as Docker Hub
    participant EC2 as EC2 Instance

    Dev->>GH: git push (main)
    GH->>GA: Trigger workflow
    GA->>GA: Checkout code
    GA->>GA: Set up JDK 21
    GA->>GA: mvnw clean package → JAR
    GA->>DH: docker login
    GA->>GA: docker buildx build (linux/arm64)
    GA->>DH: docker push image:latest
    GA->>EC2: SSH (appleboy/ssh-action)
    EC2->>EC2: docker stop + rm old container
    EC2->>DH: docker pull image:latest
    EC2->>EC2: docker run -d -p 8081:8081
    EC2-->>Dev: Application LIVE at http://<EC2_IP>:8081
```

---

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
