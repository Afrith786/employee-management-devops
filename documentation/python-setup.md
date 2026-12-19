# Python Environment Setup

## Environment
- Operating System: Amazon Linux 2023
- Python Version: 3.9.25
- User: ec2-user

## 1. Create Virtual Environment

    python3 -m venv venv

## 2. Activate Virtual Environment

    source venv/bin/activate

## 3. Upgrade pip

    pip install --upgrade pip

## 4. Install Flask

    pip install Flask

## 5. Generate Dependencies File

    pip freeze > requirements.txt

## Purpose

The Python virtual environment isolates project dependencies.
Flask is used to develop the Employee Management Portal backend.
The requirements.txt file records the installed Python dependencies.
