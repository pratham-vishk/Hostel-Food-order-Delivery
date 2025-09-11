# 🏨 Hostel-Food-Order-Delivery

A **full-stack application** designed to streamline food ordering and delivery within hostel environments.  
This system enables residents to browse menus, place orders, track deliveries, and manage payments — all while giving kitchen staff and administrators powerful tools to manage operations.

---

## 🚀 Features

- 🧾 **Menu Browsing** – View available meals from the hostel kitchen or partnered vendors.  
- 🍽 **Order Placement** – Customize orders with quantity, preferences, and delivery time.  
- 📦 **Order Tracking** – Monitor order status from preparation to delivery.  
- 💳 **Payment Integration** – Supports prepaid balances, cash on delivery, or payment gateways.  
- 🛠 **Admin Dashboard** – Manage menus, pricing, inventory, and view analytics.  

---

## 🛠 Tech Stack

*(Insert architecture diagram or tech stack image here if you have one)*  

---

## ⚙ Setup Instructions

### 🔧 Full Application Setup
1. Install **Docker Desktop**  
2. Enable **Docker Plugin** in IntelliJ IDEA  
3. Run **Docker Compose**  
4. Start services:  
   - Frontend → [http://localhost:3000](http://localhost:3000)  
   - Eureka Server → [http://localhost:8761](http://localhost:8761)  
   - Config Server → [http://localhost:8888/{service-name}/{profile:default}](http://localhost:8888/{service-name}/{profile:default})  
   - API Gateway → [http://localhost:8080/{service-name}/{base-url}](http://localhost:8080/{service-name}/{base-url})  

---

### 🧱 Backend Only
1. Run **Cassandra** using Docker Compose  
2. Start services in order:  
   - service-registry  
   - config-server  
   - any other microservice  

---

### 🎨 Frontend Only
1. Install **Node.js**  
2. Run:  
   ```bash
   npm install
   npm run dev
