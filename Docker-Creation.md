# Docker Creation

## Project Information

- **Project:** Project 1 Part 2
- **Application:** FitCheck
- **Frontend:** React
- **Server:** Amazon EC2 Ubuntu
- **Container Technology:** Docker
- **GitHub Repository:** [FitCheck Project 1 Part 2](https://github.com/pracheepatil/Fitcheck-Project1-Part2)

## Purpose of Docker

Docker was used to package and run the FitCheck React application in a container. The Docker container includes the software and files required to run the frontend application, including:

- React production files
- HTML files
- CSS files
- JavaScript files
- Images and supporting assets
- Nginx web server
- Application configuration

Using Docker makes the application easier to run consistently on the Amazon EC2 Ubuntu server.

## Docker Folder Structure

The Docker-related files are located inside the `DockerContainer` folder in the GitHub repository.

```text
Fitcheck-Project1-Part2/
│
├── DockerContainer/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── .dockerignore
│
├── src/
├── public/
├── package.json
├── package-lock.json
└── README.md

```

## Dockerfile Source Code

The complete Dockerfile is available in the GitHub source code:

[View Dockerfile](https://github.com/pracheepatil/Fitcheck-Project1-Part2/blob/design-integration/DockerContainer/Dockerfile)

## Nginx Configuration

The nginx.conf file allows Nginx to serve the React application and supports React Router pages.

[View Nginx File](https://github.com/pracheepatil/Fitcheck-Project1-Part2/blob/design-integration/DockerContainer/nginx.conf)

## Creating the Docker Image

`docker build -f DockerContainer/Dockerfile -t fitcheck-app .`

The command performs the following actions:
* Reads the Dockerfile.
* Installs the React project dependencies.
* Builds the React production files.
* Creates a Docker image named fitcheck-app.
* Packages the production files into an Nginx web server.
<img width="892" height="504" alt="docker_creation_evidence" src="https://github.com/user-attachments/assets/9d2b176e-7b08-4f34-aacf-fe55ff22738e" />

# Running the Docker Container Locally:

The Docker container was started locally using:

`docker run -d -p 8080:80 --name fitcheck-container fitcheck-app`


