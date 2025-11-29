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
Make sure you have [Maven](https://maven.apache.org/install.html) installed. Run the following command to install the necessary dependencies:
```bash
mvn clean install
```

### **3️⃣ Configure Environment Variables**
Create a `.env` file in the root directory and configure the following variables:
```
KAFKA_BROKER=localhost:9092
REDIS_HOST=localhost
POSTGRES_HOST=localhost
POSTGRES_DB=fraud_detection
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
```

### **4️⃣ Run the Application**
You can run the application using Docker Compose:
```bash
docker-compose up
```

### **5️⃣ Access the Services**
- **Fraud Detection Service**: `http://localhost:8080`
- **Grafana Dashboard**: `http://localhost:3000` (default credentials: admin/admin)

---

## 📦 Installation

To install the Financial Fraud Detection System, follow these steps:

1. Ensure you have Docker and Docker Compose installed on your machine.
2. Clone the repository as mentioned in the Setup Instructions.
3. Navigate to the project directory.
4. Run `docker-compose up` to start all services.

---

## 📖 Usage

To use the Financial Fraud Detection System, follow these steps:

1. Ensure the application is running by executing `docker-compose up`.
2. Send transaction data to the Producer Service via the appropriate API endpoint.
3. Monitor the Fraud Detection Service for flagged transactions through the Grafana Dashboard.

---

## 🤝 Contribution Guidelines

We welcome contributions! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/YourFeature`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a pull request.

Thank you for your interest in contributing to the Financial Fraud Detection System!

---

## 📄 Documentation

### **Installation**
Follow the installation steps outlined above to set up the system.

### **Usage**
Refer to the usage section for instructions on how to interact with the system.

### **Contribution**
Please adhere to the contribution guidelines to ensure a smooth collaboration process.

### **Support**
For any issues or questions, please open an issue in the repository or contact the maintainers.