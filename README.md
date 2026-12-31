# StudentHub - Final DevOps Project

## Project Overview
StudentHub is a simple website containerized using Docker and tested automatically using GitHub Actions.

This project represents my practical learning journey during the 31 Days AWS and DevOps Challenge.

## Technologies Used
- HTML
- Docker
- Docker Compose
- Nginx
- Git and GitHub
- GitHub Actions
- Docker Health Checks

## Project Features
- Containerized StudentHub website
- Lightweight Nginx Alpine image
- Docker Compose configuration
- Automatic container health checks
- Automated Docker image build
- Automated website HTTP response testing
- Website content validation through GitHub Actions
- Automatic test container cleanup

## Run the Project Locally

Clone the repository:

    git clone https://github.com/shabdrushi3511/Day30-DevOps-Final-StudentHub.git

Enter the project folder:

    cd Day30-DevOps-Final-StudentHub

Start the application:

    docker compose up -d --build

Open http://localhost:8080 in your browser.

Stop the application:

    docker compose down

## GitHub Actions CI Pipeline
1. Checks out the repository.
2. Validates Docker Compose configuration.
3. Builds the Docker image.
4. Starts a test container.
5. Checks the website HTTP response.
6. Verifies that the page contains StudentHub.
7. Removes the test container.

## What I Learned
- Docker images and containers
- Docker Compose
- Container health checks
- Git and GitHub
- GitHub Actions
- Automated website testing
- Troubleshooting errors

## Author
Rushikesh Parekar

Aspiring DevOps Engineer | AWS Learner
