# CiviSense – Project Context

## 1. Project Overview

CiviSense is a civic issue-reporting and management platform. It allows citizens to report public problems such as damaged roads, garbage accumulation, drainage issues, street-light failures, water problems, and other municipal concerns.

The platform connects citizens with municipal officers through a central system. Citizens can submit complaints, officers can manage and resolve them, and administrators can monitor the overall performance of the civic-issue workflow.

## 2. Project Motive

Many civic complaints are currently reported through informal channels, social media, phone calls, or manual office processes. These methods can make it difficult to:

- Track whether a complaint was received.
- Forward the complaint to the correct municipal department.
- Prioritize urgent or dangerous issues.
- Detect duplicate complaints.
- Measure how quickly offices respond.
- Keep citizens informed about progress.

CiviSense is designed to make this process more transparent, organized, and measurable. The main objective is to provide one digital platform where a complaint can be submitted, analyzed, routed, tracked, and resolved.

## 3. Main Objectives

- Give citizens a simple way to report civic problems.
- Support text, image, location, and complaint details.
- Automatically analyze complaints and estimate their priority.
- Route complaints to the relevant municipal office or department.
- Allow officers to update complaint status and manage workload.
- Notify citizens about important complaint updates.
- Provide administrators with dashboards, logs, analytics, and system controls.
- Improve accountability through complaint history and status tracking.

## 4. Target Users

### Citizens

Citizens can register, log in, create complaints, attach evidence, provide a location, view complaint status, and receive updates.

### Municipal Officers

Officers can view complaints assigned to their office, update progress, manage complaint details, and work on resolution activities.

### Administrators

Administrators can manage users, municipal offices, sensitive locations, complaint data, analytics, logs, and system configuration.

### Developers and System Operators

Developer and monitoring tools support system maintenance, diagnostics, service health checks, and operational visibility.

## 5. How the Project Is Designed

CiviSense is designed as a modular monorepo. Each major responsibility is kept in a separate application so that the system can be developed, tested, and deployed independently.

```text
CiviSense
├── backend                  Node.js/Express API
├── ai_service               Python/FastAPI intelligence service
├── frontend/CIVISENCE-WEBSITE  React web dashboard
├── frontend/CIVISENCE        Expo/React Native mobile app
└── database                 Seed data and database setup resources
```

## 6. System Architecture

### Backend API

The backend is built with Node.js and Express. It provides the central application API and contains:

- Authentication and JWT-based authorization.
- Role-based access for citizens, officers, administrators, and developers.
- Complaint creation, retrieval, updating, and assignment.
- Municipal office and sensitive-location management.
- Notifications and email-related services.
- File, image, APK, and spreadsheet upload handling.
- Duplicate complaint detection.
- Workload and escalation services.
- Logging, request metrics, and error handling.
- MongoDB models and database access through Mongoose.

The backend is organized into routes, controllers, services, models, middleware, configuration, and utilities. This separation keeps business logic out of route definitions and makes the code easier to maintain.

### AI Service

The AI service is built with Python and FastAPI. It supports intelligent complaint processing, including:

- Text-based issue scoring.
- Complaint priority reasoning.
- Image analysis support.
- Duplicate or similar-issue detection.
- Geographic priority multipliers.
- Complaint clustering.
- Background processing and retry queues.
- Monitoring endpoints and system metrics.

The AI service is separated from the backend so that machine-learning and processing workloads do not unnecessarily block normal API requests.

### Web Application

The web application is built with React and Vite. It provides role-based interfaces for:

- Public information pages.
- Citizen complaint management.
- Officer complaint management.
- Administrator dashboards.
- Analytics and logs.
- Developer tools.

Reusable layouts, components, API modules, authentication context, theme context, loading states, status badges, cards, and modal components are used to keep the interface consistent.

### Mobile Application

The mobile application is built with Expo and React Native. It is intended to be the most convenient channel for citizens in the field. It supports:

- Mobile authentication.
- Complaint submission using camera or image selection.
- Location-aware reporting.
- Complaint tracking.
- Map views and issue markers.
- Profile and settings screens.
- Backend connection status.
- Push-notification integration.

The mobile app communicates with the same backend API used by the web application.

## 7. Typical Complaint Workflow

```text
Citizen observes an issue
        ↓
Citizen submits text, image, and location
        ↓
Backend validates and stores the complaint
        ↓
AI service analyzes category, priority, and similarity
        ↓
Complaint is routed to a municipal office
        ↓
Officer reviews and updates the complaint
        ↓
Citizen receives status notifications
        ↓
Complaint is resolved and recorded for analytics
```

## 8. Data and Storage Design

MongoDB is used for application data. The backend models represent major domain entities such as:

- Users.
- Complaints.
- Municipal offices.
- Sensitive locations.
- Notifications.
- Developer profiles.
- Email OTP records.
- Misuse reports.
- System configuration.

Amazon S3-compatible storage is used for uploaded files such as complaint images, profile photos, spreadsheets, and application packages when configured.

The `database` directory contains seed data for local or initial deployment. It should be treated carefully because some files may contain account or test credentials.

## 9. Design Principles

- **Accessibility:** Citizens should be able to report an issue with minimal technical knowledge.
- **Transparency:** Complaint status and history should be visible to the appropriate users.
- **Separation of responsibilities:** Citizens, officers, and administrators receive different permissions and interfaces.
- **Automation:** AI-assisted prioritization, duplicate detection, routing, and notifications reduce manual effort.
- **Scalability:** The backend, AI service, web client, and mobile client are separated for independent growth.
- **Security:** Authentication, role checks, rate limiting, validation, protected uploads, and environment-based secrets are used throughout the system.
- **Maintainability:** The codebase is divided into reusable services, controllers, models, components, and utilities.

## 10. Technology Stack

| Area | Technology |
|---|---|
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB |
| AI service | Python, FastAPI, machine-learning utilities |
| Web frontend | React, Vite, Axios, React Router |
| Mobile frontend | Expo, React Native, Expo Router, TypeScript |
| Authentication | JWT, bcrypt, OTP support |
| Storage | Amazon S3-compatible storage |
| Notifications | Firebase services and backend notification APIs |
| Deployment | EC2/PM2-oriented deployment scripts |

## 11. Current Project Position

CiviSense has the structure of a full civic-service platform rather than a single-page demo. Its main foundation is implemented across the backend, AI service, web application, and mobile application. The next level of improvement should focus on polishing the user experience, strengthening automated tests, improving AI accuracy with real data, and completing production monitoring and deployment practices.

