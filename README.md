Kafka Node.js Producer & Consumer (KafkaJS)

-A simple Node.js project demonstrating how to use KafkaJS to create a Kafka producer and consumer.

-Kafka is running locally via Docker.

-Tech Stack

Node.js

KafkaJS

Apache Kafka (Docker)

Docker


-Project Structure
kafka-nodejs/
│
├── producer.js
├── consumer.js
├── package.json
└── README.md

Prerequisites

Node.js installed

Docker installed

Kafka running on localhost:9092

 Running Kafka with Docker
 Example Docker command:

docker run -d \
  -p 9092:9092 \
  -e KAFKA_CFG_NODE_ID=0 \
  -e KAFKA_CFG_PROCESS_ROLES=broker,controller \
  -e KAFKA_CFG_LISTENERS=PLAINTEXT://:9092 \
  -e KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  bitnami/kafka:latest

(You can also use Docker Compose.)

 Install Dependencies
npm install kafkajs