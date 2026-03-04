🚀 2-Tier Node.js Application with AWS RDS (MySQL)

📌 Project Overview

This project demonstrates a simple 2-Tier Architecture:

Application Layer → Node.js (Running on Localhost / EC2)

Database Layer → Amazon RDS (MySQL)

Database tested using SQLectron

Application tested on http://localhost:3000

This setup simulates a real-world production architecture where the application server communicates securely with a managed cloud database.

🏗 Architecture Diagram

User Browser
     ↓
Node.js Application (Port 3000)
     ↓
Amazon RDS (MySQL)

☁ AWS Services Used

Amazon RDS – Managed MySQL Database

Security Groups – To allow MySQL (Port 3306) access

VS Code – Backend development

SQLectron – Database testing

🗄 Database Configuration

RDS Details:

Engine: MySQL

Port: 3306

Public Access: Enabled (for testing)

Security Group: Allowed inbound MySQL traffic

📂 Database Schema

Create Database

CREATE DATABASE twotier_project;

Create Table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

➕ Insert Sample Data

INSERT INTO users (name, email, created_at)
VALUES ('Megha', 'megha@gmail.com', NOW());

🔍 Fetch Data
SELECT * FROM users;

🖥 Backend Configuration (Node.js)

▶ Run Application
node server.js

Open in browser:

http://localhost:3000
🔐 Security Considerations

🎯 Key Learning Outcomes

✔ Understanding 2-Tier Architecture
✔ Connecting Node.js to AWS RDS
✔ Configuring Security Groups
✔ Running SQL Queries from Backend
✔ Testing Database using SQLectron
