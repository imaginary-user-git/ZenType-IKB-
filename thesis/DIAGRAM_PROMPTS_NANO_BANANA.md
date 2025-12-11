# ZenType Thesis Diagram Prompts - Nano Banana Pro Edition

**Purpose:** Optimized prompts for Gemini 3 Pro (Nano Banana Pro) with Thinking mode to generate professional UML diagrams that comply with VU KnF Methodological Guidelines (Annexes 8-12).

**Last Updated:** December 2025

**Research Source:** 
- DEV Community: "Nano-Banana Pro: Prompting Guide & Strategies" (https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n)
- MGX.dev: "Nano Banana Pro: A Practical Guide with 10 Real Cases" (https://mgx.dev/blog/nanobananapro)

---

## KEY NANO BANANA PRO CAPABILITIES FOR DIAGRAMS

Based on research (December 2025), Nano Banana Pro excels at:

1. **Technical Diagrams with Data Labels** - Can create engineering-style diagrams with accurate labels and measurements
2. **Relationship Diagrams** - Generates character/entity relationship maps with proper connections
3. **Reasoning + Thinking Mode** - Uses Gemini 3 Pro's reasoning to understand structure, constraints, and UML conventions
4. **Text Rendering** - SOTA capability for legible, stylized text in images
5. **Structural Control** - Can follow specific layout requirements (UML standard)
6. **Search Grounding** - Can verify UML notation standards via Google Search

---

## GOLDEN RULES FOR DIAGRAM PROMPTS (from Official Guide)

1. **Use Natural Language & Full Sentences** - Talk to the model like briefing a human technical illustrator
2. **Be Specific and Descriptive** - Define elements, relationships, notation style, and layout
3. **Provide Context** - Specify "for a university bachelor's thesis" so model infers professional academic quality
4. **Edit, Don't Re-roll** - If 80% correct, ask for specific edits rather than regenerating
5. **Enable Thinking Mode** - Allows model to reason about UML conventions before drawing

---

## VU KnF METHODOLOGICAL COMPLIANCE CHECKLIST

Per Annexes 8-12, diagrams must:
- ✅ Use standard UML 2.0 notation
- ✅ Be labeled in English (thesis language)
- ✅ Include figure caption below diagram
- ✅ Use professional black/white or limited color
- ✅ Be high resolution (300+ DPI for print)
- ✅ Include "Source: compiled by the author" attribution

---

## DIAGRAM 1: System Architecture (Component/Deployment Hybrid)

**Thesis Section:** 3.1 System Architecture Overview  
**VU KnF Reference:** Annex 12 - Component Diagram  
**Figure Number:** Figure 1

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
You are a professional UML technical illustrator creating diagrams for a university bachelor's thesis that must follow academic standards.

Create a UML Component/Deployment Diagram for a web application called "ZenType" showing a 3-layer serverless architecture.

DIAGRAM REQUIREMENTS:
- Style: Professional technical diagram suitable for academic thesis
- Colors: Use blue (#4285F4) for Google/Firebase services, orange (#FF6B35) for client layer, gray (#666666) for external services
- Resolution: High-resolution suitable for printing at 300 DPI
- Format: 16:9 landscape orientation
- Font: Clean sans-serif, all text must be legible at thumbnail size

ARCHITECTURE LAYERS (arrange left to right):

1. CLIENT LAYER (left):
   - Large rounded rectangle labeled "Client Layer"
   - Inside: Browser icon with "User Browser" label
   - Component box labeled "Next.js 15 Application" containing:
     - "React Components"
     - "App Router"
     - "API Routes"
   - Show HTTPS connection arrow going right

2. BACKEND LAYER (center):
   - Large cloud shape labeled "Firebase Platform"
   - Inside the cloud, show 4 component boxes:
     - "Firebase Authentication" (with lock icon)
     - "Cloud Firestore" (with database cylinder icon)
     - "Cloud Functions" (with function/lambda icon)
     - "Firebase App Hosting" (with server icon)
   - Show internal arrows: Functions ↔ Firestore, Auth ↔ Firestore

3. EXTERNAL SERVICES (right):
   - Rectangle labeled "External Services"
   - Component box: "Google Gemini 2.0 Flash API" (with AI/brain icon)
   - Arrow from Cloud Functions to Gemini API labeled "HTTPS/REST"

CONNECTION LABELS:
- Browser → Firebase: "HTTPS Requests"
- Firebase → Browser: "JSON Responses"
- Cloud Functions → Gemini: "AI Content Generation"

Add at bottom: "Figure 1: ZenType System Architecture Overview"
Below that: "Source: compiled by the author."

Think carefully about UML component diagram conventions before drawing. Ensure all arrows have arrowheads showing direction, and all boxes are properly nested within their layers.
```

---

## DIAGRAM 2: Use Case Diagram

**Thesis Section:** Introduction / 3.1  
**VU KnF Reference:** Annex 8 - Use Case Diagram  
**Figure Number:** Figure 2

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
You are creating a UML Use Case Diagram for an academic thesis following standard UML 2.0 notation.

Create a professional Use Case Diagram for "ZenType" - a typing test web application.

DIAGRAM SPECIFICATIONS:
- Style: Clean black and white, professional academic style
- Use standard UML notation: stick figures for actors, ovals for use cases, rectangles for system boundary
- All text must be clearly legible
- Aspect ratio: 4:3 or 16:9
- High resolution for thesis printing

ACTORS (place on LEFT side of diagram, vertically arranged):
1. Guest User (stick figure with label)
2. Registered User (stick figure, connected to Guest with "extends" arrow)
3. Premium User (stick figure, connected to Registered with "extends" arrow)
4. Administrator (stick figure, separate from user hierarchy)
5. Super Administrator (stick figure, connected to Administrator with "extends" arrow)

SYSTEM BOUNDARY:
- Large rectangle in center labeled "ZenType System" at top

USE CASES (ovals inside system boundary):

Guest Use Cases (top section):
- "View Landing Page"
- "Take Demo Test"
- "Create Account"

Registered User Use Cases (middle section):
- "Login"
- "Take Typing Test"
- "View Test Results"
- "View Test History"
- "Edit Profile"
- "Generate AI Test" (with note: "5 per day limit")
- "View Leaderboard"

Premium User Use Cases:
- "Generate Unlimited AI Tests" (with <<extend>> arrow to "Generate AI Test")

Admin Use Cases (lower section):
- "View All Users"
- "View Analytics Dashboard"
- "Manage Subscriptions"

Super Admin Use Cases:
- "Delete Users"
- "Promote to Admin"
- "View Audit Log"

RELATIONSHIPS:
- Draw lines connecting actors to their use cases
- Use <<include>> notation where "Take Typing Test" includes "View Test Results"
- Use <<extend>> notation for Premium extending AI test generation

Caption at bottom:
"Figure 2: ZenType Use Case Diagram"
"Source: compiled by the author."

Think about proper UML 2.0 use case diagram conventions. Ensure stick figures are clearly drawn, ovals are properly sized to fit text, and the system boundary rectangle contains all use cases.
```

---

## DIAGRAM 3: Database Schema (ER-Style for NoSQL)

**Thesis Section:** 3.2 Database Design  
**VU KnF Reference:** Annex 10 - Class Diagram (adapted for NoSQL)  
**Figure Number:** Figure 3

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
Create a professional Entity-Relationship diagram adapted for NoSQL (Cloud Firestore) database design. This is for an academic thesis and must follow standard ER notation with crow's foot relationship lines.

DATABASE: Cloud Firestore (NoSQL document database)

DIAGRAM STYLE:
- Professional technical diagram for university thesis
- Colors: Light blue (#E3F2FD) fill for entities, white for attributes
- Black borders and text
- Crow's foot notation for relationships (1, N, optional)
- High resolution, 16:9 landscape format

ENTITIES (draw as rectangles with rounded corners):

1. "profiles" collection:
   - Primary Key: uid (string)
   - Attributes: email, username, displayName, photoURL, createdAt
   - Nested object: settings{theme, soundEnabled}
   - Nested object: stats{totalTests, avgWpm, avgAccuracy}

2. "test_contents" collection:
   - Primary Key: id (string)
   - Attributes: text, difficulty (easy|medium|hard), category, wordCount, timeLimit
   - Note: "528 pre-made tests"

3. "testResults" collection:
   - Primary Key: id (auto-generated)
   - Foreign Keys: userId, testId (optional)
   - Attributes: wpm, netWpm, accuracy, mistakes[], completedAt, duration

4. "subscriptions" collection:
   - Primary Key: userId (same as profiles.uid)
   - Attributes: tier (free|premium), status, aiTestsUsedToday, aiTestDailyLimit

5. "aiGeneratedTests" collection:
   - Primary Key: id (auto-generated)
   - Foreign Key: userId
   - Attributes: prompt, topic, difficulty, text, wordCount, createdAt

6. "leaderboard_all_time" / "leaderboard_weekly" / "leaderboard_daily":
   - Show as single entity with note "3 collections, same structure"
   - Foreign Key: odcumentId (= profiles.uid)
   - Attributes: wpm, accuracy, displayName, timestamp

7. "adminAuditLog" collection:
   - Primary Key: id (auto-generated)
   - Foreign Key: adminUserId
   - Attributes: action, targetUserId, changes[], timestamp

RELATIONSHIPS (crow's foot notation):
- profiles ──||────<── testResults (1 to many)
- profiles ──||────||── subscriptions (1 to 1)
- profiles ──||────<── aiGeneratedTests (1 to many)
- profiles ──||────<── leaderboard entries (1 to many)
- test_contents ─o|────<── testResults (optional 1 to many)
- profiles ──||────<── adminAuditLog (1 to many, admin only)

Caption:
"Figure 3: ZenType Firestore Database Schema"
"Source: compiled by the author."

Use your reasoning to verify crow's foot notation is correct: || means one, < or > means many, o means optional.
```

---

## DIAGRAM 4: Authentication Flow (Sequence Diagram)

**Thesis Section:** 3.5 Authentication and Security Design  
**VU KnF Reference:** Annex 9 - Sequence Diagram  
**Figure Number:** Figure 4

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
Create a UML Sequence Diagram showing the Google OAuth authentication flow for a web application. This diagram is for an academic thesis and must follow standard UML 2.0 sequence diagram notation.

DIAGRAM SPECIFICATIONS:
- Style: Professional black and white with minimal color accents
- Use proper UML sequence diagram elements: lifelines, activation boxes, messages, alt frames
- Portrait orientation (4:3 ratio)
- High resolution for print

PARTICIPANTS (lifelines from left to right):
1. Actor: "User" (stick figure)
2. Object: ":NextJS Client" (rectangle)
3. Object: ":Firebase Auth SDK" (rectangle)
4. External: ":Google OAuth" (rectangle with cloud icon)
5. Database: ":Firestore" (cylinder shape)
6. Object: ":AuthProvider" (rectangle)

MESSAGE SEQUENCE (numbered, with arrows):

1. User → :NextJS Client: "1. Click 'Login with Google'"
   (solid arrow with filled arrowhead)

2. :NextJS Client → :Firebase Auth SDK: "2. signInWithPopup(GoogleAuthProvider)"
   (solid arrow)

3. :Firebase Auth SDK → :Google OAuth: "3. Redirect to consent screen"
   (dashed arrow, asynchronous)

4. User → :Google OAuth: "4. Enter credentials & grant consent"
   (solid arrow)

5. :Google OAuth → :Firebase Auth SDK: "5. Return OAuth token"
   (dashed return arrow)

6. :Firebase Auth SDK → :NextJS Client: "6. Return UserCredential + ID Token"
   (dashed return arrow)

7. :Firebase Auth SDK → :AuthProvider: "7. onAuthStateChanged(user)"
   (solid arrow, event notification)

ALT FRAME (combined fragment with two alternatives):
Label: "alt [Profile Check]"

8a. [profile exists]:
    :AuthProvider → :Firestore: "8a. getDoc(profiles/{uid})"
    :Firestore → :AuthProvider: "Return existing profile"

8b. [profile not exists]:
    :AuthProvider → :Firestore: "8b. setDoc(profiles/{uid}, newProfile)"
    :Firestore → :AuthProvider: "Confirm creation"

END ALT FRAME

9. :AuthProvider → :NextJS Client: "9. Update auth state (logged in)"
   (solid arrow)

10. :NextJS Client → User: "10. Display dashboard"
    (solid arrow)

Show activation boxes (thin rectangles) on lifelines during their active processing time.

Caption:
"Figure 4: Google OAuth Authentication Sequence Diagram"
"Source: compiled by the author."

Think carefully about UML sequence diagram conventions: solid lines for synchronous calls, dashed lines for returns, activation boxes showing object activity period.
```

---

## DIAGRAM 5: AI Test Generation (Sequence Diagram)

**Thesis Section:** 3.6 AI Integration Design  
**VU KnF Reference:** Annex 9 - Sequence Diagram  
**Figure Number:** Figure 5

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
Create a UML Sequence Diagram showing the AI-powered typing test generation flow. This is for an academic thesis demonstrating integration with Google Gemini API.

DIAGRAM SPECIFICATIONS:
- Professional technical style suitable for university thesis
- Black and white with optional blue accent for AI service
- Use standard UML 2.0 sequence diagram notation
- 16:9 landscape orientation
- All text clearly legible

PARTICIPANTS (lifelines):
1. Actor: "User" (stick figure)
2. Object: ":TestPage Component" (rectangle)
3. Service: ":Cloud Function" (rectangle, labeled "generateAiTest")
4. Component: ":Rate Limiter" (rectangle)
5. Component: ":Subscription Service" (rectangle)
6. External: ":Gemini API" (rectangle with AI icon, blue accent)
7. Database: ":Firestore" (cylinder)

MESSAGE SEQUENCE:

1. User → :TestPage: "1. Select topic, difficulty, time limit"

2. :TestPage → :Cloud Function: "2. httpsCallable({topic, difficulty, timeLimit})"
   Note: Include auth token in request

3. :Cloud Function → :Cloud Function: "3. Validate authentication token"
   (self-call arrow)

4. :Cloud Function → :Rate Limiter: "4. checkLimit(userId)"

ALT FRAME [Rate Limit Check]:
5a. [limit exceeded]:
    :Rate Limiter → :Cloud Function: "RESOURCE_EXHAUSTED error"
    :Cloud Function → :TestPage: "Return error: Daily limit reached"
    :TestPage → User: "Show 'Limit Reached' message"
    (END - break out of sequence)

5b. [limit OK]:
    :Rate Limiter → :Cloud Function: "OK - proceed"

END ALT FRAME

6. :Cloud Function → :Subscription Service: "6. getTier(userId)"

7. :Subscription Service → :Firestore: "7. getDoc(subscriptions/{uid})"

8. :Firestore → :Subscription Service: "8. Return subscription data"

9. :Subscription Service → :Cloud Function: "9. Return tier (free|premium)"

10. :Cloud Function → :Cloud Function: "10. Build system prompt"
    Note: "Construct prompt with topic, difficulty, word count requirements"

11. :Cloud Function → :Gemini API: "11. generateContent(systemPrompt, userPrompt)"
    (This is the AI call - highlight with blue)

12. :Gemini API → :Cloud Function: "12. Return generated text"

13. :Cloud Function → :Cloud Function: "13. Clean & validate response"
    Note: "Remove quotes, verify word count, check content safety"

OPT FRAME [saveTest === true]:
14. :Cloud Function → :Firestore: "14. setDoc(aiGeneratedTests/{id})"
END OPT FRAME

15. :Cloud Function → :Firestore: "15. increment(aiTestsUsedToday)"

16. :Cloud Function → :TestPage: "16. Return {text, wordCount, difficulty}"

17. :TestPage → User: "17. Display test content, start countdown"

Caption:
"Figure 5: AI Typing Test Generation Sequence Diagram"
"Source: compiled by the author."

Use reasoning to ensure UML conventions: alt frames for conditionals, opt frames for optional flows, proper activation boxes, numbered messages for clarity.
```

---

## DIAGRAM 6: Typing Test Flow (Activity Diagram)

**Thesis Section:** 4.2 Core Features Implementation  
**VU KnF Reference:** Annex 11 - Activity Diagram  
**Figure Number:** Figure 6

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
Create a UML Activity Diagram showing the user workflow for taking a typing test. This is for an academic thesis and must use standard UML 2.0 activity diagram notation.

DIAGRAM SPECIFICATIONS:
- Professional black and white style
- Use standard UML activity diagram symbols:
  - Filled circle for start node
  - Rounded rectangles for activities
  - Diamonds for decision/merge nodes
  - Horizontal bars for fork/join (parallel activities)
  - Circle with X (or bull's eye) for end node
- Portrait orientation (3:4 ratio)
- Clear flow arrows with guards in square brackets

ACTIVITY FLOW:

● START (filled black circle)
    ↓
[Activity] "Select Test Type"
    ↓
◇ DECISION: "Test Type?"
    ├─[Pre-made]→ [Activity] "Load Pre-made Test from Database"
    └─[AI Generated]→ [Activity] "Check Rate Limit"
                           ↓
                      ◇ DECISION: "Limit OK?"
                           ├─[No]→ [Activity] "Display Limit Reached Message" → ◎ END
                           └─[Yes]→ [Activity] "Generate AI Content via Gemini"
                                        ↓
                      ← MERGE (both paths join here)
    ↓
[Activity] "Display Test Content"
    ↓
[Activity] "Show Countdown (3, 2, 1)"
    ↓
[Activity] "Start Timer"
    ↓
─── FORK (horizontal bar) ───
    ↓                    ↓
[Activity]          [Activity]
"User Types"        "Real-time Validation"
"Characters"        "& Highlighting"
    ↓                    ↓
─── JOIN (horizontal bar) ───
    ↓
[Activity] "Update WPM & Accuracy Display"
    ↓
◇ DECISION: "Test Complete?"
    ├─[Text finished OR Time expired]→ Continue to results
    └─[No]→ Loop back to "User Types Characters"
    ↓
[Activity] "Stop Timer"
    ↓
[Activity] "Calculate Final Metrics"
Note: "Net WPM = (Correct chars / 5) / Minutes"
      "Accuracy = Correct / Total × 100%"
    ↓
[Activity] "Save Result to testResults Collection"
    ↓
[Activity] "Update User Statistics in Profile"
    ↓
◇ DECISION: "Qualifies for Leaderboard?"
    ├─[Yes]→ [Activity] "Update Leaderboard Entry"
    └─[No]→ MERGE
    ↓
[Activity] "Display Results Screen"
    ↓
◎ END (bull's eye symbol)

Caption:
"Figure 6: Typing Test Activity Diagram"
"Source: compiled by the author."

Think about proper UML activity diagram flow. Ensure decision diamonds have guards in [brackets], fork/join bars are horizontal, and all paths eventually reach an end node.
```

---

## DIAGRAM 7: Frontend Component Architecture

**Thesis Section:** 3.1 / 4.1 Development Environment  
**VU KnF Reference:** Annex 12 - Component Diagram  
**Figure Number:** Figure 7

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
Create a UML Component Diagram showing the frontend architecture of a Next.js 15 web application. This is for an academic thesis demonstrating modern React application structure.

DIAGRAM SPECIFICATIONS:
- Professional technical style for university thesis
- Use UML component diagram notation:
  - Rectangles with «component» stereotype
  - Package symbols (folder tabs) for groupings
  - Provided/required interfaces (lollipop and socket)
  - Dependency arrows (dashed)
- 16:9 landscape orientation
- Colors: Light gray backgrounds, black borders, blue accents for key components

MAIN PACKAGE: "ZenType Frontend Application"

SUB-PACKAGES AND COMPONENTS:

1. «package» "App Router" (app/):
   Components inside:
   - «page» "Landing Page" (page.tsx)
   - «page» "Test Page" (/test)
   - «page» "Dashboard" (/dashboard)
   - «page» "Settings" (/settings)
   - «page» "Admin Panel" (/admin)
   - «folder» "API Routes" (/api/...)

2. «package» "Components" (components/):
   Components inside:
   - «component» "TypingArea" (core typing interface)
   - «component» "ResultsView" (test results display)
   - «component» "Leaderboard" (ranking display)
   - «component» "Header" (navigation)
   - «package» "UI" (shadcn/ui components)
     - Button, Card, Dialog, Input, etc.
   - «package» "Dashboard" (admin components)

3. «package» "Context Providers" (context/):
   - «provider» "AuthProvider" (authentication state)
   - «provider» "DebugProvider" (development tools)

4. «package» "Hooks" (hooks/):
   - useAuth
   - useProfile
   - useTest
   - useLeaderboard

5. «package» "Libraries" (lib/):
   - «config» "firebase-config" (Firebase initialization)
   - «types» "Type Definitions" (TypeScript interfaces)
   - «utility» "Utilities" (helper functions)

DEPENDENCY RELATIONSHIPS (dashed arrows):
- App Router ──uses──> Components
- Components ──uses──> Hooks
- Hooks ──uses──> Context Providers
- All packages ──uses──> Libraries
- API Routes ──connects to──> "Firebase Services" (external, shown as cloud)

INTERFACES:
- AuthProvider provides: IAuthContext (authentication state)
- TypingArea requires: ITestContent (test data)
- ResultsView requires: ITestResult (result data)

Caption:
"Figure 7: ZenType Frontend Component Architecture"
"Source: compiled by the author."

Use reasoning to ensure proper UML component notation with stereotypes in «guillemets» and correct dependency arrow directions (dependent → dependency).
```

---

## DIAGRAM 8: RBAC Access Control Matrix (Table)

**Thesis Section:** 3.5.2 Role-Based Access Control  
**VU KnF Reference:** Annex 6 - Table Presentation  
**Figure Number:** Table 1 (not Figure - it's a table)

### NANO BANANA PRO PROMPT (Copy-Paste Ready)

```
Create a professional access control matrix table for an academic thesis. This table shows Role-Based Access Control (RBAC) permissions for a web application.

TABLE SPECIFICATIONS:
- Style: Clean, professional table suitable for university thesis
- Header row: Dark blue background (#1a365d), white text
- Alternating row colors: Light gray (#f7fafc) and white
- Borders: Thin black lines (1px)
- Symbols: 
  - ✓ (green checkmark) for allowed
  - — (em dash, gray) for not applicable/denied
  - Number (e.g., "5/day") for limited access
  - ∞ (infinity symbol) for unlimited
- High resolution for print

TABLE STRUCTURE:

Header Row:
| Resource/Action | Guest | User | Premium | Admin | Super Admin |

Data Rows:

| Pre-made Tests | ✓ Read | ✓ Read | ✓ Read | ✓ Read | ✓ Read |
| AI Test Generation | — | 5/day | ∞ Unlimited | ∞ Unlimited | ∞ Unlimited |
| Own Profile | — | ✓ CRUD | ✓ CRUD | ✓ CRUD | ✓ CRUD |
| Test History | — | ✓ Read own | ✓ Read own | ✓ Read own | ✓ Read own |
| Leaderboard | ✓ Read | ✓ Read | ✓ Read | ✓ Read | ✓ Read |
| Other User Profiles | — | — | — | ✓ Read | ✓ CRUD |
| Subscription Data | — | ✓ Read own | ✓ Read own | ✓ Read all | ✓ CRUD |
| User Management | — | — | — | ✓ View | ✓ Full |
| Analytics Dashboard | — | — | — | ✓ Read | ✓ Read |
| Audit Log | — | — | — | ✓ Read | ✓ Read |
| Role Promotion | — | — | — | — | ✓ Yes |
| Delete Users | — | — | — | — | ✓ Yes |

LEGEND (below table):
- CRUD = Create, Read, Update, Delete
- 5/day = Rate-limited to 5 operations per day
- ∞ = Unlimited access

Caption (below table):
"Table 1: ZenType Role-Based Access Control Matrix"
"Source: compiled by the author."

Make the table visually clear with proper alignment. Numbers and symbols should be centered in cells. Row labels (resources) should be left-aligned.
```

---

## HOW TO USE THESE PROMPTS

### Step 1: Open Gemini with Nano Banana Pro
1. Go to gemini.google.com
2. Ensure you see the "🍌 Create image" button or "Nano Banana Pro" banner
3. Enable **Thinking mode** if available (this improves reasoning for technical diagrams)

### Step 2: Generate Diagram
1. Copy the entire prompt for your diagram
2. Paste into Gemini chat
3. Wait for generation (Thinking mode may take longer but produces better results)
4. Review the output

### Step 3: Iterate if Needed
If the diagram is 80% correct, use conversational editing:
- "Move the User actor further left"
- "Make the text in the decision diamonds larger"
- "Add a note explaining the rate limit"
- "Change the color of the Firebase cloud to match Google's brand blue"

### Step 4: Export
1. Right-click the generated image
2. Save as PNG (highest quality)
3. Rename to: `figure-XX-[diagram-name].png`
4. Save to: `docs/thesis/diagrams/`

---

## FALLBACK: MERMAID.JS ALTERNATIVE

If Nano Banana Pro is unavailable or rate-limited, ask Gemini to output Mermaid.js code instead:

```
Instead of generating an image, provide Mermaid.js code for this diagram that I can render using mermaid.live or VS Code.
```

Then render at https://mermaid.live and export as SVG/PNG.

---

## CITATIONS FOR DIAGRAM METHODOLOGY

**Nano Banana Pro Guides:**
- Google AI. (2025). "Nano-Banana Pro: Prompting Guide & Strategies." DEV Community. Available at: https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n
- MGX. (2025). "Nano Banana Pro (Gemini 3 Pro Image): A Practical Guide with 10 Real Cases." Available at: https://mgx.dev/blog/nanobananapro

**UML Standards:**
- Creately. (2025). "UML Diagram Types | Learn About All 14 Types of UML Diagrams." Available at: https://creately.com/blog/diagrams/uml-diagram-types-examples/

**VU KnF Guidelines:**
- Lopata, A. & Moskaliova, V. (2017). "Methodological Guidelines for Professional Practice and Writing Bachelor's Thesis." VU KnF ISSAI. Annexes 8-12.

---

## SESSION LOG ENTRY (for THESIS_AGENT_LOG.md)

```
### Session 17: 2025-12-04
**Focus:** Nano Banana Pro diagram prompt optimization
**Done:**
- Researched Nano Banana Pro capabilities via Playwright + Firecrawl
- Scraped DEV.to prompting guide and MGX.dev practical guide
- Created 8 optimized UML diagram prompts with Thinking mode
- Applied Golden Rules: natural language, specific descriptions, context ("academic thesis")
- Documented fallback Mermaid.js workflow
**Verified:** N/A (prompts only, no prose)
**Files:** DIAGRAM_PROMPTS_NANO_BANANA.md (new)
**Next:** Generate diagrams using prompts in Gemini with Thinking mode enabled
```

---

*Document created December 2025 for thesis diagram generation using Nano Banana Pro (Gemini 3 Pro Image) with Thinking mode.*
