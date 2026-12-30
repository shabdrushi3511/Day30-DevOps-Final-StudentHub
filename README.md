

\# StudentHub – Final DevOps Project



\## Project Overview



StudentHub is a simple student learning dashboard deployed using Docker and Nginx.



This project demonstrates practical DevOps concepts learned during the 30 Days AWS and DevOps Challenge.



\## Technologies Used



\- HTML and CSS

\- Docker

\- Docker Compose

\- Nginx

\- Git and GitHub

\- GitHub Actions

\- Docker Health Checks



\## Project Features



\- Student learning dashboard

\- Course information

\- Learning progress indicator

\- Docker container deployment

\- Docker Compose configuration

\- Automatic container health checks

\- GitHub Actions CI pipeline



\## Project Architecture



Developer

&#x20;  |

&#x20;  v

GitHub Repository

&#x20;  |

&#x20;  v

GitHub Actions CI Pipeline

&#x20;  |

&#x20;  v

Docker Image Build

&#x20;  |

&#x20;  v

Docker Compose

&#x20;  |

&#x20;  v

Nginx Container

&#x20;  |

&#x20;  v

StudentHub Website



\## Run the Project Locally



Clone the repository:



git clone YOUR\_GITHUB\_REPOSITORY\_URL



Navigate to the project:



cd Day30-DevOps-Final-StudentHub



Build and start:



docker compose up -d --build



Open in browser:



http://localhost:8080



\## Useful Docker Commands



Check containers:



docker ps



Check container health:



docker inspect studenthub-final-container --format "{{.State.Health.Status}}"



View logs:



docker compose logs



Stop application:



docker compose down



\## Learning Outcomes



\- Created a Docker image using Dockerfile.

\- Deployed an application using Docker Compose.

\- Configured Docker health checks.

\- Created a GitHub Actions CI workflow.

\- Learned basic CI automation.

\- Published a practical DevOps project.



\## Author



Rushikesh Parekar



Aspiring DevOps Engineer | AWS Learner




## CI/CD Status
This project includes automated Docker validation and image building using GitHub Actions.
