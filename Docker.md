To ensure the application can run consistently across different environments, I attempted to containerize this project using Docker. This page explains how Docker packages the application into a container, ensuring that all dependencies and configurations are consistent.

The Dockerfile defines how the Docker image for the application is built. Below is the content of the Dockerfile:

Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY. /app
EXPOSE 80
CMD ["python", "cs330_04_1.py"]

To build the Docker image, navigate to the project directory and run the following command:

docker build -t order-management-system.

Once the image is built, the Docker container should be accessed by following these commands:

docker run -p 4000:80 order-management-system
This maps port 80 in the container to port 4000 on the local machine, allowing us to access the application at http://localhost:4000.