# ☁️ AWS Multi-Tier Web App Deployment 

## 📖 Project Overview

This project demonstrates the automated deployment of a multi-tier Java web application on AWS EC2 instances using Bash scripts (User Data).

Instead of manual configuration, I have used shell scripts located in the userdata/ folder to provision various services. The architecture includes Load Balancing (ELB) and Auto Scaling Groups (ASG) to ensure high availability and scalability.

---

## 🏗️ Infrastructure Architecture

The application is deployed across multiple tiers on AWS:

### **Load Balancer Layer**
- An Application Load Balancer (ALB) distributes traffic to the application servers.

### **Application Layer (Auto Scaling)**
- Multiple Tomcat instances running on EC2, managed by an Auto Scaling Group to handle traffic spikes.

### **Backend Services**
- **RabbitMQ:** Message Broker (EC2).
- **Memcached:** Caching Service (EC2).
- **MySQL:** Relational Database (EC2/RDS).

---

## 📂 Repository Structure

The core automation logic resides in the userdata folder:
```
aws-multitierapp-java/
├── userdata/
│ ├── mysql.sh # Script to setup MySQL Database
│ ├── memcache.sh # Script to setup Memcached
│ ├── rabbitmq.sh # Script to setup RabbitMQ Broker
│ ├── tomcat.sh # Script to setup Tomcat & deploy Artifact
│ └── nginx.sh # (Optional) Nginx setup script
├── src/ # Java Source Code (for reference)
└── README.md
```

---

## ⚙️ Prerequisites

- AWS Account with permissions to create EC2, ELB, and ASG.
- Basic understanding of EC2 Security Groups.
- Knowledge of SSH and Linux commands.
- JDK 11 
- Maven 3 
- MySQL 8

---

# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
  
# Database
Here,we used Mysql DB 
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql

## 🚀 Deployment Guide

Follow these steps to deploy the application using the scripts provided in the userdata folder.

---

### **Step 1: Security Groups Setup**

Create the following Security Groups in AWS:

- **ELB-SG:** Allow HTTP/HTTPS (80/443) from Anywhere (0.0.0.0/0).
- **App-SG:** Allow traffic on port 8080 from ELB-SG.
- **Backend-SG:** Allow traffic on ports 3306 (MySQL), 11211 (Memcached), 5672 (RabbitMQ) from App-SG.

---

### **Step 2: Launch Backend Services (User Data)**

Launch three separate EC2 instances for the backend services. Copy the content of the respective script from the userdata/ folder and paste it into the User Data section during launch.

- **MySQL Instance:** Use `mysql.sh`.
- **Memcached Instance:** Use `memcache.sh`.
- **RabbitMQ Instance:** Use `rabbitmq.sh`.

Wait for instances to initialize and note down their Private IP Addresses.

---

### **Step 3: Launch Application Layer**

Before launching the Tomcat instance, you may need to update the `tomcat.sh` script (or application config) with the Private IPs of the backend services you just launched.

Launch an EC2 Instance (or create a Launch Template).

Use `tomcat.sh` in the User Data section.

This script will:

- Install Java and Tomcat.
- Clone the source code.
- Build the artifact (Maven).
- Configure connection to Backend IPs.
- Start the Tomcat server.

---

### **Step 4: Load Balancing & Auto Scaling**

- **Target Group:** Create a Target Group on port 8080.
- **Load Balancer:** Create an Application Load Balancer and attach the Target Group.
- **Auto Scaling Group:** Create an ASG using the Launch Template (from Step 3).
- Set scaling policies (e.g., Scale out if CPU > 50%).
- Attach the ASG to the Load Balancer.

---

## 🌟 Key Features

- **Infrastructure as Code (IaC):** Provisioning is handled via Bash scripts, reducing manual errors.
- **High Availability:** The Load Balancer ensures that if one server fails, traffic is rerouted.
- **Scalability:** The Auto Scaling Group automatically adds or removes instances based on traffic load.
- **Decoupled Architecture:** Services (DB, Cache, Broker) are hosted on separate instances for better management and performance.

---

## 📸 Architecture Diagram

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c63acfcd-ae2a-496c-8c81-308458bb4518" />

---

## 📄 License

This project is open-source and available under the MIT License.





