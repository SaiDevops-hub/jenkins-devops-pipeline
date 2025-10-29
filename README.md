# Jenkins DevOps Pipeline Project

This project demonstrates a complete DevOps CI/CD pipeline using **Git**, **Jenkins**, **Docker**, **Kubernetes**, and **Terraform**.

##  Tools Used
- Git & GitHub for version control  
- Jenkins for CI/CD automation  
- Docker for containerization  
- Kubernetes (Minikube) for deployment  
- Terraform for infrastructure provisioning  

##  Architecture

![Architecture Diagram](docs/jenkins-devops-architecture-v1.png)

##  Workflow Overview
1. Developer pushes code to GitHub.  
2. Jenkins automatically triggers a build.  
3. Jenkins builds Docker image and pushes it to Docker Hub.  
4. Kubernetes deploys the updated container.  
5. Terraform manages infrastructure as code.  

##  Project Structure

jenkins-pipeline-app/
  app.py                  -> Flask web application  
  requirements.txt        -> Python dependencies  
  Dockerfile              -> Docker build instructions  
  Jenkinsfile             -> Jenkins pipeline configuration  
  deployment.yaml         -> Kubernetes deployment  
  service.yaml            -> Kubernetes service  
  terraform/              -> Terraform IaC files  
  docs/                   -> Architecture diagram  
  README.md               -> Project documentation  


##  How to Run Locally
1. Clone the repo  
   ```bash
   git clone <your-repo-url>
   cd jenkins-pipeline-app

2. Build the Docker image
   docker build -t flask-app .

3. Run the container
    docker run -p 5000:5000 flask-app


 ## Final Output

The application was successfully deployed through a full CI/CD pipeline using **Jenkins**, **Docker**, and **Kubernetes**.  

 Jenkins pulled the latest code from GitHub  
 Docker built the image and pushed it  
 Kubernetes deployed the containerized Flask app  
 Application accessible via Minikube service  

**Browser Output:**

![Final Output](docs/project-output.jpg)

## Setup images

![Setup images](docs/Devops-project-2.jpg)
![Setup images](docs/Devops-project-3.jpg)
![Setup images](docs/Devops-project-4.jpg)





Author: Shaik Sai Baji (DevOps Project)
