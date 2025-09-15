# oddball-code-challenge-repo-1757939388143-smith-devops-engineer

# Coding Challenge

## Problem Description
Jane, this challenge is designed to evaluate your skills as a Senior DevOps Engineer. You will be tasked with managing cloud infrastructure, automating deployments, and implementing security best practices using AWS and Terraform.

## Requirements
1. Modify the provided Terraform configuration to set up an AWS VPC with public and private subnets.
2. Create a CI/CD pipeline using Jenkins to deploy a sample application containerized with Docker.
3. Ensure that the CI/CD pipeline includes a step for security scanning of the Docker image before deployment.
4. Implement CloudWatch monitoring for the deployed application.

## Technical Specifications  
- You should use Terraform for Infrastructure as Code (IaC) to provision AWS resources.
- The Jenkins pipeline should be written in a Jenkinsfile format.
- Use Docker to containerize the sample application, ensuring it adheres to security best practices.
- The solution must be executable within 90 minutes.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "main_vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "public_subnet"
  }
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"

  tags = {
    Name = "private_subnet"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}
```

### File 2: `Jenkinsfile`
```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                script {
                    // Build the Docker image
                    sh 'docker build -t sample-app .'
                }
            }
        }
        stage('Security Scan') {
            steps {
                script {
                    // Run security scan on Docker image
                    sh 'docker scan sample-app'
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    // Deploy to AWS
                    sh 'terraform apply -auto-approve'
                }
            }
        }
    }
}
```

### File 3: `Dockerfile`
```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["python", "app.py"]
```

## Sample Data (if applicable)
The sample application can use a simple web service that returns a "Hello, World!" message. Ensure that the Docker container exposes port 80.

## Evaluation Criteria
- Correctness and functionality of the Terraform configuration.
- Completeness and security of the Jenkins pipeline.
- Adherence to best practices in Docker containerization.
- Ability to automate infrastructure and deployments effectively.

## Submission Instructions
Please submit your completed files as a ZIP archive, including `main.tf`, `Jenkinsfile`, and `Dockerfile`. Ensure the files are organized and named correctly.