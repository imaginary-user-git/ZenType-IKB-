# ZenType Bachelor's Thesis Outline

**Thesis Title:**  
# Development of a Secure, AI-Enhanced Web-Based Typing Performance Assessment System

**Alternative Titles (for consideration):**
- *Design and Implementation of ZenType: A GDPR-Compliant Typing Test Platform with AI-Powered Content Generation*
- *Building a Modern Typing Assessment Application: Architecture, Security, and AI Integration*

---

**Student:** [Your Name]  
**Supervisor:** [Supervisor Name]  
**Programme:** Information Systems and Cyber Security  
**Institution:** Vilnius University, Kaunas Faculty  
**Institute:** Institute of Social Sciences and Applied Informatics (ISSAI)  
**Year:** 2025

---

## Document Navigation

| Section | Page Est. | Status |
|---------|-----------|--------|
| Title Pages | 2 | ⬜ |
| Table of Contents | 1 | ⬜ |
| List of Figures | 1 | ⬜ |
| List of Tables | 1 | ⬜ |
| List of Abbreviations | 1 | ⬜ |
| Summary (Lithuanian) | 1 | ⬜ |
| **Introduction** | 2 | ⬜ |
| **1. Analytical Part** | 12-15 | ⬜ |
| **2. Technical Task** | 2 | ⬜ |
| **3. Project Part** | 12-15 | ⬜ |
| **4. Software Implementation** | 10-12 | ⬜ |
| **Conclusions & Recommendations** | 2 | ⬜ |
| List of References | 2 | ⬜ |
| Summary (English) | 1 | ⬜ |
| Annexes | 10+ | ⬜ |
| **TOTAL** | **55-65 pages** | — |

---

## INITIAL PAGES

### Title Page (Page 1 - Unnumbered)
```
VILNIUS UNIVERSITY
KAUNAS FACULTY
INSTITUTE OF SOCIAL SCIENCES AND APPLIED INFORMATICS

[Student Full Name]

DEVELOPMENT OF A SECURE, AI-ENHANCED WEB-BASED 
TYPING PERFORMANCE ASSESSMENT SYSTEM

Bachelor's Thesis

Information Systems and Cyber Security Study Programme
State code 6121BX012

Supervisor: [Title, Name Surname]

Kaunas, 2025
```

### Title Page (Page 2 - Unnumbered)
*Internal title page with confirmation signatures*

### Table of Contents
*Automatic generation using Word processor*

### List of Figures
*All figures numbered sequentially (Figure 1, Figure 2, etc.)*

### List of Tables
*All tables numbered sequentially (Table 1, Table 2, etc.)*

### List of Abbreviations

| Abbreviation | Full Form |
|--------------|-----------|
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| CORS | Cross-Origin Resource Sharing |
| CRUD | Create, Read, Update, Delete |
| DB | Database |
| DBMS | Database Management System |
| GDPR | General Data Protection Regulation |
| IS | Information System |
| JSON | JavaScript Object Notation |
| JWT | JSON Web Token |
| LLM | Large Language Model |
| NoSQL | Non-Relational Database |
| RBAC | Role-Based Access Control |
| REST | Representational State Transfer |
| SDK | Software Development Kit |
| SSR | Server-Side Rendering |
| UI | User Interface |
| UID | Unique Identifier |
| UX | User Experience |
| WPM | Words Per Minute |

### Summary (Lithuanian)
*Santrauka - approximately 3000 characters covering aim, objectives, methods, results, conclusions*

---

## INTRODUCTION (2 pages)

### Relevance of the Topic
The thesis addresses the growing demand for digital typing proficiency assessment tools in educational and professional contexts. With the increasing digitisation of workplaces and the rise of remote work, typing speed and accuracy have become critical professional competencies. Existing solutions often lack modern features such as AI-powered content generation, comprehensive privacy compliance (GDPR), and secure cloud-based architecture. This thesis develops ZenType—a web-based typing assessment platform that addresses these gaps.

**Relevance dimensions:**
- **Enterprise relevance:** Modern workplaces require efficient typing skills assessment tools
- **Educational relevance:** Universities and training institutions need standardised typing evaluation
- **Global practice relevance:** Existing platforms lack comprehensive GDPR compliance and AI integration

### Research Problem
How to design and implement a secure, scalable web-based typing assessment system that integrates AI-powered content generation while ensuring full GDPR compliance and delivering a high-quality user experience comparable to industry-leading solutions?

### Object of the Thesis
The development process of a cloud-based typing performance assessment information system with AI integration and privacy-compliant architecture.

### Aim of the Thesis
To develop a secure, GDPR-compliant web-based typing performance assessment system that leverages AI for dynamic content generation while providing an intuitive user experience and reliable performance metrics.

### Objectives of the Thesis
1. To analyse existing typing test platforms, their features, limitations, and technological approaches, identifying opportunities for improvement
2. To examine GDPR requirements and security best practices applicable to web-based assessment systems handling user performance data
3. To design the architecture of a typing assessment information system incorporating AI integration, real-time performance tracking, and role-based access control
4. To implement the designed system using modern web technologies (Next.js, Firebase, TypeScript) with emphasis on security and user experience
5. To test and evaluate the developed system against established criteria, comparing functionality with existing solutions

### Research Methods
- **Analytical methods:** Literature review, comparative analysis of existing solutions, requirements analysis
- **Design methods:** UML modelling, database schema design, RESTful API design, user interface prototyping
- **Implementation methods:** Agile development methodology, iterative refinement, AI-assisted development

### IS Design Methods, Measures, and Tools
- **Requirements specification:** User stories, functional requirements documentation
- **System modelling:** Entity-Relationship diagrams, component diagrams, sequence diagrams
- **Development stack:** Next.js 14 (React framework), TypeScript, Firebase (Authentication, Firestore, Cloud Functions, App Hosting)
- **AI integration:** Google Gemini API for content generation
- **Design tools:** Figma (UI/UX), draw.io (diagrams)

### Brief Overview of Results
The thesis resulted in a fully functional typing assessment platform (ZenType) deployed in production, featuring:
- 528 pre-made typing tests across 10 categories and 3 difficulty levels
- AI-powered custom test generation with rate limiting (5 tests/day for free tier)
- Real-time WPM and accuracy calculation using industry-standard formulas
- GDPR-compliant user data management with self-deletion capability
- Administrative panel for user and subscription management

### Difficulties and Limitations
- API rate limiting constraints for AI content generation
- CORS configuration challenges in Firebase App Hosting environment
- Balancing feature richness with system performance

### Justification of Logical Structure
The thesis follows the standard structure for information systems development: analytical foundation establishing context and requirements, followed by technical specification, system design, and implementation documentation.

### Most Significant Literary Sources
The thesis draws upon academic literature in web development, cybersecurity, GDPR compliance, and typing assessment methodology. Key sources include Firebase documentation, Next.js official guides, GDPR regulatory texts, and MonkeyType's open-source implementation for WPM calculation formulas.

### Implementation Status
The developed system is deployed and operational at the production URL, with verified functionality across all core features.

### Structure and Scope
The thesis comprises an introduction, four main chapters (Analytical Part, Technical Task, Project Part, Software Implementation), conclusions, and annexes. The main text contains approximately 50 pages, X tables, Y figures, and Z annexes.

---

## 1. ANALYTICAL PART (12-15 pages)

### 1.1. Analysis of the Problem Domain

#### 1.1.1. Typing Proficiency in the Digital Era
- Evolution of typing skills requirements in professional contexts
- Importance of standardised typing assessment
- Current challenges in typing education and evaluation

#### 1.1.2. Characteristics of Typing Assessment Systems
- Key metrics: Words Per Minute (WPM), accuracy, consistency
- Assessment methodologies: timed tests, accuracy-focused tests, adaptive testing
- User experience considerations in typing applications

#### 1.1.3. AI Integration in Educational Software
- Role of Large Language Models in content generation
- Benefits and challenges of AI-powered educational tools
- Ethical considerations in AI-generated assessment content

### 1.2. Analysis of Existing Solutions

#### 1.2.1. MonkeyType
- Open-source typing test platform
- Features: customisable tests, multiple modes, themes
- Strengths: excellent UX, accurate WPM calculation, community-driven
- Limitations: no AI content generation, limited enterprise features

#### 1.2.2. TypeRacer
- Competitive typing platform with multiplayer functionality
- Features: racing format, global leaderboards, educational integration
- Strengths: gamification, engagement
- Limitations: dated interface, limited customisation

#### 1.2.3. Keybr
- Adaptive typing tutor with learning algorithms
- Features: personalised lessons, progress tracking
- Strengths: learning-focused, data-driven improvement suggestions
- Limitations: not assessment-focused, no custom content

#### 1.2.4. 10FastFingers
- Speed-focused typing test platform
- Features: multilingual support, competitions
- Strengths: simple, fast, widely used
- Limitations: limited features, no AI integration

#### 1.2.5. Comparative Analysis Summary

| Feature | MonkeyType | TypeRacer | Keybr | 10FastFingers | ZenType |
|---------|------------|-----------|-------|---------------|---------|
| WPM Tracking | ✅ | ✅ | ✅ | ✅ | ✅ |
| Accuracy Metrics | ✅ | ⚠️ | ✅ | ⚠️ | ✅ |
| AI Content Generation | ❌ | ❌ | ❌ | ❌ | ✅ |
| Custom Tests | ⚠️ | ❌ | ❌ | ❌ | ✅ |
| GDPR Compliance | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ✅ |
| User Accounts | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin Panel | ❌ | ❌ | ❌ | ❌ | ✅ |
| Cloud-Native | ❌ | ✅ | ✅ | ✅ | ✅ |
| Open Source | ✅ | ❌ | ❌ | ❌ | ❌ |

### 1.3. Technology Stack Analysis

#### 1.3.1. Frontend Framework Selection
- Comparison: React, Vue.js, Angular, Next.js
- Selection rationale: Next.js for SSR, API routes, and TypeScript integration
- Benefits for typing application: performance, SEO, developer experience

#### 1.3.2. Backend and Database Selection
- Comparison: Traditional servers vs. serverless (Firebase)
- Firebase ecosystem benefits: Authentication, Firestore, Cloud Functions, App Hosting
- NoSQL suitability for user performance data

#### 1.3.3. AI Integration Options
- Comparison: OpenAI GPT, Google Gemini, Anthropic Claude
- Selection: Google Gemini API (integration with Firebase ecosystem)
- Rate limiting and cost management strategies

#### 1.3.4. Security and Compliance Considerations
- GDPR requirements for EU data processing
- Firebase security rules and authentication
- Data encryption and privacy by design

### 1.4. Requirements for the New System

#### 1.4.1. Functional Requirements
1. User registration and authentication (email/password, Google OAuth)
2. Typing test execution with real-time feedback
3. Performance metrics calculation and storage
4. Pre-made test library with categorisation
5. AI-powered custom test generation
6. User profile and statistics dashboard
7. Leaderboard and ranking system
8. Administrative user management
9. Account self-deletion (GDPR compliance)
10. Theme and font customisation

#### 1.4.2. Non-Functional Requirements
1. Response time < 100ms for typing input
2. 99.9% uptime availability
3. GDPR compliance for EU users
4. Mobile-responsive design
5. Cross-browser compatibility
6. Scalability to 10,000+ concurrent users

#### 1.4.3. Security Requirements
1. Secure authentication with JWT tokens
2. Server-side data validation
3. Firestore security rules enforcement
4. HTTPS encryption
5. Role-based access control (RBAC)
6. Audit logging for administrative actions

### 1.5. Summary of Analytical Part
*Synthesis of findings, justification for development approach, identified gaps that ZenType addresses*

---

## 2. TECHNICAL TASK (2 pages)

### 2.1. Title of Thesis
Development of a Secure, AI-Enhanced Web-Based Typing Performance Assessment System

### 2.2. Content of Analytical and Research Study
- Analysis of typing assessment domain and existing solutions
- Comparative evaluation of technology stacks
- GDPR compliance requirements examination
- User requirements specification

### 2.3. Functions of the Designed Information System

| Function ID | Function Description | Priority |
|-------------|---------------------|----------|
| F1 | User registration and authentication | High |
| F2 | Typing test execution with real-time WPM/accuracy | High |
| F3 | Pre-made test library management | High |
| F4 | AI-powered custom test generation | High |
| F5 | User performance history and statistics | Medium |
| F6 | Leaderboard and ranking system | Medium |
| F7 | User profile and preferences management | Medium |
| F8 | Administrative user management | Medium |
| F9 | Account self-deletion (GDPR) | High |
| F10 | Theme and font customisation | Low |

### 2.4. Documents and Instructions
- System architecture documentation
- API endpoint documentation
- Database schema documentation
- User guide
- Administrator guide
- Deployment guide

### 2.5. Design and Development Tools

| Category | Tool/Technology |
|----------|-----------------|
| Frontend Framework | Next.js 14 |
| Programming Language | TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Authentication | Firebase Authentication |
| Database | Firebase Firestore (NoSQL) |
| Backend Functions | Firebase Cloud Functions |
| Hosting | Firebase App Hosting |
| AI Integration | Google Gemini API |
| Version Control | Git, GitHub |
| IDE | VS Code |

### 2.6. Hardware and Software Requirements

**Development Environment:**
- Node.js 18+
- npm/pnpm package manager
- Modern web browser

**Production Environment:**
- Firebase App Hosting (europe-west4)
- Cloud Functions (europe-west1)
- Firestore (europe-west4)

### 2.7. Testing and Evaluation
- Unit testing for utility functions
- Integration testing for API endpoints
- End-to-end testing with Playwright
- User acceptance testing
- Performance benchmarking

### 2.8. Presentation Requirements
- Demonstration of core typing functionality
- AI test generation showcase
- Administrative panel walkthrough
- GDPR compliance features demonstration

---

## 3. PROJECT PART (12-15 pages)

### 3.1. System Architecture Overview

#### 3.1.1. High-Level Architecture Diagram
*Component diagram showing: Client (Next.js), API Routes, Firebase Services, External APIs*

#### 3.1.2. Architectural Style and Design Principles
- Hybrid RESTful and RPC-style architecture
- Clean separation of concerns
- Security-first approach
- Stateless API design

### 3.2. Database Design

#### 3.2.1. Firestore Collection Structure
*Entity-Relationship diagram for NoSQL collections*

**Collections:**
1. `profiles` - User profile data and statistics
2. `test_contents` - Pre-made typing tests library (528 tests)
3. `aiGeneratedTests` - AI-generated custom tests
4. `testResults` - Individual test performance records
5. `leaderboard` - Aggregated ranking data
6. `adminSettings` - Administrative configuration
7. `subscriptions` - User subscription status
8. `auditLogs` - Administrative action logs

#### 3.2.2. Data Schema Specification
*Detailed TypeScript interfaces for each collection*

#### 3.2.3. Security Rules Design
*Firestore security rules ensuring data isolation and access control*

### 3.3. API Design

#### 3.3.1. RESTful API Endpoints
*Table of all API routes with methods, purposes, and authentication requirements*

| Endpoint | Method | Purpose | Auth Required |
|----------|--------|---------|---------------|
| `/api/tests` | GET | Retrieve pre-made tests | No |
| `/api/test/results` | POST | Submit test result | Yes |
| `/api/test/ai_text` | POST | Generate AI test | Yes |
| `/api/leaderboard` | GET | Retrieve rankings | No |
| `/api/user/profile` | GET/PUT | User profile CRUD | Yes |
| `/api/user/delete-account` | DELETE | GDPR self-deletion | Yes |
| `/api/admin/*` | Various | Administrative functions | Admin |

#### 3.3.2. Request/Response Formats
*JSON schema examples for key endpoints*

#### 3.3.3. Error Handling Strategy
*Standardised error response format and HTTP status codes*

### 3.4. User Interface Design

#### 3.4.1. Information Architecture
*Site map and navigation structure*

**Main Pages:**
- Landing Page (`/`)
- Test Page (`/test`)
- Dashboard (`/dashboard`)
- History (`/history`)
- Leaderboard (`/leaderboard`)
- Settings (`/settings`)
- Admin Panel (`/admin`)

#### 3.4.2. Typing Test Interface Design
*Wireframes and UI component specifications*

- Word-based text display with per-word feedback
- Real-time WPM and accuracy indicators
- Progress bar and timer
- Test configuration panel

#### 3.4.3. Theme System Design
*10 colour themes and 10 font options*

### 3.5. Authentication and Security Design

#### 3.5.1. Authentication Flow
*Sequence diagram for login, registration, and session management*

- Firebase Authentication with email/password
- Google OAuth integration
- JWT token management

#### 3.5.2. Role-Based Access Control
*RBAC model with user, premium, and admin roles*

### 3.6. AI Integration Design

#### 3.6.1. Content Generation Pipeline
*Sequence diagram for AI test generation flow*

1. User submits prompt with difficulty preference
2. Server validates request and checks rate limits
3. Gemini API generates content
4. Server validates and sanitises response
5. Test stored in `aiGeneratedTests` collection
6. Client receives generated test

#### 3.6.2. Rate Limiting Strategy
*Tier-based rate limiting (Free: 5/day, Premium: unlimited)*

### 3.7. Summary of Project Part
*Synthesis of design decisions and their rationale*

---

## 4. SOFTWARE IMPLEMENTATION (10-12 pages)

### 4.1. Development Environment Setup

#### 4.1.1. Project Structure
```
/app                    # Next.js app router pages
  /api                  # API route handlers
  /test                 # Typing test page
  /dashboard            # User dashboard
  /admin                # Administrative panel
/components             # React components
/lib                    # Utility functions and Firebase config
/hooks                  # Custom React hooks
/context                # React context providers
/functions              # Firebase Cloud Functions
/docs                   # Project documentation (IKB)
```

#### 4.1.2. Configuration Files
*Key configuration: next.config.mjs, firebase.json, tsconfig.json*

### 4.2. Core Feature Implementation

#### 4.2.1. Typing Engine Implementation
- Word-based typing system (vs. character-based)
- Real-time WPM calculation using MonkeyType formula
- Accuracy tracking with per-word error detection
- State management with React hooks

**WPM Formula:**
```
Gross WPM = (Total Characters Typed / 5) / (Time in Minutes)
```

#### 4.2.2. Test Content Management
- Pre-made tests: 528 tests (10 categories × 4 durations × 3 difficulties + variations)
- AI-generated tests with prompt-based customisation
- Test categorisation: technology, business, health, literature, etc.

#### 4.2.3. User Authentication Implementation
- Firebase Authentication SDK integration
- Protected route middleware
- Session persistence and token refresh

### 4.3. Database Implementation

#### 4.3.1. Firestore Integration
- Firebase Admin SDK for server-side operations
- Client SDK for real-time subscriptions
- Optimised queries with composite indexes

#### 4.3.2. Data Access Patterns
*Examples of CRUD operations for each collection*

### 4.4. API Implementation

#### 4.4.1. API Route Handlers
*Implementation details for key endpoints*

#### 4.4.2. Cloud Functions
- `generateAITestOnCall` - AI content generation
- `deleteUserData` - GDPR-compliant data deletion
- `updateLeaderboard` - Scheduled ranking updates
- `recordAuditLog` - Administrative action logging

### 4.5. AI Integration Implementation

#### 4.5.1. Gemini API Integration
- API key management with Firebase App Hosting secrets
- Prompt engineering for consistent output quality
- Error handling and fallback mechanisms

#### 4.5.2. Content Validation
- Length verification
- Difficulty appropriateness checks
- Content safety filtering

### 4.6. Security Implementation

#### 4.6.1. Firestore Security Rules
*Rule examples for user data isolation*

#### 4.6.2. API Security Measures
- Request validation with Zod schemas
- Rate limiting implementation
- CORS configuration

### 4.7. GDPR Compliance Implementation

#### 4.7.1. Firebase Delete User Data Extension
- Extension configuration for automatic data cleanup
- Collection paths: `profiles/{UID}`, `testResults/{UID}`, `aiGeneratedTests/{UID}`
- Auto-discovery enabled for related data

#### 4.7.2. User Self-Deletion Flow
- Re-authentication requirement
- Confirmation modal
- Audit logging

### 4.8. Testing and Quality Assurance

#### 4.8.1. Testing Strategy
- Unit tests for utility functions
- API endpoint testing with Jest
- End-to-end testing with Playwright
- Manual testing checklist

#### 4.8.2. Test Results Summary
*Table of test coverage and results*

### 4.9. Deployment

#### 4.9.1. Firebase App Hosting Configuration
- `apphosting.yaml` configuration
- Environment variables and secrets
- Build and deployment pipeline

#### 4.9.2. Production Verification
*Deployment checklist and verification results*

### 4.10. User and Administrator Guides

#### 4.10.1. User Guide (Summary)
*Key user workflows: registration, taking tests, viewing results*

#### 4.10.2. Administrator Guide (Summary)
*Administrative functions: user management, analytics, audit logs*

### 4.11. Summary of Implementation Part
*Synthesis of implementation decisions, challenges overcome, lessons learned*

---

## CONCLUSIONS AND RECOMMENDATIONS (2 pages)

### Conclusions

1. **Objective 1 achieved:** A comprehensive analysis of existing typing test platforms was conducted, identifying key features, limitations, and opportunities for improvement. The comparative analysis revealed that no existing solution combines AI-powered content generation with full GDPR compliance.

2. **Objective 2 achieved:** GDPR requirements and security best practices were examined and incorporated into the system design. The implementation includes all eight GDPR data subject rights, with particular emphasis on the right to erasure through automated data deletion.

3. **Objective 3 achieved:** A modern, cloud-native architecture was designed using Next.js and Firebase, incorporating RESTful API design, real-time data synchronisation, and role-based access control. The architecture supports scalability and maintainability.

4. **Objective 4 achieved:** The ZenType system was fully implemented and deployed to production. The system features 528 pre-made tests, AI-powered custom test generation, real-time performance metrics, and a comprehensive administrative panel.

5. **Objective 5 achieved:** The developed system was tested using automated and manual testing approaches. Comparative evaluation confirms that ZenType meets or exceeds the functionality of existing solutions while providing unique AI integration and privacy compliance features.

### Recommendations

1. **For future development:** Implement mobile applications (iOS/Android) to expand platform accessibility beyond web browsers.

2. **For scalability:** Consider implementing a caching layer (Redis) for frequently accessed data such as leaderboard rankings and popular pre-made tests.

3. **For AI enhancement:** Explore adaptive test difficulty adjustment based on user performance history, leveraging AI to personalise the learning experience.

4. **For enterprise adoption:** Develop organisational accounts with team management, progress reporting, and customised test libraries for corporate training programmes.

5. **For research continuation:** Conduct user studies to validate the effectiveness of AI-generated content compared to human-curated typing tests in improving typing proficiency.

---

## FINAL PAGES

### List of References
*Minimum 10-15 sources, formatted according to university guidelines*

**Categories to include:**
1. Academic sources on web development and information systems
2. GDPR regulation and compliance literature
3. Technical documentation (Firebase, Next.js, TypeScript)
4. Typing assessment methodology sources
5. AI and LLM integration literature
6. Cybersecurity best practices

### Summary (English)
*SUMMARY section - approximately 3000 characters*

**[Student Name]**, 2025, **Development of a Secure, AI-Enhanced Web-Based Typing Performance Assessment System**, Bachelor's Thesis, Vilnius University Kaunas Faculty, Institute of Social Sciences and Applied Informatics, XX pages.

**SUMMARY**

The aim of this thesis was to develop a secure, GDPR-compliant web-based typing performance assessment system that leverages AI for dynamic content generation. The research analysed existing typing test platforms, examined GDPR compliance requirements, designed a modern cloud-native architecture, implemented the system using Next.js and Firebase, and evaluated the solution against established criteria.

The developed system, ZenType, provides a comprehensive typing assessment platform featuring 528 pre-made tests across 10 categories, AI-powered custom test generation using Google Gemini, real-time performance metrics (WPM, accuracy), user profiles with historical statistics, global leaderboards, and administrative capabilities. The system is fully GDPR-compliant, featuring automated user data deletion and transparent privacy practices.

Key technologies employed include Next.js 14 with TypeScript for the frontend, Firebase (Authentication, Firestore, Cloud Functions, App Hosting) for backend services, and Google Gemini API for AI integration. The system architecture follows RESTful principles with security-first design, implementing role-based access control and comprehensive audit logging.

The thesis concludes that the developed system successfully addresses the identified gap in existing solutions by combining professional-grade typing assessment features with AI-powered content generation and full GDPR compliance. The system is deployed in production and demonstrates the feasibility of building modern, secure, AI-enhanced educational applications using cloud-native technologies.

**Keywords:** typing test, web application, information system, GDPR, Firebase, Next.js, artificial intelligence, user experience, cybersecurity, cloud computing

---

## ANNEXES

### Annex 1: System Screenshots
- Landing page
- Test interface (during typing)
- Results view
- Dashboard
- Leaderboard
- Settings page
- Admin panel

### Annex 2: Database Schema Diagrams
- Firestore collection structure (ER-style diagram)
- Data relationship visualization

### Annex 3: API Documentation
- Complete endpoint reference
- Request/response examples

### Annex 4: Firestore Security Rules
- Complete security rules file

### Annex 5: Sample Code Excerpts
- Typing engine core logic
- WPM calculation function
- AI content generation handler

### Annex 6: Test Results and Verification
- Playwright test reports
- Performance benchmarks
- GDPR compliance checklist

### Annex 7: User Survey Results (if conducted)
- Usability feedback
- Feature satisfaction ratings

### Annex 8: Deployment Configuration
- Firebase configuration files
- Environment setup guide

---

## THESIS SKELETON - Quick Navigation for Writing

| Section | IKB Sources | Writing Priority |
|---------|-------------|------------------|
| Introduction | `MAIN.md`, all feature docs | HIGH - Write last for accuracy |
| 1.1 Problem Domain | External research needed | MEDIUM |
| 1.2 Existing Solutions | External research + `MAIN.md` | MEDIUM |
| 1.3 Technology Stack | `API_DESIGN_DOCUMENTATION.md` | MEDIUM |
| 1.4 Requirements | `privacy.prd.md`, `admin-panel.prd.md` | HIGH |
| 2. Technical Task | All `.prd.md` and `.scope.md` files | HIGH |
| 3.1 Architecture | `API_DESIGN_DOCUMENTATION.md` | HIGH |
| 3.2 Database | `FIRESTORE_SCHEMA.md` | HIGH |
| 3.3 API Design | `API_ENDPOINTS.md`, `TECHNICAL_API_INVENTORY.md` | HIGH |
| 3.4 UI Design | Screenshots, `ux-improvements/*.md` | MEDIUM |
| 3.5 Security | `privacy/*.md`, security rules | HIGH |
| 3.6 AI Integration | `AI_TEST_GENERATION_GUIDE.md` | MEDIUM |
| 4.1 Dev Environment | `package.json`, project structure | LOW |
| 4.2 Core Features | `WORD_BASED_TYPING_IMPLEMENTATION_COMPLETE.md`, `WPM_ACCURACY_ANALYSIS.md` | HIGH |
| 4.3 Database Impl | `FIRESTORE_SCHEMA.md` | MEDIUM |
| 4.4 API Impl | Source code, `API_*.md` | MEDIUM |
| 4.5 AI Impl | `AI_TEST_GENERATION_GUIDE.md`, source code | MEDIUM |
| 4.6 Security Impl | `privacy/*.md`, Firestore rules | HIGH |
| 4.7 GDPR Impl | `account-deletion/*.md`, `privacy/*.md` | HIGH |
| 4.8 Testing | `PLAYWRIGHT_VERIFICATION_REPORT.md`, `QUICK_VERIFICATION_GUIDE.md` | MEDIUM |
| 4.9 Deployment | `DEPLOYMENT_GUIDE.md`, `FIREBASE_*.md` | LOW |
| Conclusions | Synthesise from all sections | HIGH - Write last |

---

## Notes for Thesis Writing

### Alignment with Methodological Guidelines

✅ **Structure follows Section 2.3 requirements:**
- Initial pages (title, contents, lists, summary)
- Introduction with all required elements
- Analytical part with problem domain, existing solutions, requirements
- Technical task with structured specification
- Project part with architecture, database, API, UI design
- Software implementation with code, testing, deployment
- Conclusions addressing each objective
- Final pages with references, English summary, annexes

✅ **Scope target:** 44-55 pages (excluding references and annexes) - this outline targets ~50 pages

✅ **Objectives format:** 
- 2 theoretical objectives (Analytical Part)
- 3 practical objectives (Project and Implementation Parts)

✅ **Conclusion format:** Each objective addressed with specific conclusion

### Key Differentiators of ZenType Thesis

1. **AI Integration** - Novel feature distinguishing from existing solutions
2. **GDPR Compliance** - Comprehensive privacy implementation
3. **Modern Tech Stack** - Next.js 14, Firebase, TypeScript
4. **Production Deployment** - Real, working system
5. **Comprehensive Documentation** - IKB as evidence of development process

---

*This outline serves as the skeleton for your thesis. Each section can be expanded using the IKB documentation and external research as needed.*
