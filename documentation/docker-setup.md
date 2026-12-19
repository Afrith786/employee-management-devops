# Docker Environment Setup

## Environment
- Operating System: Amazon Linux 2023
- Environment: AWS EC2
- User: ec2-user

## 1. Install Docker

    sudo dnf install -y docker

## 2. Start Docker

    sudo systemctl enable docker
    sudo systemctl start docker

## 3. Configure Docker Permissions

    sudo usermod -aG docker ec2-user

## 4. Verify Docker

    docker --version
    docker ps

## Purpose

Docker will package our Employee Management Portal into containers.

## 5. Installation Verification

- Docker Version: 25.0.14
- Docker Service: Active (running)
- Docker Auto-start: Enabled
- Docker Group: ec2-user added successfully
- Docker CLI: Verified without sudo
- Environment: AWS EC2 - Amazon Linux 2023
