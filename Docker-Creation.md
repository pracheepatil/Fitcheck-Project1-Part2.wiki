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

The container was checked using:

`docker ps`

<img width="1119" height="257" alt="docker_creation_port80" src="https://github.com/user-attachments/assets/193b4311-2c05-4497-80b1-60c711fb0e5b" />
<img width="1022" height="509" alt="docker-final-creation" src="https://github.com/user-attachments/assets/de0e2f6d-5f34-420e-bfae-f12d050a1967" />

## Creating the Amazon EC2 Instance

An Ubuntu EC2 instance was created from the AWS Console inside the Learner Lab environment.

The EC2 instance configuration included:
* Ubuntu AMI
* Appropriate instance type provided by the Learner Lab
* Key pair for SSH access
* Security group
* Public IPv4 address
* HTTP access on port 80
* SSH access on port 22

<img width="1727" height="899" alt="aws_fitcheck_instance" src="https://github.com/user-attachments/assets/f39ac85a-751d-4a38-a1aa-8941b9ce75d4" />

## Running the Docker Container

The Docker container was started on port 80 using:
The running container was verified using:

```bash
sudo docker ps
```
<img width="1119" height="257" alt="docker_creation_port80" src="https://github.com/user-attachments/assets/65783045-3f6b-4f0b-958c-b3bbb70833db" />

## Testing the Application on EC2

The deployed application was opened in a web browser using the EC2 public IPv4 address:

```text
[http://YOUR_EC2_PUBLIC_IPV4](http://52.45.53.193)
```

The application was successfully displayed through the Docker container.

### Screenshot: Deployed FitCheck Website

<img width="1725" height="988" alt="site_view_finalip" src="https://github.com/user-attachments/assets/f3c4fb6f-bdb5-4d5e-912b-599d7a796194" />

## Application Features Verified

The deployed website was tested to confirm that the following features were working:

* React pages loaded correctly.
* Navigation links worked.
* Bootstrap styling was displayed.
* JavaScript interactions worked.
* Images and static files loaded.
* Main website pages opened correctly.
* The website was accessible through the EC2 public IPv4 address.

The deployment process was:

```text
GitHub Repository
        ↓
Ubuntu EC2 Instance
        ↓
Docker Image
        ↓
Docker Container
        ↓
FitCheck Website
```
The deployed website was accessed using:

```text
[http://YOUR_EC2_PUBLIC_IPV4](http://52.45.53.193)
```

**Deployed Website:** [View FitCheck Website](http://52.45.53.193)