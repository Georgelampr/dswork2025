# Property Rental Management System (Java / Spring Boot)

A web-based property rental management application built with Java and Spring Boot (Maven) as a two-person team project. The system uses a layered architecture and supports three user roles — **Administrator**, **Property Owner**, and **Tenant** — covering registration approval, property listing moderation, filtered search, and rental applications.

Developed as part of the **Distributed Systems** course at the Department of Informatics and Telematics, Harokopio University of Athens (August 2025).

## Project Overview

The platform manages the property rental workflow through role-specific dashboards and approval steps:

* **Administrator:** Approves user registrations and property listings, modifies user details, activates/deactivates or deletes user accounts and listings, views users by role or linked properties, and searches across users, properties, and listings.
* **Property Owner:** Registers properties for rent (up to the platform limit), views incoming rental applications for their properties, and approves rental requests.
* **Tenant:** Searches available properties using multiple filters and submits rental applications.
* **Authentication & Registration:** Supports account registration requests (for owners and tenants), BCrypt password hashing, form-based login, and role-based post-login redirects (`ROLE_ADMIN`, `ROLE_OWNER`, `ROLE_TENANT`).

## Business Rules & Assumptions

* **Mutually exclusive roles:** A user cannot hold both the Owner and Tenant roles simultaneously.
* **Registration approval:** New Owner and Tenant registrations require Administrator approval.
* **Listing moderation:** Property listings submitted by Owners require Administrator approval.
* **Listing limit:** Each Owner can register up to **3 properties** at most.
* **Manual account deactivation:** User accounts are deactivated manually by the Administrator rather than automatically after inactivity.

## Tech Stack

* **Backend:** Java, Spring Boot, Spring Security (`BCryptPasswordEncoder`, form login, role-based redirects)
* **Data Access & ORM:** JPA / Hibernate
* **Database:** PostgreSQL
* **Frontend:** HTML, CSS, JavaScript
* **Build Tool:** Maven (via Maven Wrapper `mvnw` / `mvnw.cmd`)

## Project Structure

The source code under `src/main/java/hua/dt/ds/work2025/propertyrental/` follows a standard layered structure:

* `config` — Spring Security and application configuration (`SecurityConfig`, `AppConfig`)
* `controllers` — Web controllers for authentication, home, users, properties, listings, and rental applications
* `entities` — Domain entities and status enums (`User`, `Role`, `Property`, `PropertyForRent`, `RentalApplication`, etc.)
* `repositories` — Data access interfaces
* `security` — Custom login success handler for role-based navigation
* `service` — Business logic layer

## Configuration (Environment Variables)

Database connection settings are read from environment variables referenced in `src/main/resources/application.properties` (`${DB_URL}`, `${DB_USERNAME}`, `${DB_PASSWORD}`). Define all three before running the application:

* `DB_URL` — PostgreSQL JDBC URL (e.g., `jdbc:postgresql://<host>:<port>/<database>`)
* `DB_USERNAME` — Database username
* `DB_PASSWORD` — Database password

## How to Run

### Running the Application in IntelliJ IDEA

1. Download or clone the repository from GitHub.
2. Open the project folder in IntelliJ IDEA (load it as a Maven project).
3. Open **Run → Edit Configurations...**, select the main Spring Boot application, and add `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` under **Environment variables**.
4. Run the application.
5. Open a browser and navigate to `http://localhost:8080`.

### Compiling the Source Code

Navigate to the folder that contains `pom.xml` and run the Maven command:

**Windows (PowerShell / Command Prompt):**
```powershell
.\mvnw.cmd clean package
```

**Linux / macOS:**
```bash
./mvnw clean package
```

### Running the Compiled Program

Set the database environment variables and execute the generated JAR file:

**Windows (PowerShell):**
```powershell
$env:DB_URL="jdbc:postgresql://<host>:<port>/<database>"
$env:DB_USERNAME="<username>"
$env:DB_PASSWORD="<password>"
java -jar target\propertyrental-0.0.1-SNAPSHOT.jar
```

**Linux / macOS:**
```bash
export DB_URL="jdbc:postgresql://<host>:<port>/<database>"
export DB_USERNAME="<username>"
export DB_PASSWORD="<password>"
java -jar target/propertyrental-0.0.1-SNAPSHOT.jar
```

Then open a browser and navigate to `http://localhost:8080`.
