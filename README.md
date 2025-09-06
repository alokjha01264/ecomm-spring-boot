🛒 E-Commerce Web Application — Spring Boot & React

A production-style full-stack e-commerce platform built with Spring Boot (backend) and React.js (frontend).
The application enables product management, category-based filtering, and shopping cart workflows, with a scalable backend architecture and a responsive frontend.

⚙️ Tech Stack

Backend: Spring Boot, Spring Data JPA, Hibernate, Maven

Frontend: React.js, React Router, Axios

Database: MySQL (configurable), H2 for testing

Other Tools: Git, JSON, REST APIs

🚀 Features

Product Catalog: Create, update, delete, and view products with category mapping.

Cart Management: Add/remove items, update quantities, and persist user cart data.

Filtering & Search: Retrieve products by ID, category, or keyword.

RESTful APIs: JSON-based APIs with proper HTTP status codes.

Responsive UI: React frontend with routing, dynamic updates, and Axios API integration.

Scalable Architecture: Layered backend (Controller → Service → Repository) with modular Spring Core (IoC, Dependency Injection).

🏗️ Architecture

Backend: REST API server with layered architecture, DB persistence via JPA/Hibernate.

Frontend: SPA with React Router and Axios integration.

Database: Relational schema with products, categories, and cart tables.

🛠️ Getting Started
Backend Setup
cd backend
mvn clean install
mvn spring-boot:run


Configure application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update


Backend runs at: http://localhost:8080

Frontend Setup
cd frontend
npm install
npm start


Frontend runs at: http://localhost:3000

📡 API Endpoints

Products

GET /products → Fetch all products

GET /products/{id} → Fetch product by ID

POST /products → Add new product

PUT /products/{id} → Update product details

DELETE /products/{id} → Remove product

Categories

GET /categories → List categories

Cart

POST /cart → Add item to cart

DELETE /cart/{id} → Remove item from cart

📂 Project Structure
/ecommerce
  /backend
    /controller   # REST controllers
    /service      # Business logic
    /repository   # JPA repositories
    /model        # Entity classes
    application.properties
    pom.xml
  /frontend
    /components   # Reusable UI components
    /pages        # Page-level views (Products, Cart, etc.)
    package.json

🌟 Key Highlights

Full-stack implementation with clean separation of concerns.

Persistent storage using Spring Data JPA + Hibernate with MySQL.

Responsive React UI consuming backend APIs seamlessly.

Built with scalability and maintainability in mind.

