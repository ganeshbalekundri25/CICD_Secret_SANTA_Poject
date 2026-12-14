# Secret Santa Generator – CI/CD Pipeline on AWS :santa:

A **Secret Santa generator web application** built with **Spring Boot**, **Thymeleaf**, **JPA** and an **H2 database**, delivered through a complete **Jenkins CI/CD pipeline** that checks out the code, compiles it, scans it for quality and security issues, builds a Docker image, pushes it to Docker Hub and deploys it as a container on an **AWS EC2** server.

![Welcome page](Assets/App_Home_pg.png)

> The application is based on the open-source [secretsanta-generator](https://github.com/NotTheBest/secretsanta-generator) project by NotTheBest. This repository adds the DevOps work around it: the Jenkins pipeline, code analysis, vulnerability scanning, Docker image and deployment on AWS.

## About the application

Secret Santa is a Christmas game where friends draw names to decide who gives a gift to whom. In this app, users add names and the app generates the matches. It is not just random pairing: every person gives one gift and receives one gift, and nobody is matched with themselves, which makes this a directed-graph problem. If there is an odd number of people, one person is left alone.

The application uses the Spring MVC architecture with separate controller, service and repository layers.

## Preview

<details>
<summary>Screenshots of the application</summary>

**Welcome page**

![Welcome](Assets/App_Home_pg.png)

**Add people**

![Add people](Assets/Working_App.png)

**Generated matches**

![Matches](Assets/Worked_app.png)

</details>

## CI/CD architecture

```
  Developer
      |  git push
      v
  GitHub repository
      |
      v
  +------------------------------ AWS EC2 (Ubuntu) ------------------------------+
  |                                                                                |
  |   Jenkins (Docker container, port 8081)                                        |
  |     1. Git Checkout                                                            |
  |     2. Code Compilation (Maven)                                                |
  |     3. SonarQube Analysis  ----->  SonarQube (Docker container, port 9000)     |
  |     4. Docker Build and Push  ----->  Docker Hub (ganeshblk/santa)             |
  |     5. Trivy image scan                                                        |
  |     6. Container Deployment  ----->  App container "santa" (port 8080)         |
  |                                                                                |
  +--------------------------------------------------------------------------------+
      |
      v
  Users open http://<EC2-public-IP>:8080
```

## Tech stack

| Area | Tools |
|---|---|
| Application | Java, Spring Boot, Spring MVC, Thymeleaf, JPA, H2, HTML5, CSS |
| Build | Maven |
| CI/CD | Jenkins (declarative pipeline) |
| Code quality | SonarQube Community Build, with a quality gate |
| Security scanning | Trivy |
| Containers | Docker, Docker Hub |
| Cloud | AWS EC2 |
| Source control | Git, GitHub |

## The Jenkins pipeline

The pipeline is a **declarative pipeline** written in Groovy. It uses the JDK and Maven configured in Jenkins tools and the SonarQube scanner as an environment variable.

![Declarative pipeline](Assets/Declarative_pipeline.png)

| Stage | What it does |
|---|---|
| **Git Checkout** | Pulls the latest code from the `main` branch of this repository |
| **Code Compilation** | Compiles the project with `mvn clean compile` |
| **SonarQube Analysis** | Runs the SonarQube scanner and sends the results to the SonarQube server |
| **Docker Build and Push** | Builds the `santa` image, tags it `ganeshblk/santa:latest` and pushes it to Docker Hub |
| **Trivy Scan** | Scans the Docker image for vulnerabilities |
| **Container Deployment** | Removes the old `santa` container and starts the new one on port 8080 |

### Successful pipeline run

![Jenkins dashboard](Assets/Job.png)

![Build console output](Assets/Worked_pipeline.png)

## Code quality with SonarQube

The project is analysed by SonarQube on every build, and the result is shown inside Jenkins.

![SonarQube quality gate in Jenkins](Assets/Succeed_job.png)

![SonarQube dashboard](Assets/Sonar_server.png)

The `secret-santa` project passed the quality gate. It was analysed with about 526 lines of code (Java and CSS), and SonarQube reported 0.0% test coverage because the project has no unit tests.

## Docker image

The application image is published on Docker Hub:

![Docker Hub](Assets/Docker_hub.png)

- Image: `ganeshblk/santa:latest`

## Infrastructure on AWS

Everything runs on one EC2 instance (`CICD_Server`). Jenkins, SonarQube and the application each run in their own Docker container:

| Container | Image | Port |
|---|---|---|
| `jenkins_svr` | `jenkins/jenkins:lts` | 8081 (mapped to 8080 inside the container) |
| `sonar_qube` | `sonarqube:community` | 9000 |
| `santa` | `ganeshblk/santa:latest` | 8080 |

![EC2 instance](Assets/EC_instance.png)

![Docker images and running containers](Assets/ImgAndContainers.png)

Jenkins controls Docker on the server by mounting the host's Docker socket (`/var/run/docker.sock`) into its container. The security group must allow the ports above (8080, 8081 and 9000).


## Database configuration

The project uses an **in-memory H2 database**, so the data is lost when the application restarts. To use the H2 console during development, enable it in `application.properties`:

```properties
spring.h2.console.enabled=true
```

Then open `http://localhost:8080/h2-console` and connect with the JDBC URL `jdbc:h2:mem:testdb`.

## What I learned

- Building a declarative Jenkins pipeline from source checkout to deployment
- Running Jenkins and SonarQube as Docker containers and connecting Jenkins to the host's Docker
- Automating code quality checks with SonarQube and a quality gate
- Scanning Docker images for vulnerabilities with Trivy
- Building, tagging and pushing Docker images to Docker Hub from a pipeline
- Deploying a containerized application on AWS EC2
- Managing credentials in Jenkins for Docker Hub and SonarQube
- Troubleshooting real pipeline problems such as Docker permissions, memory limits and plugin version conflicts

## Author

**Ganesh Balekundri** – [GitHub](https://github.com/ganeshbalekundri25)
