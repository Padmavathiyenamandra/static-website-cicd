# Automated Static Website Deployment using AWS S3, CloudFront & GitHub Actions

## Project Overview

This project demonstrates an automated CI/CD pipeline for deploying a static portfolio website using **Amazon S3, Amazon CloudFront, and GitHub Actions**.

The objective is to automate website deployment whenever changes are pushed to the GitHub repository, reducing manual deployment effort and ensuring that the latest website version is delivered to users.

## Architecture

```text
       Developer
           |
           | Push Code
           v
      GitHub Repository
           |
           v
      GitHub Actions
       CI/CD Pipeline
           |
           | Configure AWS Credentials
           v
       Amazon S3
     (Website Files)
           |
           v
     Amazon CloudFront
      (Content Delivery)
           |
           v
       End Users
```

## Technologies Used

- **AWS S3:** Stores static website files.
- **AWS CloudFront:** Delivers website content through a CDN.
- **GitHub:** Source code management and version control.
- **GitHub Actions:** Automates the deployment pipeline.
- **AWS IAM:** Manages permissions for deployment access.
- **HTML, CSS and JavaScript:** Used to develop the portfolio website.

## CI/CD Workflow

The deployment process follows these steps:

1. Develop or update the static website.
2. Push the updated source code to the GitHub repository.
3. GitHub Actions automatically triggers the deployment workflow.
4. GitHub Actions configures AWS access using GitHub repository secrets.
5. AWS CLI synchronizes the website files with the S3 bucket.
6. CloudFront cache invalidation is triggered to make updated content available.
7. Users access the website through the CloudFront distribution URL.

## Key Implementations

- Configured an Amazon S3 bucket to store static website content.
- Set up an Amazon CloudFront distribution for content delivery.
- Created an IAM user and permissions policy for deployment.
- Configured GitHub Actions workflow for automated deployment.
- Used AWS CLI to synchronize website files with S3.
- Implemented CloudFront cache invalidation after deployment.
- Verified successful deployments through GitHub Actions.

## Repository Structure

```text
static-website-cicd/
│
├── index.html
├── error.html
├── README.md
├── profile-image.png
│
├── screenshots/
│   ├── 01-live-website.png
│   ├── 02-s3-bucket.png
│   ├── 03-cloudfront.png
│   ├── 04-github-actions-success.png
│   ├── 05-iam-policy.png
│   └── 06-deployment-workflow.png
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Project Screenshots

Screenshots demonstrating the implementation and deployment process are available in the [`screenshots`](./screenshots/) directory.

## Deployment Automation

The GitHub Actions workflow is configured to run whenever changes are pushed to the `main` branch.

The workflow performs:

- Source code checkout
- AWS credential configuration
- S3 synchronization
- CloudFront cache invalidation

## Learning Outcomes

Through this implementation, I gained practical experience in:

- AWS S3 and CloudFront integration.
- CI/CD pipeline configuration using GitHub Actions.
- IAM permissions and access management.
- Automating static website deployments.
- Understanding cloud-based content delivery.

## Author

**Padmavathi Yenamandra**

GitHub: [Padmavathiyenamandra](https://github.com/Padmavathiyenamandra)

---

*This project demonstrates the practical implementation of automated website deployment using AWS cloud services and GitHub Actions.*
