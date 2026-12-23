1. Basic Python App Containerization (my-first-docker-image/)
Objective: Containerize a simple Python application from scratch and manage the image/container lifecycle.

Skills Demonstrated: Writing a Dockerfile, base image selection, dependency installation, image tagging, and container inspection.

Run:

Bash
cd my-first-docker-image
docker build -t my-first-python-app:v1 .
docker run --rm my-first-python-app:v1
2. Django Web Application Containerization (django-app-containerization/)
Objective: Package a Python Django web application with isolated dependencies and expose it for external traffic.

Skills Demonstrated: Port mapping (-p), ENTRYPOINT/CMD configuration, virtual environment isolation inside containers, and foreground/detached execution.

Run:

Bash
cd django-app-containerization
docker build -t django-web-app:v1 .
docker run -d -p 8000:8000 --name django-container django-web-app:v1
Access at http://localhost:8000

3. Go Multi-Stage Build Optimization (golang-multi-stage-build/)
Objective: Significantly reduce the final Docker image footprint by separating the build environment from the minimal runtime image.

Skills Demonstrated: Multi-stage Dockerfiles (FROM ... AS builder), compiling static binaries, distroless/minimal base images, and reducing attack surface.

Run:

Bash
cd golang-multi-stage-build
docker build -t go-multistage-app:v1 .
docker run --rm go-multistage-app:v1
