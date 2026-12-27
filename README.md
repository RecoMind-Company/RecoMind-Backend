<div align="center">

# RecoMind · Backend

**AI-powered decision support platform that analyzes company data, generates improvement plans and turns approved plans into role-based tasks.**

![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

![xUnit](https://img.shields.io/badge/Tests-xUnit_%2B_Moq-5C2D91?style=flat-square)

🎓 Graduation Project · Mansoura University · Grade: **Excellent**

</div>

---

## Overview

Companies collect a lot of data, but turning it into decisions, and decisions into actual work, is hard. **RecoMind** connects to a company’s own database, lets its people ask questions in plain language, generates AI analysis reports and improvement plans, and turns approved plans into tasks that teams can follow up on.

This repository is the **backend** that powers both client apps:

```mermaid
flowchart TD
    Emp([👤 Employees]) --> Web[🖥️ Web App]
    Lead([👥 Admins & Team Leaders]) --> Mobile[📱 Mobile App]
    Web -->|REST| Backend
    Mobile -->|REST| Backend
    subgraph Backend[RecoMind Backend]
        Services[13 Microservices]
    end
```

The system has four roles (**Admin, Manager, Team Leader, Employee**), and every company’s data is isolated from the others.

## How It Works

1. **Company setup:** the admin creates an account, registers the company and subscribes to a plan.
2. **Invitations:** admins, managers and team leaders invite people by email with a specific role. An invitation is checked at login for non-admin users, and expires after 7 days if it isn’t accepted (scheduled with Hangfire).
3. **Teams:** members are organized into teams that reflect the company’s departments.
4. **Data connection:** the company’s database credentials are stored with the password encrypted, and database tables are mapped to each department so the AI works on the relevant data.
5. **Ask and analyze:** users ask questions in natural language, and the chatbot returns answers along with the generated SQL and keeps the chat history. AI analysis reports can also be generated for teams.
6. **Planning:** improvement plans are generated and reviewed through validation reports (*Under Review, Draft, Rejected, Accepted*) before being approved.
7. **Execution:** approved plans become tasks assigned to users, each with a priority and a status (*To Do, In Progress, Completed, Blocked, Overdue*).
8. **Collaboration:** team members comment on plans in real time and get notified in the app and on mobile.

## Services

13 services, each owning its own database. Click a name for its full documentation.

| Service | Responsibility |
|---|---|
| [Authentication](Microservices/AuthenticationService/README.md) | Users, roles and JWT issuance |
| [Company](Microservices/CompanyService/README.md) | Company profiles |
| [Subscription](Microservices/SubscriptionService/README.md) | Plans and billing cycles |
| [Invitation](Microservices/InvitationService/README.md) | Employee invitations |
| [Team](Microservices/TeamService/README.md) | Teams and membership |
| [DatabaseSetting](Microservices/DatabaseSettingService/README.md) | Encrypted client database credentials |
| [Mapping](Microservices/MappingService/README.md) | Maps database tables to departments (PostgreSQL) |
| [Chatbot](Microservices/chatbotservice/README.md) | Natural language questions and chat history |
| [Report](Microservices/ReportService/README.md) | AI analysis reports |
| [Plan](Microservices/PlaneService/README.md) | Operational plans |
| [Task](Microservices/TaskService/README.md) | Tasks and assignments |
| [Comment](Microservices/CommentService/README.md) | Real-time comments on plans |
| [Notification](Microservices/NotificationService/README.md) | SignalR and push notifications |

## Architecture

Solid arrows are REST, HTTP, events and data. Dotted arrows are **gRPC** calls.

```mermaid
flowchart TB
    Web[🖥️ Web App]
    Mobile[📱 Mobile App]

    subgraph Backend[RecoMind Backend · 13 Microservices]
        direction TB
        subgraph Identity[Identity and Organization]
            Auth[Authentication]
            Company
            Subscription
            Invitation
            Team
        end
        subgraph Intelligence[Data and AI]
            DbSetting[DatabaseSetting]
            Mapping
            Chatbot
            Report
        end
        subgraph Work[Planning and Collaboration]
            Plan
            Task
            Comment
            Notification
        end
    end

    Web -->|REST| Backend
    Mobile -->|REST| Backend

    Auth -.-> Company & Invitation & Team
    Invitation -.-> Auth
    Team -.-> Auth
    Company -.-> Subscription
    Plan -.-> Team & Task
    Task -.-> Team & Plan
    Comment -.-> Team & Plan & Task
    Report -.-> Team
    Chatbot -.-> Team

    Plan & Task & Comment & Report -->|events| MQ{{RabbitMQ}}
    MQ --> Notification
    Notification -->|SignalR| Web
    Notification -->|FCM push| Mobile
    Chatbot & Report -->|HTTP| AI[🤖 External AI Service]
    AI -->|queries| ClientDB[(Company Database)]

    Identity --> SQL[(SQL Server · one DB per service)]
    Work --> SQL
    DbSetting & Chatbot & Report --> SQL
    Mapping --> PG[(PostgreSQL)]
```

### 🔗 gRPC Communication

Each arrow points from the **caller** to the service it calls.

```mermaid
flowchart LR
    Auth[Authentication]
    Company
    Subscription
    Invitation
    Team
    Plan
    Task
    Comment
    Report
    Chatbot

    Auth --> Company
    Auth --> Invitation
    Auth --> Team
    Invitation --> Auth
    Team --> Auth
    Company --> Subscription
    Plan --> Team
    Plan --> Task
    Task --> Team
    Task --> Plan
    Comment --> Team
    Comment --> Plan
    Comment --> Task
    Report --> Team
    Chatbot --> Team
```

## Data

Database-per-service: no shared tables. SQL Server everywhere except Mapping, which uses PostgreSQL.
📖 [Full database design](Microservices/RecoMind_Database_Design.md)

## Authentication & Authorization

- **ASP.NET Core Identity** manages users and password hashing in the Authentication service
- **JWT access tokens** with **refresh tokens**, validated by the services as bearer tokens
- **Role-based authorization** using policies over `admin`, `manager`, `teamleader` and `employee`
- **Multi-tenancy** through the `CompanyId` token claim
- Client database passwords are encrypted at rest with **AES-256**

## Testing

Every service has its own test project, with **250+ test cases** across the system.

- **xUnit** as the test framework
- **Moq** for mocking dependencies
- **FluentAssertions** for readable assertions (most services)
- **Microsoft.AspNetCore.Mvc.Testing** set up in the Task service for in-memory API testing

```bash
dotnet test Microservices/<ServiceFolder>/<SolutionFile>.sln
```

## Getting Started

**Requirements:** .NET 8 SDK, SQL Server, PostgreSQL, RabbitMQ, and Firebase credentials for push notifications.

```bash
git clone https://github.com/ahmedMo77/RecoMind-Backend.git
cd RecoMind-Backend/Microservices/<ServiceFolder>/<WebProjectFolder>
dotnet run
```

Set connection strings, JWT settings and service URLs in `appsettings.json` or environment variables. Each service has its own `Dockerfile`, and Swagger is available at `/swagger` in development.
