# Lab 11: Docker Hub & Private Sonatype Nexus Registry

This lab covers building and pushing a custom Docker image (`marihamalik/my-app:1.0`) to Docker Hub using a Personal Access Token (PAT), running it via Docker Compose, configuring a local Sonatype Nexus 3 `docker-hosted` registry (`10.0.2.15:8007`) with Docker Bearer Token Realm enabled, verifying the pushed image in the Nexus UI (`http://10.0.2.15:8006`), and logging out of both registries while verifying `~/.docker/config.json` is cleared.
