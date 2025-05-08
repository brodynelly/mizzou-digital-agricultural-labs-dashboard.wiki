# PAAL System Documentation Summary

## Documentation Structure

The documentation is organized into the following main sections:

1. **Frontend**: Documentation related to the client-side application
2. **Backend**: Documentation related to the server-side application
3. **Architecture**: Documentation related to the overall system architecture
4. **Database**: Documentation related to the database design and implementation
5. **Internal Structure**: Documentation related to code organization and development practices

## Key Documentation Files

### Frontend Documentation

- **[Overall Architecture](./frontend/overall-architecture.md)**: Describes the frontend architecture, including the framework (Next.js), state management, and application structure.
- **[Key Components](./frontend/key-components.md)**: Details the major functional areas of the frontend and their component hierarchies.
- **[API Interactions](./frontend/api-interactions.md)**: Documents how the frontend interacts with the backend API, including request/response formats.
- **[State Management](./frontend/state-management.md)**: Explains how state is managed in the frontend application using React Context, React Query, and other approaches.
- **[UI/UX Design System](./frontend/ui-ux-design-system.md)**: Outlines the design principles, components, and styling guidelines used in the frontend.
- **[Testing Strategy](./frontend/testing-strategy.md)**: Describes the approach to testing the frontend, including unit tests, integration tests, and end-to-end tests.
- **[Deployment Process](./frontend/deployment-process.md)**: Details the process for building and deploying the frontend application.

### Backend Documentation

- **[Overall Architecture](./backend/overall-architecture.md)**: Describes the backend architecture, including the framework (Express.js), middleware, and application structure.
- **[Service Decomposition](./backend/service-decomposition.md)**: Explains how the backend is organized into logical services and their responsibilities.
- **[API Design](./backend/api-design.md)**: Documents the RESTful API endpoints, authentication mechanisms, and request/response formats.
- **[Business Logic](./backend/business-logic.md)**: Details the core business logic implemented in the backend, including data processing and validation.
- **[Data Access](./backend/data-access.md)**: Explains how the backend interacts with the database using Mongoose ODM.
- **[Caching Strategy](./backend/caching-strategy.md)**: Describes the caching mechanisms used to improve performance.
- **[Security Measures](./backend/security-measures.md)**: Outlines the security measures implemented in the backend.
- **[Logging and Monitoring](./backend/logging-monitoring.md)**: Explains how logging and monitoring are implemented.
- **[Deployment Process](./backend/deployment-process.md)**: Details the process for deploying the backend application.

### Architecture Documentation

- **[High-Level System](./architecture/high-level-system.md)**: Provides a high-level overview of the entire system architecture and how components interact.
- **[Scalability and Reliability](./architecture/scalability-reliability.md)**: Explains how the system ensures scalability and reliability.
- **[Message Queuing](./architecture/message-queuing.md)**: Describes how asynchronous processing is implemented using message queues.
- **[Data Storage](./architecture/data-storage.md)**: Outlines the overall data storage strategy.
- **[Network Architecture](./architecture/network-architecture.md)**: Provides an overview of the network infrastructure.
- **[Security Architecture](./architecture/security-architecture.md)**: Describes the overall security architecture.

### Database Documentation

- **[Database Schema](./database/database-schema.md)**: Details the database schema, including collections, fields, and relationships.
- **[Data Models](./database/data-models.md)**: Describes the key data models used in the system.
- **[Query Optimization](./database/query-optimization.md)**: Explains strategies for optimizing database queries.
- **[Replication and Backup](./database/replication-backup.md)**: Describes data replication and backup strategies.
- **[Technology Choices](./database/technology-choices.md)**: Explains the rationale behind choosing specific database technologies.

### Internal Structure Documentation

- **[Code Structure](./internal/code-structure.md)**: Describes the code organization, naming conventions, and coding style guidelines.
- **[Configuration Management](./internal/configuration-management.md)**: Explains how different configurations are managed for different environments.
- **[Dependency Management](./internal/dependency-management.md)**: Describes how dependencies are managed in both the frontend and backend.
- **[Build and Deployment](./internal/build-deployment.md)**: Details the CI/CD pipelines used for building, testing, and deploying code changes.
- **[Team Structure](./internal/team-structure.md)**: Briefly describes how development teams are organized.

## Key System Components

### Frontend Components

The frontend is built as a Next.js application with the following key components:

1. **Dashboard Overview**: Provides a high-level view of the system's status and key metrics
2. **Pig Details**: Displays detailed information about individual pigs, including health records and posture data
3. **Farm Management**: Manages farms, barns, and stalls in the system
4. **User Management**: Manages user accounts and permissions
5. **Authentication**: Handles user login and session management

### Backend Services

The backend is organized into the following logical services:

1. **Authentication Service**: Handles user authentication and token management
2. **User Management Service**: Manages user accounts and permissions
3. **Farm Management Service**: Manages farms, barns, and stalls
4. **Pig Management Service**: Manages pig data and health records
5. **Data Collection Service**: Collects and processes sensor data
6. **Analytics Service**: Generates statistics and insights
7. **Notification Service**: Provides real-time updates via Socket.IO
8. **Activity Logging Service**: Logs system activities for audit purposes

### Database Collections

The MongoDB database includes the following main collections:

1. **Pigs**: Stores information about individual pigs
2. **Farms**: Stores information about farms
3. **Barns**: Stores information about barns within farms
4. **Stalls**: Stores information about stalls within barns
5. **Users**: Stores user account information
6. **PostureData**: Stores pig posture measurements
7. **PigHealthStatus**: Stores pig health status records
8. **Devices**: Stores information about monitoring devices
9. **ActivityLog**: Stores system activity logs

## System Workflows

### User Authentication Flow

1. User provides credentials (email/password)
2. Backend verifies credentials against stored data
3. Upon successful verification, a JWT token is generated
4. Token is stored in the client (localStorage)
5. Subsequent requests include the token in the Authorization header
6. Backend verifies the token for each protected request

## Getting Started

For new team members, we recommend starting with the following documentation:

1. **[High-Level System Architecture](./architecture/high-level-system.md)**: To get a broad understanding of the system
2. **[Frontend Overall Architecture](./frontend/overall-architecture.md)**: To understand the frontend structure
3. **[Backend Overall Architecture](./backend/overall-architecture.md)**: To understand the backend structure
4. **[Database Schema](./database/database-schema.md)**: To understand the data model
5. **[Code Structure](./internal/code-structure.md)**: To understand the coding conventions



## Overview
This document provides an outline of the network structure and application architecture, detailing the components and their interactions. It serves as a guide to understanding how the various parts of the system work together to deliver the application.


## Network Architecture
![diagram-export-3-16-2025-1_45_27-AM](https://github.com/user-attachments/assets/d1ce8252-e97f-458a-ac33-5aea7f920478)

### Components
- **Docker Network**
- **Nginx Reverse Proxy**
- **MongoDB Database**
- **Express.js Backend**
- **Next.js Frontend**

### Nginx Reverse Proxy
![image](https://github.com/user-attachments/assets/87df579a-f622-4e71-8709-9248adecd986)

- **Overview**: The Nginx reverse proxy acts as a gateway to the backend services, efficiently routing incoming requests to the appropriate service. This allows us to unexposed the ports on the containers housing the frontend and backend as communication will be routed over a docker network through the NGINX reverse proxy protocol. 
- **More Information**: [Link to NGINX Config page]

- **Configuration**: [Details on Nginx configuration]
- **SSL/TLS**: [Details on handling secure connections]

### Docker Networking
![image](https://github.com/user-attachments/assets/5baa42a1-591c-494c-90ec-fdf7865ad5ed)

- **Purpose**: Docker networking facilitates communication between services by creating an isolated network for containers while enabling external access to the services.
- **Network Setup**: [Details on Docker network setup]
- **Service Access**: [Details on how services are accessed]


## Database
![image](https://github.com/user-attachments/assets/7bd120e9-01ff-447e-9fb8-6bae1076c683)

### MongoDB
- **Setup**: MongoDB is configured with replica sets to ensure high availability.
- **Authentication and Authorization**: [Details on security measures]
- **Data Model**: [Details on how data is structured]

## Backend
![image](https://github.com/user-attachments/assets/696b7d99-e286-4b47-b1c0-0242f663c6ca)

### Express.js
- **Role**: The Express.js backend handles application logic and interacts with the MongoDB database.
- **Database Interaction**: Direct database queries are performed using Mongoose.
- **API Endpoints**: [List of API endpoints and their functionalities]
## Frontend

![image](https://github.com/user-attachments/assets/b87318ae-8788-4bbc-afb0-1726ece3ee3a)

### Next.js
- **Features**: The Next.js frontend provides server-side rendering, API integration with the backend, and static site generation.
- **UI Components**: [Details on user interface components]
- **Data Fetching**: [Details on how data is fetched and rendered]
## Deployment and Scaling
- **Orchestration**: Docker Compose is used for orchestrating the deployment of the application components.
- **CI/CD Pipelines**: [Description of the CI/CD process]
## Conclusion
This document outlines the essential components and their interactions within the application architecture. It is intended to serve as a reference for understanding system operations and facilitating maintenance and development efforts.



