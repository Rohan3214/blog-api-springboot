# blog-api-springboot
A production-ready RESTful Blog API built using Spring Boot, Java 17, Spring Security, JWT authentication, and MySQL/PostgreSQL. Features include full CRUD operations, role-based access control, advanced pagination, and dynamic sorting.

# Blog Application REST API

A robust backend RESTful API for a blogging platform built using **Java 17** and **Spring Boot 3**.

## 🚀 Tech Stack
- **Backend:** Java 17, Spring Boot 3.x, Spring Data JPA
- **Security:** Spring Security, JWT (JSON Web Tokens)
- **Database:** MySQL / PostgreSQL
- **Build Tool:** Maven

## 🛠️ Features
- **User Authentication:** Secure Signup, Login, and Role-Based Access Control (ADMIN/USER) using JWT.
- **Post Management (CRUD):** Fully managed blog posts (create, read, update, delete).
- **Comment System:** Nested comments under specific blog posts with full CRUD capabilities.
- **Advanced Pagination & Sorting:** Server-side pagination and dynamic sorting on any entity property.
- **Global Exception Handling:** Clean, unified error responses for validation and resource mismatches.

## 📋 API Endpoints Preview

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/auth/register` | Register a new user | No |
| POST | `/api/v1/auth/login` | Login and get JWT token | No |
| GET | `/api/v1/posts?pageNo=0&pageSize=5&sortBy=title&sortDir=desc` | Get all posts (Paginated) | No |
| POST | `/api/v1/posts` | Create a new blog post | Yes (Admin) |
| PUT | `/api/v1/posts/{id}` | Update a post | Yes (Admin) |
| DELETE | `/api/v1/posts/{id}` | Delete a post | Yes (Admin) |

## ⚙️ How to Run Locally
1. Clone the repository: `git clone <repo-url>`
2. Configure database credentials in `src/main/resources/application.yml`.
3. Run the application: `./mvnw spring-boot:run`
