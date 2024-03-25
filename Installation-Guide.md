# Installation Guide

This guide will walk you through setting up your local development environment and deploying the application using Docker.

## Details
The system is python based Flask application which uses a sqlite database locally during development, but a MySQL database in production configured through docker. 
Consult the **`docker-compose.yml`** file for specific details for deployment. 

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
```

### Get Latest Image

To pull the latest version of the Docker image, use:

```bash
docker pull dscanga/cisc498:v1
```

### Run the Container

To run the application using Docker, execute:

```bash
docker run -p <YourPort>:8081 dscanga/cisc498:v1 python3 -m app
```
Replace <YourPort> with the port number you wish to use for accessing the application. Ensure this port is open on your system or server.