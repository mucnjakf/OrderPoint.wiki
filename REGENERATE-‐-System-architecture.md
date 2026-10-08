## System architecture

<img width="831" height="871" alt="system-architecture" src="https://github.com/user-attachments/assets/e8387d0e-68e0-4e63-8dfb-4b9632ad0b83" />

## Overview

### Frontend

#### Customer Web - React
- Anonymous — no login required
- Table context established via QR code scan
- REST calls for browsing menu and submitting orders
- SignalR subscription for live order status updates

#### Bartender Web - React
- Authenticated via JWT (Bartender role)
- REST calls for viewing and updating orders
- SignalR subscription for receiving new incoming orders in real time

#### Admin Dashboard - React
- Authenticated via JWT (Admin role)
- REST calls for managing users, items, categories, and orders

### Backend

#### REST API - ASP.NET Core Web API
- Single API serving all three web apps
- Role-based authorization
- JWT Bearer tokens issued on login

#### Real-time communication - SignalR
- Hosted within the ASP.NET Core application
- Handles two real-time flows:
  - Bartenders receive new orders as they are placed
  - Customers receive status updates for their specific order

### Database - PostgreSQL
- PostgreSQL accessed via Entity Framework Core
- Schema defined by domain entities

### File Storage - Azure Blob Storage
- entity holds an URL reference
- images must be stored externally:
  - **Dev:** local volume
  - **Production:** Azure Blob Storage
- API handles upload and returns the stored URL

### QR Code
- One QR code per table
- On scan, the customer is directed to the Customer Web app

### Orchestration
.NET Aspire manages service discovery, local development orchestration, and configuration.