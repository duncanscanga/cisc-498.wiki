# Installation Guide

Welcome to the Installation Guide for the Auto-Grader for the Engineering Department at Queen's University. This guide will walk you through setting up your local development environment and deploying the application using Docker.

## Local Development Setup

To set up your local development environment, follow these steps:

1. **Install Dependencies**: Ensure you have Python installed on your system. Then, install the required Python packages by running the following command in the root directory of this project:

    ```bash
    pip install -r requirements.txt
    ```

2. **Run the Application**:

    Once the dependencies are installed, you can start the application locally by running:

    ```bash
    python -m app
    ```

## Deploying with Docker

Docker simplifies deployment by containerizing the application. Here's how you can deploy the Auto-Grader using Docker:

### Update Image

To build and tag a new version of the Docker image, run:

```bash
docker build --tag=dscanga/cisc498:v1 .
docker push dscanga/cisc498:v1
