# Azure DevOps Flask Application

## Project Overview

This project demonstrates a Python Flask application
containerized using Docker.

## Technologies Used

- Python
- Flask
- Docker
- Git
- GitHub
- pytest

## Application Features

- Flask homepage
- Health-check endpoint
- Docker containerization
- Automated unit testing

## Running the Application

Build the Docker image:

docker build -t akash-flask-app:v2 .

Run the container:

docker run -d -p 5000:5000 akash-flask-app:v2

## Application Endpoints

Homepage:
http://localhost:5000

Health Check:
http://localhost:5000/health

## Running Tests

python -m pytest -v
