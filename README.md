# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.


## AWS EKS Capstone – DevOps CI/CD Pipeline

This project demonstrates the automation and security hardening of a distributed voting application using Docker, Kubernetes, Terraform, Helm, AWS EKS, GitHub Actions, Trivy, and GitHub Container Registry (GHCR).

### CI/CD Pipeline

GitHub Actions automates the following stages:

1. **Build:** Builds Docker images for the Vote, Result, and Worker services.
2. **Security Scanning:** Uses Trivy to scan container images for HIGH and CRITICAL vulnerabilities.
3. **Publish:** Publishes application images to GitHub Container Registry (GHCR).
4. **Deployment:** Configured for Amazon EKS using AWS OIDC authentication.

### Published Container Images

- `ghcr.io/excelochuko/example-voting-app-vote`
- `ghcr.io/excelochuko/example-voting-app-result`
- `ghcr.io/excelochuko/example-voting-app-worker`

Images are tagged using Git commit SHAs.

### Security Improvements

- Configured Docker Hub authentication for image pulls.
- Updated vulnerable Result service dependencies using npm overrides.
- Verified the updated Result Docker image with Trivy.
- Configured CI/CD security scanning to detect HIGH and CRITICAL vulnerabilities.
- Used GitHub Actions secrets to protect credentials.

### AWS EKS Configuration

- AWS Region: `eu-north-1`
- EKS Cluster: `voting-capstone`
- Kubernetes Namespace: `voting-app`
- Authentication: GitHub Actions OIDC

The application was previously deployed to Amazon EKS, and a Helm rollback demonstration was completed successfully.

**Current infrastructure status:** AWS infrastructure has been temporarily destroyed to avoid ongoing costs. The EKS deployment job is disabled, while image building, security scanning, and GHCR publishing remain enabled.

### Latest CI/CD Verification

- Branch: `capstone/security-hardening`
- Latest commit: `c8f40b0`
- GitHub Actions status: Successful
- Workflow duration: 2 minutes, 7 seconds

### Run Locally

Start the application with:

```bash
docker compose up
```

Voting application: `http://localhost:8080`

Results application: `http://localhost:8081`



## Application Evidence

The following screenshot demonstrates the voting application's results interface running successfully and displaying a recorded vote.

![Voting application results](screenshots/voting-results.webp)
