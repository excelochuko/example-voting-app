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

## AWS EKS Capstone

Deployed to Amazon EKS using Terraform and Helm. GitHub Actions builds and scans images with Trivy, publishes them to GHCR, and deploys through AWS OIDC.

Cluster: `voting-capstone`
Region: `eu-north-1`
Namespace: `voting-app`

### Verified CI/CD Deployment

GitHub Actions successfully built, scanned, and published all three application images to GitHub Container Registry (GHCR).

The images were tagged with the verified commit SHA:

`cd85e1c42e1f7aca5fbcbd6cfe5e0df170ccc60c`

Published images:

- `ghcr.io/excelochuko/example-voting-app-vote`
- `ghcr.io/excelochuko/example-voting-app-result`
- `ghcr.io/excelochuko/example-voting-app-worker`

The corresponding workflow run completed successfully, and the application was deployed to Amazon EKS.

### Verify the deployment

Run `kubectl get nodes` and `kubectl get pods,services -n voting-app` to check cluster health. Run `helm history voting-app -n voting-app` to inspect releases.

### Local access

Run `kubectl port-forward -n voting-app service/vote 8080:8080` to open the voting page at `http://localhost:8080`. In a second terminal, run `kubectl port-forward -n voting-app service/result 8081:8081` to open the results at `http://localhost:8081`. Keep both commands running while testing.

### Rollback demonstration

A test upgrade with an invalid voting image tag failed as expected. Helm rollback restored revision 2, and all five application pods returned to Ready. See `helm history voting-app -n voting-app` for the release history.
