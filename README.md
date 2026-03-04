🚀 2-Tier Node.js Application with AWS RDS (MySQL)

📌 Project Description

This project demonstrates a simple 2-Tier Architecture where:

The Backend (Node.js + Express) runs locally using VS Code.

The Database (MySQL) is hosted on Amazon RDS (AWS Cloud).

Data is tested using SQLectron.

Output is viewed in browser using http://localhost:3000.

🏗 Architecture Overview

Browser (localhost:3000)
        ↓
Node.js Backend (Local Machine)
        ↓
Amazon RDS (MySQL Database in AWS)

☁ Technologies Used

Node.js

Express.js

MySQL2 (Node package)

Amazon RDS (MySQL Engine)

SQLectron (Database GUI Tool)

![Sqlectron](https://github.com/SPaital98/Beg_2Tier_RDS_Project/blob/8e6a318c0e4b7027c3b0c2a0daa046e3059ec3e2/Sqlectron.PNG)

VS Code

🗄 Database Setup (Amazon RDS)
1️⃣ Create Database
CREATE DATABASE twotier_project;
2️⃣ Create Users Table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
3️⃣ Insert Sample Data
INSERT INTO users (name, email, created_at)
VALUES ('Megha', 'megha@gmail.com', NOW());

▶ Run the Application
node server.js

Open browser:

http://localhost:3000

![Localhost](https://github.com/SPaital98/Beg_2Tier_RDS_Project/blob/b65de43288f728454515b28b13eccebb6c6f6672/Output.PNG)

You will see data fetched from Amazon RDS.

🔐 Security Configuration

RDS Security Group allows inbound MySQL (Port 3306)

Public access enabled for testing

Credentials stored inside backend file (for learning purpose only)

🎯 Key Learning Outcomes

✔ Understanding 2-Tier Architecture
✔ Connecting Node.js to AWS RDS
✔ Running SQL queries from backend
✔ Testing database using SQLectron
✔ Viewing API response in browser
