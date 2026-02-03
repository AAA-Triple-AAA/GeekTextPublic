# Geek Text - Spring Boot REST API

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white)
![Swagger](https://img.shields.io/badge/-Swagger-%23C1E1C1?style=for-the-badge&logo=swagger&logoColor=black)

Geek Text is a robust Spring Boot REST API designed for browsing and purchasing books. This project showcases a clean architecture for managing a bookstore, including user profiles, shopping carts, wishlists, and book ratings/comments.

## 🚀 Features

* **Book Management**: Detailed browsing by ISBN, genre, and top sellers.
* **User Profiles**: Secure management of user data and credit card information.
* **Shopping Cart**: Full functionality to add/remove books and calculate subtotals with publisher-specific discounts.
* **Wishlists**: Users can maintain up to three distinct wishlists and seamlessly move items to their cart.
* **Ratings & Comments**: System for users to rate books (1-5 stars) and leave detailed feedback.
* **Security**: Role-based access control (RBAC) ensuring only admins can create new authors or books.

## 🛠️ Tech Stack

* **Framework**: Spring Boot 3.4.2.
* **Language**: Java 17.
* **Database**: PostgreSQL (Supabase).
* **Data Access**: Spring Boot Starter Data JDBC.
* **Migrations**: Flyway for version-controlled database schemas.
* **Security**: Spring Security with custom API key filter.
* **Documentation**: Springdoc-OpenAPI (Swagger UI).
* **API Testing**: Postman

## ⚙️ Setup

### Prerequisites
* Java 17 or higher.
* PostgreSQL instance.
* Maven (or use the provided `mvnw` wrapper).

### Configuration
1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/AAA-Triple-AAA/geek-text.git](https://github.com/AAA-Triple-AAA/geek-text.git)
    ```
2.  **Environment Variables**: Create a `.env` file in the root directory with your database connection:
    ```text
    DB_URL=jdbc:postgresql://[host]:[port]/[database_name]?user=[username]&password=[password]
    ```
3.  **Run the application**:
    ```bash
    ./mvnw spring-boot:run
    ```

## 📖 API Documentation

Once the application is running, you can explore the interactive API documentation at:
* **Local**: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

## 👤 Author

**Adrian Abella Acosta** 
* **Portfolio**: [adrianabella.dev](https://adrianabella.dev)
* **GitHub**: [@AAA-Triple-AAA](https://github.com/AAA-Triple-AAA)
* **LinkedIn**: [adrian-e-abella](https://linkedin.com/in/adrian-e-abella)
