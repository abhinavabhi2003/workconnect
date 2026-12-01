WorkConnect – Full Stack Job & Service Marketplace

Connecting Customers with Skilled Workers Through a Smart Digital Platform.

WorkConnect is a full-stack web application designed to bridge the gap between customers looking for services and skilled workers offering their expertise. The platform provides a centralized environment where customers can post jobs, workers can discover opportunities, submit applications, and manage their work progress.

Our goal is to make finding services and hiring skilled professionals easier, faster, and more reliable.

 Key Features

 User Authentication

- User registration and login.
- JWT-based authentication.
- Role-based access for Customers and Workers.
- Secure API access.

 Customer Module

- Register and manage customer accounts.
- Post service requirements and job opportunities.
- View available workers.
- Review job applications.
- Track job progress and status.

 Worker Module

- Create and manage worker profiles.
- Explore available job opportunities.
- Apply for jobs.
- Track application status.
- Manage ongoing work.

 Job Management

- Create and manage job postings.
- Job application management.
- Track job status and progress.
- Customer-worker interaction workflow.

 Technology Stack

Category| Technologies
Frontend| React.js, JavaScript
Backend| Java, Spring Boot
Security| Spring Security, JWT
Database| SQL / Relational Database
Build Tool| Maven
API| REST API
Version Control| Git & GitHub

 Project Architecture

The application follows a full-stack architecture:

Frontend (React.js)
↓ REST API Requests
Backend (Java Spring Boot)
↓
Controllers → Services → Repositories
↓
Database

 Backend Structure

backend/
├── src/
│   └── main/
│       ├── java/com/workconnect/backend/
│       │   ├── controllers/
│       │   ├── dto/
│       │   ├── entities/
│       │   ├── repositories/
│       │   ├── security/
│       │   └── config/
│       └── resources/
│           └── application.properties
├── pom.xml
└── README.md

 Getting Started

Prerequisites

- Java JDK
- Maven
- Node.js and npm
- SQL Database
- Git

1. Clone the Repository

git clone https://github.com/Genesisdoss/workconnect

2. Backend Setup

Navigate to the backend directory:

cd backend

Configure your database credentials in "application.properties".

Run the Spring Boot application:

mvn clean spring-boot:run

3. Frontend Setup

Navigate to the frontend directory:

cd frontend

Install dependencies:

npm install

Start the development server:

npm run dev

 Security

- JWT-based authentication.
- Role-based authorization.
- Protected REST API endpoints.
- Secure user authentication workflow.

 Project Objectives

- Simplify the process of finding skilled professionals.
- Provide workers with accessible job opportunities.
- Improve transparency in job applications and progress tracking.
- Build a scalable full-stack service marketplace.

 Future Enhancements

- Real-time chat between customers and workers.
- Online payment integration.
- Worker ratings and reviews.
- Advanced job search and filtering.
- Real-time notifications.
- AI-powered worker recommendations.

 Development

WorkConnect is developed as a collaborative full-stack development project, combining modern frontend technologies with Java Spring Boot backend development.

 License

This project is developed for educational and portfolio purposes.

---

WorkConnect – Connecting People, Creating Opportunities. 
