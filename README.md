# Dockerized Web Application Optimization
**Project by: Suresh Ganta**

## Project Overview
The goal of this project was to containerize a legacy web application to ensure consistency across different environments (Development, Testing, Production). I solved the issue of "it works on my machine" by using Docker.

## Tech Stack
*   **Docker:** For containerization.
*   **Multi-stage Builds:** To optimize image size.
*   **Docker Hub:** For image registry.
*   **Linux (Ubuntu):** Development environment.

## Step-by-Step Guide
1. Clone the repo: `git clone <your-repo-link>`
2. Build the Docker image: `docker build -t my-app:v1 .`
3. Run the container: `docker run -d -p 80:80 my-app:v1`
4. Access the app at `http://localhost:80`

## Impact / Outcome
*   **Reduced Image Size:** Optimized the Docker image from **2.3GB to 22MB** using multi-stage builds.
*   **Faster Deployment:** Decreased deployment time by 60% through lightweight containers.
