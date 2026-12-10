# Java and PostgreSQL Connection Exercise

This project is a practical integration exercise between **Java** and **PostgreSQL** using core technologies only:

- **Java 17**
- **JDBC** (`java.sql`)
- **PostgreSQL JDBC Driver**
- **Maven**

The goal is to learn how to open a database connection, execute SQL queries, and organize data access without frameworks such as Spring or Hibernate.

> This is not a REST API, a web application, or a Spring project. It is a simple Java program executed from a `main` method.

## What This Project Does

The application creates a customer object in memory and uses the **DAO (Data Access Object)** pattern to store it in PostgreSQL.

In the current execution flow:

1. The program starts in `Main`.
2. A `Costumer` instance is created with a name and email address.
3. `CostumerDAOImpl` receives the object.
4. `ConnectionFactory` loads database credentials from `database.properties`.
5. JDBC opens a connection to PostgreSQL.
6. The application executes an `INSERT` on the `clientes` table.
7. The connection, prepared statement, and result set resources are automatically closed.

## Technologies and Concepts Used

| Resource | Purpose in the project |
| --- | --- |
| JDBC | Direct communication with PostgreSQL |
| `DriverManager` | Creates the database connection |
| `PreparedStatement` | Executes parameterized SQL safely |
| `ResultSet` | Reads data returned by the database |
| `Properties` | Loads credentials from a configuration file |
| DAO | Separates application logic from data access |
| Custom exceptions | Represents domain-specific and infrastructure errors |

## Project Structure

```text
src/main/java/com/connecting
├── application
│   └── Main.java                 # Application entry point
├── config
│   └── ConnectionFactory.java    # Loads configuration and opens connections
├── dao
│   ├── CostumerDAO.java          # Data operations contract
│   └── CostumerDAOImpl.java      # JDBC implementation
├── model
│   └── Costumer.java             # Customer entity
└── shared
    ├── connection                # Connection-related exceptions
    ├── dao                       # DAO-related exceptions
    └── model                     # Model validation exceptions
```

## Available Operations

The `CostumerDAO` interface defines three operations:

- `save(Costumer costumer)` — Creates a customer.
- `findById(int id)` — Finds a customer by ID.
- `update(Costumer costumer)` — Updates an existing customer's name and email.

### SQL Used by the Project

```sql
INSERT INTO clientes (nome, email)
VALUES (?, ?);

SELECT id, nome, email
FROM clientes
WHERE id = ?;

UPDATE clientes
SET nome = ?, email = ?
WHERE id = ?;
```

## Prerequisites

Make sure the following tools are installed:

- JDK 17 or later
- Maven
- PostgreSQL
- An existing PostgreSQL database

## Configuration

### 1. Create the Table

Connect to PostgreSQL and execute:

```sql
CREATE TABLE IF NOT EXISTS clientes (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

### 2. Configure the Connection

Create the following file:

```text
src/main/resources/database.properties
```

Use `database.properties.example` as a template:

```properties
db.url=jdbc:postgresql://localhost:5432/database_name
db.username=your_username
db.password=your_password
```

The `database.properties` file is ignored by Git, so credentials are not included in version control.

## Running the Project

Compile the project with Maven:

```bash
mvn clean compile
```

Then run the main class with the PostgreSQL JDBC driver on the classpath:

```bash
java -cp "target/classes:$HOME/.m2/repository/org/postgresql/postgresql/42.7.14/postgresql-42.7.14.jar" \
  com.connecting.application.Main
```

When the configuration is valid, the program attempts to insert the customer defined in `Main` into the `clientes` table.

## Application Flow

```mermaid
flowchart LR
    A[Main] --> B[CostumerDAO]
    B --> C[CostumerDAOImpl]
    C --> D[ConnectionFactory]
    D --> E[database.properties]
    D --> F[PostgreSQL]
    C --> G[PreparedStatement]
    G --> F
```

## Validation and Error Handling

The `Costumer` entity validates that the name and email are neither null nor blank.

The project also includes custom exceptions for situations such as:

- Configuration file not found;
- Connection credentials not loaded;
- Customer could not be saved;
- Email already registered;
- Customer not found;
- Customer could not be retrieved by ID.