# 🏦 Financial Fraud Detection System

A distributed, real-time **Financial Fraud Detection System** designed to identify and flag suspicious transactions using modern data infrastructure and observability tooling. The system leverages **Spring Boot microservices**, **Apache Kafka** for streaming, **Redis** for caching, **PostgreSQL** for persistent storage, and **Prometheus + Grafana** for monitoring and visualization.

---

## 🚀 Architecture Overview

### **Core Components**
1. **Producer Service**  
   - Simulates incoming transaction streams and publishes them to Kafka topics.  
   - Configurable producer settings (`acks=all`, `linger.ms`, `compression=zstd`) for reliability and throughput.

2. **Consumer Service (Fraud Detection Service)**  
   - Subscribes to Kafka topics and applies fraud detection logic.  
   - Uses statistical models and rule-based heuristics to detect anomalies.  
   - Writes flagged transactions to PostgreSQL.

3. **Common Library (`common-lib`)**  
   - Shared DTOs, configurations, and utilities used across services.  
   - Includes Kafka configuration, data models, and constants.

4. **Database (PostgreSQL)**  
   - Stores transaction data, fraud results, and metadata.  
   - Schema includes fields like `amount`, `merchant_id`, `fraud_score`, and `fraud_reason`.

5. **Redis Cache**  
   - Used for caching frequent queries (e.g., merchant risk scores) and state management between detection cycles.

6. **Prometheus & Grafana Stack**  
   - Prometheus scrapes metrics from Spring Boot actuator endpoints.  
   - Grafana visualizes metrics such as:
     - Kafka message throughput  
     - Fraud detection latency  
     - Redis cache hit ratio  
     - Database query performance  

7. **Docker & Docker Compose**  
   - Spins up the entire stack (Kafka, Zookeeper, Redis, PostgreSQL, Prometheus, Grafana, services).  
   - Enables local orchestration for end-to-end testing.

---

## 🧠 Features

- ✅ **Real-time Fraud Detection** with Kafka Streams and Spring Boot  
- ⚡ **High-Throughput Kafka Producers** with optimized configuration  
- 🔄 **Idempotent Processing** to prevent duplicate alerts  
- 💾 **Persistent Storage** using PostgreSQL  
- 🔍 **Caching & Performance Optimization** with Redis  
- 📊 **Observability Stack** powered by Prometheus and Grafana  
- 🧩 **Modular Architecture** via Maven multi-module structure (`producer-service`, `consumer-service`, `common-lib`)

---

## 🛠️ Tech Stack

| Category | Technologies |
|-----------|---------------|
| Backend Services | Spring Boot, Maven |
| Messaging | Apache Kafka, Zookeeper |
| Caching | Redis |
| Database | PostgreSQL |
| Monitoring | Prometheus, Grafana |
| Containerization | Docker, Docker Compose |
| Build & Deployment | Maven, Docker CLI |
| Language | Java 17 |

---

## ⚙️ Setup Instructions

### **1️⃣ Clone the Repository**
```bash
git clone https://github.com/your-username/financial-fraud-detection.git
cd financial-fraud-detection
```

### **2️⃣ Install Dependencies**
Ensure you have the following installed:
- Java 17
- Maven
- Docker and Docker Compose

### **3️⃣ Build the Project**
Run the following command to build the project:
```bash
mvn clean install
```

### **4️⃣ Start the Services**
Use Docker Compose to start all services:
```bash
docker-compose up
```

### **5️⃣ Access the Application**
Once the services are running, you can access the application at `http://localhost:8080`.

### **6️⃣ Monitor the System**
Access Grafana at `http://localhost:3000` to visualize metrics. Default credentials are `admin/admin`.

---

## 📄 Usage Examples

### **Detecting Fraudulent Transactions**
To test the fraud detection, you can simulate transactions using the Producer Service. Ensure you have the necessary configurations set in `application.yml`.

### **Viewing Metrics**
After starting the services, navigate to Grafana to view various metrics related to transaction processing and fraud detection.

---

## 🤝 Contribution Guidelines
We welcome contributions! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/YourFeature`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a Pull Request.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📜 Project Overview
This project aims to provide a robust solution for detecting financial fraud in real-time, utilizing a microservices architecture to ensure scalability and maintainability. The system is designed for ease of use and integration, making it suitable for various financial applications.

### **Important Note**
For any issues or feature requests, please open an issue in the repository. Your feedback is valuable to us!