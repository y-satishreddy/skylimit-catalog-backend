# Skylimit Catalog Backend (Spring Boot)

Spring Boot backend service for **Skylimit** managing **Products**, **Categories**, **Product Images**, and **User details**, complete with DTO mappers, global exception handling, and unit tests (`CategoryServiceImplTest`, `ProductServiceImplTest`).

## API Endpoints

| Controller | Base Path | Endpoints |
| --- | --- | --- |
| `CategoryController` | `/category` | CRUD & `GET /{id}` |
| `ProductController` | `/products` | CRUD, `GET /{id}`, `PUT /{id}`, `PATCH /{id}` |
| `ProductImageController` | `/product-image` | Image endpoints & `GET /{id}` |

## Tech Stack

- **Framework:** Java, Spring Boot, Spring Web, Spring Data JPA, Spring Security UserDetailsService, Maven
- **Testing:** JUnit & Mockito (`CategoryServiceImplTest`, `ProductServiceImplTest`)
- **Database:** MySQL (`ddl-auto=validate`)

## Environment Configuration

```bash
DB_URL=jdbc:mysql://localhost:3306/products
DB_USERNAME=root
DB_PASSWORD=your_db_password
```

## Local Setup

```bash
./mvnw spring-boot:run
./mvnw test
```
