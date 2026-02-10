
---

````md
# BFHL REST API – Chitkara University Qualifier

This repository contains the implementation of the **BFHL Qualifier Round 1 REST APIs** for  
**Chitkara University | Class of 2027**.

The project exposes two public REST APIs:
- `POST /bfhl`
- `GET /health`

The APIs are built using **Node.js and Express.js**, following strict response structures, proper HTTP status codes, robust input validation, graceful error handling, and production-ready practices.

---

## 🚀 Tech Stack

- Node.js
- Express.js
- Axios
- dotenv
- CORS
- Google Gemini AI API

---

## 📌 API Endpoints

### 1️⃣ GET `/health`

Health check endpoint to verify API availability.

**Response**
```json
{
  "is_success": true,
  "official_email": "shridhi1485.be23@chitkarauniversity.edu.in"
}
````

---

### 2️⃣ POST `/bfhl`

Processes exactly **one functional key per request**.

#### Supported Keys

| Key         | Input Type    | Output                  |
| ----------- | ------------- | ----------------------- |
| `fibonacci` | Integer       | Fibonacci series        |
| `prime`     | Integer Array | Prime numbers           |
| `lcm`       | Integer Array | LCM value               |
| `hcf`       | Integer Array | HCF value               |
| `AI`        | String        | Single-word AI response |

---

## 📥 Request Examples

### Fibonacci

```json
{
  "fibonacci": 7
}
```

### Prime

```json
{
  "prime": [2, 4, 7, 9, 11]
}
```

### LCM

```json
{
  "lcm": [12, 18, 24]
}
```

### HCF

```json
{
  "hcf": [24, 36, 60]
}
```

### AI

```json
{
  "AI": "What is the capital city of Maharashtra?"
}
```

---

## 📤 Success Response Format

```json
{
  "is_success": true,
  "official_email": "shridhi1485.be23@chitkarauniversity.edu.in",
  "data": "response_data"
}
```

---

## ❌ Error Response Format

```json
{
  "is_success": false,
  "message": "Error description"
}
```

Appropriate HTTP status codes are returned for invalid requests.

---

## 🧪 Local Setup & Testing

### 1️⃣ Clone Repository

```bash
git clone https://github.com/<your-username>/bfhl-api-chitkara.git
cd bfhl-api-chitkara
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Environment Variables

Create a `.env` file:

```env
PORT=3000
OFFICIAL_EMAIL=shridhi1485.be23@chitkarauniversity.edu.in
GEMINI_API_KEY=your_api_key_here
```

⚠️ Do not commit `.env` to GitHub.

---

### 4️⃣ Start Server

```bash
node index.js
```

---

### 5️⃣ Test APIs

* GET `/health` → Browser

  ```
  http://localhost:3000/health
  ```
* POST `/bfhl` → Postman / Thunder Client

  ```
  http://localhost:3000/bfhl
  ```

---

## 🌍 Deployment

The API can be deployed on:

* **Vercel**
* **Railway**
* **Render**

Environment variables must be configured on the hosting platform before deployment.

---

## 🔐 Security & Validation

* Only **one key per request** is accepted
* Invalid input returns proper error responses
* Graceful error handling (no crashes)
* API keys managed using environment variables
* Publicly accessible APIs

---

## 👤 Author

**Name:** Shridhi
**Email:** [shridhi1485.be23@chitkarauniversity.edu.in](mailto:shridhi1485.be23@chitkarauniversity.edu.in)
**University:** Chitkara University

---

## ✅ Status

✔ Public repository
✔ Production-ready APIs
✔ Fully compliant with BFHL Qualifier requirements

```

---

