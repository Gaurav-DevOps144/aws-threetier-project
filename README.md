## AWS & DevOps Capstone Project

#### End-to-End Cloud Infrastructure, CI/CD Automation & Container Deployment

### Project Overview

This project demonstrates AWS Cloud Computing and DevOps concepts through deployment of **CampusFlow | Student Portal**, a static student-registration website. GitHub manages source code, Docker and Nginx package the website, Jenkins automates build and deployment, and Kubernetes manifests define website replicas. AWS EC2, S3 and an Application Load Balancer are included in the infrastructure work.


### 1. Docker – Application Containerization

Docker packages the student portal with Nginx for consistent website hosting.

**Implementation:**
- Built a Docker image named `mywebsite` using Nginx.
- Configured Docker Compose to manage `mywebsite-container`.
- Exposed the website using port mapping `81:80`.

### 2. Jenkins – CI/CD Pipeline Automation

Jenkins defines an automated pipeline for building and deploying the website.

**Implementation:**
- Integrated the GitHub source with the Jenkins pipeline.
- Defined checkout, Docker Compose validation and image-build stages.
- Added website deployment through Docker Compose.
- The project report records a successful pipeline run.


### 3. Kubernetes – Container Orchestration

Kubernetes configuration manages the desired website replicas and network access.

**Implementation:**
- Created Deployment YAML for `mywebsite-deployment`.
- Set **2 desired replicas** using image `mywebsite:latest`.
- Defined `mywebsite-service` as a NodePort Service on `30080`.
- Included Minikube commands for local deployment and testing; actual Pod readiness remains unverified.

### 4. AWS – Cloud Infrastructure

Amazon Web Services provides storage, compute and application traffic routing.

**Implementation reported in the project report:**
- **Amazon S3:** Created a bucket for object storage.
- **Amazon EC2:** Launched a virtual server.
- **Application Load Balancer:** Deployed a load balancer for application traffic.

_The report does not provide account-specific settings or verified live endpoints._

### Technologies & Tools Used

| Category | Technologies |
| --- | --- |
| Operating System | Linux |
| Version Control | Git, GitHub |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins |
| Container Orchestration | Kubernetes, Minikube |
| Cloud Platform | AWS EC2, S3, Application Load Balancer |
| Web Server | Nginx |
| Frontend & Configuration | HTML, CSS, JavaScript, YAML |

### Project Workflow

- Maintain application source code in GitHub.
- Build and package the website using Docker and Nginx.
- Automate Docker deployment through Jenkins.
- Define Kubernetes Deployment and Service resources.
- Use AWS S3, EC2 and ALB for cloud infrastructure practice.

### Skills Demonstrated

- Linux and Git/GitHub basics
- Docker container management
- Jenkins CI/CD pipeline configuration
- Kubernetes Deployments and Services
- AWS cloud infrastructure fundamentals
- YAML configuration and troubleshooting

### About the Author

Gaurav Sunil Sonawane 
Aspiring AWS DevOps Engineer  
GitHub: Gaurav-DevOps144

