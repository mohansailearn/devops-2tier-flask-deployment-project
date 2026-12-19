# Automated Flask Deployment on AWS

A two-tier Flask and MySQL application deployed on AWS with Terraform, Ansible, Docker, Jenkins, and Nginx.

## What this project is

This project provisions AWS infrastructure with Terraform, configures the servers with Ansible, containerises a two-tier Flask and MySQL application with Docker Compose, and deploys it through a Jenkins pipeline — with Nginx as a reverse proxy in front of the Flask app.

It is a hands-on DevOps project: infrastructure as code, configuration automation, containerisation, and CI/CD, all working together on one application.

## Tech stack

| Area | Technologies |
| --- | --- |
| Cloud | AWS (EC2, VPC, networking) |
| Infrastructure as code | Terraform |
| Configuration automation | Ansible |
| Containers | Docker, Docker Compose |
| CI/CD | Jenkins, Groovy pipeline, GitHub |
| Web server / reverse proxy | Nginx |
| Application | Flask (Python) |
| Database | MySQL |
| Monitoring | Prometheus + Grafana (basics — see below) |
| Operating system | Linux (Ubuntu/CentOS) |

## Architecture and request flow

```
GitHub push
    |
    v
Jenkins (Groovy pipeline: build -> test -> deploy)
    |
    v
Terraform provisions AWS EC2 instances and networking
    |
    v
Ansible automates server setup
    |
    v
Docker Compose runs the application containers
    |
    v
Browser -> Nginx (reverse proxy) -> Flask app -> MySQL
```

- **Terraform** provisions the AWS EC2 instances and networking resources, so the infrastructure is reproducible.
- **Ansible** automates server setup on the provisioned instances.
- **Docker Compose** runs the two-tier application: the Flask app and MySQL as separate containers.
- **Nginx** sits in front of the Flask app as a reverse proxy.
- **Jenkins** runs a Groovy pipeline with build, test, and deployment stages, triggered by GitHub pushes.

## Project structure

Only the top-level layout is listed here, as it appears in the repository:

```
devops-2tier-flask-deployment-project/
├── terraform/          # Terraform configuration for AWS EC2 and networking
├── ansible/            # Ansible automation for server setup
├── app/                # Flask application
├── docker/             # Docker-related files
├── nginx/              # Nginx configuration
├── Jenkinsfile         # Jenkins Groovy pipeline (build, test, deploy)
├── docker-compose.yml  # Docker Compose definition for the Flask + MySQL app
├── .gitignore
├── README.md
└── *.png               # Screenshots documenting the deployment (see below)
```

The contents of the `terraform/`, `ansible/`, `app/`, `docker/`, and `nginx/` folders are not listed here — open the folders in the repository to see what is inside them.

## Prerequisites

- An AWS account with permissions to create EC2 instances and networking resources.
- Terraform, Ansible, Docker, Docker Compose, and Jenkins installed and available.
- Git, and access to this repository.
- A Linux environment (Ubuntu/CentOS) for the servers.

## Deployment — overview

The deployment follows four stages, in order. Work through the folders in the repository for the details of each stage; the steps below describe the flow, not a copy-paste command list.

1. **Provision infrastructure with Terraform**
   Use the configuration in `terraform/` to provision the AWS EC2 instances and networking resources. Check the plan before applying it, and note the public IP generated for the created server.

2. **Configure the servers with Ansible**
   Use the automation in `ansible/` (including the inventory file) to install the required software on the provisioned servers, including Docker.

3. **Build and run the application with Docker Compose**
   Use `docker-compose.yml` at the repository root to build and run the two-tier Flask and MySQL application. The screenshots in the repository show the Compose file being created and run, and the containers in running status.

4. **Deploy through Jenkins**
   The `Jenkinsfile` at the repository root defines the Groovy pipeline with build, test, and deployment stages. A push to GitHub triggers the pipeline; check the Jenkins console output and the success message to confirm each stage.

## How to verify it worked

- The Terraform-created server is reachable at its generated public IP.
- The Docker containers are in running status (see the screenshots below).
- The Flask application loads in the browser through Nginx.
- Jenkins shows the pipeline stages completing, with a success message in the console output.

## Monitoring

Prometheus and Grafana are part of this project at a basics level, as described in the repository description. This is an area still being developed — do not expect a finished monitoring setup with dashboards and alerting in this repository.

## Screenshots

The screenshots below are already in the repository root, documenting the deployment as it was done. Filenames are shown exactly as they appear in the repository.

### Terraform and AWS setup

![Creation of Terraform Server](Creation%20of%20Terraform%20Server.png)
![Creation of vpc in IAM User](Creation%20of%20vpc%20in%20%20IAM%20User.png)
![Using Terraform plan and Creating Terraform User](Using%20Terraform%20plan%20and%20Creating%20Terraform%20User.png)
![Using Terraform Apply](Using%20Terraform%20Apply.png)
![Public-Ip Generated when terraform is Created](Public-Ip%20Genreated%20when%20terraform%20is%20Created.png)
![Connection to the server created using terraform generated public-ip](connection%20to%20%20the%20server%20created%20using%20terraform%20genrated%20public-ip.png)

### Docker and server setup

![Docker and Docker Compose versions](Docker%20and%20Docker%20compose%20versions.png)
![Installion of docker on the servers](Installion%20of%20docker%20on%20the%20servers.png)
![Installion of ansible](Installion%20of%20ansible.png)
![Using inventory file to install required softwares](using%20inventroy%20file%20to%20install%20required%20sofwares.png)
![Viewing files using ls command](viewing%20files%20using%20%20ls%20command.png)
![Creation of a folder called trie 2 project](Creation%20of%20a%20floder%20called%20trie%202%20project.png)

### Docker Compose

![Creation of Docker compose file and runing it](Creation%20of%20Docker%20compose%20file%20and%20runing%20it.png)
![Using build operation to build the docker compose file](using%20build%20operation%20%20to%20build%20the%20docker%20compose%20file.png)
![Using both docker compose up and down commands](using%20both%20docker%20compose%20up%20and%20down%20%20commands.png)
![Containers are in running status](containers%20are%20in%20running%20status.png)
![Viewing the docker ps to check the container are in running status](viewing%20the%20docker%20ps%20to%20check%20the%20container%20are%20in%20running%20status.png)

### Jenkins pipeline

![Jenkins start page](jenkins%20start%20page.png)
![Checking for the status in jenkins](checking%20for%20the%20status%20in%20jenkins.png)
![Groovy code stages](groovy%20code%20stages.png)
![Groovy code stages2](groovy%20code%20stages2.png)
![Groovy code stage3](groovy%20code%20stage3.png)
![Groovy code for flask app](groovy%20code%20for%20flask%20app.png)
![Groovy code for nginx](groovy%20code%20for%20nginx.png)
![Jenkins console output](jenkins%20console%20output.png)
![Success msg in jenkins](success%20msg%20in%20jenkins.png)

## Learning outcomes

Through this project, I gained practical experience with:

- Provisioning AWS EC2 instances and networking with Terraform.
- Automating server setup with Ansible.
- Containerising a two-tier Flask and MySQL application with Docker Compose.
- Configuring Nginx as a reverse proxy.
- Building a Jenkins Groovy pipeline with build, test, and deployment stages, triggered by GitHub pushes.
- Working with Docker, Jenkins, and Linux server administration end to end.
- Prometheus and Grafana basics.

## Author

**Mandalapu Mohan Sai** — Associate Cloud / DevOps Engineer, Hyderabad, India

- LinkedIn: https://linkedin.com/in/mohan-sai-mandalapu-4768b1354
- GitHub: https://github.com/mohansailearn
- Portfolio: https://mohansailearn.github.io
- Email: mohansai9ra8@gmail.com

I am looking for an entry-level DevOps / Cloud Engineer role in India. Feedback on this project is welcome.
