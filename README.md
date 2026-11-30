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
- Docker (for containerized setup)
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

The port mapping above is an example. Adjust it to match the port exposed by the application and the Dockerfile.

### Run Frontend and Backend Separately

Open separate terminals and follow the setup instructions and scripts defined in each directory:

```bash
cd Backend
```

```bash
cd Frontend
```

Install dependencies and start each application using the scripts provided in its respective package configuration.

## Configuration

If the application requires environment variables, create the appropriate environment file for the relevant service. Use the project's expected variable names and keep credentials, API keys, and other secrets out of version control.

## Development

1. Clone the repository.
2. Install the frontend and backend dependencies.
3. Configure the required environment variables.
4. Start the backend and frontend using their respective development scripts.
5. Make changes and test the application locally.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes with a clear message.
4. Push the branch to your fork.
5. Open a pull request describing your changes.

## License

No license has been specified for this repository yet.
