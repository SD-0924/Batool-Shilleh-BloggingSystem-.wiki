
Welcome to the **Blogging System Wiki**! This project implements a powerful and scalable blogging system API built with **Node.js**, **Express**, **Sequelize**, and **MySQL**, leveraging TypeScript for a robust and type-safe development experience. This wiki will guide you through every aspect of the project, from setting up the environment to deploying your application.

---

### Project Overview

This **Blogging System** API allows users to:

- Create and manage posts.
- Categorize posts into various categories.
- Leave comments on posts.
- Register and authenticate users.

The project is designed with a clean architecture, following best practices such as MVC, repositories, and services. It also includes comprehensive unit tests, JWT-based authentication, and an efficient database design using Sequelize ORM.

---

### Technologies Used

- **Node.js**: A JavaScript runtime used to build the backend.
- **Express.js**: A web framework to build RESTful APIs.
- **TypeScript**: For static typing and a more structured codebase.
- **Sequelize**: ORM to manage MySQL database.
- **MySQL**: A relational database management system to store data.
- **JWT Authentication**: To secure API routes and user authentication.

---

### Project Structure

The project follows an organized and modular structure to ensure scalability and maintainability:

- **Controllers**: Handle the logic of CRUD operations.
- **Models**: Sequelize models representing entities (Users, Posts, Comments, Categories).
- **Repositories**: Abstract database interactions.
- **Services**: Contain business logic and work with repositories.
- **Middleware**: For tasks such as authentication and error handling.
- **Routes**: API endpoints.
- **Utils**: Utility functions like JWT signing, password hashing, etc.
- **Tests**: Unit tests for various features and scenarios.

---

### Key Features

- **User Registration and Authentication**:
  - Register, login, and authenticate users with JWT.
  - Secure routes with authentication middleware.
  
- **Post Management**:
  - Create, update, delete, and retrieve posts.
  - Associate posts with users and categories.

- **Category Management**:
  - Create and manage categories for posts.
  - Retrieve categories for individual posts.

- **Comment Management**:
  - Create, retrieve, and delete comments associated with posts.
  - Each comment is linked to a specific user.

- **Database Relations**:
  - Users can have multiple posts.
  - Posts can belong to multiple categories and have many comments.

---

### Getting Started

Follow these steps to get started with the Blogging System API:

1. **Clone the repository**:
    ```bash
    git clone https://github.com/batooldshilleh/blogging-system.git
    cd blogging-system
    ```

2. **Install dependencies**:
    ```bash
    npm install
    ```

3. **Set up MySQL Database**:
    - Create a new database for the project in MySQL.
    - Update the `config.ts` file with your database connection details.

4. **Run the application**:
    ```bash
    npm run dev
    ```

5. **Access the API**:
    - The API will be available at `http://localhost:3000`.

---

### Bonus Section: Testing

This project includes unit tests that cover:

- User registration and login functionality.
- CRUD operations for posts and comments.
- Category management.
- Error handling and validation.

Tests are located in the `tests` directory, and you can run them using:

```bash
npm test
```

---

### GitHub Workflows and Deployment

This project uses GitHub workflows to ensure the quality and stability of the codebase:

- **Baseline Check**: Runs basic tests on pull requests to check for any issues.
- **Nightly Workflow**: Runs all unit tests every 24 hours to ensure new changes do not break existing functionality.

To deploy the application, the project can be Dockerized using `Dockerfile` and `docker-compose.yml`, making it easy to run on any cloud platform.

---

### Conclusion

The Blogging System project provides a comprehensive backend solution for managing blog posts, comments, and categories. With robust features, secure authentication, and scalable architecture, it's ready for expansion with additional features like image uploads, rich text formatting, and more.

---

### Next Steps

- **Explore the API**: Use tools like Postman to interact with the API and test different endpoints.
- **Expand the Application**: Add new features like user roles, post tagging, or search functionality.
- **Deployment**: Dockerize the application and deploy it on a cloud provider for production use.

Happy coding! 😊