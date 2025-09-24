# 🏢 AWS Employee Management System

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python) ![Flask](https://img.shields.io/badge/Flask-2.3-orange?logo=flask) ![AWS](https://img.shields.io/badge/AWS-Cloud-yellow?logo=amazon-aws) ![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql)

A **cloud-based employee management system** built with **Flask** and **AWS Services**.

---

## 🚀 Features
- ✅ Add employees with profile images
- ✅ Search and filter employees by multiple criteria
- ✅ Upload and store images securely in **AWS S3**
- ✅ Store employee data in **AWS RDS MySQL**
- ✅ Responsive and user-friendly web interface

---

## 🛠️ Tech Stack
- **Backend:** Python (Flask)
- **Database:** AWS RDS (MySQL)
- **Storage:** AWS S3
- **Frontend:** HTML, CSS, JavaScript

---

## 📂 Project Structure


Create virtual environment

python -m venv venv
venv\Scripts\activate   # Windows


Install dependencies

pip install -r requirements.txt


Configure AWS credentials (IAM user with S3 + RDS access)

Set environment variables (example for Windows)

set AWS_ACCESS_KEY_ID=your-access-key
set AWS_SECRET_ACCESS_KEY=your-secret-key
set AWS_REGION=your-region
set S3_BUCKET_NAME=your-s3-bucket
set RDS_HOST=your-rds-endpoint
set RDS_USER=your-db-username
set RDS_PASSWORD=your-db-password
set RDS_DB=your-db-name


Run the application

python app.py


Access the app at: http://localhost:8080

☁️ Deployment Options

👨‍💻 Local Development

☁️ AWS EC2 Deployment

🚀 AWS Elastic Beanstalk Deployment

🔄 GitHub Actions CI/CD Automation