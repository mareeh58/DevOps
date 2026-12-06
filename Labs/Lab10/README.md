# Lab 10 – Multi-Container Applications with Docker Compose

## Overview
This directory contains the Docker Compose configurations, application source files, and verification screenshots for **Lab 10**, covering multi-container orchestration on Ubuntu (`mareeh58@Ubuntu`).

## Tasks Completed
* **Task 1:** Deployed Nginx (`nginx:latest`) on port `9000:80` using `compose.yaml` and verified connectivity via `curl`, `ping`, and browser.
* **Task 2:** Built and ran a custom Python Flask application (`app.py`, `requirements.txt`, `Dockerfile`) mapped to port `8000:5000`.
* **Task 3:** Enabled live code synchronization using `develop.watch` (`docker compose up --watch`) to auto-reload changes in `app.py`.
* **Task 4:** Connected Flask with a `redis:alpine` service to track and increment page visit counts across requests.
* **Task 5:** Modularized the Flask + Redis stack into `infra.yaml` and `compose.yaml` using the `include` directive.
* **Task 6:** Deployed WordPress and MariaDB (`mariadb:10.6.4-focal`) on port `80` with named volumes (`db_data`, `wp_data`) and cleaned up volumes with `docker compose down -v`.
* **Task 7:** Cloned and ran the Node.js profile app (`staging` branch) with MongoDB and Mongo Express (`ports 3000` and `8080`), verified logs, and removed containers and `mongo-data` volume.

## Directory Structure
* `Task1/` – `Task6/`: Compose files and service configurations for Tasks 1–6
* `screenshots/`: CLI and browser verification screenshots for Tasks 1–7
* `Lab10.docx`: Complete lab report with commands and screenshots
