# Quiz Microservices

A quiz application built with **Java, Spring Boot, Spring Cloud, MySQL, and React**. The backend separates question management and quiz creation/scoring into services, uses Eureka for service discovery, and includes an API gateway and a Vite-powered web interface.

## Features

- Create, browse, and categorize multiple-choice questions.
- Generate quizzes from questions in a selected category.
- Retrieve a quiz and submit answers for scoring.
- Discover backend services through Netflix Eureka and call the question service from the quiz service with OpenFeign.
- Explore a React web interface for the quiz experience and question management.

## Architecture

```mermaid
flowchart LR
    UI[React + Vite frontend] --> GW[Spring Cloud API Gateway]
    GW --> QS[Question service]
    QUIZ[Quiz service] -->|OpenFeign| QS
    QS --> QDB[(MySQL: quizservice)]
    QUIZ --> ZDB[(MySQL: quizdb)]
    GW -. service discovery .-> E[Eureka registry]
    QS -. register .-> E
    QUIZ -. register .-> E
```

| Component | Purpose | Default address |
|---|---|---|
| Service registry | Eureka service discovery | `http://localhost:8761` |
| API gateway | Gateway; currently routes question-service requests | `http://localhost:8765` |
| Question service | Question CRUD, category lookup, quiz question selection, and scoring | `http://localhost:8094` |
| Quiz service | Quiz creation, retrieval, and submission | Configure a unique port (see setup) |
| Auth service | Spring Boot service scaffold | Not configured as a working authentication API |
| Web frontend | React single-page application served by Vite | `http://localhost:5173` |

## Technology stack

- **Backend:** Java 25, Spring Boot 4, Spring Cloud, Spring MVC, Spring Data JPA
- **Microservices:** Netflix Eureka, Spring Cloud Gateway (Web MVC), OpenFeign, Spring Cloud LoadBalancer
- **Database:** MySQL
- **Frontend:** React 19, React Router, Vite

## Getting started

### Prerequisites

- JDK 25
- MySQL
- Node.js 20.19+ or 22.12+
- npm

### Configure MySQL

Create the databases used by the question and quiz services:

```sql
CREATE DATABASE quizservice;
CREATE DATABASE quizdb;
```

Update the datasource URL, username, and password in:

- `Backend/question-service/src/main/resources/application.properties`
- `Backend/quiz-service/src/main/resources/application.properties`

The checked-in configuration uses the local MySQL user `root` with password `root`; change these values to match your local setup. The question and quiz services both currently specify port `8094`. Set a different `server.port` for one service (for example, `8095` for the quiz service) before starting both.

### Start the backend

Open a separate terminal for each service and run its Maven wrapper from that service's directory. Start Eureka first, then the question and quiz services, and finally the gateway:

```bash
# Terminal 1
cd Backend/service-registry && ./mvnw spring-boot:run
# Terminal 2
cd Backend/question-service && ./mvnw spring-boot:run
# Terminal 3
cd Backend/quiz-service && ./mvnw spring-boot:run
# Terminal 4
cd Backend/api-gateway && ./mvnw spring-boot:run
```

Before starting the quiz service, configure its unique port as described above. The Maven wrapper downloads the required Maven distribution on its first run.

### Start the frontend

```bash
cd Frontend/Quiz-App
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). To create a production build, run `npm run build`; to run the frontend linter, run `npm run lint`.

## Backend API

The question service exposes these endpoints:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/question/all` | List questions |
| `GET` | `/question/category/{category}` | Find questions by category |
| `POST` | `/question/add` | Add a question |
| `GET` | `/question/generate?categoryName={category}&numQuestions={count}` | Select question IDs for a quiz |
| `POST` | `/question/getQuestions` | Retrieve question details for a list of IDs |
| `POST` | `/question/getScore` | Score a list of submitted responses |

The quiz service exposes:

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/quiz/create` | Create a quiz from a category, question count, and title |
| `GET` | `/quiz/get/{id}` | Retrieve a quiz's questions |
| `POST` | `/quiz/submit/{id}` | Submit responses and get a score |

The gateway currently has a question-service route under `/question-service/**`; the quiz endpoints are not routed through the gateway.

## Project structure

```text
Backend/
  api-gateway/       Spring Cloud API gateway
  auth-service/      Authentication service scaffold
  question-service/  Question API and persistence
  quiz-service/      Quiz API and question-service client
  service-registry/  Eureka service registry
Frontend/
  Quiz-App/          React and Vite application
```

## Current integration status

The backend services and frontend are at different stages of integration. The frontend's existing API calls target `localhost:8091`, while the checked-in backend configuration uses `8094` for the question service and `8765` for the gateway. Update the frontend API URLs (and ensure the gateway has the required routes) before using it against the local backend. The login and signup pages are UI only; authentication endpoints are not implemented yet.
