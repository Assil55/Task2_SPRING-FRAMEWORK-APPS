# Task 2 - REST API Application with Spring Boot

## PROJECT OVERVIEW

This project is a Spring Boot REST API application that demonstrates a layered architecture commonly used in Java backend systems. The application manages a simple Product resource and exposes HTTP endpoints that allow clients to create, read, update, delete, and list products.

The main goal of the project is to show how different application layers cooperate with each other, how HTTP requests are handled, how business logic is separated from data access, and how objects are transformed between layers.

**Project Type:** REST API (Backend only, no frontend)  
**Framework:** Spring Boot  
**Database:** H2 (In-memory database)  
**ORM:** Hibernate with Spring Data JPA  
**API Documentation:** Swagger/OpenAPI  
**Java Version:** 21  
**Spring Boot Version:** 4.0.1

---

## TABLE OF CONTENTS

1. [Project Structure](#project-structure)
2. [Application Architecture](#application-architecture-overview)
3. [Prerequisites](#prerequisites)
4. [Setup and Installation](#setup-and-installation)
5. [Running the Application](#running-the-application)
6. [API Endpoints](#api-endpoints)
7. [Testing with Postman](#testing-with-postman)
8. [Testing with Swagger](#testing-with-swagger)
9. [H2 Database Console](#h2-database-console)
10. [Project Components Explained](#project-components-explained)

---

## PROJECT STRUCTURE

```
Task2JavaProject-RestAPI/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── pl/edu/vistula/firstrestapispring/
│   │   │       ├── FirstrestapispringApplication.java
│   │   │       ├── product/
│   │   │       │   ├── api/
│   │   │       │   │   ├── ProductController.java
│   │   │       │   │   ├── request/
│   │   │       │   │   │   ├── ProductRequest.java
│   │   │       │   │   │   └── UpdateProductRequest.java
│   │   │       │   │   └── response/
│   │   │       │   │       └── ProductResponse.java
│   │   │       │   ├── domain/
│   │   │       │   │   └── Product.java
│   │   │       │   ├── repository/
│   │   │       │   │   └── ProductRepository.java
│   │   │       │   ├── service/
│   │   │       │   │   └── ProductService.java
│   │   │       │   └── support/
│   │   │       │       ├── ProductMapper.java
│   │   │       │       ├── ProductExceptionAdvisor.java
│   │   │       │       ├── ProductExceptionSupplier.java
│   │   │       │       └── exception/
│   │   │       │           └── ProductNotFoundException.java
│   │   │       └── shared/
│   │   │           └── api/
│   │   │               └── response/
│   │   │                   └── ErrorMessageResponse.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── images/
│   ├── POST.png
│   ├── GET.png
│   ├── PUT.png
│   ├── DELETE.png
│   ├── Database_after_GET.png
│   ├── Database_after_PUT.png
│   ├── Database_after_DELETE.png
│   └── trying_GET_after_deleting_the_resource.png
├── pom.xml
└── README.md
```

---

## APPLICATION ARCHITECTURE OVERVIEW

The project follows a **layered architecture** pattern, where each layer has a specific responsibility:

### Layer Responsibilities:

1. **API Layer (Controller)** - Handles HTTP requests and responses
2. **Request/Response Layer (DTOs)** - Data transfer objects for API communication
3. **Service Layer** - Contains business logic
4. **Repository Layer** - Handles database operations
5. **Domain Layer (Entity)** - Represents the core business object
6. **Support Layer** - Mappers, exception handling, and utilities

Each layer communicates only with adjacent layers, ensuring separation of concerns and maintainability.

---

## PREREQUISITES

Before running this application, ensure you have the following installed:

- **Java Development Kit (JDK) 21** or compatible version
- **Maven 3.6+** (or use the included Maven Wrapper)
- **IDE** (IntelliJ IDEA, Eclipse, or VS Code recommended)
- **Postman** or similar API testing tool (optional, for testing endpoints)
- **Web Browser** (for accessing Swagger UI and H2 Console)

---

## SETUP AND INSTALLATION

### 1. Clone or Download the Project

If you have the project in a Git repository, clone it:
```bash
git clone <repository-url>
cd Task2JavaProject-RestAPI
```

### 2. Import into IDE

**For IntelliJ IDEA:**
1. Open IntelliJ IDEA
2. Select `File` → `Open`
3. Navigate to the project directory
4. Select the `pom.xml` file
5. Click "Open as Project"
6. Wait for Maven to download dependencies

### 3. Maven Dependencies

The project uses the following key dependencies (defined in `pom.xml`):

- **Spring Boot Starter Web MVC** - For REST API functionality
- **Spring Boot Starter Data JPA** - For database operations
- **H2 Database** - In-memory database
- **Spring Boot DevTools** - For development convenience
- **Springdoc OpenAPI** - For Swagger documentation
- **Spring Boot Starter Validation** - For request validation

If dependencies are not automatically downloaded:
- **IntelliJ:** Right-click on `pom.xml` → `Maven` → `Reload Project`
- **Eclipse:** Right-click on project → `Maven` → `Update Project`

---

## RUNNING THE APPLICATION

### Method 1: Using IDE

1. Open `FirstrestapispringApplication.java`
2. Right-click on the class
3. Select `Run 'FirstrestapispringApplication'`
4. Wait for the application to start
5. You should see: `Started FirstrestapispringApplication in X.XXX seconds`

### Method 2: Using Maven

```bash
cd Task2JavaProject-RestAPI
./mvnw spring-boot:run
```

Or on Windows:
```bash
cd Task2JavaProject-RestAPI
mvnw.cmd spring-boot:run
```

### Method 3: Build and Run JAR

```bash
./mvnw clean package
java -jar target/firstrestapispring-0.0.1-SNAPSHOT.jar
```

### Verify Application is Running

Once started, the application will be available at:
- **Base URL:** `http://localhost:8080`
- **API Base Path:** `http://localhost:8080/api/v1/products`
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **H2 Console:** `http://localhost:8080/console/`

---

## API ENDPOINTS

The application provides the following REST API endpoints:

### Base URL
```
http://localhost:8080/api/v1/products
```

### 1. Create Product (POST)

Creates a new product in the database.

**Endpoint:** `POST /api/v1/products`

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "Laptop"
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "name": "Laptop"
}
```

**Example using cURL:**
```bash
curl -X POST http://localhost:8080/api/v1/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Laptop"}'
```

---

### 2. Get Product by ID (GET)

Retrieves a single product by its ID.

**Endpoint:** `GET /api/v1/products/{id}`

**Path Parameters:**
- `id` (Long) - The ID of the product to retrieve

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "Laptop"
}
```

**Error Response:** `404 Not Found` (if product doesn't exist)
```json
{
  "message": "Product with id=1 not found"
}
```

**Example using cURL:**
```bash
curl -X GET http://localhost:8080/api/v1/products/1
```

---

### 3. Get All Products (GET)

Retrieves a list of all products in the database.

**Endpoint:** `GET /api/v1/products`

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "name": "Laptop"
  },
  {
    "id": 2,
    "name": "Mouse"
  }
]
```

**Example using cURL:**
```bash
curl -X GET http://localhost:8080/api/v1/products
```

---

### 4. Update Product (PUT)

Updates an existing product's information.

**Endpoint:** `PUT /api/v1/products/{id}`

**Path Parameters:**
- `id` (Long) - The ID of the product to update

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "Gaming Laptop",
  "id": 1
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "Gaming Laptop"
}
```

**Error Response:** `404 Not Found` (if product doesn't exist)
```json
{
  "message": "Product with id=1 not found"
}
```

**Example using cURL:**
```bash
curl -X PUT http://localhost:8080/api/v1/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Gaming Laptop", "id": 1}'
```

---

### 5. Delete Product (DELETE)

Deletes a product from the database.

**Endpoint:** `DELETE /api/v1/products/{id}`

**Path Parameters:**
- `id` (Long) - The ID of the product to delete

**Response:** `204 No Content` (successful deletion, no response body)

**Error Response:** `404 Not Found` (if product doesn't exist)
```json
{
  "message": "Product with id=1 not found"
}
```

**Example using cURL:**
```bash
curl -X DELETE http://localhost:8080/api/v1/products/1
```

---

## TESTING WITH POSTMAN

### Setup Postman Collection

1. Open Postman
2. Create a new Collection named "Product API"
3. Set the base URL variable: `{{baseUrl}} = http://localhost:8080/api/v1/products`

### Test Scenarios

#### Scenario 1: Create Products

1. **Request:** POST `{{baseUrl}}`
2. **Headers:** `Content-Type: application/json`
3. **Body (raw JSON):**
   ```json
   {
     "name": "Laptop"
   }
   ```
4. **Expected Response:** 201 Created with product data

![Using POST](images/POST.png)

#### Scenario 2: Get All Products

1. **Request:** GET `{{baseUrl}}`
2. **Expected Response:** 200 OK with array of products

![Using GET](images/GET.png)

**Database State:**
![Database after GET](images/Database_after_GET.png)

#### Scenario 3: Get Product by ID

1. **Request:** GET `{{baseUrl}}/1`
2. **Expected Response:** 200 OK with single product

#### Scenario 4: Update Product

1. **Request:** PUT `{{baseUrl}}/1`
2. **Headers:** `Content-Type: application/json`
3. **Body (raw JSON):**
   ```json
   {
     "name": "Gaming Laptop",
     "id": 1
   }
   ```
4. **Expected Response:** 200 OK with updated product

![Using PUT](images/PUT.png)

**Database State:**
![Database after PUT](images/Database_after_PUT.png)

#### Scenario 5: Delete Product

1. **Request:** DELETE `{{baseUrl}}/1`
2. **Expected Response:** 204 No Content

![Using DELETE](images/DELETE.png)

**Database State:**
![Database after DELETE](images/Database_after_DELETE.png)

#### Scenario 6: Error Handling - Get Deleted Product

1. **Request:** GET `{{baseUrl}}/1` (after deletion)
2. **Expected Response:** 404 Not Found with error message

![GET after DELETE](images/trying_GET_after_deleting_the_resource.png)

---

## TESTING WITH SWAGGER

Swagger UI provides an interactive interface to test all API endpoints.

### Access Swagger UI

1. Start the application
2. Open your browser
3. Navigate to: `http://localhost:8080/swagger-ui.html`

### Using Swagger UI

1. **View Available Endpoints:**
   - You'll see all endpoints listed under "Products API for Vistula"
   - Each endpoint shows its HTTP method, path, and description

2. **Test an Endpoint:**
   - Click on an endpoint to expand it
   - Click "Try it out"
   - Fill in required parameters or request body
   - Click "Execute"
   - View the response below

3. **Example - Create Product:**
   - Expand `POST /api/v1/products`
   - Click "Try it out"
   - In the request body, enter:
     ```json
     {
       "name": "Keyboard"
     }
     ```
   - Click "Execute"
   - View the response (should be 201 Created)

4. **View Response Schema:**
   - Swagger shows the expected request/response structure
   - Helps understand the API contract

---

## H2 DATABASE CONSOLE

The H2 database console allows you to view and query the database directly.

### Access H2 Console

1. Start the application
2. Open your browser
3. Navigate to: `http://localhost:8080/console/`

### Connect to Database

1. **JDBC URL:** `jdbc:h2:mem:testdb`
2. **Username:** (leave empty or use `sa`)
3. **Password:** (leave empty or use `sa`)
4. Click **Connect**

### View Database Schema

Once connected, you can:

1. **View Tables:**
   ```sql
   SHOW TABLES;
   ```

2. **View Products Table:**
   ```sql
   SELECT * FROM products;
   ```

3. **View Table Structure:**
   ```sql
   DESCRIBE products;
   ```

### Important Notes

- **In-Memory Database:** Data is stored only while the application is running
- **Data Persistence:** All data is lost when the application stops
- **Development Only:** H2 is suitable for development/testing, not production

### Configuration

The H2 console is configured in `application.properties`:

```properties
spring.h2.console.enabled=true
spring.h2.console.path=/console/
spring.datasource.url=jdbc:h2:mem:testdb
```

---

## PROJECT COMPONENTS EXPLAINED

### 1. API Layer (Controller)

**File:** `ProductController.java`

**Annotation:** `@RestController` - Marks the class as a REST controller that returns JSON responses

**Responsibilities:**
- Receives HTTP requests
- Maps requests to service methods
- Returns HTTP responses with appropriate status codes
- Uses `@RequestMapping("/api/v1/products")` to define the base path

**Key Methods:**
- `create()` - Handles POST requests, returns 201 Created
- `findById()` - Handles GET requests for single product, returns 200 OK
- `findAll()` - Handles GET requests for all products, returns 200 OK
- `update()` - Handles PUT requests, returns 200 OK
- `delete()` - Handles DELETE requests, returns 204 No Content

**Example Code Explanation:**
```java
@PostMapping
public ResponseEntity<ProductResponse> create(@RequestBody ProductRequest productRequest) {
    ProductResponse productResponse = productService.create(productRequest);
    return new ResponseEntity<>(productResponse, HttpStatus.CREATED);
}
```
- `@PostMapping` - Maps HTTP POST requests to this method
- `@RequestBody` - Converts JSON request body to `ProductRequest` object
- `ResponseEntity` - Wraps the response with HTTP status code
- Calls `productService.create()` to handle business logic

---

### 2. Request/Response Layer (DTOs)

**Purpose:** Separate API contract from internal domain model

#### ProductRequest.java
- Used for creating new products
- Contains only the `name` field
- Uses `@JsonCreator` and `@JsonProperty` for JSON deserialization

#### UpdateProductRequest.java
- Extends `ProductRequest`
- Includes `id` field for identifying which product to update

#### ProductResponse.java
- Returned to clients after operations
- Contains `id` and `name` fields
- Immutable (final fields, no setters)

#### ErrorMessageResponse.java
- Returned when errors occur
- Contains error message string

---

### 3. Domain Layer (Entity)

**File:** `Product.java`

**Annotations:**
- `@Entity(name = "products")` - Marks as JPA entity, maps to "products" table
- `@Id` - Marks `id` as primary key
- `@GeneratedValue` - Auto-generates ID values

**Purpose:**
- Represents the core business object
- Maps to database table using Hibernate
- Contains business data (id, name)

**Code Explanation:**
```java
@Entity(name = "products")
public class Product {
    @Id
    @GeneratedValue
    private Long id;
    private String name;
    
    public Product() {} // Required by JPA
}
```
- `@Entity` tells Hibernate this class represents a database table
- `@Id` and `@GeneratedValue` ensure each product gets a unique auto-generated ID
- Parameterless constructor is required by JPA for entity instantiation

---

### 4. Service Layer (Business Logic)

**File:** `ProductService.java`

**Annotation:** `@Service` - Marks as a Spring service component

**Responsibilities:**
- Contains business logic
- Coordinates between controller and repository
- Uses mapper to convert between DTOs and entities
- Handles exception scenarios

**Key Methods:**

**create():**
```java
public ProductResponse create(ProductRequest productRequest) {
    Product product = productRepository.save(productMapper.toProduct(productRequest));
    return productMapper.toProductResponse(product);
}
```
- Converts `ProductRequest` to `Product` entity using mapper
- Saves to database via repository
- Converts saved entity back to `ProductResponse`

**find():**
```java
public ProductResponse find(Long id) {
    Product product = productRepository.findById(id)
        .orElseThrow(ProductExceptionSupplier.productNotFound(id));
    return productMapper.toProductResponse(product);
}
```
- Finds product by ID
- Throws exception if not found (using `orElseThrow`)
- Returns product response

**update():**
```java
public ProductResponse update(Long id, UpdateProductRequest updateProductRequest) {
    Product product = productRepository.findById(id)
        .orElseThrow(ProductExceptionSupplier.productNotFound(id));
    productRepository.save(productMapper.toProduct(product, updateProductRequest));
    return productMapper.toProductResponse(product);
}
```
- Finds existing product
- Updates product name using mapper
- Saves updated product
- Returns updated response

**findAll():**
```java
public List<ProductResponse> findAll() {
    return productRepository.findAll().stream()
        .map(productMapper::toProductResponse)
        .collect(Collectors.toList());
}
```
- Retrieves all products
- Converts each to `ProductResponse` using stream API
- Returns list of responses

**delete():**
```java
public void delete(Long id) {
    Product product = productRepository.findById(id)
        .orElseThrow(ProductExceptionSupplier.productNotFound(id));
    productRepository.deleteById(product.getId());
}
```
- Verifies product exists before deletion
- Deletes product by ID

---

### 5. Repository Layer (Data Access)

**File:** `ProductRepository.java`

**Annotation:** `@Repository` - Marks as a Spring repository component

**Interface:**
```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
}
```

**Explanation:**
- Extends `JpaRepository<Product, Long>`
  - First parameter: Entity type (`Product`)
  - Second parameter: Primary key type (`Long`)
- **No implementation needed!** Spring Data JPA provides:
  - `save(Product)` - Save or update entity
  - `findById(Long)` - Find by ID (returns `Optional<Product>`)
  - `findAll()` - Find all entities
  - `deleteById(Long)` - Delete by ID
  - And many more methods automatically

**How it works:**
- Spring creates a proxy implementation at runtime
- Methods are implemented based on method names and return types
- Uses Hibernate under the hood to execute SQL queries

---

### 6. Support Layer

#### ProductMapper.java

**Annotation:** `@Component` - Marks as a Spring component for dependency injection

**Purpose:** Converts between different object types

**Methods:**
- `toProduct(ProductRequest)` - Converts request DTO to entity
- `toProduct(Product, UpdateProductRequest)` - Updates entity from request
- `toProductResponse(Product)` - Converts entity to response DTO

**Why use a mapper?**
- Separates API layer from domain layer
- Allows independent evolution of DTOs and entities
- Centralizes conversion logic

#### ProductNotFoundException.java

**Purpose:** Custom exception for when a product is not found

**Usage:** Thrown when operations are attempted on non-existent products

#### ProductExceptionSupplier.java

**Purpose:** Provides exception suppliers for use with `Optional.orElseThrow()`

**Code:**
```java
public static Supplier<ProductNotFoundException> productNotFound(Long id) {
    return () -> new ProductNotFoundException(id);
}
```

**Usage:**
```java
productRepository.findById(id)
    .orElseThrow(ProductExceptionSupplier.productNotFound(id));
```

#### ProductExceptionAdvisor.java

**Annotation:** `@ControllerAdvice` - Global exception handler for all controllers

**Purpose:** Centralized exception handling

**Code:**
```java
@ExceptionHandler(ProductNotFoundException.class)
@ResponseStatus(HttpStatus.NOT_FOUND)
@ResponseBody
public ErrorMessageResponse productNotFound(Exception e) {
    LOG.error(e.getMessage(), e);
    return new ErrorMessageResponse(e.getLocalizedMessage());
}
```

**How it works:**
- Catches `ProductNotFoundException` from any controller
- Returns 404 status code
- Returns error message in JSON format
- Logs the error for debugging

---

### 7. Application Configuration

**File:** `application.properties`

**Configuration:**
```properties
spring.application.name=firstrestapispring
spring.h2.console.enabled=true
spring.h2.console.path=/console/
spring.datasource.url=jdbc:h2:mem:testdb
logging.level.org.hibernate.SQL=DEBUG
```

**Explanation:**
- `spring.h2.console.enabled=true` - Enables H2 web console
- `spring.h2.console.path=/console/` - Sets console URL path
- `spring.datasource.url=jdbc:h2:mem:testdb` - Configures in-memory H2 database
- `logging.level.org.hibernate.SQL=DEBUG` - Logs all SQL queries to console

---

### 8. Main Application Class

**File:** `FirstrestapispringApplication.java`

**Annotations:**
- `@SpringBootApplication` - Combines:
  - `@Configuration` - Marks as configuration class
  - `@EnableAutoConfiguration` - Enables Spring Boot auto-configuration
  - `@ComponentScan` - Scans for Spring components
- `@OpenAPIDefinition` - Configures Swagger/OpenAPI documentation

**Purpose:**
- Entry point of the application
- Starts the Spring Boot application context
- Scans and initializes all Spring components

---

## STEREOTYPE ANNOTATIONS USED

The project demonstrates the use of Spring stereotype annotations:

1. **@RestController** - `ProductController`
   - Combines `@Controller` and `@ResponseBody`
   - Used for REST API endpoints

2. **@Service** - `ProductService`
   - Marks business logic layer
   - Indicates service component

3. **@Repository** - `ProductRepository`
   - Marks data access layer
   - Provides exception translation

4. **@Component** - `ProductMapper`
   - Generic Spring component
   - Used for utility classes

5. **@ControllerAdvice** - `ProductExceptionAdvisor`
   - Global exception handling
   - Applies to all controllers

---

## HTTP STATUS CODES

The application uses appropriate HTTP status codes:

- **200 OK** - Successful GET, PUT requests
- **201 Created** - Successful POST request (resource created)
- **204 No Content** - Successful DELETE request (no response body)
- **404 Not Found** - Resource not found (e.g., product doesn't exist)

---

## ERROR HANDLING

The application implements proper error handling:

1. **ProductNotFoundException** - Custom exception for missing products
2. **ProductExceptionAdvisor** - Global handler that:
   - Catches exceptions
   - Returns appropriate HTTP status codes
   - Provides error messages in JSON format
   - Logs errors for debugging

**Example Error Response:**
```json
{
  "message": "Product with id=999 not found"
}
```

---

## DATABASE QUERIES

### View All Products
```sql
SELECT * FROM products;
```

### View Product by ID
```sql
SELECT * FROM products WHERE id = 1;
```

### Count Products
```sql
SELECT COUNT(*) FROM products;
```

### View Table Structure
```sql
DESCRIBE products;
```

---

## TESTING CHECKLIST

Use this checklist to verify all functionality:

- [ ] Application starts without errors
- [ ] H2 console is accessible at `http://localhost:8080/console/`
- [ ] Swagger UI is accessible at `http://localhost:8080/swagger-ui.html`
- [ ] POST creates a new product (201 Created)
- [ ] GET returns all products (200 OK)
- [ ] GET by ID returns single product (200 OK)
- [ ] PUT updates existing product (200 OK)
- [ ] DELETE removes product (204 No Content)
- [ ] GET non-existent product returns 404
- [ ] DELETE non-existent product returns 404
- [ ] Database shows correct data after operations
- [ ] SQL queries work in H2 console

---

## TROUBLESHOOTING

### Application Won't Start

1. **Check Java Version:**
   ```bash
   java -version
   ```
   Should be Java 21 or compatible

2. **Check Port 8080:**
   - Ensure port 8080 is not in use
   - Change port in `application.properties` if needed:
     ```properties
     server.port=8081
     ```

3. **Maven Dependencies:**
   - Right-click `pom.xml` → Maven → Reload Project
   - Check for dependency download errors

### Database Not Accessible

1. **Check H2 Console URL:**
   - Should be: `http://localhost:8080/console/`
   - Note the trailing slash

2. **Check JDBC URL:**
   - Use: `jdbc:h2:mem:testdb`
   - Not: `jdbc:h2:file:~/testdb`

### Endpoints Not Working

1. **Check Application is Running:**
   - Look for "Started FirstrestapispringApplication" in console

2. **Check Base URL:**
   - Use: `http://localhost:8080/api/v1/products`
   - Not: `http://localhost:8080/products`

3. **Check Request Format:**
   - Ensure `Content-Type: application/json` header is set
   - Verify JSON syntax is correct

---

## ADDITIONAL RESOURCES

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA Documentation](https://spring.io/projects/spring-data-jpa)
- [H2 Database Documentation](https://www.h2database.com/html/main.html)
- [REST API Best Practices](https://restfulapi.net/)

---

## AUTHOR

**Student:** Assil Sediri 73476 <br>
**Email:** asediri1@stu.vistula.edu.pl<br>
**Course:** Java Programming <br>
**Institution:** Akademia Finansów i Biznesu Vistula  <br>
**Instructor:** mgr inż. Dominik Bielecki  <br>
**Email:** d.bielecki@vistula.edu.pl

---

## LICENSE

This project is created for educational purposes as part of the Spring Framework course at Vistula University.

---

## CONCLUSION

This REST API application demonstrates:

✅ Spring Boot project setup  
✅ Layered architecture implementation  
✅ REST API endpoint creation  
✅ Database integration with H2 and JPA  
✅ Exception handling  
✅ Request/Response DTOs  
✅ Service and Repository patterns  
✅ API documentation with Swagger  
✅ Testing with Postman and Swagger UI  

The application is fully functional and ready for demonstration and testing.
