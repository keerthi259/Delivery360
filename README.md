# Delivery360

Delivery360 is an enterprise-style delivery-governance platform designed to help teams monitor project execution, identify delivery risks, and make project health easier to understand.

The application will bring projects, milestones, tasks, risks, blockers, actions, and weekly status updates into one centralized system.

## Project Status

Delivery360 is currently under active development as a continuous full-stack, Azure, and AI learning project.

## Planned Features

- Project creation and management
- Milestone and task tracking
- Risk and blocker management
- Action ownership and escalation
- Weekly project status updates
- Project-health scoring
- Milestone-slippage detection
- Blocker-aging analysis
- Stale-update detection
- Delivery dashboards and reports
- Role-based access control
- Grounded AI-generated project summaries

## Planned Technology Stack

### Frontend

- Angular
- TypeScript
- HTML
- CSS

### Backend

- NestJS
- Node.js
- REST APIs
- JWT authentication
- Role-based access control

### Database

- PostgreSQL
- Prisma ORM

### Cloud and DevOps

- Docker
- Docker Compose
- Microsoft Azure
- Terraform
- Kubernetes
- Prometheus
- Grafana

### AI Capabilities

- AI-generated delivery summaries
- Retrieval-Augmented Generation
- Grounded answers based on project data
- Vector database integration

## Planned Architecture

1. The Angular frontend will provide dashboards and project-management screens.
2. The NestJS backend will expose REST APIs and apply business rules.
3. Prisma will manage communication between the backend and PostgreSQL.
4. JWT and role-based access control will protect application resources.
5. Docker will provide consistent local and deployment environments.
6. Azure will host the application and its supporting infrastructure.
7. Prometheus and Grafana will support monitoring and observability.
8. The AI layer will generate grounded summaries from Delivery360 project data.

## Core Modules

- Projects
- Milestones
- Tasks
- Risks
- Blockers
- Actions
- Weekly Status

## API Overview

The backend is planned to provide REST endpoints for:

- Creating and retrieving projects
- Managing project milestones
- Creating and assigning tasks
- Recording risks and blockers
- Tracking actions and escalation
- Submitting weekly status updates
- Calculating project-health indicators
- Generating grounded AI summaries

Detailed API documentation will be added as the backend is implemented.

## Local Setup

Local installation and environment-configuration instructions will be added when the initial Angular, NestJS, and PostgreSQL applications are created.

## Screenshots

Application screenshots will be added as the user interface is developed.

## Learning Objectives

Delivery360 is being built to demonstrate practical knowledge of:

- Enterprise full-stack application development
- Angular and TypeScript
- NestJS and REST API development
- Relational database design
- Authentication and authorization
- Testing and software quality
- Docker and cloud deployment
- Infrastructure as code
- Application monitoring
- AI and RAG integration

## Author

Keerthi Selvi Padmanabhan