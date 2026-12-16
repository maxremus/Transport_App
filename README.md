# 🚚 Transport Management System (`Transport_App`)

A full-stack web application designed to streamline logistics, fleet management, and cargo operations. Built with **Java** and **Spring Boot**, the system enables transport companies to efficiently manage vehicles, drivers, routes, and client orders in one centralized platform.

---

## 📋 Key Features

* **Role-Based Access Control (RBAC):** Secure authentication and authorization for different user roles (Admin, Dispatcher, Driver, Client) using Spring Security.
* **Fleet & Driver Management:** Track vehicle availability, maintenance schedules, technical inspections, and assign drivers to specific routes.
* **Order & Shipment Tracking:** Create, update, and monitor transport orders from pickup to final delivery with real-time status updates.
* **Financial & Expense Overview:** Calculate route costs, fuel consumption, and generate basic financial summaries for completed trips.
* **RESTful API & Validation:** Clean backend architecture with server-side data validation and structured exception handling.

---

## 🛠️ Tech Stack

* **Backend:** Java [17 / 21], Spring Boot 3, Spring MVC, Spring Data JPA, Spring Security
* **Database:** [MySQL / PostgreSQL]
* **Frontend:** [Thymeleaf, HTML5, CSS3, Bootstrap / JavaScript]
* **Build Tool:** Maven
* **Version Control:** Git & GitHub

---

## 🏗️ Project Architecture

The application follows a standard layered architecture for maintainability and scalability:
* `model / entity` – JPA entities representing core domain objects (`Vehicle`, `Driver`, `Order`, `Route`, `User`).
* `repository` – Spring Data JPA interfaces for database operations.
* `service` – Business logic layer handling validations, calculations, and workflows.
* `controller` – Web / REST controllers managing HTTP requests and responses.
* `dto` – Data Transfer Objects for clean separation between internal entities and external views/APIs.

---

## 🚀 Getting Started

### Prerequisites
* Java JDK 17 or higher
* Maven 3.8+
* [MySQL / PostgreSQL] installed and running

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Transport_App
   ```

2. **Configure the database:**
   Open `src/main/resources/application.properties` (or `application.yml`) and update your database credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/transport_db?createDatabaseIfNotExist=true
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

3. **Build and run the application:**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the app:**
   Open your browser and navigate to `http://localhost:8080`.

---

## 👤 Author

**Marian Petrov**
* GitHub: [@maxremus](https://github.com)
* Background: Accounting & Economics | Java Backend Developer
