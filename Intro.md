## Welcome to the Mastering Golang Micro-services Workshop!

This workshop will guide you through the process of building a robust and scalable microservices-based application using Go.  We'll cover essential concepts, patterns, and tools to design, implement, and deploy interconnected services.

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

1. **`01-create-our-first-micro-service`:** Create a basic User service with Fiber, handling requests in-memory (without a database or CQRS).

2. **`(Upcoming Branches)`:**
   - Integrate MySQL database into the User service.
   - Implement the CQRS pattern in the User service.
   - Build the Task service and establish communication with the User service using HTTP.
   - Introduce NATS for asynchronous event-driven communication.
   - (Optional) Develop the Notification service for user notifications. 

### Getting Started

1. **Prerequisites:**
   - Make sure you have Go installed on your system. ([https://golang.org/doc/install](https://golang.org/doc/install))
   - Install Docker and Docker Compose. ([https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/))
   - Basic understanding of RESTful APIs and JSON.

2. **Clone the Repository:**
   - We'll provide the repository link at the start of the workshop.

3. **Navigate to the First Branch:**
   -  ```bash
      git checkout 01-create-our-first-micro-service 
      ```

Now you're ready to begin the workshop! Let's start by building our first micro-service. 
