# IP Monitoring Application

##  Project Overview
The IP Monitoring Application is a web-based system developed to monitor the online and offline status of IP addresses in real time. The application provides secure authentication, role-based access, and an intuitive interface for managing and monitoring IP health status.

This project was developed during an internship to demonstrate practical implementation of Java backend development, database integration, and real-time monitoring concepts.

---

##  Tech Stack
- **Backend:** Java, Spring Boot
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MySQL
- **ORM:** Hibernate / JPA
- **Build Tool:** Maven
- **Server:** Apache Tomcat
- **Version Control:** Git, GitHub

---

##  Key Features
- Secure User and Admin Authentication
- Role-Based Access Control
- Add, Edit, and Delete IP Addresses
- Real-Time IP Status Monitoring (Online / Offline)
- Database Persistence
- Clean and Responsive User Interface

---

##  Application Architecture
- **Controller Layer:** Handles client requests and responses
- **Service Layer:** Contains business logic
- **Repository Layer:** Manages database operations
- **UI Layer:** Frontend using HTML, CSS, and JavaScript

---

##  Setup and Installation

### Prerequisites
- Java 21
- MySQL Server
- Maven
- IDE (IntelliJ IDEA / Eclipse / VS Code)
- Apache Tomcat (if deploying WAR)

---

### Steps to Run the Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/Asha9112/IP_MONOTORING_APPLICATION.git
2. Import the project

- Open your IDE

- Import as a Maven project

3. Database Configuration

- Create a MySQL database

- Update database credentials in application.properties

4. Build the application
   
- mvn clean install
  
5.Run the application
  
- Run the Spring Boot main class

            OR

Deploy the generated WAR file to Apache Tomcat

- Access the application

http://localhost:8080/   

**Database Details**

MySQL is used for data persistence

Tables include:

- Users

- IP Address Details

- IP Status Logs

**SCREENSHOTS**

<img width="1338" height="582" alt="image" src="https://github.com/user-attachments/assets/75841770-1bed-4685-a53a-28246f373719" />


