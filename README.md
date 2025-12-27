# VerifyPro

VerifyPro is a comprehensive full-stack application designed for automated document verification, signature authentication, and intelligent chatbot assistance.

## 🚀 Tech Stack

### Frontend
- **Framework:** [Next.js](https://nextjs.org/) (React)
- **Styling:** Tailwind CSS (inferred), CSS Modules
- **Language:** TypeScript

### Backend Services
The backend is composed of two microservices:

1.  **Express Service (Node.js)**
    -   Primary API Gateway & Business Logic
    -   Authentication (JWT)
    -   Email Services (Nodemailer)
    -   Database Integration (MongoDB)

2.  **FastAPI Service (Python)**
    -   AI & ML Operations
    -   OCR (Optical Character Recognition) using OpenCV
    -   LLM Integration (Gemini, IBM WatsonX, AWS Bedrock)
    -   Vector Embeddings & PDF Processing

### Database & Storage
-   **MongoDB:** Primary transactional database
-   **Supabase:** Vector storage / Additional data services

## 🛠️ Prerequisites

-   **Node.js** (v18+ recommended)
-   **Python** (v3.9+)
-   **npm** or **yarn**
-   **pip**

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone <repository_url>
cd VerifyPro
```

### 2. Install Frontend Dependencies
```bash
cd client
npm install
```

### 3. Install Express Backend Dependencies
```bash
cd ../server/express_service
npm install
```

### 4. Install FastAPI Backend Dependencies
```bash
cd ../fastapi_service
pip install -r requirements.txt
```

## 🔑 Environment Variables

You need to set up environment variables for each service. Create a `.env` file in the respective directories.

### Client (`client/.env.local`)
```properties
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
```

### Express Backend (`server/express_service/.env`)
```properties
PORT=8080
CORS_ORIGIN=http://localhost:3000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string

# Authentication
ACCESS_TOKEN_SECRET=your_access_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_secret
REFRESH_TOKEN_EXPIRY=10d

# Microservices
OCR_SERVICE_BASE_URL=http://localhost:8000

# Email (Nodemailer)
GMAIL_USER=your_email@gmail.com
GMAIL_APP_PASSWORD=your_app_password
# OR SMTP
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=user
SMTP_PASS=password
```

### FastAPI Backend (`server/fastapi_service/.env`)
```properties
# Google Gemini
GEMINI_API_KEY=your_gemini_key
GEMINI_REGION=us-central1

# AWS (Bedrock/Langchain)
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key

# IBM WatsonX
IBM_API_KEY=your_ibm_api_key
IBM_PROJECT_ID=your_ibm_project_id

# Supabase
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_key
```

## 🏃‍♂️ How to Run

You can run each service individually in separate terminals:

**1. Start FastAPI Service**
```bash
cd server/fastapi_service
python run.py
# Runs on http://localhost:8000
```

**2. Start Express Service**
```bash
cd server/express_service
npm run dev
# Runs on http://localhost:8080
```

**3. Start Frontend**
```bash
cd client
npm run dev
# Runs on http://localhost:3000
```

---
**Alternative: Helper Script**
If configured correctly (Python & Node in PATH), you can try the helper script from the root:
```bash
python simple_run.py
```

## 🚀 Deployment

-   **Frontend:** Deploy the `client` folder to **Vercel** or **Netlify**. Ensure `NEXT_PUBLIC_API_URL` points to your production backend.
-   **Backends:**
    -   Deploy `server/express_service` to **Render/Railway/Heroku** (Node.js environment).
    -   Deploy `server/fastapi_service` to **Render/Railway/AWS Lambda** (Python environment).
-   **Database:** Use **MongoDB Atlas** for the database and **Supabase** for vector/auth services if needed.

## 👥 Contributors

-   **Nischala GS**
-   **Dimpana Jadhav**
-   **Tanmay Anand**
