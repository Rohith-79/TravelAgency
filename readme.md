Travel Agency CRUD Application
A Spring Boot application that provides CRUD (Create, Read, Update, Delete) operations for managing travel agency data such as destinations, bookings, customers, and packages.

🚀 Features
Customer Management – Add, update, view, and delete customer records.

Booking Management – Manage travel bookings with status updates.

Package Management – Create and update travel packages with pricing.

Destination Management – Maintain destination information.

RESTful API – Well-structured endpoints for each entity.

Database Integration – Uses Spring Data JPA with Hibernate for ORM.

🛠 Tech Stack
Layer	Technology
Backend	Java 11, Spring Boot 3.x
ORM	Hibernate, JPA
Database	MySQL / PostgreSQL
Build Tool	Maven
API Testing	Postman / Swagger
IDE	IntelliJ IDEA / Eclipse

📂 Project Structure
bash
Copy
Edit
travel-agency-crud/
│── src/main/java/com/example/travelagency
│   ├── controller       # REST Controllers
│   ├── entity           # JPA Entities
│   ├── repository       # Spring Data JPA Repositories
│   ├── service          # Business Logic
│   ├── dto              # Data Transfer Objects
│   └── TravelAgencyApplication.java
│
│── src/main/resources
│   ├── application.properties
│   └── data.sql         # Initial sample data (optional)
│
└── pom.xml
⚙️ 
2️⃣ Configure the database
Edit src/main/resources/application.properties:

properties
spring.datasource.url=jdbc:mysql://localhost:3306/travel_agency
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
3️⃣ Build & run the application
bash
Copy
Edit
mvn clean install
mvn spring-boot:run
📌 API Endpoints
Method	Endpoint	Description
GET	/api/customers	Get all customers
GET	/api/customers/{id}	Get customer by ID
POST	/api/customers	Add a new customer
PUT	/api/customers/{id}	Update customer details
DELETE	/api/customers/{id}	Delete a customer
GET	/api/bookings	Get all bookings
POST	/api/bookings	Create a booking

📖 Full API documentation is available in Swagger at:


http://localhost:8080/swagger-ui/index.html
🧪 Testing
Use Postman to test API endpoints.

Unit tests are located under src/test/java.

Run tests:

bash

mvn test