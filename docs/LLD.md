# Low-Level Design (LLD) — GUIDOC

## 1. Introduction

This document details the Low-Level Design (LLD) of the GUIDOC application. It provides an in-depth look at the codebase structure, API endpoints, database models, and internal workflows based on the actual implementation in the repository.

## 2. Frontend Structure

The React frontend is located in the `frontend/` directory and follows a modular component-based architecture.

- **`src/components/`**: Reusable UI elements.
  - `AIAssistant/` (e.g., `AIChatWidget.jsx`, `ChatMessage.jsx`)
  - `Auth/` (Login and Registration forms)
  - `EligibilityWizard/` (Wizard form components)
  - `Navbar/`, `Footer/` (Layout components)
  - `OfficeLocator/`
- **`src/pages/`**: Main page components acting as views.
  - `Home.jsx`, `DashboardPage.jsx`, `DocumentDetails.jsx`, `MyDocumentsPage.jsx`, `ScannerPage.jsx`, `TrackerPage.jsx`, `VoiceAssistant.jsx`, `WizardPage.jsx`
  - `admin/` (Admin portal pages)
- **`src/contexts/`**: React Context providers for global state.
  - `AuthContext.jsx` (Manages user session via Firebase)
  - `NotificationContext.jsx` (Global notification state)
- **`src/services/`**: API integration files making HTTP requests to the backend.
  - `documentService.js`, `aiService.js`, `eligibilityService.js`, `userService.js`
- **`src/routes/`**: `AppRoutes.jsx` (Handles React Router DOM route definitions).
- **`src/App.jsx` & `main.jsx`**: Application entry points.

## 3. Backend Structure

The Express.js backend is located in the `backend/` directory.

- **`src/routes/v1/`**: API route definitions mapping to controllers.
  - `document.routes.js`, `ai.routes.js`, `eligibility.routes.js`, `health.routes.js`
- **`src/controllers/`**: Logic to handle HTTP requests and responses.
  - `document.controller.js`, `ai.controller.js`, `eligibility.controller.js`, `health.controller.js`
- **`src/models/`**: Mongoose schemas for MongoDB.
  - `Document.js`
- **`src/services/`**: Business logic abstractions.
  - `document.service.js`, `ai.service.js`, `eligibility.service.js`
- **`src/middleware/`**: Express middleware functions.
  - `authMiddleware.js` (Firebase token verification: `verifyToken`, `verifyAdmin`)
  - `errorHandler.js` (Centralized error handling)
- **`src/config/`**: Configuration loaders.
  - `database.js`, `env.js`
- **`src/index.js`**: Application entry point and server setup.

## 4. API Design

| Method | Endpoint | Purpose | Request | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | System health check | None | `{ status: 'ok' }` |
| `GET` | `/api/v1/documents/search` | Search documents by keywords | Query: `q` | `[ { document details... } ]` |
| `GET` | `/api/v1/documents/:slug` | Get specific document details | Params: `slug` | `{ document details... }` |
| `GET` | `/api/v1/documents/` | Get list of all documents | None | `[ { document details... } ]` |
| `GET` | `/api/v1/documents/admin/all` | Get all docs (Admin only) | Header: `Authorization` | `[ { document details... } ]` |
| `POST` | `/api/v1/documents/` | Create new document (Admin) | Header: Auth, Body: Doc data | `{ created document... }` |
| `PUT` | `/api/v1/documents/:id` | Update document (Admin) | Params: `id`, Body: Updates | `{ updated document... }` |
| `DELETE`| `/api/v1/documents/:id` | Delete document (Admin) | Params: `id` | `{ success message }` |
| `POST` | `/api/v1/ai/chat` | Send message to AI Assistant | Body: `{ messages: [...] }` | `{ responseText }` |
| `POST` | `/api/v1/eligibility` | Evaluate eligibility | Body: `{ criteria: {...} }` | `{ eligible: true/false, ... }` |

## 5. Database Design

GUIDOC primarily utilizes a single core collection for documents, offloading user management to Firebase.

### Model: `Document`

- **Fields & Data Types:**
  - `name` (String, Required, Unique): Name of the document.
  - `slug` (String, Required, Unique): URL-friendly identifier.
  - `category` (String, Enum): Category (e.g., Identity, Vehicle, Property).
  - `description` (String, Required): Detailed explanation.
  - `eligibility` ([String]): List of who can apply.
  - `requiredDocuments` ([String]): Array of needed prerequisite documents.
  - `onlineSteps`, `offlineSteps` ([String]): Array of procedural steps.
  - `fees`, `processingTime` (String): Fee details and expected time.
  - `faqs` (Array of subdocuments): `{ question, answer }`.
  - `officialWebsite`, `formUrl` (String): Relevant external links.
  - `isActive` (Boolean): Soft deletion flag.
  - `officeInfo` (Object): Details about the government department.
- **Indexes:** A text index is created on `name` (weight: 10), `category` (weight: 5), and `description` (weight: 1) for optimized search.
- **Hooks:** Pre-validate hook automatically generates the `slug` from the `name` if not provided.

## 6. Authentication Flow

1. User submits login/signup details on the React frontend.
2. `AuthContext` calls Firebase Authentication methods (`signInWithEmailAndPassword`, etc.).
3. Firebase validates credentials and returns a User object containing a JWT (Access Token).
4. For protected backend API calls (e.g., Admin routes), the frontend attaches this JWT in the `Authorization: Bearer <token>` header.
5. Backend route intercepts the request via `verifyToken` middleware, uses `firebase-admin` SDK to decode and verify the token.
6. If valid, `req.user` is populated and the request proceeds; otherwise, a 401/403 error is returned.

## 7. AI Integration

- **Where:** `VoiceAssistant.jsx`, `AIChatWidget.jsx` components.
- **Request Flow:** User enters text/voice. The frontend sends the chat history to the `POST /api/v1/ai/chat` endpoint.
- **Processing:** `ai.controller.js` forwards the request to `ai.service.js`.
- **API Integration:** The backend uses the official `@google/genai` or relevant Gemini HTTP client, passing the `GEMINI_API_KEY` from environment variables.
- **Response:** The text response from Gemini is cleaned and returned to the frontend.
- **Security:** The Gemini API key is strictly kept in the backend `.env` file to prevent client-side exposure and abuse.

## 8. Important Modules

- **`errorHandler.js` (Backend):** Intercepts all thrown errors and formats them into a standard JSON response (`{ status, message, stack }`).
- **`Document.js` Schema (Backend):** Central source of truth for the document structure, handling default values, validation, and search indexing.
- **`AuthContext.jsx` (Frontend):** Wraps the application to provide real-time user session state across all components without prop drilling.

## 9. Error Handling

- **Frontend:** Axios interceptors or `try/catch` blocks in services catch API errors. These are usually surfaced to the user via UI toast notifications (handled by `NotificationContext`).
- **Backend:** Uses an `errorHandler` middleware. Synchronous errors are caught natively, and async route handlers typically use `try/catch` wrapping or an async error wrapper to forward errors to the middleware via `next(err)`.

## 10. Sequence Diagrams

### Document Search Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant DocumentController
    participant MongoDB
    
    User->>Frontend: Types search query "Aadhar"
    Frontend->>DocumentController: GET /api/v1/documents/search?q=Aadhar
    DocumentController->>MongoDB: Query Text Index ($text: { $search: "Aadhar" })
    MongoDB-->>DocumentController: Return matches
    DocumentController-->>Frontend: JSON response [documents]
    Frontend-->>User: Renders search results
```

### AI Assistant Chat

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant AIController
    participant GeminiAPI
    
    User->>Frontend: Asks "How to get a passport?"
    Frontend->>AIController: POST /api/v1/ai/chat { message }
    AIController->>GeminiAPI: Prompt injection + user message
    GeminiAPI-->>AIController: LLM response
    AIController-->>Frontend: Cleaned text response
    Frontend-->>User: Displays AI reply
```

## 11. Future Technical Improvements

- **Database:** Migrate user-specific features (like saved documents or trackers) currently relying on local storage or Firebase custom claims to a dedicated `User` MongoDB collection.
- **Backend Cache:** Introduce Redis to cache heavy AI responses or static document lists.
- **Testing:** Implement automated unit tests (Jest) for backend services and controllers.
