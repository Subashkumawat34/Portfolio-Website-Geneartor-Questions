# 🗄️ Database Deep Dive (MongoDB)
## **AI-Based Portfolio Website Generator**

This document focuses on the database layer, schema design, and data modeling decisions.

---

### **1. SQL vs. NoSQL (The Classic Question)**
**Question:** "Why did you choose MongoDB over a relational database like MySQL or PostgreSQL?"

**Answer:**
"I chose **MongoDB (NoSQL)** primarily for its **Schema Flexibility**.
*   **The Data:** A resume is inherently unstructured or semi-structured.
    *   Person A has `Certifications`, Person B does not.
    *   Person C has 5 `Projects` with nested links, Person D has 0.
*   **The Conflict:** In SQL, I would need multiple tables (`Users`, `Skills`, `Experiences`, `Projects`) with foreign keys and complex JOINS to reconstruct a single user's profile.
*   **The Win:** With MongoDB, I can store the *entire* parsed resume as a single BSON document. This makes retrieval incredibly fast (one query vs. four joins) and matches the JSON format used by my frontend and the AI output perfectly."

---

### **2. Schema Design in Mongoose**
**Question:** "Walk me through your Mongoose Schema."

**Answer:**
"I defined a `UserSchema` in `models/User.js`.
```javascript
const UserSchema = new mongoose.Schema({
    name: { type: String, required: true },
    email: { type: String, required: true, unique: true },
    password: { type: String, required: true },
    createdAt: { type: Date, default: Date.now }
});
```
*   **Validation:** I used `required: true` to enforce data integrity at the application level.
*   **Indexing:** Setting `unique: true` on `email` automatically creates a generic unique index in MongoDB, preventing duplicate user registrations."

---

### **3. Connecting to the Database**
**Question:** "How does your application connect to MongoDB?"

**Answer:**
"I use the `mongoose.connect()` method in a dedicated `db.js` file.
*   **Connection String:** I store the connection URI (`mongodb+srv://...`) in my `.env` file to keep credentials safe.
*   **Async Nature:** The connection returns a Promise. I handle the success (`.then()`) to log 'Connected' and the failure (`.catch()`) to log the error and kill the process (`process.exit(1)`), because the API shouldn't start if it can't talk to the DB."

---

### **4. Future Scaling (Sharding/Replication)**
**Question:** "If you had 1 million users, how would MongoDB help you scale?"

**Answer:**
"MongoDB supports **Horizontal Scaling** via **Sharding**.
*   **Sharding:** I could distribute the user data across multiple servers (shards) based on a key (e.g., `_id` or `region`). This means no single server holds all the data, allowing for massive write throughput.
*   **Replication:** I would use a **Replica Set** (Primary + Secondaries) to ensure high availability. If the main server crashes, a secondary one automatically takes over, ensuring the portfolio generator never goes down."

---

### **5. ACID Transactions**
**Question:** "Does MongoDB support ACID transactions? Did you use them?"

**Answer:**
"Yes, modern MongoDB (v4.0+) supports multi-document ACID transactions.
*   **My Usage:** For this specific MVP (User Registration), I didn't strictly need complex multi-document transactions because creating a user is a single atomic operation on one document. However, if I were to implement a feature where 'Paying for a Premium Theme' updates the `User` document AND a `PaymentLog` document simultaneously, I would use a Transaction `session` to ensure both happen or neither happens."
