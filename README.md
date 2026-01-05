# 🚖 Taxi Booking System

**CODEHUNT SOFTWARE TRAINING**

A full-stack Taxi Booking System developed using **Spring Boot**, **Java 17**, and **MySQL**, designed to manage taxi bookings, users, and cars through an admin panel with a clean and responsive UI powered by **Thymeleaf**.

---

## 📌 Overview

The Taxi Booking System is a web-based application that allows users to book taxis and interact with the system through various pages such as booking, services, about, and contact. The admin panel enables administrators to manage users, cars, bookings, authentication, and file uploads efficiently.

The application is built using **Spring Boot 3.x** with the **Jakarta API**, ensuring modern standards, scalability, and maintainability.

---

## 🛠️ Technologies Used

- **Spring Boot 3.3.0**
- **Java 17**
- **Hibernate (JPA)**
- **Jakarta API**
- **MySQL**
- **Apache Tomcat Server**
- **Thymeleaf**
- **Lombok**
- **Maven**
- **Spring Tool Suite (STS) IDE**

---

## ✅ Prerequisites

Before running the project, ensure you have the following installed:

- JDK 17  
- MySQL Server & MySQL Workbench  
- Spring Tool Suite (STS) IDE  
- Lombok configured in your IDE  
- Maven  

---

## ✨ Features

### 1️⃣ Admin Panel
- Manage users, cars, and bookings
- Dedicated admin controllers and views
- Thymeleaf templates located at:
src/main/resources/templates/admin

markdown
Copy code

### 2️⃣ Admin Authentication (Login / Logout)
- Admin registration, login, and logout functionality
- Secure session handling
- Views located in:
src/main/resources/templates/admin

markdown
Copy code

### 3️⃣ File Uploading
- Admin can upload files for profiles or booking-related data
- Multipart file upload handling via Spring Boot
- Upload views located in:
src/main/resources/templates

markdown
Copy code

### 4️⃣ Contact Module
- Users can submit queries through a contact form
- Backend handling of contact requests
- View located in:
src/main/resources/templates

markdown
Copy code

### 5️⃣ Car Booking
- Users can select cars and submit booking details
- Booking management handled via controller and service layers
- Booking view located in:
src/main/resources/templates

markdown
Copy code

### 6️⃣ About Page
- Displays information about the taxi booking service
- Simple and informative UI
- View located in:
src/main/resources/templates

markdown
Copy code

### 7️⃣ Services Page
- Lists services provided by the taxi booking system
- Dedicated controller and view
- View located in:
src/main/resources/templates

yaml
Copy code

---

## 🚀 Running the Application

1. Start the **MySQL Server**
2. Create the required database and update credentials in `application.properties`
3. Open the project in **Spring Tool Suite (STS)**
4. Run the application from:
TaxiBookingSystemApplication.java

markdown
Copy code
5. Access the application at:
http://localhost:8080

yaml
Copy code

---

## 📂 Project Structure (High Level)

src
├── main
│ ├── java
│ │ └── com.example.demo
│ │ ├── controller
│ │ ├── service
│ │ ├── repository
│ │ └── model
│ └── resources
│ ├── templates
│ │ ├── admin
│ │ └── user
│ └── application.properties
└── test

yaml
Copy code

---

## 🏁 Conclusion

This Taxi Booking System demonstrates a complete **Spring Boot MVC architecture** with real-world features such as authentication, file uploading, booking management, and admin operations. The use of **Spring Boot**, **Thymeleaf**, **Hibernate**, and **MySQL** ensures a robust, scalable, and maintainable application suitable for academic projects and real-world learning.

---

## 👨‍💻 Developed Under
**CODEHUNT SOFTWARE TRAINING**

---

✨ *Feel free to extend this project by adding payment integration, role-based access control, REST APIs, or a mobile frontend.*

