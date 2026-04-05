# 🚀 Production Deployment Using AWS Elastic Beanstalk with Secure RDS Integration

## 📌 Project Overview

This project demonstrates how to deploy a Python Flask web application on AWS using Elastic Beanstalk with a secure backend database (Amazon RDS). The goal is to implement a production-ready architecture with proper networking, security, and environment configuration.

---

## 🧠 Architecture

```
User (Browser)
        ↓
Elastic Beanstalk
        ↓
EC2 Instance (Flask App)
        ↓
Amazon RDS (MySQL Database)
```

---

## ⚙️ Tech Stack

* Python (Flask)
* AWS Elastic Beanstalk
* Amazon EC2
* Amazon RDS (MySQL)
* Amazon S3 (for deployment package)
* IAM & Security Groups

---

## 📂 Project Structure

```
flask-app/
│── application.py
│── requirements.txt
│── app.zip
```

---

## 🚀 Application Functionality

The Flask application connects to a MySQL database and displays:

```
Database Connected Successfully ✅
```

If the connection fails:

```
Database Connection Failed ❌
```

---

## 🛠️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone <your-repo-url>
cd flask-app
```

---

### 2️⃣ Create Virtual Environment (Optional)

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Configure Environment Variables

Set the following variables in AWS Elastic Beanstalk:

| Key     | Description       |
| ------- | ----------------- |
| DB_HOST | RDS Endpoint      |
| DB_USER | Database Username |
| DB_PASS | Database Password |
| DB_NAME | Database Name     |

---

### 5️⃣ Run Application Locally

```bash
python3 application.py
```

Open browser:

```
http://localhost:5000
```

---

### 6️⃣ Deploy to AWS Elastic Beanstalk

* Zip project files:

```bash
zip -r app.zip .
```

* Upload `app.zip` via Elastic Beanstalk console or S3
* Create environment and deploy application

---

### 7️⃣ Configure Security Groups

* Allow **port 3306 (MySQL)** in RDS Security Group
* Source should be **EC2 / Elastic Beanstalk Security Group**

---

## 🌐 Output

### ✅ Successful Deployment

```
Database Connected Successfully ✅
```

---

## 📸 Screenshots (Add Here)

* Application running (EB URL)
* Elastic Beanstalk health (Green)
* EC2 instance running
* RDS database status
* Security group configuration
* Environment variables setup

---

## ⚠️ Challenges Faced

* Database connection failed due to incorrect `DB_HOST`
* Security group misconfiguration (RDS not accessible)
* Deployment errors in Elastic Beanstalk (missing application module)
* S3 upload issues for deployment package

---

## 🔧 Solutions Implemented

* Replaced `localhost` with RDS endpoint
* Configured correct inbound rules for RDS
* Used environment variables for secure credentials
* Fixed application entry point for Elastic Beanstalk

---

## 🚀 Future Improvements

* Add frontend UI (HTML/CSS)
* Implement user authentication
* Add REST API endpoints
* Use Docker for containerization
* CI/CD pipeline with Jenkins or GitHub Actions

---

## 💼 Resume Description

> Deployed a Flask-based web application using AWS Elastic Beanstalk integrated with Amazon RDS. Implemented secure database connectivity using environment variables and security groups. Designed a scalable and production-ready cloud architecture.

---

## 🏁 Conclusion

This project demonstrates end-to-end deployment of a cloud-native application using AWS managed services, focusing on scalability, security, and best practices.

---

## 🙌 Author

**Vansh Deshmukh**
