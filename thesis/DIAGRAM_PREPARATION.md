# ZenType Thesis Diagram Preparation

**Purpose:** Document all diagrams needed for the thesis, their content sources, and Gemini 2.0 Flash prompts for generation via Google AI Studio web app.
**Tool:** Google AI Studio (aistudio.google.com) with Gemini 2.0 Flash + Nano Banana Pro (diagram generation webapp)
**Last Updated:** January 2025

---

## RESEARCH SUMMARY

### Source: Creately Blog - "UML Diagram Types Guide"
**URL:** https://creately.com/blog/diagrams/uml-diagram-types-examples/
**Crawled via:** Firecrawl MCP (December 2024)

**Key Finding:** UML 2.0 defines 14 diagram types split into two categories:

1. **Structural Diagrams** (static architecture):
   - Class Diagram, Component Diagram, Deployment Diagram, Object Diagram, Package Diagram, Profile Diagram, Composite Structure Diagram

2. **Behavioral Diagrams** (dynamic behavior):
   - Use Case Diagram, Activity Diagram, State Machine Diagram, Sequence Diagram, Communication Diagram, Interaction Overview Diagram, Timing Diagram

**For web applications like ZenType, the most practical diagrams are:**
- Use Case Diagram (actors & functions)
- Sequence Diagram (object interactions over time)
- Component Diagram (software structure)
- Activity Diagram (workflows)
- Class Diagram (data models for TypeScript interfaces)
- Deployment Diagram (cloud infrastructure)

### Source: VU KnF Methodological Guidelines (ANNEXES 8-12)
**Specified Examples:**
- ANNEX 8: Use Case Diagram
- ANNEX 9: Sequence Diagrams
- ANNEX 10: Class Diagram
- ANNEX 11: Activity Diagram
- ANNEX 12: Component Diagram

---

## REQUIRED DIAGRAMS FOR ZENTYPE THESIS

Based on methodological guidelines (Section 2.3.5 Project Part) and thesis content analysis:

### Diagram 1: System Architecture Overview
**Type:** Component Diagram / Deployment Diagram Hybrid
**Section:** 3.1 System Architecture Overview
**Purpose:** Show the 3-layer serverless architecture

**Content Source (from 04-project-3.1-architecture.txt):**
- Client Layer: Next.js React application (browser)
- Backend Layer: Firebase (Authentication, Firestore, Cloud Functions, Admin SDK)
- External Services: Google Gemini API, Firebase App Hosting

**Elements to Include:**
- Browser/Client (Next.js 15 App)
- Firebase Authentication
- Cloud Firestore
- Cloud Functions
- Firebase App Hosting
- Google Gemini API
- Data flow arrows showing HTTPS requests/responses

---

### Diagram 2: Use Case Diagram
**Type:** UML Use Case Diagram
**Section:** 3.1 / Introduction
**Purpose:** Show actors and system functions

**Actors:**
1. Guest User (unauthenticated)
2. Registered User (authenticated)
3. Premium User (subscriber)
4. Administrator
5. Super Administrator

**Use Cases:**
- Guest: View landing page, Take demo test, Sign up
- Registered: Take typing tests, View results, View history, Edit profile, Generate AI test (limited), View leaderboard
- Premium: Unlimited AI test generation, All registered features
- Admin: View users, Manage subscriptions, View analytics
- Super Admin: All admin features + Delete users, Promote admins

---

### Diagram 3: Database Schema / Entity-Relationship Diagram
**Type:** ER Diagram (adapted for NoSQL)
**Section:** 3.2 Database Design
**Purpose:** Show Firestore collections and relationships

**Content Source (from 04-project-3.2-database.txt):**

**Collections:**
1. `profiles` - User data (uid, email, username, settings, stats)
2. `test_contents` - 528 pre-made tests (text, difficulty, category)
3. `aiGeneratedTests` - AI-created tests (userId, prompt, text)
4. `testResults` - Performance records (wpm, accuracy, mistakes)
5. `leaderboard_all_time` - Best scores ever
6. `leaderboard_weekly` - Weekly leaderboard
7. `leaderboard_daily` - Daily leaderboard
8. `subscriptions` - User tiers and limits
9. `adminAuditLog` - Admin action records
10. `adminUsers` - Admin preferences
11. `generate_ai_test_limiter` - Rate limiting

**Relationships:**
- profiles.uid → testResults.userId
- profiles.uid → subscriptions.userId
- profiles.uid → aiGeneratedTests.userId
- test_contents.id → testResults.testId (optional)

---

### Diagram 4: Authentication Flow Sequence Diagram
**Type:** UML Sequence Diagram
**Section:** 3.5 Authentication and Security Design
**Purpose:** Show login process interactions

**Content Source (from 04-project-3.5-security.txt):**

**Actors/Objects:**
- User (Browser)
- Next.js Client
- Firebase Auth SDK
- Firebase Authentication Service
- Cloud Firestore
- AuthProvider Context

**Flow:**
1. User clicks "Login with Google"
2. Client calls signInWithPopup(GoogleAuthProvider)
3. Firebase Auth opens Google consent screen
4. User authenticates with Google
5. Firebase Auth returns ID token + user info
6. AuthProvider listens for onAuthStateChanged
7. AuthProvider fetches/creates profile from Firestore
8. User session established

---

### Diagram 5: AI Test Generation Sequence Diagram
**Type:** UML Sequence Diagram
**Section:** 3.6 AI Integration Design
**Purpose:** Show AI content generation pipeline

**Content Source (from 04-project-3.6-ai-integration.txt):**

**Actors/Objects:**
- User (Browser)
- Test Page Component
- Cloud Function (generateAiTest)
- Rate Limiter
- Subscription Checker
- Gemini API
- Cloud Firestore

**Flow:**
1. User selects topic, difficulty, time limit
2. Client calls generateAiTest Cloud Function
3. Function validates authentication
4. Rate limiter checks daily limit
5. Subscription checker verifies tier
6. Function constructs system prompt
7. Function calls Gemini 2.0 Flash API
8. Gemini returns generated text
9. Function cleans/validates response
10. Function saves to aiGeneratedTests (if saveTest=true)
11. Function increments usage counter
12. Returns test content to client

---

### Diagram 6: Activity Diagram - Typing Test Flow
**Type:** UML Activity Diagram
**Section:** 4.2 Core Features Implementation
**Purpose:** Show user workflow during typing test

**Activities:**
1. Start: User selects test (pre-made or AI)
2. Decision: AI test? → Check rate limit
3. Display test content and countdown
4. User begins typing
5. Real-time character comparison
6. Calculate WPM and accuracy continuously
7. Decision: Time expired or text completed?
8. Calculate final metrics (Net WPM, total errors)
9. Save result to testResults collection
10. Update user statistics
11. Check if qualifies for leaderboard
12. Display results screen
13. End

---

### Diagram 7: Component Diagram - Frontend Architecture
**Type:** UML Component Diagram
**Section:** 3.1 / 4.1 Development Environment
**Purpose:** Show Next.js application structure

**Components:**
- App Router (app/)
  - Pages (landing, test, dashboard, settings, admin)
  - API Routes (api/)
- Components (components/)
  - UI Components (shadcn/ui)
  - Feature Components (typing-area, results-view)
  - Dashboard Components
- Context Providers
  - AuthProvider
  - DebugProvider
- Hooks (hooks/)
- Libraries (lib/)
  - Firebase config
  - Type definitions
  - Utilities

---

### Diagram 8: RBAC Access Control Matrix
**Type:** Table/Matrix Diagram
**Section:** 3.5.2 Role-Based Access Control
**Purpose:** Show permissions per role

**Roles:** Guest, User, Premium, Admin, Super Admin
**Resources:** Tests, Profile, AI Generation, User Management, Subscriptions, Audit Log

| Resource | Guest | User | Premium | Admin | Super Admin |
|----------|-------|------|---------|-------|-------------|
| Pre-made Tests | Read | Read | Read | Read | Read |
| Own Profile | - | CRUD | CRUD | CRUD | CRUD |
| AI Generation | - | 5/day | Unlimited | Unlimited | Unlimited |
| Other Profiles | - | - | - | Read | CRUD |
| Subscriptions | - | Read own | Read own | Read all | CRUD |
| Audit Log | - | - | - | Read | Read |
| Promote Users | - | - | - | - | Yes |

---

## GEMINI 2.0 FLASH PROMPTS FOR DIAGRAM GENERATION

### Prompt 1: System Architecture Diagram
```
Create a professional system architecture diagram for a web application called ZenType with these components:

CLIENT LAYER (left side):
- Browser icon labeled "User Browser"
- Box labeled "Next.js 15 App" containing: React Components, App Router, API Routes

BACKEND LAYER (center):
- Firebase cloud icon containing:
  - Firebase Authentication
  - Cloud Firestore (database icon)
  - Cloud Functions (function icon)
  - Firebase App Hosting

EXTERNAL SERVICES (right side):
- Google Gemini API (AI icon)

Show data flow arrows:
- HTTPS requests from Browser to Firebase
- Function invocations from Cloud Functions to Gemini API
- Database read/write from Functions to Firestore

Use a clean, modern style with blue/orange color scheme. Label all connections.
Output as SVG or high-resolution PNG suitable for academic thesis.
```

### Prompt 2: Use Case Diagram
```
Create a UML Use Case Diagram for ZenType typing test platform with:

ACTORS (stick figures on left):
1. Guest User
2. Registered User (extends Guest)
3. Premium User (extends Registered)
4. Administrator
5. Super Administrator (extends Administrator)

USE CASES (ovals in system boundary):
Guest: View Landing Page, Take Demo Test, Register Account
Registered: Login, Take Typing Test, View Results History, Edit Profile, Generate AI Test (5/day), View Leaderboard
Premium: Generate Unlimited AI Tests (extends Generate AI Test)
Admin: View All Users, View Analytics, Manage Subscriptions
Super Admin: Delete Users, Promote to Admin, View Audit Log

Draw system boundary rectangle labeled "ZenType System"
Use proper UML notation with <<include>> and <<extend>> relationships where appropriate
Professional black and white style suitable for academic thesis
```

### Prompt 3: Database Schema Diagram
```
Create an Entity-Relationship style diagram for a NoSQL Firestore database with these collections:

MAIN ENTITIES:
1. profiles (document per user)
   - uid (PK), email, username, photoURL, createdAt, settings{}, stats{}

2. test_contents (528 documents)
   - id (PK), text, difficulty, category, wordCount, timeLimit

3. testResults (many documents)
   - id (PK), userId (FK→profiles), testId (FK→test_contents), wpm, accuracy, mistakes

4. subscriptions (document per user)
   - userId (PK/FK→profiles), tier, status, aiTestsUsedToday, aiTestDailyLimit

5. aiGeneratedTests
   - id (PK), userId (FK→profiles), prompt, text, difficulty

6. leaderboard_all_time, leaderboard_weekly, leaderboard_daily
   - userId (FK→profiles), wpm, accuracy, displayName

7. adminAuditLog
   - id (PK), adminUserId, action, targetUserId, changes[], timestamp

RELATIONSHIPS:
- profiles 1:N testResults
- profiles 1:1 subscriptions
- profiles 1:N aiGeneratedTests
- test_contents 1:N testResults (optional)

Use crow's foot notation, professional style, clearly labeled
```

### Prompt 4: Authentication Sequence Diagram
```
Create a UML Sequence Diagram showing Google OAuth login flow:

PARTICIPANTS (left to right):
1. :User (actor)
2. :NextJS_Client (component)
3. :Firebase_Auth (service)
4. :Google_OAuth (external)
5. :Firestore (database)
6. :AuthProvider (context)

MESSAGES:
1. User → NextJS_Client: Click "Login with Google"
2. NextJS_Client → Firebase_Auth: signInWithPopup(GoogleAuthProvider)
3. Firebase_Auth → Google_OAuth: Open consent screen
4. User → Google_OAuth: Enter credentials & consent
5. Google_OAuth → Firebase_Auth: Return OAuth token
6. Firebase_Auth → NextJS_Client: Return UserCredential + ID Token
7. Firebase_Auth → AuthProvider: onAuthStateChanged(user)
8. AuthProvider → Firestore: getDoc(profiles/{uid})
9. alt [profile exists]
   Firestore → AuthProvider: Return profile data
9. alt [profile not exists]
   AuthProvider → Firestore: setDoc(profiles/{uid}, newProfile)
10. AuthProvider → NextJS_Client: Update auth state
11. NextJS_Client → User: Show dashboard

Use proper UML sequence diagram notation with lifelines and activation boxes
Clean professional style for academic thesis
```

### Prompt 5: AI Generation Sequence Diagram
```
Create a UML Sequence Diagram for AI typing test generation:

PARTICIPANTS:
1. :User
2. :TestPage
3. :CloudFunction (generateAiTest)
4. :RateLimiter
5. :SubscriptionChecker
6. :GeminiAPI
7. :Firestore

FLOW:
1. User → TestPage: Select topic, difficulty, time
2. TestPage → CloudFunction: httpsCallable(params)
3. CloudFunction → CloudFunction: Validate auth token
4. CloudFunction → RateLimiter: checkLimit(userId)
5. alt [limit exceeded]
   RateLimiter → CloudFunction: throw RESOURCE_EXHAUSTED
5. alt [limit OK]
   RateLimiter → CloudFunction: return OK
6. CloudFunction → SubscriptionChecker: getTier(userId)
7. SubscriptionChecker → Firestore: getDoc(subscriptions/{uid})
8. Firestore → SubscriptionChecker: Return subscription
9. CloudFunction → CloudFunction: Build system prompt
10. CloudFunction → GeminiAPI: generateContent(prompt)
11. GeminiAPI → CloudFunction: Return generated text
12. CloudFunction → CloudFunction: Clean & validate text
13. opt [saveTest=true]
    CloudFunction → Firestore: setDoc(aiGeneratedTests/...)
14. CloudFunction → Firestore: increment(aiTestsUsedToday)
15. CloudFunction → TestPage: Return {text, wordCount}
16. TestPage → User: Display test content

Professional UML style with proper notation
```

### Prompt 6: Typing Test Activity Diagram
```
Create a UML Activity Diagram for the typing test user flow:

START: User on test selection page

ACTIVITIES & DECISIONS:

1. [Decision Diamond] Test Type?
   → Pre-made: Go to "Load Pre-made Test"
   → AI Generated: Go to "Check Rate Limit"

2. Check Rate Limit
   [Decision] Limit OK?
   → No: Display "Limit Reached" → END
   → Yes: Go to "Generate AI Content"

3. Generate AI Content → Load Test Content

4. Load Pre-made Test → Load Test Content

5. Load Test Content
6. Display Countdown (3, 2, 1)
7. Start Timer
8. [Fork] Parallel activities:
   - User Types Characters
   - Real-time Validation
   - Update WPM/Accuracy Display

9. [Decision] Test Complete?
   → Text finished OR Time expired: Go to "Calculate Results"
   → No: Continue typing loop

10. Calculate Results (Net WPM, Accuracy, Errors)
11. Save to Database
12. Update User Statistics
13. [Decision] Leaderboard Qualified?
    → Yes: Update Leaderboard
    → No: Skip
14. Display Results Screen

END

Use proper UML activity diagram symbols (rounded rectangles, diamonds, bars)
Professional clean style
```

### Prompt 7: Frontend Component Diagram
```
Create a UML Component Diagram for Next.js 15 application structure:

MAIN PACKAGE: ZenType Frontend

SUB-PACKAGES:

1. <<package>> App Router
   Components:
   - [page] Landing Page
   - [page] Test Page
   - [page] Dashboard
   - [page] Settings
   - [page] Admin Panel
   - [folder] API Routes

2. <<package>> Components
   Components:
   - [component] TypingArea
   - [component] ResultsView
   - [component] Leaderboard
   - [component] Header
   - [folder] UI (shadcn/ui)
   - [folder] Dashboard

3. <<package>> Context
   Components:
   - [provider] AuthProvider
   - [provider] DebugProvider

4. <<package>> Hooks
   Components:
   - useAuth
   - useProfile
   - useTest

5. <<package>> Libraries
   Components:
   - firebase-config
   - types
   - utils

INTERFACES/CONNECTIONS:
- App Router uses Components
- Components use Hooks
- Hooks use Context
- All use Libraries
- API Routes connect to Firebase (external)

Professional UML component diagram style
```

### Prompt 8: RBAC Matrix Table
```
Create a professional access control matrix table for thesis documentation:

HEADER ROW: Resource | Guest | User | Premium | Admin | Super Admin

DATA ROWS:
Pre-made Tests | ✓ Read | ✓ Read | ✓ Read | ✓ Read | ✓ Read
Own Profile | - | ✓ CRUD | ✓ CRUD | ✓ CRUD | ✓ CRUD
AI Generation | - | 5/day | ∞ | ∞ | ∞
Test History | - | ✓ Own | ✓ Own | ✓ Own | ✓ Own
Other Profiles | - | - | - | ✓ Read | ✓ CRUD
Subscriptions | - | ✓ Read own | ✓ Read own | ✓ Read all | ✓ CRUD
User Management | - | - | - | ✓ View | ✓ Full
Audit Log | - | - | - | ✓ Read | ✓ Read
Role Promotion | - | - | - | - | ✓

STYLE:
- Clean professional table with alternating row colors
- Header row in dark blue
- Checkmarks (✓) in green
- Dashes (-) in gray
- Infinity symbol for unlimited
- Suitable for academic thesis
```

---

## GENERATION WORKFLOW

### Step 1: Open Google AI Studio
1. Navigate to aistudio.google.com
2. Select Gemini 2.0 Flash model
3. Set temperature to 0.3 (precise output)

### Step 2: Generate Each Diagram
1. Copy prompt from this document
2. Paste into AI Studio
3. If AI Studio cannot create visual diagrams directly, use the prompt in Nano Banana Pro webapp or Mermaid.js
4. Export as PNG/SVG at 300 DPI minimum

### Step 3: Alternative - Mermaid.js
For sequence and activity diagrams, ask Gemini to output Mermaid.js code:
```
Convert the above diagram description to Mermaid.js syntax
```
Then render using mermaid.live or VS Code Mermaid extension

### Step 4: Save Diagrams
- Save to: `docs/thesis/diagrams/`
- Naming: `figure-XX-[diagram-type].png`
- Example: `figure-01-system-architecture.png`

---

## DIAGRAM-TO-SECTION MAPPING

| Diagram # | Type | Thesis Section | Figure # |
|-----------|------|----------------|----------|
| 1 | System Architecture | 3.1 | Figure 1 |
| 2 | Use Case | Introduction / 3.1 | Figure 2 |
| 3 | Database Schema | 3.2 | Figure 3 |
| 4 | Auth Sequence | 3.5 | Figure 4 |
| 5 | AI Generation Sequence | 3.6 | Figure 5 |
| 6 | Activity (Typing Flow) | 4.2 | Figure 6 |
| 7 | Component (Frontend) | 3.1 / 4.1 | Figure 7 |
| 8 | RBAC Matrix | 3.5 | Table X |

---

## RESEARCH CITATIONS FOR DIAGRAM METHODOLOGY

**UML Standards:**
- Creately. (2025). "UML Diagram Types | Learn About All 14 Types of UML Diagrams." Available at: https://creately.com/blog/diagrams/uml-diagram-types-examples/ (Accessed: December 2024)

**Thesis Guidelines:**
- Lopata, A. & Moskaliova, V. (2017). "Methodological Guidelines for Professional Practice and Writing Bachelor's Thesis." VU KnF ISSAI. Annexes 8-12.

**Firebase NoSQL Modeling:**
- Firebase. (2024). "Structure Your Database." Available at: https://firebase.google.com/docs/database/web/structure-data (Accessed: December 2024)

---

## NEXT STEPS (for new chat session)

1. Spin up new chat focused on diagram generation
2. Use Playwright MCP to open Google AI Studio
3. Generate each diagram using prompts above
4. Save to `docs/thesis/diagrams/` folder
5. Update thesis sections with figure references
6. Update THESIS_AGENT_LOG.md with diagram session

---

*Document created for thesis diagram preparation. All prompts are ready for copy-paste into Gemini 2.0 Flash.*
