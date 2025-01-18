## Building our first Service 

Welcome to the Go Microservice Workshop! In this branch, we'll create a fundamental microservice using Go and the Fiber framework. This initial service will focus on user management but without the complexity of connecting to a database or implementing the CQRS pattern just yet. This will allow us to understand the basic structure and routing of a microservice.

### Branch Goal

By the end of this branch, you will have a running Go microservice that can:

- Handle HTTP requests for creating, retrieving, updating, and deleting users.
- Respond with appropriate status codes and JSON data. 

### Project Setup

1. **Create the Service Directory:**
   ```bash
   mkdir user-service
   cd user-service
   ```

2. **Initialize Go Modules:**
   ```bash
   go mod init github.com/rfashwall/user-service
   ```

3. **Install Fiber:**
   ```bash
   go get github.com/gofiber/fiber/v2
   ```

### Create the User Service

1. **Create the main file (`main.go`):**
   ```bash
   touch main.go
   ```

2. **Add the following code to `main.go`:**
   ```go 
   package main

   import (
       "github.com/gofiber/fiber/v2"
       "github.com/google/uuid"
   )

   type User struct {
       ID   string `json:"id"`
       Name string `json:"name"`
       Email  string `json:"email"`
   }

   var users = make([]*User, 0)

   func main() {
       app := fiber.New()

       // Create a new user
       app.Post("/users", func(c *fiber.Ctx) error {
           user := new(User)
           if err := c.BodyParser(user); err != nil {
               return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
                   "message": "Invalid request body",
               })
           }

           // Generate a UUID for the user
           user.ID = uuid.New().String()

           // Append the user to the users slice
           users = append(users, user)

           return c.Status(fiber.StatusCreated).JSON(user)
       })

       // Get all users
       app.Get("/users", func(c *fiber.Ctx) error {
           return c.JSON(users)
       })

       // Get a user by ID
       app.Get("/users/:id", func(c *fiber.Ctx) error {
           userID := c.Params("id")

           for _, u := range users {
               if u.ID == userID {
                   return c.JSON(u)
               }
           }

           return c.Status(fiber.StatusNotFound).JSON(fiber.Map{
               "message": "User not found",
           })
       })

       // Update a user by ID
       app.Put("/users/:id", func(c *fiber.Ctx) error {
           userID := c.Params("id")
           updatedUser := new(User)

           if err := c.BodyParser(updatedUser); err != nil {
               return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
                   "message": "Invalid request body",
               })
           }

           for i, u := range users {
               if u.ID == userID {
                   users[i] = updatedUser
                   users[i].ID = userID // Ensure the ID is not overwritten
                   return c.JSON(users[i])
               }
           }

           return c.Status(fiber.StatusNotFound).JSON(fiber.Map{
               "message": "User not found",
           })
       })

       // Delete a user by ID
       app.Delete("/users/:id", func(c *fiber.Ctx) error {
           userID := c.Params("id")

           for i, u := range users {
               if u.ID == userID {
                   users = append(users[:i], users[i+1:]...)
                   return c.SendStatus(fiber.StatusNoContent) 
               }
           }

           return c.Status(fiber.StatusNotFound).JSON(fiber.Map{
               "message": "User not found",
           })
       })

       // Start the server
       app.Listen(":3000")
   }
   ```

### Explanation

- **Importing Packages:**
   - `github.com/gofiber/fiber/v2`: The Fiber framework for building web applications.
   - `github.com/google/uuid`:  Used to generate unique user IDs.

- **User Struct:**
   - Defines the structure of our user data with `ID`, `Name`, and `Email` fields.

- **Users Slice (In-Memory Storage):**
   - `var users = make([]*User, 0)`: We'll temporarily store users in memory using a slice. In a real application, you would typically use a database for persistence.

- **Fiber App and Routes:**
   - `app := fiber.New()`:  Creates a new Fiber application instance.
   - The code defines the following routes:
     - **`POST /users`**: Creates a new user.
     - **`GET /users`**: Retrieves all users.
     - **`GET /users/:id`**: Retrieves a single user by their ID. 
     - **`PUT /users/:id`**: Updates a user by their ID. 
     - **`DELETE /users/:id`**: Deletes a user by their ID.

- **Handlers:**
   - Each route has a corresponding handler function that processes the request and sends a response. 
   - For example, the `createUser` handler:
     - Parses the request body to get user data.
     - Generates a UUID for the user's ID.
     - Appends the new user to the `users` slice. 
     - Returns the newly created user as a JSON response with a `201 Created` status code.

- **Starting the Server:**
   - `app.Listen(":3000")`:  Starts the Fiber server on port 3000.

### Running the Service

1. **Start the Server:**
   - From your terminal, in the project directory, run:
      ```bash
      go run main.go
      ```

2. **Testing with cURL:**

   - **Create a user:**
     ```bash
     curl -X POST -H "Content-Type: application/json" -d '{"name": "Alice", "email": "alice@example.com"}' http://localhost:3000/users
     ```
    - **Get all users:**
        ```bash
        curl -X GET -H "Content-Type: application/json"  http://localhost:3000/users
        ```
    - **Get user by ID:**
        ```bash
        curl -X GET -H "Content-Type: application/json" http://localhost:3000/users/{id}
        ```
    - **Update user by ID:**
        ```bash
        curl -X PUT -H "Content-Type: application/json" -d '{"name": "Alice Smith", "email": "alice.smith@example.com"}' http://localhost:3000/users/{id}
        ```
     - **Delete a user:**
        ```bash
        curl -X DELETE -H "Content-Type: application/json"  http://localhost:3000/users/{id}
        ```

### Branch Completion

You have now successfully created a basic user service microservice with Go and Fiber! This service can handle basic user management operations, although it currently stores data in memory. 

In the next branch, we'll start refactoring the service for much better code base  
