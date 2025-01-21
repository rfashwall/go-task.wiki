This workshop will guide you through the process of building a robust and scalable microservices-based application using Go. We'll cover essential concepts, patterns, and tools to design, implement, and deploy interconnected services.

### Workshop Overview

Throughout this workshop, we'll be building a simple **User and Task Management** system. This system will be decomposed into independent micro-services, each responsible for a specific domain or functionality.

#### Learning Objectives

By the end of this workshop, you'll be able to:

* Understand the core principles of micro-service architecture.
* Design and implement Go micro-services using the Fiber framework.
* Set up communication between micro-services using HTTP and the NATS messaging system.
* Persist data using a MySQL database.
* Implement the Command Query Responsibility Segregation (CQRS) pattern for better data handling.
* Use Docker Compose to define and run multi-container applications. 
* Gain insights into testing, monitoring, and other crucial aspects of micro-service development.

### Technologies

We'll be using a modern technology stack that is well-suited for micro-service development:

* **Go (Golang):** A fast, concurrent, and efficient programming language ideal for building micro-services.
* **Fiber:** A lightweight and high-performance web framework for Go, perfect for creating RESTful APIs ([https://gofiber.io/](https://gofiber.io/)).
* **MySQL:** A popular open-source relational database for data persistence.
* **NATS:** A simple and performant messaging system for asynchronous communication between services ([https://nats.io/](https://nats.io/)).
* **Docker Compose:** A tool for defining and managing multi-container Docker applications.

### Project Structure

Our project will be divided into multiple services, each representing a distinct part of our system:

1. **User Service:**
   - Responsible for managing user data (creation, retrieval, updates, deletion).
   - Will be implemented using the CQRS pattern, separating commands (data modification) from queries (data retrieval).

2. **Task Service:**
   - Handles task-related operations (creating tasks, assigning tasks to users, updating task status, etc.).
   - Will communicate with the User Service to retrieve user information when needed. 

3. **Notification Service (Optional):**
   - A potential addition for handling asynchronous notifications to users, such as email or real-time updates.

### Workshop Branches

To help you learn progressively, the workshop is divided into branches. Each branch builds upon the previous one, introducing new concepts and features:

### Getting Started

#### 1. Install Go

1. **Download Go**: Visit the [official Go download page](https://golang.org/dl/) and download the installer for your operating system.
2. **Install Go**: Follow the installation instructions for your OS.
3. **Verify Installation**: Open a terminal and run `go version` to verify the installation.

#### 2. Install Docker

1. **Download Docker**: Visit the [Docker website](https://www.docker.com/products/docker-desktop) and download Docker Desktop for your OS.
2. **Install Docker**: Follow the installation instructions provided by Docker.
3. **Verify Installation**: Run `docker --version` in your terminal to ensure Docker is installed correctly.

#### 3. Install Helm

1. **Download Helm**: Follow the instructions on the [Helm installation guide](https://helm.sh/docs/intro/install/) for your OS.
2. **Verify Installation**: Run `helm version` to check if Helm is installed.

#### 4. Install Kind (Kubernetes in Docker)

1. **Download Kind**: Follow the instructions on the [Kind installation guide](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) for your OS.
2. **Verify Installation**: Run `kind version` to ensure Kind is installed.

#### 5. Install kubectl

**Download kubectl**: Follow the instructions on the [Kubernetes documentation](https://kubernetes.io/docs/tasks/tools/install-kubectl/) for your OS.


Certainly! Here's a suggested structure for your project's introductory page and a wiki for installing prerequisite tools.

### Introductory Page for the Project

#### Project Name: Go-Task

**Overview:**
Go-Task is a microservices-based application designed to manage tasks and users efficiently. It leverages modern technologies such as Docker, Kubernetes, and NATS for scalable and reliable service orchestration.

**Features:**
- User management with CRUD operations.
- Task management with assignment and status tracking.
- Event-driven architecture using NATS for inter-service communication.
- Health checks and logging for monitoring and debugging.
- Tracing with OpenTelemetry for performance insights.

**Architecture:**
The project is composed of several microservices:
- **User Service**: Manages user data and operations.
- **Task Service**: Handles task creation, updates, and assignments.
- **Notification Service**: Sends notifications based on task events.
- **NATS**: A lightweight messaging system for event-driven communication.

## REPO URL: https://tinyurl.com/go-task

![go-task-400](https://github.com/user-attachments/assets/e2fe767f-6c48-491f-a188-101d34a1643c)

2. **Clone the Repository:**
   - ```bash
     git clone https://github.com/rfashwall/go-task.git
     ```
3. **Navigate to the First Branch:**
   -  ```bash
      git checkout 01-create-our-first-micro-service 
      ```

Now we're ready to begin the workshop! Let's start by building our first micro-service. 
