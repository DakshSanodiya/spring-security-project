# 🔐 Spring Security JWT Authentication Project

This project demonstrates how to implement **secure authentication and authorization using Spring Security and JWT (JSON Web Token)** in a Spring Boot application.

The main goal of this project is to protect REST APIs using **token-based authentication** instead of traditional session-based authentication.

---

## 🚀 Features

- User Registration and Login
- Secure Authentication using Spring Security
- JWT Token Generation and Validation
- Stateless Session Management
- Protected API Endpoints
- Custom Security Configuration
- Password Authentication
- REST API Implementation

---

## 🛠 Tech Stack

- **Java**
- **Spring Boot**
- **Spring Security**
- **JWT (JSON Web Token)**
- **Maven**
- **REST APIs**

---

## 📂 Project Structure

```
SpringSecEx
│
├── config
│   └── SecurityConfig.java
│
├── controller
│   └── AuthController.java
│
├── model
│   └── User.java
│
├── repository
│   └── UserRepository.java
│
├── service
│   └── UserService.java
│
├── filter
│   └── JwtFilter.java
│
└── SpringSecExApplication.java
```

---

## 🔑 Authentication Flow

1. User sends **login request** with username and password.
2. Spring Security authenticates the user.
3. If authentication is successful, the server generates a **JWT token**.
4. The client receives the token.
5. For every protected API request, the client sends the **JWT token in the Authorization header**.
6. The JWT filter validates the token before allowing access.

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| POST | `/register` | Register new user |
| POST | `/login` | Authenticate user |
| GET | `/home` | Protected endpoint |

---

## ⚙️ How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/your-repository-name.git
```

### 2️⃣ Open the Project

Open the project in **IntelliJ IDEA** or any Java IDE.

### 3️⃣ Install Dependencies

Maven will automatically install dependencies.

### 4️⃣ Run the Application

Run the main class:

```
SpringSecExApplication.java
```

The application will start on:

```
http://localhost:8080
```

---

## 🧠 What I Learned

Through this project, I gained hands-on experience with:

- Spring Security configuration
- JWT authentication workflow
- API security best practices
- Custom authentication filters
- Stateless authentication in REST APIs

---

## 📸 Future Improvements

- Add Refresh Tokens
- Implement Role-Based Authorization
- Add Database Integration for Users
- Create Frontend Interface

---

## 👨‍💻 Author

**Daksh Sanodiya**

- Computer Science Student
- Java & Backend Development Enthusiast
- NCC Cadet

---

⭐ If you like this project, consider giving it a **star** on GitHub!
