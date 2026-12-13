# 🍔 Food Service Website – AWS CI/CD Pipeline

## 📌 Project Overview

This project demonstrates the implementation of an automated CI/CD pipeline for a Food Service Website using AWS services.

The website provides information about food items, popular dishes, food categories and contact details. The application source code is maintained in GitHub, and AWS CodePipeline automatically triggers the build and deployment process whenever a developer pushes changes to the `main` branch.

## 🎯 Project Objectives

- Develop a responsive Food Service Website.
- Maintain application source code in GitHub.
- Automate the build process using AWS CodeBuild.
- Configure AWS CodePipeline for continuous integration and continuous deployment.
- Store deployment artifacts in Amazon S3.
- Host and distribute the website using Amazon CloudFront.
- Secure the application using AWS WAF.
- Configure a custom domain and HTTPS using Route 53 and AWS Certificate Manager.

## 🛠️ Technologies Used

**Frontend:**
- HTML5
- CSS3
- JavaScript

**Version Control:**
- Git
- GitHub

**AWS Services:**
- AWS CodePipeline
- AWS CodeBuild
- Amazon S3
- Amazon CloudFront
- AWS WAF
- Amazon Route 53
- AWS Certificate Manager (ACM)
- AWS IAM

## 📂 Project Structure

```text
Food-service-website/
│
├── Assets/
│   └── Food images
│
├── index.html
├── style.css
├── script.js
├── buildspec.yml
└── README.md
```

## ⚙️ CI/CD Pipeline Architecture

Developer → GitHub → AWS CodePipeline → AWS CodeBuild → Amazon S3 → Amazon CloudFront → AWS WAF → End User

### Pipeline Workflow

1. **Source Stage:** Developer pushes application code to the GitHub `main` branch.
2. **Build Stage:** AWS CodeBuild validates the website files using `buildspec.yml` and generates deployment artifacts.
3. **Artifact Storage:** CodePipeline stores pipeline artifacts in Amazon S3.
4. **Deployment Stage:** The website files are deployed to the private Amazon S3 hosting bucket.
5. **Content Delivery:** Amazon CloudFront distributes website content globally.
6. **Security:** AWS WAF protects the CloudFront distribution using managed security rules and rate-based protection.
7. **Domain Configuration:** Route 53 manages DNS records, while ACM provides SSL/TLS certificates for secure HTTPS access.

## 🔐 Security Implementation

- AWS WAF Managed Rules for common web attacks.
- Rate-based rules to help protect against excessive requests.
- Private S3 bucket access using CloudFront Origin Access Control (OAC).
- HTTPS communication using ACM SSL/TLS certificates.

## 🚀 Deployment

The website deployment is automated using AWS CodePipeline.

Whenever new changes are pushed to the GitHub `main` branch, the pipeline automatically starts the source, build and deployment stages.

## 👩‍💻 Project Purpose

This project is developed as a practical AWS DevOps implementation to understand Git-based version control, CI/CD automation, static website hosting, content delivery and cloud security.

---

**Project:** Food Service Website  
**Domain:** AWS DevOps and CI/CD  
**Repository:** Food-service-website
