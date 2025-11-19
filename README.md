# Calculator REST API

A Spring Boot-based REST calculator application that provides both basic and scientific mathematical operations through HTTP endpoints.

## Features

### Basic Operations
- **Addition** - Add two numbers
- **Subtraction** - Subtract two numbers
- **Multiplication** - Multiply two numbers
- **Division** - Divide two numbers (with zero division protection)

### Scientific Operations
- **Square** - Calculate the square of a number
- **Factorial** - Calculate factorial of a number
- **Prime Check** - Check if a number is prime

## Technology Stack

- **Java 11**
- **Spring Boot 2.2.0**
- **Maven** - Build tool and dependency management
- **Swagger/OpenAPI** - API documentation
- **JUnit 5** - Testing framework

## Project Structure
calculator/

├── src/

│ ├── main/

│ │ ├── java/com/example/calculator/

│ │ │ ├── basic/

│ │ │ │ └── BasicController.java

│ │ │ ├── scientific/

│ │ │ │ ├── ScientificController.java

│ │ │ │ └── ScientificCalculatorService.java

│ │ │ ├── config/

│ │ │ │ ├── CalculatorResponseEntityExceptionHandler.java

│ │ │ │ └── SwaggerConfig.java

│ │ │ ├── model/

│ │ │ │ ├── ApiResult.java

│ │ │ │ └── ResultBuilder.java

│ │ │ └── CalculatorApplication.java

│ │ └── resources/

│ │ └── application.properties

│ └── test/

│ └── java/com/example/calculator/

│ ├── CalculatorApplicationTests.java

│ └── ScientificCalculatorServiceTest.java

├── .mvn/

├── mvnw

├── mvnw.cmd

├── pom.xml

└── .gitignore


## API Endpoints

### Basic Calculator Endpoints

| Method | Endpoint | Parameters | Description |
|--------|----------|------------|-------------|
| GET | `/calculator/basic/add` | `augend`, `addend` | Add two numbers |
| GET | `/calculator/basic/subtract` | `minuent`, `subtrahend` | Subtract two numbers |
| GET | `/calculator/basic/multiply` | `multiplier`, `multiplicand` | Multiply two numbers |
| GET | `/calculator/basic/divide` | `dividend`, `divisor` | Divide two numbers |

### Scientific Calculator Endpoints

| Method | Endpoint | Path Variable | Description |
|--------|----------|---------------|-------------|
| GET | `/calculator/scientific/square/{factor}` | `factor` | Calculate square of a number |
| GET | `/calculator/scientific/factorial/{number}` | `number` | Calculate factorial of a number |
| GET | `/calculator/scientific/prime/{number}` | `number` | Check if number is prime |

## Response Format

The API returns responses in the following JSON format:

**Success Response:**
```json
{
  "result": "42"
}
```
## Error Response:
```json
{
  "error": "Error message description"
}
```
## Getting Started
### Prerequisites
Java 11 or higher
Maven 3.6+ (or use the included Maven Wrapper)

## Installation & Running

1. Clone the repository
```bash
git clone <repository-url>
cd calculator
```

2. Build the application
```bash
./mvnw clean package
```

3. Run the application
```bash
./mvnw spring-boot:run
```

Or using the JAR file:
```bash
java -jar target/calculator-0.0.1-SNAPSHOT.jar
```

4. Access the application
Application: http://localhost:8080/calculator
Swagger UI: http://localhost:8080/calculator/swagger-ui.html

## Usage Examples

### Basic Operations
```bash
# Addition
curl "http://localhost:8080/calculator/basic/add?augend=10&addend=5"

# Subtraction
curl "http://localhost:8080/calculator/basic/subtract?minuent=10&subtrahend=5"

# Multiplication
curl "http://localhost:8080/calculator/basic/multiply?multiplier=10&multiplicand=5"

# Division
curl "http://localhost:8080/calculator/basic/divide?dividend=10&divisor=5"
```

### Scientific Operations
```bash
# Square
curl "http://localhost:8080/calculator/scientific/square/5"

# Factorial
curl "http://localhost:8080/calculator/scientific/factorial/5"

# Prime Check
curl "http://localhost:8080/calculator/scientific/prime/17"
```

## Testing
Run the test suite with:
```bash
./mvnw test
```

## Configuration
The application can be configured through 
src/main/resources/application.properties:

```properties
server.servlet.context-path=/calculator
spring.jackson.default-property-inclusion=non_null
```
## Error Handling
Type Mismatch: Returns error when parameters are not numeric
Missing Parameters: Returns error when required parameters are missing
Division by Zero: Returns error when attempting division by zero
Negative Factorial: Returns error when calculating factorial of negative numbers

## Development
Using Maven Wrapper
The project includes Maven Wrapper, so you don't need Maven installed locally:
Linux/Mac: ./mvnw [command]
Windows: mvnw.cmd [command]

## IDE Support
The project includes configuration files for:
IntelliJ IDEA
Eclipse STS
NetBeans
VS Code

## License
This project is licensed under the Apache License 2.0 - see the LICENSE file for details.
#

