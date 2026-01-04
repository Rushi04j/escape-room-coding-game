# Escape Room Coding Game

This project is a full-stack, logic-driven coding game designed to teach JavaScript, HTML, and CSS through an escape-room style experience.
The application is intentionally split into separate repositories to reflect real-world deployment boundaries and separation of concerns.

---

## Repository Structure

### 1. Landing Page
**Repository:** escape-room-landing-page  
**Tech:** HTML, CSS, JavaScript  

- Entry point of the application
- Handles user onboarding and navigation
- Deployed independently for fast load and static hosting

---

### 2. Game Frontend
**Repository:** escape-room-frontend  
**Tech:** HTML, CSS, Vanilla JavaScript  

- Core gameplay logic
- Timers, challenges, scoring, and UI interactions
- Communicates with backend APIs

---

### 3. Backend API
**Repository:** escape-room-backend  
**Tech:** Node.js, Express.js, MongoDB, JWT  

- Handles authentication and user management
- Provides REST APIs for login and gameplay integration
- Uses MongoDB for persistent user data

---

## Architecture Overview

- Frontend and backend are decoupled using REST APIs
- Authentication is handled using JWT
- Each component can be deployed and scaled independently

---

## Purpose

This structure demonstrates:
- End-to-end full-stack development
- Clear separation of frontend, backend, and static assets
- Practical application architecture used in real-world systems

---

## Note for Reviewers

This project is intentionally structured across multiple repositories for clarity and deployment flexibility.
