# AWS Deployment Assignment 6

This repository contains my Assignment 6 project for deploying a Flask backend and Express frontend using AWS services.

## Tasks Covered

1. Deploy Flask backend and Express frontend on a single EC2 instance.
2. Deploy Flask backend and Express frontend on separate EC2 instances.
3. Deploy Flask backend and Express frontend Docker containers using AWS ECR, ECS, and VPC services.

## Project Structure

```text
.
â”œâ”€â”€ backend
â”‚   â”œâ”€â”€ app.py
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â””â”€â”€ requirements.txt
â”œâ”€â”€ frontend
â”‚   â”œâ”€â”€ server.js
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â””â”€â”€ package.json
â”œâ”€â”€ aws
â”‚   â”œâ”€â”€ single-ec2-commands.txt
â”‚   â”œâ”€â”€ separate-ec2-commands.txt
â”‚   â””â”€â”€ ecr-ecs-vpc-commands.txt
â”œâ”€â”€ docker-compose.yaml
â”œâ”€â”€ .gitignore
â””â”€â”€ AWS_Assignment_6_Submission.md
```

## Local Docker Test

```bash
docker compose up --build
```

Frontend:

```text
http://localhost:3000
```

Backend API:

```text
http://localhost:5000/api
```

## Submission URLs

GitHub Repo Link:

```text
https://github.com/YOUR_USERNAME/aws-assignment-6
```

Single EC2 App URL:

```text
http://YOUR_SINGLE_EC2_PUBLIC_IP:3000
```

Separate EC2 Frontend URL:

```text
http://YOUR_FRONTEND_EC2_PUBLIC_IP:3000
```

ECS App URL:

```text
http://YOUR_ECS_PUBLIC_URL
```

## Cost Note

After testing and taking screenshots, stop EC2 instances and unused ECS services to avoid unnecessary AWS charges.
