# Docker Lab 3 — Build, Tag and Ship

## Overview

This lab demonstrates how to build Docker images, tag different versions, push images to a private Docker registry, and deploy specific versions from that registry.

It also covers Docker multi-stage builds using Go to reduce final image size.

## Objectives

- Set up a private Docker Registry.
- Build and tag multiple application versions.
- Push images to a private registry.
- Pull and run specific image versions.
- Build a Go application using a multi-stage Dockerfile.
- Compare image sizes and inspect image history.
- Understand version-based deployments and rollback.

## 1. Private Docker Registry

Started a private Docker Registry on port `5000`.

```bash
sudo docker run -d -p 5000:5000 \
  --restart=always \
  --name registry registry:2
```

## 2. Build and Push Application Versions

Built two versions of the `hello-site` application.

```bash
sudo docker build -t hello-site:1.0 .
sudo docker tag hello-site:1.0 localhost:5000/hello-site:1.0
sudo docker push localhost:5000/hello-site:1.0
```

Built and pushed version 1.1:

```bash
sudo docker build -t hello-site:1.1 .
sudo docker tag hello-site:1.1 localhost:5000/hello-site:1.1
sudo docker push localhost:5000/hello-site:1.1
```

Verified registry tags:

```bash
curl localhost:5000/v2/hello-site/tags/list
```

## 3. Deploy Different Versions

Ran both versions using separate host ports.

```bash
sudo docker run -d --name hello-v1 -p 8080:80 \
  localhost:5000/hello-site:1.0

sudo docker run -d --name hello-v2 -p 8081:80 \
  localhost:5000/hello-site:1.1
```

**Browser verification:**

- Version 1.0: http://localhost:8080
- Version 1.1: http://localhost:8081

## 4. Go Multi-Stage Docker Build

Created a Go application and used a multi-stage Dockerfile.

**Build command:**

```bash
sudo docker build -t go-multistage:v1 .
```

**Run application:**

```bash
sudo docker run --rm go-multistage:v1
```

### Docker Image Size Comparison

| Image | Size |
|---|---:|
| golang:1.26-alpine | 365 MB |
| go-multistage:v1 | 16.9 MB |

**Calculation:**

365 / 16.9 = 21.6

The final multi-stage image is approximately **21.6 times smaller** than the Go builder image.

## 5. Docker Image History

Inspected image history:

```bash
sudo docker image history go-multistage:v1
```

**Findings:**
- 5 history entries.
- 2 filesystem-changing layers.
- The final image contains the Alpine runtime and compiled application binary.
- Go compiler and build tools are excluded from the final image.

## 6. Image Tagging and Rollback

Using the `latest` tag can make rollback difficult because it can point to a newer image after deployment.

Version-specific tags such as:

- `myapp:1.0.0`
- `myapp:1.1.0`
- `myapp:1.2.0`

make deployments easier to track and allow teams to redeploy a previous stable version.

## Skills Practiced

- Docker image building
- Image tagging and versioning
- Private Docker Registry
- Docker image push and pull
- Container deployment
- Multi-stage Docker builds
- Image size optimization
- Docker image history
- Deployment rollback concepts

## Lab Status

Core lab tasks completed. Buddy registry exchange remains pending because a buddy registry IP and instructor configuration are required.
