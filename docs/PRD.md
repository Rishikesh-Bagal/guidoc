# Product Requirements Document (PRD) — GUIDOC

## 1. Product Overview

- **Product Name:** GUIDOC
- **Product Vision:** To become the definitive, intelligent, and user-friendly portal for citizens to navigate complex government bureaucracy.
- **Product Objective:** To reduce the time, effort, and confusion associated with applying for government documents by providing clear, step-by-step guidance, AI-driven assistance, and an eligibility verification wizard.

## 2. Problem Statement

Citizens frequently struggle with applying for essential government documents (such as Passports, Driving Licenses, or PAN Cards). Information is often scattered across poorly maintained official websites, procedures change without clear notice, and it is difficult to determine eligibility or exactly which prerequisite documents are required. This leads to wasted time, multiple visits to government offices, and high reliance on expensive third-party agents.

## 3. Target Users

- **General Citizens:** Individuals needing basic identity or property documents.
- **Students & Youth:** People applying for educational certificates, scholarships, or first-time IDs.
- **Senior Citizens:** Users who may struggle with complex digital interfaces and prefer voice-assisted guidance.
- **Rural Population:** Users seeking guidance in regional languages (Hindi support).

## 4. User Pain Points

- Information fragmentation across different portals.
- Complex and highly bureaucratic language.
- Uncertainty regarding document eligibility.
- Lack of centralized tracking for application requirements.
- Accessibility barriers for users not proficient with standard search interfaces.

## 5. Product Goals

- Centralize accurate information for major government documents.
- Provide an intuitive and accessible interface (including voice support).
- Enable instant eligibility checks to prevent application rejections.
- Leverage AI to provide conversational answers to specific, nuanced queries.

## 6. Product Features

| Feature | Description | Status |
| :--- | :--- | :--- |
| **User Authentication** | Secure sign-up, login, and session management. | Implemented |
| **Document Discovery** | Lightning-fast semantic search for documents by category and keyword. | Implemented |
| **Document Guidance** | Detailed online and offline step-by-step procedures, fees, and requirements. | Implemented |
| **AI Assistant** | Chat widget to answer contextual questions regarding documents. | Implemented |
| **Voice Support** | Web-based voice assistant for hands-free interactions and accessibility. | Implemented |
| **Eligibility Wizard** | Interactive wizard assessing user criteria against document rules. | Implemented |
| **Application Tracker** | Interface to help users manually track their real-world application stages. | Implemented |
| **Admin Portal** | Dashboard for administrators to add/edit/delete documents. | Implemented |
| **Push Notifications** | Proactive alerts for document updates or status changes. | **Planned** |
| **Document OCR** | Automatic parsing of uploaded physical documents. | **Planned** |
| **Payment Gateway** | Direct fee payment capability. | **Planned** |

## 7. User Stories

- **As a general user**, I want to search for "Driving License", so that I can see the exact steps and fees required to apply.
- **As a user unsure of my eligibility**, I want to use the Eligibility Wizard, so that I don't waste time applying for a document I do not qualify for.
- **As a senior citizen**, I want to use the Voice Assistant, so that I can ask questions naturally without having to type.
- **As an administrator**, I want to log into an admin portal, so that I can securely update document procedures when government rules change.

## 8. Functional Requirements

- **FR-01:** The system shall allow users to register and log in using an email and password via Firebase Auth.
- **FR-02:** The system shall provide a search bar that returns relevant document results based on name, category, and description.
- **FR-03:** The system shall display a dedicated page for each document showing prerequisites, online steps, offline steps, fees, and processing time.
- **FR-04:** The system shall provide an AI chat interface that sends user queries to the backend and returns a conversational response based on the Gemini API.
- **FR-05:** The system shall include a Voice Assistant page utilizing browser speech recognition.
- **FR-06:** The system shall restrict document creation, modification, and deletion endpoints to administrators only.

## 9. Non-Functional Requirements

- **Performance:** Document search queries should return results in under 500ms.
- **Security:** API endpoints modifying data must require a valid JWT token. API keys (Gemini) must not be exposed to the client.
- **Scalability:** The backend must be stateless to support multiple container instances.
- **Usability:** The UI must be fully responsive, working seamlessly on mobile and desktop devices.
- **Accessibility:** Ensure high contrast, clear fonts, and Voice support for better accessibility.

## 10. User Flow

```mermaid
flowchart TD
    Start((Start)) --> VisitHome[Visit Home Page]
    VisitHome --> Search[Search for Document]
    VisitHome --> Wizard[Use Eligibility Wizard]
    VisitHome --> AI[Ask AI Assistant]
    
    Search --> DocDetails[View Document Details]
    Wizard --> DocDetails
    AI --> DocDetails
    
    DocDetails --> AuthCheck{Is Logged In?}
    AuthCheck -- Yes --> Save[Save to Dashboard/Tracker]
    AuthCheck -- No --> Login[Login / Register]
    Login --> Save
```

## 11. Success Metrics

- **User Engagement:** Daily Active Users (DAU) and Monthly Active Users (MAU).
- **Search Success Rate:** Percentage of searches that result in a user viewing a document details page.
- **AI Assistant Usage:** Number of queries processed by the AI Assistant per user session.
- **Wizard Completion Rate:** Percentage of users who start the Eligibility Wizard and reach the final result.

## 12. Scope

### In Scope
- Web application (React frontend).
- REST API and database for document storage.
- Search functionality and categorization.
- AI Chat and Voice assistance functionality.
- User authentication.

### Out of Scope
- Direct integrations with actual government portals (e.g., auto-filling forms on external sites).
- Processing actual government applications.
- Legal representation or guaranteed application approval.

## 13. Future Roadmap

- **Phase 1 (Current):** Core guidance, AI integration, Search, Authentication.
- **Phase 2:** OCR capabilities to verify user documents locally before they go to the government office.
- **Phase 3:** Push notifications for tracked application milestones.
- **Phase 4:** Dedicated mobile applications (React Native) for broader reach.
