# Earn & Learn: UTeM Student Part-Time Job Portal

A web-based platform designed to streamline part-time job postings by PTJ, student applications, and approval/monitoring workflows managed by HEPA UTeM.

## Team Members & Roles
- **Suha** – Lead Full-Stack
- **Aida** – Project Manager, Backend Lead
- **Yana** – Lead Systems Analyst & UI/UX Designer 
- **Inas** – QA & DevOps Engineer 

## RACI Matrix (Key SDD & Git Tasks)
| Task / Deliverable | Suha | Aida | Yana | Inas |
| :--- | :---: | :---: | :---: | :---: |
| System Architecture & DB Schema (3NF / DDL) | **R** | C | C | I |
| Data Dictionary & Requirements Alignment | C | **R** | C | C |
| User Journeys & UI Wireframes | C | C | **R** | I |
| Git Governance, Branching & QA Checklist | C | C | C | **R** |

*(R = Responsible, C = Consulted, I = Informed)*

## Local Setup Guide (XAMPP / Apache & MySQL)
1. Clone this repository into your local web root (for example, `htdocs/earn-learn-portal` inside XAMPP).
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Open **phpMyAdmin** (`http://localhost/phpmyadmin`), create a database (e.g., `earn_learn_db`), and import the SQL schema/seed script once available.
4. Configure your database connection settings locally (keep sensitive credentials out of version control).
5. Open the project in your browser via `http://localhost/earn-learn-portal`.

## Branching Workflow
- `main`: Protected branch for stable/baseline milestones.
- `develop`: Integration branch for tested features.
- `feature/<module-name>`: Individual feature branches merged into `develop` via Pull Request.
