# Basic CI/CD Pipeline with GitHub Actions & Docker

This project demonstrates a basic CI/CD pipeline setup for a Python Flask app.

## Features
- Flask-based web app
- Docker containerization
- GitHub Actions workflow to:
  - Install dependencies
  - Run tests with pytest
  - Build Docker image

## How to Run Locally
```bash
pip install -r requirements.txt
python app.py
```

Visit: `http://localhost:5000`

## Run with Docker
```bash
docker build -t my-flask-app .
docker run -p 5000:5000 my-flask-app
```
