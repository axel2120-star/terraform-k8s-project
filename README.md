# 🚀 Terraform + Kubernetes DevOps Project

## 📌 Project Overview

This project demonstrates automated infrastructure provisioning and application deployment using Terraform and Kubernetes.

The infrastructure is created on AWS using Terraform (Infrastructure as Code), and the application is deployed into a Kubernetes cluster. A Jenkins CI/CD pipeline automates the entire workflow.

---

## 🏗 Architecture

Developer → GitHub → Jenkins CI/CD → Terraform → AWS Infrastructure → Kubernetes → Application Deployment

---

## 🛠 Tools & Technologies Used

* Terraform (Infrastructure as Code)
* Kubernetes (Container Orchestration)
* Jenkins (CI/CD Automation)
* Docker (Containerization)
* AWS (Cloud Infrastructure)
* Git & GitHub

---

## ⚙️ Project Workflow

1️⃣ Developer pushes code to GitHub
2️⃣ Jenkins pipeline is triggered automatically
3️⃣ Terraform provisions infrastructure on AWS
4️⃣ Kubernetes cluster runs the containerized application
5️⃣ Application becomes accessible through Kubernetes service

---

## 📂 Project Structure

terraform-k8s-project

main.tf – Terraform infrastructure configuration
deployment.yaml – Kubernetes deployment configuration
service.yaml – Kubernetes service configuration
Jenkinsfile – CI/CD pipeline definition
.gitignore – Prevents Terraform binaries from being pushed
README.md – Project documentation

---

## 🚀 Key Features

✔ Infrastructure as Code using Terraform
✔ Automated CI/CD pipeline using Jenkins
✔ Kubernetes deployment automation
✔ Cloud infrastructure provisioning on AWS
✔ End-to-end DevOps workflow implementation

---

## 📸 Screenshots

Include the following screenshots:

• Terraform apply successful
• AWS infrastructure created
• Kubernetes pods running
• Jenkins pipeline success
• Application running in browser

---

## 🎯 Learning Outcomes

Through this project I gained hands-on experience in:

• Infrastructure automation using Terraform
• Kubernetes deployment and service management
• CI/CD pipeline automation using Jenkins
• Cloud infrastructure provisioning on AWS
• End-to-end DevOps workflow implementation

---

## 🔮 Future Improvements

• Implement Terraform remote state using S3
• Add monitoring with Prometheus and Grafana
• Deploy application using Kubernetes Helm charts
