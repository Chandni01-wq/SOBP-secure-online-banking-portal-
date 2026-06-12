# Secure Online Banking Portal (SOBP)

A full-stack banking application developed using Angular and Spring Boot Microservices architecture. The platform enables users to securely manage accounts, perform transactions, add beneficiaries, and monitor financial activities through an intuitive web interface.

## Project Overview

Secure Online Banking Portal (SOBP) is a banking management system designed to simulate core online banking operations. The application follows a microservices architecture using Spring Boot and Spring Cloud, with Angular powering the frontend.

The system provides secure authentication, account management, beneficiary management, transaction tracking, and profile management functionalities.

---

## Features

### Authentication & Security

* User Registration
* User Login
* JWT-Based Authentication
* Password Recovery Support
* Secure Session Management

### Account Management

* Create New Bank Accounts
* View Account Details
* Monitor Account Balance
* Account Overview Dashboard

### Transaction Management

* Fund Transfers
* Transaction History Tracking
* Deposit and Withdrawal Records
* Transaction Status Monitoring

### Beneficiary Management

* Add Beneficiaries
* Manage Beneficiary Information
* Secure Fund Transfer Support

### User Profile

* Profile Management
* Nominee Information
* Contact Details Management

---

## Technology Stack

### Frontend

* Angular
* TypeScript
* HTML5
* CSS3

### Backend

* Spring Boot
* Spring Security
* Spring Cloud Gateway
* Eureka Service Discovery
* REST APIs

### Database

* MySQL

### Tools & Technologies

* Git
* GitHub
* IntelliJ IDEA
* VS Code
* MySQL Workbench

---

## Microservices Architecture

The backend is implemented using a microservices architecture consisting of:

* Eureka Service Registry
* API Gateway
* User Service
* Account Service
* Beneficiary Service
* Transaction Service

---

## Project Structure

```text
backend/
├── api-gateway
├── eurekaService
├── userService
├── accountService
├── beneficiaryService
└── transactionService

frontend/
```

---

## Screenshots

### Login Page

![Login](screenshots/login.png)

### Registration Page

![Registration](screenshots/register.png)

### Dashboard

![Dashboard](screenshots/dashboard.png)

### Accounts

![Accounts](screenshots/accounts.png)

### Profile

![Profile](screenshots/profile.png)

### Transactions

![Transactions](screenshots/transactions.png)

---

## Team Contributions

### Chandni Sahu

* Frontend Development using Angular
* UI Design and Implementation
* Angular Components and Routing
* REST API Integration
* Dashboard, Authentication, Profile and Account Management Screens

### Aryan Jadon

* Backend Development using Spring Boot
* Microservices Architecture
* Database Design and Integration
* API Development and Service Communication

---

## Getting Started

### Prerequisites

* Java 17+
* Node.js
* Angular CLI
* MySQL Server
* Maven

### Run Backend Services

Start services in the following order:

1. Eureka Service
2. User Service
3. Account Service
4. Transaction Service
5. Beneficiary Service
6. API Gateway

Eureka Dashboard:

```text
http://localhost:8761
```

### Run Frontend

```bash
cd frontend
npm install
ng serve
```

Application URL:

```text
http://localhost:4200
```

---

## Future Enhancements

* Bill Payment Services
* SMS and Email Notifications
* Admin Dashboard
* Advanced Security Features
* Loan Management Module

---

## Project Status

Completed Full-Stack Banking Application developed as a team project using Angular, Spring Boot Microservices, and MySQL.

---

## License

This project is intended for educational and portfolio purposes.
