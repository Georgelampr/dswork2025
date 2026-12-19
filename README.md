Markdown

# Property Rental Management System (Java)

A web-based property rental management application designed and implemented in Java with Maven as a two-person team project. The system supports three distinct user roles — **Administrator**, **Property Owner**, and **Tenant** — covering registration approval, property listing moderation, filtered search, and rental applications.

Developed as part of the **Distributed Systems** course at the Department of Informatics and Telematics, Harokopio University of Athens (August 2025).

## Project Overview

The platform manages the property rental workflow through role-specific operations and approval steps:

* **Administrator:** Approves user registrations and property listings, modifies user details, activates/deactivates or deletes user accounts and listings, views users by role or linked properties, and searches across users, properties, and listings.
* **Property Owner:** Registers properties for rent (up to the platform limit), views incoming rental applications for their properties, and approves rental requests.
* **Tenant:** Searches available properties using multiple filters and submits rental applications.
* **Authentication & Registration:** Supports account registration requests (for owners and tenants) and user login.

## Business Rules & Assumptions

* **Mutually exclusive roles:** A user cannot hold both the Owner and Tenant roles simultaneously.
* **Registration approval:** New Owner and Tenant registrations require Administrator approval.
* **Listing moderation:** Property listings submitted by Owners require Administrator approval.
* **Listing limit:** Each Owner can register up to **3 properties** at most.
* **Manual account deactivation:** User accounts are deactivated manually by the Administrator rather than automatically after inactivity.

## Tech Stack

* **Languages:** Java, HTML, JavaScript, CSS
* **Build Tool:** Maven (via Maven Wrapper `mvnw` / `mvnw.cmd`)
* **Web Interface:** Local web server on `http://localhost:8080`

## How to Run

### Running the Application in IntelliJ IDEA

1. Download or clone the repository from GitHub.
2. Open the project folder in IntelliJ IDEA (load it as a Maven project).
3. Run the application.
4. Open a browser and navigate to `http://localhost:8080`.

### Compiling the Source Code

To compile the source code, navigate to the folder that contains `pom.xml` and run the Maven command:

**Windows (PowerShell / Command Prompt):**
```powershell
.\mvnw.cmd clean package
```

**Linux / macOS:**
```bash
./mvnw clean package
```

### Running the Compiled Program

To run the application, execute the following command:

**Windows (PowerShell / Command Prompt):**
```powershell
java -jar target\propertyrental-0.0.1-SNAPSHOT.jar
```

**Linux / macOS:**
```bash
java -jar target/propertyrental-0.0.1-SNAPSHOT.jar
```

Then open a browser and navigate to `http://localhost:8080`.
