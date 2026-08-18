# High-Level Design (HLD) — GUIDOC

## 1. Introduction

**Project Name:** GUIDOC
**Project Purpose:** An AI-powered platform designed to help citizens navigate government document application processes effortlessly through guided workflows, semantic search, and intelligent voice assistance.
**Problem Being Solved:** Citizens often face confusion, lack of clear information, and complex procedures when applying for government documents. GUIDOC centralizes and simplifies this information.
**High-Level Solution:** A web-based platform providing step-by-step guidance, AI conversational support, an eligibility wizard, and a centralized database of document procedures.

## 2. System Overview

GUIDOC operates as a modern Single Page Application (SPA). Users interact with a React frontend that handles routing and state. Authentication is securely managed by Firebase Auth. Once authenticated, the frontend communicates via REST APIs with an Express.js backend. The backend processes requests, queries the MongoDB database for document information, and integrates with the Google Gemini API to provide intelligent AI assistant responses and eligibility logic.

## 3. System Architecture

```mermaid
flowchart TD
    User([User]) -->|Interacts with UI| Frontend[React Frontend]
    Frontend -->|Login/Register| Firebase[Firebase Auth]
    Frontend -->|REST API Calls| Backend[Express.js Backend]
    
    Backend -->|CRUD Operations| DB[(MongoDB Atlas)]
    Backend -->|AI Prompts| Gemini[Google Gemini API]
    
    Firebase -.->|Provides JWT| Frontend
    Frontend -.->|Sends Token in Header| Backend
```

## 4. Major Components

- **Frontend:** Built with React and Vite. Handles UI rendering, user interactions, search, wizard forms, and AI chat interfaces. (Implemented)
- **Backend:** Express.js REST API providing endpoints for documents, AI chat, eligibility, and health checks. (Implemented)
- **Authentication:** Firebase Authentication manages user registration, login, and token generation. There is no custom user database table; identity is federated via Firebase. (Implemented)
- **Database:** MongoDB Atlas storing document metadata, steps, FAQs, and office information. (Implemented)
- **AI Assistant:** Integration with Google Gemini API to provide conversational responses to user queries regarding document processes. (Implemented)
- **Voice Support:** A web-based voice assistant utilizing the Web Speech API on the frontend to allow voice-driven interactions. (Implemented)
- **Eligibility Wizard:** An interactive wizard to help users check if they qualify for specific documents. (Implemented)
- **Document Scanner/OCR:** Upload documents to automatically parse and verify details. (**Planned / Future Implementation**)
- **Payment Gateway:** Direct fee payment integrations. (**Planned / Future Implementation**)

## 5. Technology Stack

| Technology | Purpose | Where it is used |
| :--- | :--- | :--- |
| **React + Vite** | SPA Framework & Build Tool | Frontend |
| **Vanilla CSS** | Styling and Design System | Frontend |
| **Node.js + Express.js** | REST API Server | Backend |
| **MongoDB (Mongoose)** | NoSQL Database | Backend (Data Layer) |
| **Firebase Auth** | User Authentication | Frontend / Backend Middleware |
| **Google Gemini API** | AI / LLM Capabilities | Backend (AI Service) |
| **Vercel / Netlify** | Frontend Hosting | Deployment |
| **Render** | Backend Hosting | Deployment |

## 6. Data Flow

### User Authentication Flow
1. User enters credentials on the Frontend.
2. Frontend sends credentials to Firebase Auth.
3. Firebase Auth returns a JWT (JSON Web Token).
4. Frontend attaches this JWT as a Bearer token in subsequent API requests.
5. Backend middleware verifies the token using Firebase Admin SDK.

### Document Search Flow
1. User enters a query in the search bar.
2. Frontend sends a `GET /api/v1/documents/search?q=query` request to the Backend.
3. Backend performs a text-index search on MongoDB.
4. Backend returns a list of matched documents.
5. Frontend renders the search results.

### AI Assistance Flow
1. User sends a message via the AI Chat Widget or Voice Assistant.
2. Frontend sends a `POST /api/v1/ai/chat` request containing the user's message.
3. Backend constructs a prompt and calls the Google Gemini API.
4. Gemini API returns the generated response.
5. Backend forwards the text response to the Frontend for display.

## 7. Security Considerations

- **Authentication:** Relies on industry-standard Firebase Authentication.
- **Authorization:** Backend implements role-based middleware (`verifyAdmin`) to restrict CRUD operations on documents to administrators.
- **API Security:** Backend utilizes `helmet` for secure HTTP headers, `cors` for origin restriction, and `express-rate-limit` to prevent abuse.
- **Environment Variables:** Sensitive credentials (MongoDB URI, Gemini API Key, Firebase service account) are securely stored in `.env` files and never exposed to the frontend.
- **Input Validation:** Mongoose schemas enforce data validation and sanitization before writing to the database.

## 8. Scalability and Performance

- **Frontend:** Built with Vite for optimized bundling. Uses static assets that can be easily cached and served via a CDN.
- **Backend:** Express backend is stateless, allowing for horizontal scaling behind a load balancer. 
- **Database:** MongoDB allows flexible schema scaling. Text indexes are used to optimize search queries. 
- **Future Scale:** Caching layer (like Redis) could be introduced for frequently accessed documents to reduce database reads.

## 9. Deployment Architecture

The application is deployed using a decoupled architecture:
- **Frontend** is hosted on Vercel or Netlify, acting as a global CDN for fast static delivery.
- **Backend** is hosted on Render, scaling automatically based on incoming API traffic.
- **Database** is hosted on MongoDB Atlas, ensuring high availability and automated backups.

## 10. Future Improvements

- **Push Notifications:** Implementing proactive alerts for application status updates.
- **OCR Integration:** Automatically reading physical documents using Vision APIs.
- **Mobile Application:** Building a React Native version for iOS and Android platforms.
- **Localization Enhancements:** Adding robust support for regional Indian languages beyond English and Hindi.
