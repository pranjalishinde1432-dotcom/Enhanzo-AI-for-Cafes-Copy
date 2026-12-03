# Enhanzo – AI-Powered Cafe Business Intelligence Platform

An intelligent cafe business platform designed to organise business information, collect cafe survey data and explore data-driven insights through a modern web application.

## Project Overview

Enhanzo is a cafe business intelligence platform that brings together business information management, data collection and AI-oriented analysis.

The application uses React.js for its frontend, Python Flask for backend API development and Supabase for database integration. Its AI service module includes Google Gemini and LlamaIndex components for exploring cafe survey data and analysing menu information.

## Key Modules

### 1. Business Information Management
- Collect cafe and business-related information.
- Submit business details through backend APIs.
- Retrieve stored business information.
- Integrate application data with Supabase.

### 2. Interactive Dashboard
- React-based user interface.
- Dashboard pages for business information and analysis.
- Login and registration interfaces.
- Profile management interface.
- Protected route components.

### 3. Data Collection and Management
- Cafe survey data management.
- Excel-based data collection dataset.
- Structured database schema.
- Supabase database integration.

### 4. AI and Data Analysis
- Google Gemini integration in the AI service module.
- LlamaIndex-based document indexing.
- Hugging Face sentence-transformer embeddings.
- Vector storage for survey-data retrieval.
- Menu image analysis functionality.

*Note: Some AI-related API endpoints are currently disabled or implemented as placeholders in the supplied codebase.*

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python, Flask |
| API | Flask REST API |
| Database | Supabase |
| Database Schema | SQL |
| AI Integration | Google Gemini |
| AI Framework | LlamaIndex |
| Embeddings | Hugging Face |
| Data Processing | Pandas, OpenPyXL |
| API Communication | Axios |
| Version Control | Git, GitHub |

## System Architecture

```text
             ENHANZO APPLICATION
                       |
              React.js Frontend
                       |
                  Axios API
                       |
                 Python Flask
                       |
            +----------+----------+
            |                     |
        Supabase              AI Service
        Database                  |
                            Google Gemini
                                  |
                              LlamaIndex
                                  |
                           Survey Data
                           Vector Storage
```

## Project Structure

```text
Enhanzo/
│
├── backend/
│   ├── app.py
│   ├── routes.py
│   ├── routes_api.py
│   ├── ai_service.py
│   ├── schema.sql
│   ├── requirements.txt
│   ├── data/
│   └── storage/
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
│   ├── package.json
│   └── vite.config.js
│
├── frontend_old/
├── requirements.txt
└── README.md
```

## Installation and Setup

### Prerequisites

- Python
- Node.js and npm
- Git
- Supabase account

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Enhanzo_AI_for_Cafes
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt
```

Create a `.env` file in the backend directory:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
GOOGLE_API_KEY=your_google_api_key
```

Run the Flask backend:

```bash
python app.py
```

Backend URL:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

Frontend development URL:

```text
http://localhost:5173
```

Configure the frontend environment variables using `.env.example`.

## Database Integration

Supabase is used for database connectivity and business information management.

The backend includes:

- Supabase client configuration.
- Business details insertion.
- Business details retrieval.
- SQL database schema.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend status |
| POST | `/api/business-details` | Save business information |
| GET | `/api/business-details` | Retrieve business information |
| POST | `/api/upload-survey` | Survey upload endpoint (disabled) |
| POST | `/api/chat` | Chat endpoint (placeholder implementation) |
| GET | `/api/chat/history` | Retrieve chat history (currently returns an empty list) |

## Future Enhancements

- Complete AI-powered cafe recommendations.
- Enable survey upload and processing.
- Integrate AI responses with the frontend.
- Develop interactive business analytics dashboards.
- Improve data visualisation.
- Expand menu analysis functionality.

## Security Considerations

- Store API keys in environment variables.
- Configure Supabase Row Level Security.
- Protect database credentials.
- Avoid publishing private survey information.
- Review environment files before deployment.

## Project Information

**Project:** Enhanzo – AI for Cafes  
**Category:** Cafe Business Intelligence / Web Application  
**Architecture:** Frontend and Backend Application  
**Technologies:** React.js, Python Flask, Supabase, Google Gemini and LlamaIndex
