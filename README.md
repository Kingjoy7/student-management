# Student Management System

A simple **Spring Boot web application** that allows users to register students and view them in a list.
The application follows the **MVC architecture** and uses **Hibernate (JPA)** for database interaction.

---

## 🚀 Features

* Add new student records
* View all registered students
* Auto-generated student ID
* Data stored in relational database
* Prevent duplicate email registrations
* MVC architecture implementation

---

## 🛠 Technologies Used

* **Java**
* **Spring Boot**
* **Spring MVC**
* **Hibernate (JPA)**
* **MySQL**
* **Thymeleaf**
* **Maven**

---

## 🏗 Project Architecture

The application follows the **MVC (Model–View–Controller) pattern**.

### Model

Represents the data structure of the application.

```
Student.java
```

Attributes:

* id (auto-generated)
* name
* email
* course

---

### Repository

Handles database operations using Spring Data JPA.

```
StudentRepository.java
```

Provides CRUD operations for student records.

---

### Service Layer

Contains business logic and validations.

```
StudentService.java
```

Responsibilities:

* Handle student registration
* Prevent duplicate email entries
* Coordinate with repository

---

### Controller

Handles HTTP requests and connects the View with the Service layer.

```
StudentController.java
```

Endpoints:

| Method | Endpoint      | Description                        |
| ------ | ------------- | ---------------------------------- |
| GET    | `/`           | Displays student registration form |
| POST   | `/addStudent` | Adds a new student                 |

---

### View

Frontend built using **Thymeleaf templates**.

```
index.html
```

Contains:

* Student registration form
* Table displaying registered students

---

## 📂 Project Structure

```
student-management
│
├── src/main/java/com/example/student_management
│   ├── controller
│   │   └── StudentController.java
│   │
│   ├── service
│   │   └── StudentService.java
│   │
│   ├── repository
│   │   └── StudentRepository.java
│   │
│   ├── model
│   │   └── Student.java
│   │
│   └── StudentManagementApplication.java
│
├── src/main/resources
│   ├── templates
│   │   └── index.html
│   │
│   └── application.properties
│
└── pom.xml
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/student-management.git
```

---

### 2. Navigate to project folder

```bash
cd student-management
```

---

### 3. Configure database

Create a MySQL database:

```sql
CREATE DATABASE studentdb;
```

Update `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 4. Run the application

Using Maven wrapper:

```bash
./mvnw spring-boot:run
```

For Windows:

```bash
.\mvnw.cmd spring-boot:run
```

---

### 5. Open the application

```
http://localhost:8080
```

---

## 📊 Expected Output

The homepage displays:

* Student Registration Form
* Student List Table

Users can add students and see them immediately listed on the page.

---

## 📌 Functional Requirements Implemented

✔ Add new student
✔ Display student list
✔ Auto-generated ID
✔ Duplicate email prevention
✔ Data persistence in database
✔ MVC architecture

---

## 📜 License

This project is created for **educational purposes**.
