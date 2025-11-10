E-Commerce Application
📘 Project Overview

This is a Spring Boot–based E-Commerce backend that supports user authentication (JWT), product management, shopping cart operations, and order management.
It’s built using Spring Boot, Spring Security (JWT), JPA/Hibernate, and MySQL, following clean architecture and layered design (Controller → Service → Repository → Entity).

🚀 Tech Stack
Layer	Technology
Backend Framework	Spring Boot 3.x
Security	Spring Security with JWT
ORM / Persistence	Spring Data JPA, Hibernate
Database	MySQL (or H2 for testing)
Build Tool	Maven
Mapping	ModelMapper
Validation	Jakarta Validation API
Testing	JUnit, Mockito (optional)
⚙️ How to Run Locally
🧩 Prerequisites

Java 17+

Maven 3+

MySQL database running locally

IDE (Eclipse / IntelliJ)

🪜 Setup Steps

Clone the repository

git clone https://github.com/<your-username>/ecommerce-springboot.git
cd ecommerce-springboot


Create Database

CREATE DATABASE ecommerce;


Configure application.properties

# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce?useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

# JWT Secret
app.jwt.secret=your_jwt_secret_key
app.jwt.expiration-ms=86400000


Build and Run

mvn clean install
mvn spring-boot:run


Access the API

http://localhost:8080/

🔐 Authentication Endpoints
Method	Endpoint	Description	Request Body
POST	/api/auth/register	Register a new user	{ "name": "John", "email": "john@gmail.com", "password": "12345" }
POST	/api/auth/login	Authenticate user & return JWT token	{ "email": "john@gmail.com", "password": "12345" }

✅ After login, use the returned token in headers for all secured APIs:

Authorization: Bearer <token>

🛒 Product APIs
Method	Endpoint	Description	Body / Params
POST	/api/products	Create new product (Admin only)	{ "name": "Laptop", "price": 89999, "stock": 10, "category": "Electronics" }
GET	/api/products/{id}	Get product by ID	—
GET	/api/products	List all products (supports pagination/filter)	?category=Electronics&minPrice=100&maxPrice=5000
PUT	/api/products/{id}	Update product details	{ "price": 79999, "stock": 15 }
DELETE	/api/products/{id}	Delete product (Admin only)	—
🛍️ Cart APIs
Method	Endpoint	Description	Request Body
GET	/api/cart	Get current user’s cart	—
POST	/api/cart/add/{productId}	Add a product to cart	{ "quantity": 2 }
PUT	/api/cart/update/{productId}	Update quantity of an item	{ "quantity": 3 }
DELETE	/api/cart/remove/{productId}	Remove product from cart	—
POST	/api/cart/clear	Clear all cart items	—
📦 Order APIs
Method	Endpoint	Description	Request Body / Params
POST	/api/orders/checkout	Checkout and create order from cart	—
GET	/api/orders	Get all orders for logged-in user	—
GET	/api/orders/{id}	Get single order details	—
PUT	/api/orders/{id}/status	Update order status (Admin only)	?status=DELIVERED (or JSON: { "status": "DELIVERED" })
🧮 Database Schema (Simplified ER Diagram)
erDiagram
    USER ||--o{ CART : owns
    USER ||--o{ ORDER : places
    CART ||--o{ CART_ITEM : contains
    PRODUCT ||--o{ CART_ITEM : listed_in
    ORDER ||--o{ ORDER_ITEM : includes
    PRODUCT ||--o{ ORDER_ITEM : ordered

    USER {
        Long id
        String name
        String email
        String password
        String role
    }

    PRODUCT {
        Long id
        String name
        String description
        Double price
        Integer stock
        String category
        Double rating
    }

    CART {
        Long id
        Long user_id
    }

    CART_ITEM {
        Long id
        Long product_id
        Long cart_id
        Integer quantity
    }

    ORDER {
        Long id
        Long user_id
        Double totalAmount
        String status
        Date createdAt
    }

    ORDER_ITEM {
        Long id
        Long order_id
        Long product_id
        Integer quantity
        Double price
    }

🧰 Roles and Access
Role	Permissions
USER	Browse products, manage own cart, place orders
ADMIN	Manage all products and update order statuses
🧾 Example Workflow

Register → /api/auth/register

Login → /api/auth/login → Get JWT token

Add products (Admin) → /api/products

Add to cart → /api/cart/add/{productId}

Checkout → /api/orders/checkout

Admin updates order → /api/orders/{id}/status?status=SHIPPED
