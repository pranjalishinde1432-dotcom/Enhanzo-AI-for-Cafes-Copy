# Enhanzo – AI-Powered Cafe Business Intelligence Platform

Enhanzo is a cafe business intelligence platform designed to help cafe owners collect business information, organise operational data and explore data-driven insights through an interactive web application.

The project combines a React-based frontend with a Python Flask backend and Supabase database integration. It also includes an AI service architecture for exploring cafe survey data and menu analysis.

> **Project type:** Collaborative Team Project  
> **Project status:** Development / Foundational Implementation  
> **Attribution:** Developed collaboratively. Please add the names of the actual project contributors and link to the original project repository where applicable.

---

## Project Overview

The cafe industry involves multiple business decisions related to menu offerings, customer preferences and business performance.

Enhanzo aims to provide a digital platform for collecting cafe business information and supporting business analysis through structured data workflows.

The application includes a frontend dashboard, backend API services, database integration and an AI service module.

## Key Components

### 1. Business Information Management
- Collects cafe and business-related information.
- Provides API endpoints to submit business details.
- Retrieves saved business information through backend services.

### 2. Interactive Dashboard
- React-based user interface.
- Dashboard pages for displaying and managing application information.
- User authentication context and protected route components.

### 3. Data Management
- Supabase integration for database operations.
- SQL schema for database structure.
- Excel-based cafe survey data included in the backend data directory.

### 4. AI Service Architecture
- AI service module using LlamaIndex.
- Google Gemini integration configured for language and multimodal tasks.
- Hugging Face sentence-transformer embeddings.
- Local vector index storage for survey-data retrieval.
- Menu image analysis functionality defined in the AI service module.

**Implementation note:** Some AI-facing API endpoints are currently disabled or return placeholder responses. The presence of the AI service module does not mean every AI feature is currently available through the application.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python, Flask |
| API | Flask REST endpoints |
| Database | Supabase |
| Database Schema | SQL |
| AI Integration | Google Gemini, LlamaIndex |
| Embeddings | Hugging Face Sentence Transformers |
| Data Processing | Pandas, OpenPyXL |
| HTTP Client | Axios |
| Version Control | Git, GitHub |

---

## Project Architecture

The application follows a frontend-backend architecture.

```text
                 ENHANZO PLATFORM
                        |
             +----------+----------+
             |                     |
        React Frontend         Python Backend
             |                     |
       User Interface          Flask API
             |                     |
       Axios Requests       API Endpoints
                                   |
                         +---------+---------+
                         |                   |
                     Supabase            AI Service
                     Database        Gemini / LlamaIndex
                                             |
                                      Survey Data and
                                      Vector Storage
```

---

## Project Directory Structure

```text
Enhanzo_AI_for_Cafes/
│
├── backend/
│   ├── app.py
│   ├── routes.py
│   ├── routes_api.py
│   ├── ai_service.py
│   ├── schema.sql
│   ├── requirements.txt
│   ├── available_models.txt
│   ├── check_models.py
│   │
│   ├── data/
│   │   └── Cafes Data Collection (Responses).xlsx
│   │
│   └── storage/
│       ├── default__vector_store.json
│       ├── docstore.json
│       ├── graph_store.json
│       └── index_store.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── frontend_old/
│   ├── static/
│   └── templates/
│
└── README.md
```

---

## Installation and Setup

### Prerequisites

Install the following before running the application:

- Python 3.10 or a compatible version
- Node.js and npm
- Git
- A Supabase project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Enhanzo-AI-for-Cafes
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the environment variables in a `.env` file:

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_key
GOOGLE_API_KEY=your_google_api_key
```

Start the Flask application:

```bash
python app.py
```

The backend is configured to run at:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file using `.env.example` as a reference:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_KEY=your_supabase_anon_key
VITE_API_BASE_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local development URL displayed in the terminal, usually:

```text
http://localhost:5173
```

---

## API Endpoints

The backend defines the following API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend status response |
| POST | `/api/business-details` | Submit business information |
| GET | `/api/business-details` | Retrieve business information |
| POST | `/api/upload-survey` | Survey upload endpoint (currently disabled) |
| POST | `/api/chat` | Chat endpoint (currently placeholder) |
| GET | `/api/chat/history` | Chat history endpoint (currently returns an empty list) |

---

## Database

The project uses Supabase for database integration.

The backend includes:
- Supabase client configuration.
- Business details insertion and retrieval.
- SQL schema file (`schema.sql`).

The database must be configured with the required tables and access policies before the application can use persistent data successfully.

---

## Future Development Scope

Potential areas for further development include:

- Enabling the AI-powered cafe recommendation workflow.
- Completing survey-data upload and processing.
- Integrating the AI service with the frontend chat interface.
- Expanding cafe performance analytics.
- Improving data visualisation and reporting.
- Strengthening authentication and database access controls.

These are development opportunities, not claims that the features are already implemented.

---

## Security Considerations

- Keep API keys and database credentials in environment variables.
- Never commit `.env` files containing actual credentials.
- Review Supabase Row Level Security (RLS) policies.
- Avoid publishing private survey responses or personal information.
- Review all configuration files before making the repository public.

---

## Team Contribution

This project was developed collaboratively.

**Project contributors:** Add the actual names of the team members and describe their respective contributions here.

---

## Project Disclaimer

This repository represents a collaborative project codebase. Features and services may require additional configuration, integration and testing. The documentation describes the structure and implementation visible in the repository and does not imply that all components are production-ready.

