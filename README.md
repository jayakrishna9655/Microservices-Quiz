# Microservices Quiz Platform

A quiz back end split into four Spring Boot services. It creates quizzes from a question bank, serves them without the correct answers, and scores them on the server.

I built this personal project to learn how microservices find each other, call each other and work with separate databases. **This repository contains the quiz service.** The other services have their own folders and repositories, listed below.

## Services

| Service | Port | What it does | Database | Code |
|---|---|---|---|---|
| Service registry | 8761 | Eureka server that keeps the list of running services | none | Not published yet |
| API gateway | 8765 | Single entry point; routes requests by path | none | [Microservice-API-GATEWAY](https://github.com/jayakrishna9655/Microservice-API-GATEWAY) |
| **Quiz service** | 8082 | Creates quizzes and stores the title and question IDs | `microQuizdb` | This repository |
| Question service | 8081 | Owns the questions and answers, and calculates the score | `microQuestiondb` | [Microservices-QuetionService](https://github.com/jayakrishna9655/Microservices-QuetionService) |

**Built with:** Java 17, Spring Boot 4.1, Spring Cloud (Gateway, Eureka, OpenFeign), Spring Data JPA, Hibernate, MySQL and Maven.

## How it works

```mermaid
flowchart LR
    C[Client or Postman] --> G[API gateway :8765]
    G --> Q[Quiz service :8082]
    G --> S[Question service :8081]
    Q -- OpenFeign --> S
    Q --> DB1[(microQuizdb)]
    S --> DB2[(microQuestiondb)]
    G -. finds services .-> E[Eureka :8761]
    Q -. registers .-> E
    S -. registers .-> E
```

**Creating a quiz**

1. The client sends a category, a title and the number of questions to the gateway.
2. The gateway finds the quiz service through Eureka and forwards the request.
3. The quiz service asks the question service for random question IDs, using OpenFeign.
4. The quiz service saves the title and the IDs in its own database and returns `201 Created`.

## Design decisions

- **One database per service.** The quiz service stores only question IDs, so it never reads the question tables. The cost is an extra network call.
- **Answers stay out of the quiz response.** The question service returns a `QuestionWrapper` DTO that has no correct answer field.
- **Scoring happens in the question service,** because it owns the correct answers.

## API

Send these requests to the gateway at `http://localhost:8765`.

| Method | Path | What it does |
|---|---|---|
| `POST` | `/quiz/create` | Create a quiz |
| `GET` | `/quiz/get/{id}` | Get the questions, without the answers |
| `POST` | `/quiz/submit/{id}` | Submit answers and get the score |

```bash
# Create a quiz
curl -X POST http://localhost:8765/quiz/create \
  -H "Content-Type: application/json" \
  -d '{"categoryName": "Java", "numQuestions": 2, "title": "My Java Quiz"}'

# Get the questions (use the ID from the quiz table)
curl http://localhost:8765/quiz/get/1

# Submit answers; the response is the number of correct answers
curl -X POST http://localhost:8765/quiz/submit/1 \
  -H "Content-Type: application/json" \
  -d '[{"id": 3, "response": "extends"}, {"id": 1, "response": "Java Virtual Machine"}]'
```

## Run it

You need Java 17 and MySQL. You also need a Eureka server on port 8761, because the registry is not published yet.

1. Create the databases. Hibernate creates the tables.

   ```sql
   CREATE DATABASE microQuizdb;
   CREATE DATABASE microQuestiondb;
   ```

2. Set your MySQL username and password in each service's `application.properties`.
3. Check that the question service uses port `8081` and has `eureka.client.service-url.defaultZone=http://localhost:8761/eureka/`.
4. Start the services in this order: registry, question service, quiz service, gateway. In each folder, run:

   ```bash
   ./mvnw spring-boot:run
   ```

5. Open `http://localhost:8761` to see the registered services, then add a few questions with `POST /question/add` before you create a quiz.

## Known limitations

- There is no login yet. `/question/allQuestions` and `/question/category/{category}` return the correct answers, so they need an admin role before real use.
- If the question service is down, the client gets a `500` error. A timeout and a circuit breaker would handle this better.
- Scoring loads each question with a separate query. `findAllById` would load them in one.
- The only automated test checks that the application starts.
