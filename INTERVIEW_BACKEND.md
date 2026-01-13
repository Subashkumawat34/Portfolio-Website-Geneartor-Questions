# 🛠 Backend Deep Dive (Node.js & Express)
## **AI-Based Portfolio Website Generator**

This document focuses on the server-side logic, API design, middleware, and integration with the Google Gemini AI.

---

### **1. Node.js & Event Loop (Conceptual)**
**Question:** "Why is Node.js a good choice for this specific application?"

**Answer:**
"Node.js runs on a **Single-Threaded Event Loop** model, which is non-blocking.
*   **Relevance:** My application relies heavily on I/O operations:
    1.  Receiving a file stream (Upload).
    2.  Reading a file from disk (`fs.readFileSync`).
    3.  Waiting for an external HTTP request to Google Gemini (Network Latency).
*   **Benefit:** While the server is waiting for Gemini to reply (which can take 2-5 seconds), Node.js can handle other incoming requests (like serving static assets) without blocking the main thread. A traditional blocking server (like older PHP or Java setups) might hang or require a new thread for each connection, which is heavier."

---

### **2. Middleware Explanation**
**Question:** "Explain the role of Middleware in your Express app."

**Answer:**
"Middleware are functions that have access to the request object (`req`), the response object (`res`), and the next function (`next`) in the application’s request-response cycle.
In my `backend/index.js`, I use:
1.  **`express.json()`:** To parse incoming JSON payloads.
2.  **`cors()`:** To execute Cross-Origin Resource Sharing logic, allowing my Frontend (on port 5000) to talk to my Backend (on port 3000).
3.  **`multer`:** Specialized middleware for handling `multipart/form-data` (file uploads). It processes the raw stream before it hits my controller logic."

---

### **3. The AI Integration Logic**
**Question:** "Detailed walkthrough of how you get the structured JSON from the AI."

**Answer:**
"I use the `@google/generative-ai` SDK.
1.  **Text Extraction:** First, I convert the PDF/DOCX to raw string data.
2.  **Prompt Engineering:** This is the critical part. I send a prompt like:
    > "You are a resume parser. Extract data from the following text and return ONLY a VALID JSON object with this schema: { personalInfo, skills, experience ... }."
3.  **Safety & Parsing:**
    *   I wrap the API call in a `try/catch`.
    *   The AI returns a string that often creates Markdown code blocks (```json ... ```).
    *   I use a Regex (`/\{[\s\S]*\}/`) to strip away the markdown and isolate the JSON string.
    *   Finally, `JSON.parse()` converts it to a JavaScript object."

---

### **4. Error Handling & Robustness**
**Question:** "What happens if the User uploads a corrupted file or an image?"

**Answer:**
*   **File Type Validation:** In the Multer configuration or the controller, I check the file MIME type `req.file.mimetype`. If it's not PDF or DOCX, I throw an error: "Invalid File Format".
*   **Extraction Failure:** If `pdf-parse` fails to read the buffer (e.g., encrypted PDF), I catch the error and return a 400 Bad Request: "Unable to read file content".
*   **AI Failure:** If the API Key is invalid or rate-limited, I return a 500 Server Error with a helpful message, rather than crashing the server.

---

### **5. Security Best Practices**
**Question:** "How did you secure your backend API?"

**Answer:**
1.  **Environment Variables:** I used `dotenv` to store sensitive keys (`GEMINI_API_KEY`, `MONGO_CONN`) in a `.env` file, which is added to `.gitignore`. They are never hardcoded.
2.  **Input Validation:** (Ideally) I should use a library like **Joi** or **Zod** to validate the incoming data and ensures the file size isn't massive (DoS prevention).
3.  **CORS Policy:** I restricted CORS to only allow requests from my specific frontend domain/port, blocking unauthorized websites from hitting my API.

---

### **6. REST API Design**
**Question:** "Is your API RESTful? How?"

**Answer:**
"Yes, it loosely follows REST principles.
*   **Resource:** The resource is the 'Resume'.
*   **Method:** I use `POST /extract-resume`.
    *   Why `POST`? Because I am sending data (the file) to the server to be processed. `GET` would not be appropriate for a file upload.
*   **Status Codes:** I use standard HTTP codes:
    *   `200 OK`: Success + JSON data.
    *   `400 Bad Request`: Missing file.
    *   `500 Internal Server Error`: AI processing failed."
