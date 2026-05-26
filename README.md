# Task Management REST API

A production-ready RESTful API for managing tasks built with Spring Boot, MySQL, and Docker.

## 🚀 Tech Stack

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Data JPA**
- **MySQL 8**
- **Docker & Docker Compose**
- **Maven**
- **Lombok**

## 📁 Project Structure

```
taskmanager/
├── src/
│   └── main/
│       ├── java/com/mayur/taskmanager/
│       │   ├── TaskmanagerApplication.java
│       │   ├── controller/
│       │   │   └── TaskController.java
│       │   ├── service/
│       │   │   ├── TaskService.java
│       │   │   └── TaskServiceImpl.java
│       │   ├── repository/
│       │   │   └── TaskRepository.java
│       │   ├── entity/
│       │   │   └── Task.java
│       │   └── exception/
│       │       ├── ResourceNotFoundException.java
│       │       └── GlobalExceptionHandler.java
│       └── resources/
│           └── application.properties
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## 🏗️ Architecture

The project follows a **layered architecture** pattern:

- **Controller Layer**: Handles HTTP requests and responses
- **Service Layer**: Contains business logic
- **Repository Layer**: Data access using Spring Data JPA
- **Entity Layer**: JPA entities representing database tables
- **Exception Layer**: Custom exception handling

## 📋 Features

- ✅ Complete CRUD operations for tasks
- ✅ RESTful API design
- ✅ Proper HTTP status codes
- ✅ Custom exception handling
- ✅ MySQL database integration
- ✅ Docker containerization
- ✅ Docker Compose orchestration
- ✅ Production-ready configuration

## 🗄️ Database Schema

**Task Entity:**
- `id` (Long) - Primary Key, Auto-generated
- `title` (String) - Task title (Required)
- `description` (String) - Task description (Max 1000 chars)
- `completed` (Boolean) - Task completion status (Default: false)

## 🔌 API Endpoints

| Method | Endpoint | Description | Status Code |
|--------|----------|-------------|-------------|
| POST | `/tasks` | Create a new task | 201 Created |
| GET | `/tasks` | Get all tasks | 200 OK |
| GET | `/tasks/{id}` | Get task by ID | 200 OK |
| PUT | `/tasks/{id}` | Update task | 200 OK |
| DELETE | `/tasks/{id}` | Delete task | 204 No Content |

## 🚀 Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6+
- Docker & Docker Compose
- Postman (for API testing)

### Option 1: Run with Docker Compose (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd taskmanager
   ```

2. **Build and start all services**
   ```bash
   docker-compose up --build
   ```

3. **Access the application**
   - API Base URL: `http://localhost:8080`
   - MySQL: `localhost:3306`

4. **Stop the services**
   ```bash
   docker-compose down
   ```

### Option 2: Run Locally

1. **Start MySQL with Docker**
   ```bash
   docker run --name taskmanager-mysql \
     -e MYSQL_ROOT_PASSWORD=root \
     -e MYSQL_DATABASE=taskdb \
     -p 3306:3306 \
     -d mysql:8
   ```

2. **Build the application**
   ```bash
   mvn clean package
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```
   
   Or run the JAR directly:
   ```bash
   java -jar target/taskmanager-1.0.0.jar
   ```

## 📝 API Usage Examples

### 1. Create a Task

**Request:**
```bash
POST http://localhost:8080/tasks
Content-Type: application/json

{
    "title": "Complete Spring Boot Project",
    "description": "Build a task management REST API",
    "completed": false
}
```

**Response:** `201 Created`
```json
{
    "id": 1,
    "title": "Complete Spring Boot Project",
    "description": "Build a task management REST API",
    "completed": false
}
```

### 2. Get All Tasks

**Request:**
```bash
GET http://localhost:8080/tasks
```

**Response:** `200 OK`
```json
[
    {
        "id": 1,
        "title": "Complete Spring Boot Project",
        "description": "Build a task management REST API",
        "completed": false
    },
    {
        "id": 2,
        "title": "Learn Docker",
        "description": "Understand containerization",
        "completed": true
    }
]
```

### 3. Get Task by ID

**Request:**
```bash
GET http://localhost:8080/tasks/1
```

**Response:** `200 OK`
```json
{
    "id": 1,
    "title": "Complete Spring Boot Project",
    "description": "Build a task management REST API",
    "completed": false
}
```

### 4. Update a Task

**Request:**
```bash
PUT http://localhost:8080/tasks/1
Content-Type: application/json

{
    "title": "Complete Spring Boot Project",
    "description": "Build a task management REST API with MySQL",
    "completed": true
}
```

**Response:** `200 OK`
```json
{
    "id": 1,
    "title": "Complete Spring Boot Project",
    "description": "Build a task management REST API with MySQL",
    "completed": true
}
```

### 5. Delete a Task

**Request:**
```bash
DELETE http://localhost:8080/tasks/1
```

**Response:** `204 No Content`

### 6. Error Handling Example

**Request:**
```bash
GET http://localhost:8080/tasks/999
```

**Response:** `404 Not Found`
```json
{
    "timestamp": "2026-05-26T10:30:00",
    "status": 404,
    "error": "Not Found",
    "message": "Task not found with id: 999"
}
```

## 🧪 Testing with Postman

1. Import the API endpoints into Postman
2. Set base URL: `http://localhost:8080`
3. Test each endpoint with the examples provided above
4. Check `postman-examples.txt` for detailed request/response examples

## 🐳 Docker Commands

### Using Docker Compose

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Remove volumes
docker-compose down -v
```

### Using Docker Manually

```bash
# Build image
docker build -t taskmanager-app .

# Create network
docker network create taskmanager-network

# Run MySQL
docker run --name taskmanager-mysql \
  --network taskmanager-network \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=taskdb \
  -p 3306:3306 \
  -d mysql:8

# Run application
docker run --name taskmanager-app \
  --network taskmanager-network \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://taskmanager-mysql:3306/taskdb \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=root \
  -p 8080:8080 \
  -d taskmanager-app
```

## ⚙️ Configuration

### application.properties

```properties
# Application Name
spring.application.name=taskmanager

# Database Configuration
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:mysql://localhost:3306/taskdb}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:root}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:root}

# JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

# Server Configuration
server.port=8080
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://localhost:3306/taskdb` | Database URL |
| `SPRING_DATASOURCE_USERNAME` | `root` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | `root` | Database password |

## 🛠️ Development

### Build the Project

```bash
mvn clean install
```

### Run Tests

```bash
mvn test
```

### Package the Application

```bash
mvn clean package
```

The JAR file will be created in `target/taskmanager-1.0.0.jar`

## 📦 Dependencies

- **spring-boot-starter-web**: REST API support
- **spring-boot-starter-data-jpa**: JPA and Hibernate
- **mysql-connector-j**: MySQL driver
- **lombok**: Reduce boilerplate code
- **spring-boot-starter-test**: Testing support

## 🔒 Best Practices Implemented

- ✅ Layered architecture (Controller → Service → Repository)
- ✅ Dependency injection with constructor injection
- ✅ Global exception handling
- ✅ RESTful API conventions
- ✅ Proper HTTP status codes
- ✅ Environment-based configuration
- ✅ Docker containerization
- ✅ Clean code with Lombok
- ✅ JPA entity relationships
- ✅ Service interface abstraction

## 🚧 Future Enhancements

- [ ] Add authentication and authorization (Spring Security)
- [ ] Implement pagination and sorting
- [ ] Add input validation with Bean Validation
- [ ] Implement search and filter functionality
- [ ] Add unit and integration tests
- [ ] API documentation with Swagger/OpenAPI
- [ ] Add logging with SLF4J
- [ ] Implement caching with Redis
- [ ] Add CI/CD pipeline
- [ ] Deploy to cloud (AWS/Azure/GCP)

## 📄 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

**Mayur**

---

**Note:** This is a learning project designed for internship interviews and portfolio purposes. It demonstrates production-ready Spring Boot development practices.
