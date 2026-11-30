# Online Code Editor

A web-based code editor project with a frontend and backend. The repository is organized into separate application directories to keep the client-side interface and server-side functionality modular.

## Project Structure

```
onlineeditor/
├── Backend/
├── Frontend/
├── Dockerfile
├── dockerfile
├── .dockerignore
└── .gitignore
```

## Getting Started

### Prerequisites

Install the tools required by the project:

- Git
- Docker
- AWS CLI (for AWS deployment)
- The runtime and package manager required by the frontend and backend

### Clone the Repository

```bash
git clone https://github.com/shekharray24/onlineeditor.git
cd onlineeditor
```

### Run with Docker

Build the Docker image from the repository root:

```bash
docker build -t onlineeditor .
```

Run the image:

```bash
docker run --name onlineeditor -p 3000:3000 onlineeditor
```

The port mapping is an example. Confirm the port exposed by the Dockerfile and the port on which the application listens before running the container.

## AWS Deployment with Docker and Amazon ECR

The project uses Docker for containerization and Amazon Elastic Container Registry (Amazon ECR) to store the Docker image for deployment on AWS.

### AWS Configuration

Install and configure the AWS CLI, then verify the active identity:

```bash
aws configure
aws sts get-caller-identity
```

Use an AWS identity with the permissions required to authenticate to Amazon ECR and push images to the target repository.

The deployment registry is in the `ap-northeast-1` region:

- AWS Region: `ap-northeast-1`
- Amazon ECR registry: `271658744667.dkr.ecr.ap-northeast-1.amazonaws.com`
- Image name: `onlineeditor`

### Authenticate Docker with Amazon ECR

Run the following command in PowerShell or a compatible terminal:

```bash
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin 271658744667.dkr.ecr.ap-northeast-1.amazonaws.com
```

### Build the Docker Image

From the repository root, build the image:

```bash
docker buildx build -t onlineeditor --load .
```

### Tag the Image for Amazon ECR

```bash
docker tag onlineeditor:latest 271658744667.dkr.ecr.ap-northeast-1.amazonaws.com/onlineeditor:latest
```

### Push the Image to Amazon ECR

```bash
docker push 271658744667.dkr.ecr.ap-northeast-1.amazonaws.com/onlineeditor:latest
```

After the push completes, the image is available in the Amazon ECR repository. Configure your chosen AWS compute service to pull and run this image.

### Run the Image on an AWS Host

For an EC2 instance configured with Docker and permission to pull from the ECR repository, authenticate to ECR from the instance and pull the image:

```bash
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin 271658744667.dkr.ecr.ap-northeast-1.amazonaws.com

docker pull 271658744667.dkr.ecr.ap-northeast-1.amazonaws.com/onlineeditor:latest
```

Run the container using the application's configured listening port:

```bash
docker run -d --name onlineeditor -p 3000:3000 --restart unless-stopped 271658744667.dkr.ecr.ap-northeast-1.amazonaws.com/onlineeditor:latest
```

The `3000:3000` port mapping is an example; update it to match the actual container port. Also configure the relevant AWS security group or load balancer to allow the required application traffic. The EC2 example applies only when EC2 is the selected compute service; ECS or another AWS service requires its own service configuration.

## Run Frontend and Backend Separately

Open separate terminals and follow the setup instructions and scripts defined in each directory:

```bash
cd Backend
```

```bash
cd Frontend
```

Install dependencies and start each application using the scripts provided in its respective package configuration.

## Configuration

If the application requires environment variables, create the appropriate environment file for the relevant service. Use the project's expected variable names and keep credentials, API keys, and other secrets out of version control. Do not add AWS access keys or application secrets to the Docker image or this repository.

## Development

1. Clone the repository.
2. Install the frontend and backend dependencies.
3. Configure the required environment variables.
4. Start the backend and frontend using their respective development scripts.
5. Make changes and test the application locally.
6. Rebuild and push the Docker image when preparing an updated AWS deployment.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes with a clear message.
4. Push the branch to your fork.
5. Open a pull request describing your changes.

## License

No license has been specified for this repository yet.
