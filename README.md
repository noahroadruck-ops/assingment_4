## Starting the Application

### Build the Docker image

```bash
docker build -t docker-demo .
```

### Run the Docker container

```bash
docker run -d -p 3000:3000 --name docker-demo-container docker-demo
```

### Access the application

- Homepage: http://localhost:3000
- API Status: http://localhost:3000/api/status

## Screenshots

### Application Homepage

![Application Homepage](screenshots/homepage.png)

### API Response

![API Response](screenshots/api-status.png)


## Reflection Question

How does containerization with Docker differ from using
virtual machines, and why might a development team choose
Docker containers over VMs?

Docker containers share the operating system kernel of
their host environment, while virtual machines run their
own separate operating systems. This makes Docker
containers more lightweight and generally faster to
start than virtual machines.

A development team might choose Docker because it packages
an application with its required dependencies, making it
easier to run consistently across different environments.
Docker also generally requires fewer system resources than
virtual machines.

For this application, Docker allows developers to run the
Node.js application without needing to install Node.js
directly on their computers. This makes development,
collaboration, and deployment easier.