VILNIUS UNIVERSITY  
KAUNAS FACULTY

INSTITUTE OF SOCIAL SCIENCES AND APPLIED INFORMATICS

Study programme Information Systems and Cyber Security

State code 6121BX003

**Jaykumar Mathukiya**

BACHELOR’S THESIS

**ZENTYPE: AI-ENHANCED TYPING TEST PLATFORM**

VILNIUS UNIVERSITY  
KAUNAS FACULTY

INSTITUTE OF SOCIAL SCIENCES AND APPLIED INFORMATICS

**Jaykumar Mathukiya**

BACHELOR’S THESIS

**ZENTYPE: AI-ENHANCED TYPING TEST PLATFORM**

Allowed to defend

Bachelor student

(signature)

Scientific advisor

(signature)

(scientific degree of the advisor, scientific pedagogical name, name and surname)

Thesis submitted on

Registration No:

**LIST OF ABBREVIATIONS**

AI – Artificial Intelligence

API – Application Programming Interface

BaaS – Backend as a Service

GDPR – General Data Protection Regulation

CORS – Cross-Origin Resource Sharing

CRUD – Create, Read, Update, Delete

CSS – Cascading Style Sheets

DB – Database

ECTS – European Credit Transfer and Accumulation System

FCM – Firebase Cloud Messaging

GDPR – General Data Protection Regulation

HTML – Hypertext Markup Language

HTTP – Hypertext Transfer Protocol

HTTPS – Hypertext Transfer Protocol Secure

IDE – Integrated Development Environment

IS – Information System

ISSAI – Institute of Social Sciences and Applied Informatics

JSON – JavaScript Object Notation

JWT – JSON Web Token

KnF – Kaunas Faculty (Kauno fakultetas)

LLM – Large Language Model

NoSQL – Non-Relational Database

OAuth – Open Authorization

RBAC – Role-Based Access Control

REST – Representational State Transfer

SDK – Software Development Kit

SPA – Single Page Application

SSR – Server-Side Rendering

TLS – Transport Layer Security

UI – User Interface

UID – Unique Identifier

URL – Uniform Resource Locator

UX – User Experience

VU – Vilnius University (Vilniaus universitetas)

# INTRODUCTION

The Relevance of the Topic

I started my research for this thesis with some big numbers from National Skills Coalition: about 92% of job today requires some sort of digital literacy. However, around a third of workers don't even have basic computer skills to write or type. That is a huge gap, especially in the era where AI is taking over every jobs at a rapid speed and it shows the importance of Typing when there are many people like who do their job online or working from home. Pew Research found that 35% of people who can work remotely now doing it full time and may companies have shown it as a productivity boost. Also, 65% of businesses now use AI tools regularly in their workflow. This might help you see the bigger picture that why typing speed and digital fluency aren’t just things to show off rather it’s becoming essential workplace skills.

Also, looking at the typing test solutions out there, I noticed most aren't keeping up with what users actual need. MonkeyType is good with accuracy and customization, but it doesn't have AI tests which is a missing feature. Type Racer is fun if you like competition, but the interface feels really old. And none of them really seem to take GDPR in consideration, at least not in a way that is transparent to users. This shows a clear chance to build something better that has great user experience and uses modern AI while following the privacy rules

.

Research Problem

I asked myself during the research time that can I actually build a typing test that feels modern and handles user data responsibly? I mean "modern" is, using AI to create custom practice texts. And by "responsible", I mean proper GDPR rules - letting users delete their accounts, being transparent about what data you're collecting and for what purpose. I looked at a bunch of existing platforms, and honestly? Most of them are good at something while completely forget or not clear about other. That gap helped me identify the issue, and filling it became the core problem that my thesis tackles.

Object of the Thesis

The process from a starting point of “wouldn’t it be great if…” to a working system is recorded in this project. The working end product is quite relevant, but the process inbetween is also explored in this project to be studied and understood: the basis for identifying a suitable tech stack, the process of designing a database to ensure it is scaleable and maintainable, the process of testing the viability of the authentication mechanisms, and how GDPR functionality plays a side function in relation to other components in the system. This project involves the development of a cloud typing test system based upon an AI content generator and a performance monitoring system while having privacy mechanisms in place and in function.

Aim of the Thesis

The goal of the project completion is to produce a secure and GDPR compliant typing test utilizing artificial intelligence in creating dynamic content and which will show a level of competency similar to the MonkeyType platform. The project will not be a demo but a full implementation of the typing test system meant to be operational. This will be the end result.

(ZenType IKB, API\_DESIGN\_DOCUMENTATION.md - API Architecture, 2025)

Objectives of the Thesis

Five objectives. Two research-focused, three practical.

First, I performed a competitor analysis. For a period of weeks, I employed the services of MonkeyType, TypeRacer, and Keybr in a manner typical of a user aiming to increase his typing rate and not a researcher gathering results and synthesizing notes. By immersion in the tools, I gained an insight into the experiences the users go through: the aggravations, the components working well, and the elements seemingly redundant at first but gaining significance in their absence.

Secondly, the focus was shifted to ensuring that the software complied with the terms of the General Data Protection Regulation (GDPR) provisions. Since the application involves the storage of user emails and test results, along with the targeting of European users, strict data handling procedures had to be impl qemented. This involved a thorough review of the GDPR manuals, which are complex but important to ensure the right handling of user data.

Organized Development Plan

Thirdly, the system design took place before the actual coding began. This step involved the design of the database schemas, the design of the architecture of the API, the definition of the authentication flow, and the construction of the content pipeline. Though the process took longer than expected, the design blueprint that was created made the entire development process much easier.

Fourth, the development process used Next.js for the front-end technology, TypeScript for early bug detection, and Firebase for support of other back-end functionalities. Each of these choices was not arbitrary but was informed by experience with other projects that the developer had undertaken.

Fifth, a final product assessment was also carried out, focusing on answering the following two relevant questions: whether the implementation operates correctly, and how well it compares with other solutions. Even though these questions relate to different variables, both are critical for project success.

Research Approach

Different methods for different parts. Literature review for the theoretical foundation - lots of documentation reading, some academic papers, user reviews of existing platforms. Hands-on testing for competitor analysis. I probably completed fifty or sixty tests on MonkeyType. Maybe more. Lost count.

For the design phase, I drew diagrams. ERDs. Component diagrams. Sketched UI layouts using ai tools NotebookLM, then digitized them. AI-assisted but very effective.

Development was messy. Build something. Test it. Find bugs. Fix them. Repeat. That's just how software works. AI tools helped with code suggestions and documentation - GitHub Copilot mostly.

Methods of Designing Information System, Measures and Tools Used

What did I actually use to build this thing? For figuring out requirements, I wrote user stories - like "as a user, I want to see my WPM after a test" - nothing fancy, just clear descriptions of what people need. The database design started with a discussion on Gemini mobile app where I was just talking with it for hours and asking many things, that was very helpful to preserve my ideas. Same for the architecture - component diagrams showing how everything connects. Those were not perfect but a good starting point.

The technology stack that I used includes Next.js version 14 with TypeScript for the front-end components. TypeScript is considered a necessity because of the autocomplete and bug identification features it offers. Firebase is used for the back end and includes services like authentication, Firestore for the database, server logic using Cloud Functions if needed, and App Hosting for hosting the App. The generated AI data uses the Gemini API of Google for the generation of typing test texts. Coding was performed using VS Code, supplemented with a host of extensions, and version control was handled using Git, where the repositories resided on GitHub.

Brief Overview of Results and Their Significance

As a result, a complete typing assessment tool, named ZenType, is developed, hosted, and continuously operated. The hosting environment provides the typing assessment tool with 528 ready-to-use typing tests divided into 10 domains and 3 difficulty levels. Also, users have the privilege of using artificially generated typing tests using AI, which is rate-limited for free accounts (five tests per day) but is not limited for premium accounts. Additionally, computing the words per minute (WPM) and accuracy score is also carried out using the same approaches used by MonkeyType. Implementation of the GDPR is also integrated, which allows users to erase their accounts and data using only a few clicks. It also provides the administration panel, which provides management for users and other subscription-related features. The relevance of the project derives from the fact that it proves the possibility of building a comprehensive web application that prioritizes privacy and is secure. Many thanks.

Difficulties and Limitations of the Thesis

There were a number of development challenges that came up. The issue of rate limiting for the API on AI-based content creation was complex, requiring a balanced approach that prevents abuse without annoying the user. The implementation of CORS on the Firebase App Hosting service involved more debugging than expected. It was always a trade-off between functionality and the speed of code. Mobile apps, for example, did not make it into the project.

Justification of Logical Structure of the Thesis

The thesis follows a standard structure for information systems development. I start with an analytical part that establishes context - what's the problem, what exists already, what technologies are available. Then comes the technical task, a formal specification of what the system should do. The project part covers the design - architecture, database, API, UI, security. Implementation chapter. How I built it. How I tested it. Deployment details. Each chapter builds on the last. Makes sense that way.

Most Significant Literary Sources Used

Additionally, other considerations involved the use of performance data, including the calculation of words per minute, analysis of the open-source code used for the MonkeyType system, and the sources on cybersecurity and information systems that provided the theoretical base used for this project.

Data on the Implementation of the Developed System

ZenType is deployed and operational at its [production URL](https://zentype--zentype-65eb3.europe-west4.hosted.app/) through Firebase App Hosting. Testing. Auth works. Email, Google, both fine. Tests run smoothly. AI generates relevant stuff. Leaderboards update. Account deletion wipes everything. GDPR compliant. Playwright tests. Manual checks too.

Structure and Scope of the Thesis

Intro. Four main chapters. Conclusions. Recommendations. References. English summary. Annexes. About 50 pages. Main text only. Screenshots. Diagrams. API docs. Security rules. Code excerpts. Config files.

# 1\. ANALYTICAL PART

## 1.1. Analysis of the Problem Domain

1.1.1. Typing Proficiency in the Digital Era

The growing need for telework and distant learning, for example, has increased the need for typing skills (Pew Research Center, 2023). However, there is still a large gap regarding these skills because not very many professionals possess basic computer skills. This gap also exists concerning the average typing speeds of individuals because it is a demarcation line between average computer users and professionals. Faster typing speeds also result in higher productivity, less cognitive load, and the ability to attend to higher-order tasks, where studies link touch typing with better essay quality. Yet, the need for typing skills is on the increase, with decreasing attention towards formal learning of these skills..

1.1.2. Characteristics of Typing Assessment Systems

Typing tests offer a common interaction mechanism, but their implementation varies considerably. Such differences are observable with regard to scoring approaches, particularly concerning the calculation of words per minute and the handling of errors, which hinders the comparability of scores across platforms. The calculation of accuracy and the feedback timing express the trade-off between the need for immediate corrective feedback and the induction of user-related stress. The data used for the tests, varying from random words to code excerpts, defines the specific skills assessed. The user experience and progress-tracking mechanisms, incorporating the use of gamification and visualization, play essential roles in user engagement. Finally, the structure of the user accounts impacts data processing practices and privacy obligations.

1.1.3. The AI Integration in Educational Software

While AI-assisted learning shows recent attention, large language models have introduced new possibilities for typing practice platforms. AI allows for dynamic and personalized content, where the user can practice with specific-domain texts of their choice, overcoming the limitations of storage in the context of static content. However, the array of challenges that need to be addressed includes: the need for careful attention when filtering out nonsensical results for quality control, restrictions imposed by per-token pricing, where rate limiting and tiered services need to be considered, latency-related considerations that demand caching or pre-computation strategies, and privacy concerns, where the external server of the AI processes the user requests, raising the need for attention regarding the data practices.

1.1.4. Summary of Problem Domain Analysis

This analysis outlines several essential areas. Firstly, the digital skills gap exists. Secondly, typing skills matter when it comes to productivity. Thirdly, the market offers a definite opportunity. Though the current solutions work well, they also contain downsides, for example, the fact that the stationary content will eventually get outdated. The use of artificial intelligence will offer new material, though privacy is of the utmost importance.

The new technological demands will include the need for real-time analyses and accurate word per minute calculation. However, if the use of AI-created content is involved, necessary precautions should be taken, and the requirements of the GDPR will need to be adhered to.

These findings provide the backdrop for the following section, where existing solutions will be analyzed for their respective strengths, weaknesses, and identified gaps for the mapping of the competitive landscape.

## 1.2. Analysis of Existing Solutions

This section looks at what's already out there. Four major platforms. Each with strengths. Each with gaps. Understanding them helps position ZenType.

1.2.1. MonkeyType

MonkeyType is a well-known typing test site, distinguished by their minimalistic design, high level of customization, and large user base of over 40 million tests passed. Types of tests range from the typical timed and word-based challenges, along with detailed analysis results that include net words per minute with penalties for errors, accuracy percentage, and consistency score. Account services include tracking, rankings, and customization, and these services are free of charge, using a donation-based model. Yet, the site provides static libraries with the absence of AI-based generation, lacks specific handling for the GDPR, and is not mobile-optimized.

1.2.2. TypeRacer

TypeRacer features a race-based, gaming-style interface where users can immediately race each other, with the only controlling variable being the typing speed, which automatically regulates the progress of the racing activity. It leverages quotes sourced from licensed media platforms, with a level of repeated exposure for frequent users, following the freemium business model where the removal of advertisements and access to better insights can be gained with premium subscription services. Even though the competitive social platform is very efficient and incentivizes users for their engagement, it features several outdated design features, excessive advertisements, and the absence of integrating Artificial Intelligence services.

1.2.3. Keybr

Keybr uses an adaptive learning algorithm that offers the keys sequentially on the basis of the learner's results, hence forming letter sequences that are pronounceable and do not constitute language, per se, but rather tackle specific needs. It provides real-time visual feedback using finger location markers and performance data. It is a donation-funded platform that allows for free synchronization on diverse devices. Though very effective when used for structured learning for amateurs, the learning material used is less interesting for experts, lacking competitiveness and AI integration.

1.2.4. 10FastFingers

10FastFingers delivers a straightforward one-minute test built around randomized high-frequency words and expansive leaderboard-driven competition in more than fifty languages, which keeps multilingual communities active. Premium subscriptions remove advertising and unlock extra statistics, but the service still relies on static word lists, minimal privacy controls, and a dated mobile experience. Without AI-driven variety or deeper account features, accuracy practice becomes predictable and long-term retention depends mainly on the competitive ladder.

1.2.5. Comparative Analysis Summary

Common strengths across platforms:

\- WPM and accuracy measurement standardized

\- Some form of progress tracking

\- Free tiers available

\- Active user communities

Common gaps:

\- No AI content generation. None of them.

\- GDPR compliance unclear or absent

\- Mobile experiences weak across board

\- Static content eventually exhausted

Market opportunity confirmed. AI-generated content is the differentiator. GDPR compliance is the trust builder. Combining MonkeyType's UX quality with AI freshness and privacy transparency - that's the gap ZenType fills.

_Table 1Comparative Analysis of Typing Test Applications_

Source: Complied by author based on Feature analysis of competitors, generated on [https://table-generator.de/](https://table-generator.de/)

## 1.3. Analysis of Technologies

Choosing technologies was not random. Every pick matters otherwise wrong choice early and pain later. This section explains the decisions.

_Figure 1 ZenType Technology Stack Overview_

1.3.1. Frontend Framework Selection

During the selection of the framework for ZenType, the shortlisted frameworks were React, Vue, and Next.js. React is highly supported by the ecosystem, but it is not optimal for routing and server-side rendering. It is easier to get started with Vue, but it lags behind other frameworks in terms of the number of users. Next.js is built on React and is opinionated, meaning it promotes specific design patterns, including API routes, routing via files, and server-side rendering. Next.js will be used for the project, and the reasons for the selection are the framework’s support for the backend, good support for TypeScript, support for search engine optimization via server-rendering, the range of ways for deployment, and familiarity with the framework. It is understood that the project will suffer from potential vendor lock-in and over-engineering.

1.3.2. Backend and Database Selection

To reduce the development time, I looked into Backend-as-a-Service solutions such as Firebase, Supabase, or AWS Amplify. Firebase, developed by Google, provides the entire suite of features ranging from a NoSQL database to user authentication services and serverless computing. Supabase is a great open-source competitor that is actually PostgreSQL-based, and AWS Amplify is very powerful but not ideal for a solo project.

I picked Firebase for the project. Firstly, the presence of a mature authentication service made it very easy for me to integrate the Google sign-in functionality. The Firestore database that Firebase provides is suitable for storing the data I need, like profiles and test results, without the need for complex queries. Lastly, the server-side functionality that the Cloud Functions of Firebase provide is well taken care of, with the free plan generous enough for any new project.

The structure of the data is pretty simple. Users have tests, and tests have results. This structure is ideal for a NoSQL database like Firestore.

1.3.3. AI Integration Options

For the AI solution, I had a choice between OpenAI and Google Gemini. While OpenAI is very powerful, it's also pricier. Google Gemini, on the other hand, was the better choice for me. It's cheaper, and it offers a free tier that's ideal for development. Plus, it integrates well with the Google cloud services I was already using, such as Firebase. It's certainly good enough for the purposes of typing practice text. I make calls to the Gemini API directly from my server-side cloud functions. This allows me to keep my API keys private and also gives me control.

1.3.4. Security and Compliance Considerations

Security considerations for user data are of utmost importance, especially when it comes to the European General Data Protection Regulation (GDPR) guidelines. Firebase Authentication is used for handling password hashing, sessions, and OAuth tokens, thus reducing the need for rolling out custom cryptographic codes. Firestore Security Rules help ensure database security by enforcing declarative security for access control, allowing users to access their own data only, along with controlling administrative tasks. API endpoints are safeguarded using cloud functions that are secured using HTTPS. Also, CORS headers, token validation, and rate limits are properly handled.

GDPR compliance is handled through data minimization, the right for users to delete data, privacy policies, the requirement for consent at the time of sign-up, and data portability. The Firebase Delete User Data add-on takes care of automatically deleting user data when user accounts are deleted. Also, data transmitted and stored are encrypted using Transport Layer Security (TLS), with data-at-rest encrypted using Firebase's native data encryption, handled by keys managed by Google.

Even though the requests for artificial intelligence (AI) processing are carried out on Google's server, the privacy policy reveals the fact, and the users agree to it when they use the service. Even though there is no foolproof security system, the site offers sensible defense-in-depth security commensurate with the typing test service that deals with non-personal data.

1.3.5. Development and Research Tools

Development didn't happen in isolation. Various tools supported the process. Worth documenting.

Primary Development Environment:

-   Visual Studio Code. The IDE. Extensions make it powerful.
-   GitHub Copilot. AI coding assistant integrated into VS Code. Uses Claude models for suggestions.
-   Git and GitHub. Version control. Code hosting. Issue tracking.
-   pnpm. Package manager. Faster than npm. Stricter dependency handling.

MCP Tools (Model Context Protocol):

-   Microsoft Playwright MCP. Browser automation. Tests run like a human would interact. Click buttons. Fill forms. Check results. Invaluable for verification.
-   Firecrawl MCP. Web research tool. Scrapes and searches websites. Used for technology comparisons and gathering current information.

Firebase and Google Tools:

-   Firebase Console. Project management dashboard. Database viewer. Auth management. Hosting control.
-   Google Cloud Console. Logs. Monitoring. Function metrics. Error tracking.
-   Firebase Admin SDK. Server-side user management. Custom claims for admin roles. Secure operations.
-   Firebase CLI. Deployment commands. Local emulation. Project configuration.

AI Research and Comparison Tools:

-   Yupp.ai. Model comparison platform. Tested different AI models side by side. Helped understand which models work best for different tasks. Tried various Claude versions here.
-   Various AI chat interfaces. Testing prompts. Comparing outputs. Finding optimal approaches.

Report making and diagrams:

-   [Table Generator](https://table-generator.de/): for making tables mention in thesis.
-   [Draw.io](https://app.diagrams.net/): For diagrams generation.
-   Google Nano Banana Pro inside [Gemini app](https://gemini.google.com/app): For accurate infographic and poster making with prompts

\[Additional AI tools used during development for idea and imaginations - to be expanded as remembered\]

Research approach was iterative. Try a tool. See if it helps. Keep it or move on. Not every tool stayed in the workflow. But each contributed something to understanding the problem space or improving the solution.

The MCP tools deserve special mention. Playwright MCP transformed testing. Instead of manual clicking through flows, automated browser sessions verify functionality. Real browser. Real interactions. Catches issues that unit tests miss. Firecrawl MCP enabled rapid research. Technology comparisons that would take hours became quick searches.

## 1.4. Requirements Specification

This is where the analytical work I did led me. I saw that I understood the problem, the solutions considered, and the Technologies selected. But what exactly should the system do? This is where I get specific. Details matter. Ambitious goals often get unspecified results. “Make it good” is not a requirement. “The user will take less than 60 seconds for the typing test” is.

1.4.1. Functional Requirements

What the system must do, Core behaviors, User interactions and Feature checklist.

FR1: User Registration and Authentication

\- Users create accounts with email and password

\- Google Sign-In supported as alternative

\- Password reset via email available

\- Account deletion fully removes user data

\- Email verification optional but encouraged

FR2: Typing Test Execution

\- Tests present text passages for users to type

\- Real-time character comparison shows errors immediately

\- Timer tracks duration (configurable: 30s, 60s, 120s, or text-complete)

\- Test can be paused (optional feature)

\- Test can be abandoned without saving

FR3: Performance Calculation

\- Words Per Minute (WPM) calculated on test completion

\- Accuracy percentage tracked

\- Raw WPM vs corrected WPM both available

\- Results displayed immediately after test ends

FR4: AI-Generated Content

\- Users can request custom topic passages

\- AI generates appropriate difficulty text

\- Content suitable for typing practice (no problematic material)

\- Fallback to premade passages if AI fails

FR5: History and Progress Tracking

\- All completed tests stored in user profile

\- Historical performance viewable (graphs, lists)

\- Progress over time visible

\- Statistics summarised (average WPM, best score, tests taken)

FR6: Leaderboards

\- Global rankings by WPM

\- Filtering by time period (daily, weekly, all-time)

\- Anonymous participation option (display name configurable)

FR7: User Preferences

\- Theme selection (dark/light mode)

\- Keyboard layout options

\- Difficulty preferences saved

FR8: Responsive Interface

\- Works on desktop browsers

_Figure 2 ZenType Use Case Diagram_

Source:

1.4.2. Non-Functional Requirements

How the system should perform, Quality attributes and Not features but standards.

NFR1: Performance

\- Test page loads in under 3 seconds on average connection

\- Keystroke processing latency under 50ms

\- API responses under 500ms for non-AI requests

\- AI text generation under 5 seconds

NFR2: Availability

\- System available 99% uptime monthly

\- Firebase handles most reliability concerns

\- Graceful degradation if AI service unavailable

\- Offline mode not required (typing tests need fresh content)

NFR3: Scalability

\- Handles 100 concurrent users minimum

\- Firebase auto-scaling for traffic spikes

\- Database structure supports growth to 10,000+ users

\- Cloud Functions scale with demand

NFR4: Usability

\- New users complete first test without instructions

\- Key actions achievable in 3 clicks or fewer

\- Consistent interface patterns throughout

NFR5: Compatibility

\- Chrome, Firefox, Safari, Edge supported

\- Modern browsers only (ES6+ JavaScript required)

\- No Internet Explorer support

\- Responsive design covers 320px to 2560px widths

NFR6: Maintainability

\- TypeScript for type safety and documentation

\- Component-based architecture (reusable pieces)

\- Consistent code style (ESLint, Prettier)

\- Clear folder structure

1.4.3. Security Requirements

Protection measures. Data safety. User trust.

SR1: Authentication Security

\- Passwords hashed using industry-standard algorithms (bcrypt via Firebase)

\- Sessions expire after inactivity

\- Multi-factor authentication available (via Firebase)

\- OAuth 2.0 for third-party login

SR2: Data Protection

\- All traffic encrypted via HTTPS

\- Database encrypted at rest

\- User data not shared with third parties (except AI generation necessity)

\- Personal data minimized

SR3: Access Control

\- Users access only their own data

\- Admin functions protected by role-based access

\- API endpoints authenticated

\- CORS configured correctly

SR4: GDPR Compliance

\- Users can view their stored data

\- Users can request data deletion

\- Users can export their data

\- Privacy policy clearly explains data usage

\- Consent obtained at registration

SR5: Input Validation

\- All user inputs sanitized

\- SQL/NoSQL injection prevented

\- XSS attacks mitigated

\- Rate limiting prevents abuse

## 1.5 Summary of Analytical Part

The analysis reveals the demand for a typing platform that provides personalization using AI. Existing solutions, such as TypeRacer and Monkeytype, are good for various purposes, but they do not provide novel types of generated content.ZenType solves the problem using Next.js and Firebase. This particular choice was made for the business reason that it allows the project to go fast, even though it will depend on third-party vendors. However, it will provide excellent security along with the observance of the GDPR, without adding complexity. The essential thing is that innovation will come from the use of AI for the generation of new content, not for the purpose of adding complexity.

# 2\. TECHNICAL TASK

This document formalizes the project scope. Agreement between student and supervisor. What will be built. How it will be assessed.

## 2.1. Title of Thesis

" Design and Development of AI-Enhanced Typing Test Web Application"

Short title: ZenType

The thesis covers the complete development lifecycle: analysis, design, implementation, testing, and documentation.

## 2.2. Functions of the Designed Information System

Core functions:

1\. User registration and authentication (email, Google OAuth)

2\. Typing test execution with real-time feedback

3\. Performance calculation (WPM, accuracy metrics)

4\. AI-generated practice text on user-specified topics

5\. Historical performance tracking and visualization

6\. Global leaderboard with filtering options

7\. User preferences management

8\. GDPR-compliant data handling

Supporting functions:

\- Dark and light theme options

\- Account management and deletion

\- Admin dashboard for system monitoring

## 2.3. Documents and Instructions of Information System Description

Project documentation includes:

\- System architecture overview

\- Database schema documentation

\- API endpoint specifications

\- Security implementation details

\- Deployment instructions

\- User guide (in-application)

\- Administrator guide

Code documentation:

\- TypeScript interfaces and types

\- Component documentation

\- Function-level comments where complexity warrants

## 2.4. Information System Design and Development Tools

Frontend:

\- Next.js 14+ (React framework)

\- TypeScript (type safety)

\- Tailwind CSS (styling)

\- shadcn/ui (component library)

Backend:

\- Firebase Authentication

\- Cloud Firestore (database)

\- Cloud Functions for Firebase (server logic)

\- Firebase Admin SDK (server-side operations)

\- Firebase App Hosting (deployment)

AI Integration:

\- Google Gemini API (content generation)

Development Environment:

\- Visual Studio Code (primary IDE)

\- GitHub Copilot with Claude AI assistant

\- Git and GitHub (version control)

\- ESLint and Prettier (code quality)

\- pnpm (package manager)

MCP Tools (Model Context Protocol):

\- Microsoft Playwright MCP (browser automation testing)

\- Firecrawl MCP (web research and data extraction)

Administration and Monitoring:

\- Firebase Console (project management, database, auth)

\- Google Cloud Console (logging, monitoring, functions)

\- Firebase Admin SDK (user management, custom claims)

Research Tools:

\- Firecrawl API (technology comparisons, web scraping)

## 2.5. Software and Hardware Requirements

Development Environment:

\- Node.js 18+ runtime

\- pnpm package manager (preferred over npm)

\- Modern web browser for testing

\- Firebase CLI for deployment

\- VS Code with Copilot extension

Server Requirements:

\- Firebase free tier sufficient for development

\- Blaze plan recommended for production (pay-as-you-go)

\- No dedicated server hardware required (serverless architecture)

Client Requirements:

\- Modern web browser (Chrome, Firefox, Safari, Edge)

\- JavaScript enabled

\- Internet connection

\- Physical keyboard (for typing tests)

Server Requirements:

\- Firebase Spark plan (free) sufficient for development

\- Firebase Blaze plan (pay-as-you-go) recommended for production

\- No dedicated server hardware required (serverless architecture)

\- Google Cloud infrastructure handles scaling automatically

Client Requirements:

\- Modern web browser with JavaScript enabled

\- Stable internet connection

\- Screen resolution 320px minimum width (mobile responsive)

\- No software installation required (web application)

## 2.6. Testing and Assessment of Information System

Testing approach:

\- Microsoft Playwright MCP for automated browser testing

\- End-to-end user flow verification (login, test, results, logout)

\- Real browser interactions simulating human behaviour

\- Dialog handling (prompts, confirmations, alerts)

\- Manual exploratory testing for edge cases

Testing methodology:

\- Human demonstration recorded in learning logs

\- Agent replication of demonstrated workflows

\- Pattern documentation for future reference

\- Continuous verification before code commits

Assessment criteria:

\- Functional requirements met (all 8 verified)

\- Performance targets achieved (sub-3-second loads)

\- Security measures implemented (Firebase Auth, rules)

\- GDPR compliance verified (deletion, export, consent)

\- Code quality standards maintained (TypeScript strict)

\- Documentation completeness (IKB system)

## 2.7. Requirements for Presentation of the Thesis

Thesis structure follows VU Kaunas Faculty methodological guidelines:

Initial pages:

\- Title page with standard formatting

\- Table of contents with page numbers

\- List of abbreviations

\- Summary in Lithuanian

Main sections:

\- Introduction covering all required elements

\- Analytical Part (problem domain, existing solutions, technologies, requirements)

\- Technical Task (this document)

\- Project Part (architecture, database, API, UI, security, AI integration)

\- Implementation Part (environment, features, testing, deployment)

\- Conclusions (assessment of objective achievement)

\- Recommendations (future development directions)

Final pages:

\- References in standard academic format

\- Summary in English

\- Annexes (database schema, code samples, screenshots)

Format specifications:

\- Approximately 50-55 pages excluding annexes

\- Standard academic formatting per faculty requirements

\- Figures and tables numbered with captions

\- Citations using consistent reference style

Submission requirements:

\- Digital version uploaded to VU Studies Information System

\- Printed and bound copy as specified by faculty

\- All source code available in GitHub repository

Student signature: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Supervisor signature: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 3\. PROJECT PART

## 3.1. System Architecture Overview

This is where the analytical work I did led me. I saw that I understood the problem, the solutions considered, and the Technologies selected. But what exactly should the system do? This is where I get specific. Details matter. Ambitious goals often get unspecified results. “Make it good” is not a requirement. “The user will take less than 60 seconds for the typing test” is.

3.1.1. High-Level Architecture

Studies have shown that serverless technology is the optimal choice. This is because the usual server demands round-the-clock maintenance. This poses a problem for a solo developer, or for individuals, for that matter, in 2025, who are responsible for the creation and management of the server, apart from large corporations. This technology flips the script on the matter, doing the maintenance of the infrastructure on behalf of the cloud service provider, with the capability of the code running on demand. This will help cut expenses. The free tier of Firebase meets the demands for development.

_Figure 3 ZenType System Architecture Overview_

It's a complex system that breaks down into three logical layers, and these layers are hosted in Google's data centers. The client layer is actually a Next.js app that runs entirely on the browser. This allows for faster loading speeds. The server, on the other hand, leverages Firebase for identity, storage, and logic. This means that there is no need for server management. Lastly, the external services, the Google Gemini API, offer the AI-based content. This system is a well-organized and efficient loop.

_Figure 4 Firebase Services Ecosystem in ZenType_

_Figure 5 ZenType Data Flow Diagram (Level 0)_

3.1.2. Architectural Patterns and Design Principles

The API follows a hybrid architectural design, whereby it uses the REST approach for the typical resource-based endpoints (e.g., /api/tests) and the RPC style for process-based operations, specifically AI generation. The structuring of these design choices is informed by five canonical principles. Firstly, security is, of course, prioritized, whereby every endpoint is protected by authentication, every input parameter is server-side validated, and database constraints serve as the ultimate failsafe. To avoid obfuscating the code base, there is also a clean separation of concerns, whereby React components are kept strictly for display, data fetching is handled by custom hooks, and API routes contain business logic. This helps ensure that a change in storage strategies will not affect the UI. It’s engineered to fail safely, expecting the worst regarding the presence of bad network conditions and timeouts. This hands users clear indication of errors, which are recorded, of course, for logging purposes. Indeed, progressive enhancement helps ensure that the underlying functionality will still work regardless of slow networks and the presence of JavaScript. Through the promotion of a great developer experience, the use of TypeScript and careful naming conventions helps ensure that maintainability is improved. There is adherence to typical conventions regarding URLs, and the architecture is also deliberately typical. By following typical patterns, the developer can invest time, for example, in advancing the features of the current application rather than the underlying infrastructure.

## 3.2. Database Design

Choosing a database for ZenType wasn't obvious. Traditional SQL databases are everywhere. I started earlier with using MongoDB while starting ZenType (formerly “SoloType” during my coursework initial preparation) However while changing complete architecture I also came to FireStore and it was perfect choice for me to integrate everything smoothly in my workspace.

3.2.1. Collection Structure

_Figure 6 ZenType Database Schema (Firestore Collections)_

Through several cycles, the database of ZenType matured to the current eleven collections. Some of the collections existed at the very beginning, while others were realized with the growth of features.

These profiles make up the central database of user information. Every authenticated user holds exactly one document in the database, which is identified by their FirebaseUID. The document contains their displayName, email, theme choices, font choices, and aggregated statistics. The keys of the statistics object contain rank, testsCompleted, average WPM, and average accuracy. Every time the user completes a test, these statistics are updated.

Test content lives in the test\_contents collection. This is where all 528 pre-made tests reside. Each document has text, difficulty, category, source, wordCount, and timeLimit. Categories include technology, customer\_support, business\_finance, and health\_medical and many new added before thesis, Three difficulty levels per category. Four time durations. The math works out to 48 tests per category.

The aiGeneratedTests collection mirrors test\_contents but for AI-created tests. It adds userId (who created it), prompt (what they asked for), and generatedByAi flag.

The results of the tests are stored in the testResults database. Each time a test is finished, it produces a document. This document contains data that includes words per minute (wpm), accuracy, timeSpent, mistakes, testText, and userInput. TestType helps distinguish between practice tests, AI tests, and customized versions of tests.

Leaderboard results are divided into three separate collections. The leaderboard\_all\_time collection holds the best-ever records. The leaderboard\_weekly results reset weekly, and the leaderboard\_daily results reset on a daily basis. This helps with faster access of results during querying, especially for the daily results, since it does not require scanning the large history of results.

Administrative features introduced three new collections. The subscriptions collection is responsible for tracking the individuals with premium subscription access and the respective limits on their use of the AI test. The adminAuditLog collection is used for recording the actions carried out by the admins for the purposes of fulfilling the requirements of the GDPR. The adminUsers collection holds the user preferences for the admins. They were introduced in phase 5 of development, together with the build of the admin panel.

The generate\_ai\_test\_limiter collection contains functionality for rate limiting. For every user document, the fields requestCount, lastRequest, and resetTime are stored. Once the daily limit is attained, these fields help the system understand the current state of use.

3.2.2. Data Schema Specification

TypeScript interfaces define every document structure. This isn't just documentation. The codebase uses these interfaces for type checking. If code tries to access a field that doesn't exist, TypeScript catches it at compile time.

The UserProfile interface shows the profile structure:

\- uid: string (matches the document ID)

\- email: string or null

\- username: string (display name)

\- photoURL: string, optional

\- createdAt: ISO timestamp string

\- bio: string, optional

\- preferredThemeId: string, defaults to 'neon-wave'

\- preferredFontId: string, defaults to 'fira-code'

\- settings: object with keyboardSounds, visualFeedback, autoSaveAiTests booleans

\- stats: object with rank, testsCompleted, avgWpm, avgAcc

The PreMadeTest interface covers typing content:

\- id: string (document ID)

\- text: string (the actual content to type)

\- difficulty: 'Easy', 'Medium', or 'Hard'

\- category: string (technology, customer\_support, etc.)

\- source: string (attribution)

\- wordCount: number (50, 100, 200, or 500)

\- timeLimit: number (seconds, calculated from word count)

\- createdAt: ISO timestamp string

The TestResult interface captures performance:

\- id: string (document ID)

\- userId: string (links to profiles collection)

\- testId: string, optional (links to source test)

\- testType: 'practice', 'ai', or 'custom'

\- wpm: number (words per minute achieved)

\- accuracy: number (percentage, 0-100)

\- timeSpent: number (seconds)

\- mistakes: number (error count)

\- testText: string (the text that was typed)

\- userInput: string (what the user actually entered)

\- completedAt: ISO timestamp string

The Subscription interface supports premium features:

\- userId: string (matches document ID)

\- tier: 'free' or 'premium'

\- status: 'active', 'cancelled', 'expired', or 'trial'

\- aiTestsUsedToday: number (resets daily)

\- aiTestDailyLimit: number (5 for free, -1 for unlimited)

\- aiTestResetDate: ISO string (midnight UTC reset)

\- stripeCustomerId: string, optional

\- stripeSubscriptionId: string, optional

\- startDate, endDate, cancelledAt: ISO strings

\- createdAt, updatedAt: ISO timestamps

The AdminAuditLogEntry interface enforces GDPR compliance:

\- id: string (auto-generated)

\- timestamp: ISO string

\- adminUserId: string (who did it)

\- adminEmail: string (human-readable)

\- adminRole: 'admin' or 'superAdmin'

\- action: enum of action types like 'user\_updated', 'subscription\_cancelled'

\- targetUserId, targetUserEmail: optional strings

\- changes: array of {field, oldValue, newValue} objects

\- metadata: optional object with ipAddress, userAgent, reason

\- success: boolean

\- error: string, optional

These interfaces live in /lib/types/database.ts. Every API route and component imports them. The result? Consistency across the codebase. If the schema changes, TypeScript shows every place that needs updating.

3.2.3. Security Rules Design

Firestore Security Rules act as the final gatekeeper. Even if application code has bugs, these rules protect data. They run on Firebase's servers before any read or write completes.

The production rules follow a tiered access model. I'll walk through each tier.

Tier One: Admin-Only Collections. The adminAuditLog and adminUsers collections block all client access entirely. The rule is simple: allow read, write: if false. No exceptions. These collections store sensitive operational data. Admin actions, user management history, GDPR audit trails. Only Cloud Functions running with the Firebase Admin SDK can touch them. The generate\_ai\_test\_limiter collection follows the same pattern. Rate limiting logic runs server-side. Users shouldn't be able to reset their own limits.

Tier Two: Restricted Write Collections. Subscriptions fall here. Users can read their own subscription status. They need to know if they're premium or free, how many AI tests they've used today. But writing? Blocked. The rule is: allow read: if request.auth != null && request.auth.uid == userId; allow write: if false. If users could write to their own subscription, they'd just upgrade themselves. Subscription changes happen through admin actions. Both use server-side code.

Tier Three: User-Owned Data. Profiles, testResults, and aiGeneratedTests live here. Users can read and write their own documents. The profile rule checks that the authenticated user's UID matches the document ID. The testResults rule checks that the userId field in the document matches the authenticated UID. Same for aiGeneratedTests. This prevents one user from reading another's test history or modifying someone else's profile.

Tier Four: Public Read Collections. test\_contents and all three leaderboard collections allow public reads. Anyone can browse practice tests without logging in. Leaderboards are public by design. But writing is blocked. Only server-side scripts can add new tests or update leaderboard positions.

The fallback rule catches everything else: match /{document=\*\*} { allow read, write: if false; }. Any collection not explicitly defined gets denied. This prevents accidents. If I forget to add rules for a new collection, it's locked down by default. Better to fail closed than fail open.

During development, I used a temporary wildcard rule that allowed everything. That's gone now. The firestore.rules file in version control contains only production rules. Every deployment updates them automatically through Firebase CLI.

3.2.4. Composite Index Design

Firestore creates single-field indexes automatically. Query on userId? Index exists. Query on createdAt? Also exists. But combine them? That needs a composite index.

The firestore.indexes.json file defines five composite indexes that the application requires.

First index: testResults collection, userId ascending plus createdAt descending. This powers the history page. "Show me this user's tests, newest first." Without this index, the query would fail.

Second index: testResults collection, userId ascending plus completedAt descending. Similar purpose but using a different timestamp field. Some queries use createdAt, others use completedAt. Both need indexes.

Third index: leaderboard\_daily collection, date ascending plus bestWpm descending. The daily leaderboard needs to filter by date then sort by score. "Show me today's top scores, highest first."

Fourth index: leaderboard\_weekly collection, weekStart ascending plus bestWpm descending. Same logic for weekly leaderboards. Filter by week, sort by WPM.

Fifth index: aiGeneratedTests collection, userId ascending plus createdAt descending. Users can browse their AI-generated tests. "Show me my AI tests, newest first."

Index creation isn't instant. When a new composite index is needed, Firebase takes 5-10 minutes to build it. The first deployment had a frustrating gotcha here. The application crashed because indexes weren't ready. Now I know to check the Firebase Console for index build status before testing new queries.

The indexes file stays in version control. Running firebase deploy --only firestore:indexes updates them. If queries need new indexes, the deployment handles it automatically.

3.2.5. Data Relationships and Flow

Collections connect through references, not foreign keys. The userId field in testResults points to a document in profiles. But Firestore doesn't enforce this relationship. The application code does.

When a user completes a test, several operations happen in sequence.

First, a new document gets created in testResults. It captures wpm, accuracy, timeSpent, mistakes, the original text, and the user's input. The testType field distinguishes between practice, ai, and custom tests.

Second, the user's profile gets updated. The testsCompleted counter increments. avgWpm and avgAcc get recalculated from all historical results. The rank field might change if the user crossed a threshold.

Third, leaderboard collections might update. If the new score is a personal best, it updates leaderboard\_all\_time. Daily and weekly boards update regardless. The Cloud Function handling this checks existing records and updates only when necessary.

Firestore supports batch writes for atomicity. Multiple documents update together or not at all. No partial updates that leave data inconsistent. When updating profile stats and leaderboard entries, I use batched writes. If any operation fails, they all roll back.

The data flow creates natural read patterns. "Get all tests for user X" queries testResults with a where clause on userId. "Get user's best score" queries testResults filtered by userId and ordered by wpm descending, limited to one result. The composite indexes make these queries efficient.

3.2.6. Data Recovery and Backup

Pre-made test data can be regenerated from scratch. The generate-premade-tests.js script recreates all 528 tests deterministically. Categories, difficulties, word counts, time limits. Run the script, get identical content. This was intentional. Test content shouldn't be precious.

User data is different. Test results and profiles represent actual user activity. That data can't be regenerated. Firestore backups happen automatically as part of Firebase's infrastructure. Point-in-time recovery protects against accidental deletion.

The recreate-firestore-collections.js script handles collection structure recreation. It doesn't restore user data but ensures the right collections exist with proper configuration and sample documents. Useful for setting up development environments.

Schema documentation serves as the ultimate reference. The FIRESTORE\_SCHEMA.md file in the docs folder shows exactly what each collection should contain. TypeScript interfaces in /lib/types/database.ts provide machine-readable verification. If something goes wrong, these sources define what "correct" looks like.

3.2.7. Lessons Learned

Building the database taught me several things worth documenting.

First lesson: collection naming matters more than you'd think. Early in development, I called the test library "preMadeTests". Later, the API used "test\_contents". The mismatch caused confusion and bugs. Now there's one source of truth: the FIRESTORE\_SCHEMA.md file. All code references it. (ZenType IKB, FIRESTORE\_SCHEMA.md - Database Schema Documentation, 2025)

Second lesson: security rules need testing. The Firebase Console has a "Rules Playground" feature. You can simulate reads and writes from different authentication states. I found multiple bugs this way before they reached production. A rule that looks correct in the file might behave unexpectedly.

Third lesson: indexes aren't optional. Forgetting a composite index doesn't cause a graceful fallback. The query simply fails. Hard. During early testing, several features broke because I hadn't defined the required indexes. Now I add index definitions before writing the queries that need them.

Fourth lesson: batch writes prevent data corruption. Early versions updated profiles and leaderboards in separate calls. Sometimes the profile updated but the leaderboard didn't. Users saw inconsistent data. Switching to batch writes eliminated the problem.

The database design evolved through iteration. The version documented here reflects months of refinement. Earlier versions had fewer collections, simpler schemas, and security holes. Each deployment taught me something new.

## 3.3. API Design

When I first started designing ZenType's backend, I kept asking myself: what kind of API makes sense for a typing test app? The answer wasn't straightforward. Looking through my documentation (docs/API\_DESIGN\_DOCUMENTATION.md), I ended up with what I call a "hybrid architecture" - part RESTful, part Firebase Cloud Functions. Here's why that worked better than going pure REST.

The frontend talks to the backend in two distinct ways. For simple data fetching - like grabbing a list of pre-made tests - I use standard Next.js API routes that follow REST conventions. But for anything requiring security or complex processing - submitting test results, generating AI content - those requests go through Firebase Cloud Functions instead (docs/API\_ENDPOINTS.md, lines 250-300). That split wasn't obvious at first, but it made sense once I realized that Cloud Functions handle authentication automatically and run in a trusted server environment.

3.3.1. API Endpoints Specification

The actual endpoint structure evolved through several iterations. According to my API documentation (docs/API\_ENDPOINTS.md), the production-ready endpoints fall into two categories.

For the Next.js routes, I kept things predictable with RESTful naming. The main public endpoint is GET /api/v1/tests, which retrieves pre-made typing tests with optional filtering by difficulty, timeLimit, and category. Pagination uses cursor-based navigation with a limit parameter (default 20, max 50). That "v1" prefix matters - it's not just decoration. The documentation explicitly notes that the older /api/tests endpoint is deprecated and will be removed eventually.

The Cloud Functions side handles the sensitive operations. There's generateAiTest which creates personalized typing tests using Google's Gemini AI, and submitTestResult which validates and stores user performance data. Both require authentication, and both have rate limiting built in - 20 requests per hour for AI generation, 100 per hour for test submissions (functions/src/rate-limiter.ts, lines 14-35). Those numbers came from trial and error; early versions didn't have any limits and that became a problem during testing.

Looking at the actual implementation in my functions folder, I found that the CORS configuration lists specific allowed origins rather than using wildcards (functions/src/index.ts, lines 114-126). That was a deliberate security choice documented in docs/API\_ENDPOINTS.md - the whitelist includes localhost for development plus the production Firebase hosting domains. No wildcards means no surprises.

3.3.2. Request and Response Formats

Every request and response uses JSON with camelCase field naming throughout. That consistency wasn't accidental - my API\_DESIGN\_DOCUMENTATION.md explicitly calls it out as a design principle. Dates follow ISO 8601 format (like 2025-01-23T10:30:00Z), which makes parsing predictable across different client implementations.

The response structures depend on what you're asking for. Test collection responses wrap data in a structured object that includes pagination metadata:

{

"data": \[ /\* array of test objects \*/ \],

"pagination": {

"nextCursor": "document\_id",

"hasNextPage": true,

"currentPage": 1,

"totalResults": 45

}

}

For test submissions, the response confirms success with a document ID reference:

{

"success": true,

"testResultId": "document\_id",

"message": "Test result submitted successfully"

}

That testResultId is important - it gives clients a way to reference the stored result if needed later. The AI generation endpoint returns similar success confirmations along with the generated test content and metadata.

Authentication flows through Firebase's JWT tokens. Every authenticated request includes an Authorization: Bearer <token> header, and those tokens have a one-hour lifetime with automatic refresh handled by the Firebase client SDK (docs/API\_DESIGN\_DOCUMENTATION.md, Section 5). I didn't have to build token refresh logic myself, which saved considerable development time.

3.3.3. Error Handling Strategy

Error responses follow a consistent pattern across all endpoints, though the exact format differs slightly between Next.js routes and Cloud Functions. The standard HTTP status codes apply: 400 for validation failures, 401 for missing authentication, 403 for permission denied, 404 for not found, 429 for rate limit exceeded, and 500 for server errors.

For Cloud Functions specifically, errors come with a Firebase-specific error code alongside the human-readable message:

{

"errorCode": "functions/unauthenticated",

"errorMessage": "User must be authenticated"

}

The rate limiting implementation (functions/src/rate-limiter.ts) throws an HttpsError with code "resource-exhausted" when limits are exceeded. In practice, this means clients receive a 429 response with a clear message about trying again later.

What I learned from building this: consistency matters more than I initially thought. Having predictable response shapes - even for errors - makes client-side code much simpler. The frontend doesn't need special handling for different endpoint quirks because they all behave the same way.

One implementation detail worth noting: the rate limiters use Firestore as their backend storage (FirebaseFunctionsRateLimiter.withFirestoreBackend). That means rate limit state persists across function invocations and different server instances. Early testing with in-memory rate limiting had obvious problems when functions scaled across multiple instances.

\[IKB Sources Used\]

\- docs/API\_ENDPOINTS.md (787 lines) - Endpoint specifications, CORS, rate limits

\- docs/API\_DESIGN\_DOCUMENTATION.md (281 lines) - Architecture principles, HTTP methods, auth

\- functions/src/index.ts (lines 1-150) - Cloud Function implementation, CORS whitelist

\- functions/src/rate-limiter.ts (70 lines) - Rate limiting configuration and logic

## 3.4. User Interface Design

When I started building ZenType's interface, I had one guiding principle: keep the focus on typing. Every design decision circles back to that. Too many typing applications clutter their screens with stats, buttons, and options that distract from the core experience. I wanted something cleaner.

The foundation came from shadcn/ui, which is less a traditional component library and more a collection of accessible, customizable React components you can copy directly into your project. Their philosophy matched mine - they describe it as "a set of beautifully-designed, accessible components and a code distribution platform" where "the top layer of your component code is open for modification" (ui.shadcn.com/docs). That openness mattered because I knew I'd need to customize heavily for a typing-focused application.

3.4.1. Component Architecture and Prebuilt Integration

Rather than building everything from scratch, I assembled ZenType's interface from multiple component sources. The components.json configuration file shows the setup - I'm using the "new-york" style variant with React Server Components enabled, TypeScript, and Tailwind CSS variables for theming (components.json, lines 1-20).

The core UI components come from shadcn/ui, built on top of Radix UI primitives. Looking at my package.json (lines 14-30), I'm using quite a few Radix packages: accordion, alert-dialog, avatar, checkbox, dialog, dropdown-menu, label, popover, select, switch, tabs, toast, and tooltip. Each handles accessibility automatically - keyboard navigation, focus management, ARIA attributes - which saved weeks of development time.

_Figure 7 Frontend Component Architecture_

For the progress tracking charts on the dashboard, I found what I needed on 21st.dev, a community component marketplace. They have a whole category of chart components under their "progress chart" search (21st.dev/community/components/search?q=progress+chart). The component I adapted uses Recharts under the hood - that's the "composable charting library built on React components" that's become standard for React data visualization (recharts.org). What I liked about the 21st.dev approach was getting a styled, ready-to-use component rather than configuring Recharts from scratch.

Looking at my actual implementation (components/ui/line-chart.tsx, lines 1-100), you can see how I adapted the chart component. It wraps Recharts primitives with a ChartContext system that manages configuration, theming, and tooltip styling. The component includes automatic dark mode support through CSS variables - something I had to add because the original didn't handle theme switching as gracefully as I needed.

3.4.2. Progress Chart Customizations

The progress chart for the dashboard (components/dashboard/progress-chart.tsx) tracks WPM and accuracy over time. Here's what I modified from the original 21st.dev base:

I created custom tooltips that show more context than the default. When you hover over a data point, you see the date, the exact WPM or accuracy value, and the time of the test (lines 44-77). The original just showed the number. I also added custom color schemes - #00BFFF for WPM (the "ZenType blue") and #5D3FD3 for accuracy (the secondary purple). Those colors appear in the chart config objects (lines 23-36).

The empty state handling was entirely custom. When there's no data yet, the component shows a friendly message with a TrendingUp icon rather than a broken or confusing chart (lines 88-99). Small detail, but important for new users.

One technical challenge: I wanted subtle glow effects on the chart lines. The SVG filter definitions (lines 146-164) create drop shadows with the theme colors. Getting the blur values right took some trial and error - too much looks gaudy, too little doesn't add any depth.

3.4.3. Typing Interface Design

The typing test interface required the most original work. There's no component library for "typing test with real-time character highlighting" - that's specialized enough that I built it from scratch.

The central design decision was a dark background with monospaced text. According to my theme system documentation (docs/theme-system/theme-system.current.md), I implemented 10 different typing themes ranging from standard (subtle gradients) to vibrant multi-color options. All themes work in both light and dark modes.

The glass card effect that appears throughout the app uses CSS custom properties for cross-theme consistency. Looking at globals.css (lines 45-52 and 84-92), I defined glassmorphism variables: --glass-bg, --glass-border, --glass-shadow, and --glass-blur. These change between light and dark modes to maintain readability. Light mode uses 70% white opacity with a 15px blur; dark mode uses 40% dark opacity with a 20px blur.

One problem I hit: the glass-card CSS class was overriding gradient backgrounds in the typing area. The theme system documentation (docs/theme-system/theme-system.current.md, lines 72-96) explains the fix - I had to remove the glass-card class from certain elements and manually apply the border and shadow styles that I actually wanted.

3.4.4. Theme and Font Customization

The customization system turned out more complex than expected. According to my theme documentation (docs/theme-system/theme-system.current.md, lines 42-56), the final implementation includes 10 themes and 10 fonts. The fonts split into two categories: 5 monospaced fonts for traditional typing (Fira Code, JetBrains Mono, Source Code Pro, Roboto Mono, Ubuntu Mono) and 5 decorative fonts for users who want something different (Playfair Display, Lobster, Pacifico, Merriweather, Righteous).

The font choices are defined in globals.css (lines 97-110) using CSS custom properties. This approach means changing fonts at runtime requires no JavaScript - just swapping the CSS variable value.

One font caused problems: Bebas Neue. It's an all-caps display font, which made it impossible for users to distinguish capital letters from lowercase during typing tests. I replaced it with Merriweather (theme-system.current.md, lines 99-103). Small oversight, important fix.

3.4.5. Dark and Light Mode Implementation

Theme switching uses next-themes, a library specifically for Next.js applications (components/theme-provider.tsx). The implementation is minimal - just wrapping the app with NextThemesProvider - but the CSS variable system does the heavy lifting.

The light mode styling required extra attention. My styling documentation (docs/ui/styling-system.md, lines 79-105) notes that development happened primarily in dark mode, leaving light mode as an afterthought initially. I went back and fixed contrast issues, particularly around the glass morphism effects that became too transparent in light mode.

\[IKB Sources Used\]

\- components.json - shadcn/ui configuration

\- package.json (lines 1-70) - dependencies including Radix UI, Recharts, next-themes

\- components/ui/line-chart.tsx (291 lines) - Chart component implementation

\- components/dashboard/progress-chart.tsx (353 lines) - Progress chart customization

\- components/ui/glass-card.tsx (23 lines) - Glass morphism component

\- components/ui/virtual-keyboard.tsx (57 lines) - Virtual keyboard implementation

\- app/globals.css (lines 1-180) - CSS variables and theme system

\- docs/ui/styling-system.md (288 lines) - Styling architecture documentation

\- docs/theme-system/theme-system.current.md (493 lines) - Theme system implementation

\[External References\]

\- shadcn/ui documentation: ui.shadcn.com/docs

\- 21st.dev component marketplace: 21st.dev/community/components/search?q=progress+chart

\- Recharts library: recharts.org

## 3.5. Authentication and Security Design

Security wasn't something I tacked on at the end - it shaped every architectural decision from the start. One of the Firebase team's YouTube videos really drove this home for me. In "What is Firebase Authentication?", Rachel Myers and Peter Friese from the Firebase Developer Relations team explain that "building secure applications is more important than ever" and that "users trust apps with the most sensitive information" (Firebase, 2021). That stuck with me. When you're building a system that stores user data, tracks performance metrics, and eventually handles payments, getting security wrong isn't an option.

I also spent quite a bit of time listening to The Firebase Podcast while working on this project. The show dives deep into Firebase products and features episodes specifically about security rules - like "15 minutes to learn Security Rules" and "7 Security Rules features you should know" (The Firebase Podcast, 2021). What I appreciated most was how the podcast reinforced Firebase's philosophy: you don't build everything from scratch. It's like building a car - you don't start by manufacturing tires and spark plugs when you can get reliable components and focus your energy on what makes your vehicle unique. Firebase gives you authentication, database, hosting, and security rules out of the box, so you can focus on building the actual application.

The core challenge was this: I needed a system that could handle regular users, premium subscribers, and administrators - each with different permissions - while keeping the complexity manageable for a solo developer. Firebase Authentication gave me the foundation, but the role-based access control layer on top required careful planning.

3.5.1. Authentication Flow

ZenType supports three ways to sign in: email and password, Google OAuth, and anonymous guest access. That last one might seem odd for a typing test app, but I wanted people to try the tests without creating an account first. The friction of forced registration kills conversion rates. The Firebase video actually covers this well - they explain how authentication (knowing who someone is) differs from authorization (knowing what they're allowed to do), and how both work together through ID tokens and security rules (Firebase, 2021).

Looking at my login implementation (app/login/page.tsx, lines 10-90), the authentication flow uses Firebase's client SDK directly. For email login, it's straightforward - signInWithEmailAndPassword handles the heavy lifting. Google login uses signInWithPopup with a GoogleAuthProvider, which opens the familiar Google consent screen. Anonymous login calls signInAnonymously and creates a temporary session.

_Figure 8 Authentication Sequence Diagram (Google Sign-In)_

What happens after login is more interesting. The AuthProvider context (context/AuthProvider.tsx, lines 25-85) listens for authentication state changes and immediately tries to fetch or create the user's Firestore profile. If someone logs in for the first time, the system creates their profile document automatically. The code comment calls this "emergency profile creation" - probably overdramatic, but it captures the idea that a user should never end up in a logged-in state without a profile.

Firebase handles JWT tokens automatically on the client side. Every authenticated request includes the user's ID token, which the backend can verify. Tokens expire after one hour, but the Firebase SDK refreshes them transparently. I didn't have to build any token refresh logic myself (firebase.google.com/docs/auth).

3.5.2. Role-Based Access Control

Here's where things get more complex. Firebase's documentation on custom claims (firebase.google.com/docs/auth/admin/custom-claims) describes them as "custom attributes on user accounts" that enable "various access control strategies, including role-based access control." That's exactly what I needed.

_Table 2 Comparative Analysis of Typing Test Applications_

My RBAC system defines three user levels through custom claims stored in the JWT token itself. The AdminClaims interface in my type definitions (lib/types/database.ts) specifies four boolean fields: admin, superAdmin, canDeleteUsers, and canManageSubscriptions. According to my PRD (docs/admin-panel/admin-panel.prd.md, lines 54-72), this creates a clear hierarchy:

Regular users have no custom claims - they can take tests, view their stats, and manage their own profile. Admins (admin: true) can access the admin dashboard and view user data but can't make destructive changes. Super admins get all four flags set to true and can promote other users, delete accounts, and modify subscriptions.

The middleware that enforces these roles lives in lib/admin-middleware.ts. I built five functions here: requireAdmin for basic admin access, requireSuperAdmin for elevated permissions, requirePermission for granular checks, isAdmin for quick boolean checks, and getAdminClaims for UI purposes. Each function extracts the Bearer token from the request header, verifies it using Firebase Admin SDK, and checks the appropriate custom claim.

One thing I learned from Firebase's documentation: "Custom claims are limited in size. Passing a custom claims payload greater than 1000 bytes will throw an error." That's why I kept the claims minimal - just booleans. Anything more complex goes in Firestore.

3.5.3. Admin Panel Architecture

The admin panel lives at /admin with its own separate login flow. Looking at my implementation status document (docs/admin-panel/admin-panel.current.md), the panel reached 100% completion across seven phases: foundation, user management, subscription system, simple mode, audit and analytics, bug fixes, and authentication provider display.

The admin login page (app/admin/login/page.tsx) differs from the regular login in one critical way: after Firebase authenticates the user, it makes an additional API call to /api/v1/admin/auth/verify. This endpoint checks whether the authenticated user actually has admin claims. Regular users who somehow navigate to /admin/login will authenticate successfully with Firebase but then get rejected by the verification step with "Access denied. This account does not have admin privileges."

The admin route structure follows a predictable pattern. There's /admin/users for the user list with search and filtering, /admin/users/\[uid\] for individual user details, /admin/subscriptions for subscription management, /admin/analytics for usage dashboards, and /admin/audit-log for tracking admin actions. Each route's API endpoint uses the appropriate middleware - requireAdmin for read-only operations, requireSuperAdmin for anything that modifies data.

User management from the admin side includes viewing profiles, changing subscription tiers, suspending accounts, promoting users to admin, and deleting accounts entirely. My current.md file (lines 165-195) shows that all these operations go through dedicated API endpoints: PUT for profile updates, POST /suspend for account suspension, POST /promote for role changes, and DELETE for account deletion. Every action requires confirmation and gets logged.

3.5.4. Subscription System

The subscription architecture ties into both the payment system and the rate limiting for AI test generation. Looking at my Firestore schema (docs/FIRESTORE\_SCHEMA.md, lines 168-205), the subscriptions collection stores one document per user with fields for tier (free or premium), status (active, cancelled, expired, or trial), and rate limiting counters.

The rate limiting fields matter most: aiTestsUsedToday tracks daily AI test usage, aiTestDailyLimit sets the cap (5 for free, -1 for premium meaning unlimited), and aiTestResetDate triggers counter resets at midnight UTC. The schema also includes placeholders for Stripe integration - stripeCustomerId, stripeSubscriptionId, and stripePriceId - which will connect to payment processing when I add that feature.

The subscription tiers themselves are simple by design. Free users get unlimited access to the 528 pre-made tests and 5 AI-generated tests per day. Premium users get unlimited AI tests. According to my PRD (docs/admin-panel/admin-panel.prd.md, lines 156-170), premium pricing is set at $3 per month or $30 per year, though the payment integration is marked for a future phase.

What's interesting from a security perspective: users can read their own subscription document but can't write to it. The Firestore rules (firestore.rules, lines 25-30) explicitly block client writes with "allow write: if false". Only the Firebase Admin SDK running on the server can modify subscription data. This prevents users from upgrading themselves to premium by manipulating client-side requests.

3.5.5. Firestore Security Rules

The security rules file (firestore.rules) defines who can read and write each collection. I organized it into four categories: admin-only collections with no client access, user collections with restricted writes, user collections with full read/write for the owner, and public read collections.

The strictest category includes adminAuditLog and adminUsers - both have "allow read, write: if false" which means only the Firebase Admin SDK can touch them. The subscriptions collection falls into the second category: users can read their own data (useful for displaying their tier in the UI) but can't write.

User profiles and test results allow owners to read and write their own documents. The rules use request.auth.uid to verify ownership. For test results, the check is slightly different - it looks at the userId field within the document rather than the document ID.

Public collections like test\_contents and the leaderboard tables allow anyone to read but block all client writes. The pre-made tests need to be publicly accessible for the typing interface to work, but I definitely don't want users creating their own "official" tests.

One catch-all rule at the bottom denies everything not explicitly permitted: "match /{document=\*\*} { allow read, write: if false }". This is a security best practice - any new collection I add will be locked down by default until I write specific rules for it.

3.5.6. Audit Logging

Every admin action gets logged to the adminAuditLog collection. The schema (docs/FIRESTORE\_SCHEMA.md, lines 208-250) captures who did what, when, and to whom. Each entry includes the admin's user ID and email, their role at the time, the action type (like 'user\_updated' or 'subscription\_updated'), the target user if applicable, and a detailed changes array showing before and after values.

The action types cover everything: user CRUD operations, subscription changes, role modifications, AI limit adjustments, and even admin login and logout events. This creates a complete audit trail for GDPR compliance - if a user requests information about how their data was accessed or modified, the audit log has the answers.

The changes array is particularly useful. Rather than just logging "subscription updated," it records the specific field ('subscription.tier'), the old value ('free'), and the new value ('premium'). This granular tracking makes it possible to answer questions like "who upgraded this user and when?"

\[IKB Sources Used\]

\- app/login/page.tsx (223 lines) - Regular user authentication flow

\- app/admin/login/page.tsx (223 lines) - Admin-specific login implementation

\- context/AuthProvider.tsx (121 lines) - Authentication state management

\- lib/admin-middleware.ts (303 lines) - RBAC middleware functions

\- lib/types/database.ts - AdminClaims interface definition

\- firestore.rules (100 lines) - Security rules for all collections

\- docs/admin-panel/admin-panel.prd.md (615 lines) - Admin panel requirements

\- docs/admin-panel/admin-panel.current.md (2276 lines) - Implementation status

\- docs/FIRESTORE\_SCHEMA.md (lines 165-300) - Subscription and audit schemas

\[External References\]

\- Firebase Authentication Documentation: firebase.google.com/docs/auth

\- Firebase Custom Claims for RBAC: firebase.google.com/docs/auth/admin/custom-claims

\- Firebase (2021). "What is Firebase Authentication?" \[Video\]. YouTube, Better Safe Than Sorry series. Available at: youtube.com/watch?v=vBUk293QSKY (Accessed: December 2024). Presented by Peter Friese and Rachel Myers, Firebase Developer Relations.

\- The Firebase Podcast (2021). Available at: firebasepodcast.libsyn.com. Episodes consulted: "15 minutes to learn Security Rules", "7 Security Rules features you should know", "Security wrap-up with Rachel Myers".

## 3.6. AI Integration Design

Honestly, integrating AI wasn't part of my original plan at all. It grew out of frustration. After I'd built 528 pre-made tests covering everything from JavaScript to medieval history, the obvious hit me: users would always want something I hadn't thought of. A Rust programmer might want memory management content. Someone studying marine biology might prefer coral reef ecosystems. No matter how many tests I created, someone would want something different.

That frustration pushed me toward generative AI. What started as a "maybe someday" feature ended up becoming central to the whole project. The thesis title says "AI-Enhanced" and I mean it - that's not just buzzword padding. Monkeytype and TypingClub offer static content only. This actually sets ZenType apart.

I spent a lot of time with Google's AI documentation trying to figure out how Gemini works. The generous free tier hooked me - perfect for a student project where I'm not exactly flush with cash. I also went down a YouTube rabbit hole watching Google AI demos to see what other developers were building. One thing that really stood out was how Gemini handles content safety on its own. I would've struggled to build those filters myself.

3.6.1. Content Generation Pipeline

The system runs on Google's Gemini 2.0 Flash through Firebase Cloud Functions. Basic flow looks like this: user makes a request, Cloud Function processes it, calls Gemini, gets text back, sends it to the user. Sounds straightforward. It wasn't.

_Figure 9 AI Test Generation Sequence Diagram_

The generateAiTest function lives in functions/src/index.ts (lines 309-500). When someone hits "Generate AI Test" in the interface, the frontend fires off a call with topic, difficulty, and timeLimit. There's also an optional userInterests array - more on that later.

Before Gemini sees anything, the function runs through validation. Is the user logged in? Have they hit their rate limit? Is the input actually valid? Topic needs to be a real string under 200 characters. Difficulty has to be exactly "Easy", "Medium", or "Hard" - no creative interpretations. And saveTest needs to be true or false, nothing else.

When validation fails, the function throws an HttpsError with details about what went wrong. I added this after spending way too many hours debugging vague error messages. Now everything logs with prefixes like "🔍 DEBUG:" and "🚨 DEBUG:" so I can actually trace problems in the Firebase console.

The real generation happens in genkit\_functions.ts. The generateTypingText function constructs a system prompt based on difficulty. Easy mode tells Gemini to stick with simple vocabulary and straightforward sentences. Medium allows some specialized terms and mixed complexity. Hard mode goes full professional terminology with complex sentence structures.

Here's something I'm kinda proud of: word count scales automatically with time limit. A 30-second test gets roughly 50 words because nobody types faster than that. A 5-minute test gets around 500. The prompt literally tells Gemini "Generate EXACTLY ~{targetWordCount} words." It mostly listens.

The prompt also demands a single continuous paragraph with proper punctuation and varied sentence lengths. That last bit matters more than you'd think - predictable sentence patterns let users develop a typing rhythm that doesn't match real-world scenarios. Defeats the whole purpose.

The personalization feature took extra work but it's worth it. Users can set interests in their profile, stored in the profiles collection. When someone generates a test, the function checks for interests and appends them to the prompt: "USER INTERESTS: {interests}. If possible, relate the content to these interests while staying on topic." So a test about "renewable energy" for someone interested in "economics" might emphasize cost comparisons and market trends.

The Gemini configuration in genkit\_functions.ts (lines 133-160) uses temperature 0.7 for balanced creativity, topK at 40, topP at 0.95 for nucleus sampling, and maxOutputTokens at 1024. More than enough for any typing test.

Safety settings were non-negotiable. I configured HarmCategory filters to block harassment, hate speech, sexually explicit content, and dangerous content at BLOCK\_MEDIUM\_AND\_ABOVE. Last thing I need is my typing test generating something offensive because someone tried prompt injection.

After Gemini returns text, there's cleanup: trim whitespace, replace newlines with spaces, collapse multiple spaces. Whatever formatting Gemini decided on, the typing test gets clean text.

3.6.2. Rate Limiting Strategy

AI APIs cost money. That's just reality. Even with Gemini's generous free tier, I couldn't let users hammer the endpoint. One malicious actor running a script could burn through my entire quota in minutes.

So I built two layers of protection. The first layer in rate-limiter.ts does general throttling - nobody can spam generateAiTest more than a few times per minute. Stops automated attacks and also catches bugs where client code accidentally loops.

The second layer in subscription-rate-limiter.ts handles the business model stuff. Free users get 5 AI tests per day. Premium users get unlimited. The checkAiTestLimit function runs before every generation request to enforce this.

Tracking happens in the subscriptions collection. Each user document stores aiTestsUsedToday (counter that goes up after each successful generation), aiTestDailyLimit (5 for free, -1 for premium which means unlimited), and aiTestResetDate (triggers the counter reset at midnight UTC).

When a free user tries to generate test number 6, they get a clear message explaining they've hit the limit and can upgrade for unlimited access. I went back and forth on whether this should be a "soft" limit with warnings or a "hard" cutoff. Went with hard. Gemini costs add up.

The UI in app/test/page.tsx shows remaining tests on page load. Users see "3 of 5 AI tests remaining today" instead of hitting a wall out of nowhere. That transparency helps a lot with frustration.

3.6.3. Error Handling and Fallbacks

Things break. APIs time out. Networks glitch. I've learned (the hard way, multiple times) that vague error messages destroy user experience faster than almost anything else.

The Cloud Function wraps everything in try-catch blocks with specific error types. HttpsError with 'unauthenticated' means the user isn't logged in. 'invalid-argument' means bad input data - wrong difficulty value, empty topic, that kind of thing. 'resource-exhausted' fires when rate limits hit. 'internal' covers everything else that explodes unexpectedly.

For those internal failures, there's a fallback. If Gemini dies completely, the function returns placeholder content saying the AI service is temporarily unavailable. Not great, but way better than an infinite spinner.

Timeouts matter too. Gemini gets generous time because generating 500 words can take a few seconds. The overall Cloud Function has its own timeout so nothing runs forever eating resources.

I log everything obsessively. Authentication checks, rate limit checks, prompt building, API calls, response processing - all of it generates log entries with context. When production broke (and it has, more than once), those logs saved me hours of guessing.

3.6.4. Security Considerations

Security here overlaps with section 3.5 but some stuff is AI-specific.

The Gemini API key lives in Firebase secrets using defineSecret('GEMINI\_API\_KEY'). Never touches client code. The Cloud Function grabs it at runtime through environment injection. Basic stuff but easy to mess up.

User topics get trimmed and length-checked before hitting the API. Gemini has its own safety filters but I'd rather not test them with obviously malicious input. Belt and suspenders.

Generated text gets validated before going back to users. Empty responses or weird formatting trigger the fallback path. Can't have broken content reaching the typing interface.

AI generation requires authentication, unlike the pre-made tests anyone can view. That creates accountability. If someone manages to generate something awful through prompt manipulation, I have their user ID for follow-up.

Rate limiting does double duty here - it's not just about cost. It also caps how much damage a prompt injection attack can do. Even if someone cracks Gemini's filters, they get 5 tries per day on a free account before getting blocked.

And critically: subscription checks happen server-side. Users can't modify localStorage to claim premium status. The Cloud Function queries Firestore directly before allowing any generation. Client never gets trusted on this.

## 3.7. Summary of Project Part

Looking back at this chapter, what strikes me is how every decision connects to the others. Pick a different database and the security model changes. Choose a different AI provider and rate limiting works differently. Each section covered a piece, but they're really one system that happened to be easier to explain in parts.

The architecture choice set everything else in motion. Going serverless with Firebase meant I didn't spend weeks configuring infrastructure. That time went into features instead. It also meant accepting Firebase's way of doing things - Firestore's document model, their authentication flow, their rules syntax. Not always my first choice on how things should work, but consistent and well-documented choices that somebody else debugged already.

The database design section showed how Firestore's structure influenced data modeling. NoSQL doesn't mean "no schema" - it means thinking about access patterns before deciding how to store things. Those eleven collections emerged from asking "what queries will I need?" rather than "what entities exist?" The denormalization that would horrify database professors makes the application faster and cheaper to run.

API design became surprisingly important once real features started emerging. Early versions had endpoints appearing randomly wherever I needed functionality. Migrating to the organized structure took effort, but now finding code is predictable. The error handling patterns established there propagate throughout - users see friendly messages while I get detailed logs for debugging.

UI design was where design component libraries proved their worth. Building everything from scratch would have taken months. Shadcn/ui and 21st.dev provided the foundation, but customization made ZenType look like its own product rather than a template. The glass morphism theme decisions affected every visual element, creating coherence across pages that took deliberate effort to achieve.

Security stopped being an afterthought once I understood Firebase Custom Claims. The admin panel, subscription management, rate limiting - these all build on the same identity foundation. A user is authenticated. Their token contains claims. Every protected operation checks those claims. Simple pattern, applied consistently, creates security that's hard to break without being hard to use.

AI integration taught me the most about working with external services. Gemini doesn't always return valid JSON. Prompts that work perfectly on test data fail with edge cases. Building reliability on top of probabilistic outputs required thinking about failure modes I'd never considered. The rate limiting wasn't about cost - though that mattered - but about preventing abuse from automated scripts.

What I didn't expect was how much this project taught about software engineering beyond just coding. Reading Firebase documentation for hours before writing anything. Sketching database schemas on paper. Actually thinking about what happens when things go wrong. My coursework covered these topics theoretically. Building something real made them stick.

The implementation section comes next, where these designs become actual code. The planning documented here made that implementation dramatically smoother than my initial attempts. Not smooth - software development is never smooth - but manageable. Problems could be isolated to specific layers. Debugging meant checking one thing at a time rather than wondering where to even start.

Whether these exact technical choices would work for another project depends entirely on context. A typing test application for thousands of users might need different infrastructure. An enterprise system would require different security considerations. But the approach - thinking through architecture before coding, documenting decisions for future reference, accepting trade-offs consciously rather than accidentally - that applies universally. This chapter captures what I learned about planning before building, and why that planning matters.

# 4\. Software Implementation

## 4.1. Development Environment Setup

Setting up a development environment sounds boring until you've wasted three days debugging why something works on your machine but breaks in production. I learned this the hard way early in ZenType's development. What follows is the setup that actually works, arrived at through trial and a lot of error.

4.1.1. Project Structure

The folder structure evolved organically at first. Bad idea. Files ended up wherever seemed convenient at the moment. Finding anything meant searching through random locations. Eventually I reorganized everything into a predictable layout that Next.js 14's App Router expects.

Root level contains configuration files. package.json for dependencies. tsconfig.json for TypeScript settings. next.config.mjs for Next.js behavior. firebase.json for deployment rules. These rarely change after initial setup, so they stay out of the way at the top.

The app folder holds all routes. Each subfolder becomes a URL path. app/dashboard becomes /dashboard. app/test becomes /test. app/admin becomes /admin. Inside each route folder sits a page.tsx file that renders that page. Simple pattern, easy to find things.

Current route structure looks like this. Main pages include dashboard, test, history, leaderboard, settings, and pricing. Authentication pages cover login, signup, and forgot-password. Admin section lives under app/admin with its own protected routes. Legal pages handle privacy-policy and terms-of-service. API routes sit in app/api with subfolders for each endpoint group.

The components folder separates reusable UI pieces from page-specific code. A ui subfolder contains primitive components - buttons, cards, inputs, modals. These come mostly from shadcn/ui with customizations. A dashboard subfolder holds complex components specific to that feature. Same pattern for other features as they grew.

Context folder manages React Context providers. AuthProvider handles Firebase authentication state. DebugProvider toggles developer tools. These wrap the entire application in layout.tsx, making authentication state available everywhere without prop drilling.

Lib folder contains utility functions and Firebase configuration. The firebase folder inside holds client and admin SDK setup. Helper functions for dates, formatting, and calculations live in separate files. Keeping these isolated makes testing easier and prevents circular import issues.

Functions folder is separate from the Next.js app entirely. It contains Firebase Cloud Functions code that deploys independently. Has its own package.json and TypeScript configuration. Took me a while to understand why Firebase wants this separation, but it makes deployment cleaner.

4.1.2. Configuration Files

Package.json grew to over 70 dependencies. Some essential, some probably removable. The key ones: Next.js 15 as the framework foundation. React 18 for the UI layer. Firebase and firebase-admin for backend services. TypeScript for type safety. Tailwind CSS for styling. Radix UI primitives through multiple @radix-ui packages. Recharts for data visualization. Zod for form validation.

Dev dependencies include TypeScript itself, ESLint for code quality, PostCSS for Tailwind processing, and bundle-analyzer for checking what's bloating the build. The scripts section stays minimal - dev, build, start, and lint. No complicated build pipelines.

TypeScript configuration took multiple attempts to get right. The strict flag enables all type checking - annoying at first, helpful later when it catches bugs before runtime. Module resolution set to bundler for Next.js compatibility. Path aliases configured so imports look like @/components/ui/button instead of ../../../components/ui/button. Much cleaner.

Next.config.mjs handles framework-specific settings. ESLint errors ignored during builds because a circular reference in the config kept breaking deployment but didn't affect actual code quality. TypeScript errors not ignored - those need fixing. Image optimization disabled since Firebase App Hosting handles that differently. Webpack configured to ignore TypeScript definition files that caused build issues with some node modules.

Firebase.json defines deployment targets. The hosting section configures Firebase App Hosting integration - public directory, rewrites, headers. Functions section points to the functions folder with Node.js 18 runtime. Firestore section references rules and indexes files. Keeping everything in one config file makes deployment straightforward.

Firestore.rules started simple and grew complex. Security rules that seemed sufficient early on needed expansion as features like admin panels and subscriptions emerged. The file now runs over 200 lines with rules for each collection, role-based access patterns, and validation logic.

Environment variables split between .env.local for development and Firebase's secret manager for production. API keys, Firebase config values, Gemini API keys - none of these belong in source control. The .env.local file is gitignored. Took one accidental commit of API keys to learn that lesson permanently.

4.1.3. Development Workflow

Local development runs with pnpm dev. Hot reloading means changes appear instantly without full rebuilds. The terminal shows compilation status and any TypeScript errors. Browser dev tools stay open constantly for debugging.

Version control through Git with GitHub hosting. Commits happen frequently - sometimes too frequently when debugging. The main branch stays deployable. Feature branches for anything experimental. This habit formed after breaking production with an untested commit and spending an evening rolling back.

Firebase emulators available but honestly underused. They're useful for testing Firestore rules without affecting real data. But the authentication emulator never quite matched production behavior, so I mostly test against real Firebase with a development project.

Code editor is VS Code with GitHub Copilot. The AI assistance genuinely helped, especially with boilerplate code and catching typos. TypeScript integration provides autocomplete and error highlighting. ESLint extension shows issues inline before they become problems.

Deployment happens through Firebase App Hosting connected to the GitHub repository. Push to main triggers automatic builds. If the build passes, deployment proceeds. If it fails, the current production version stays live. This CI/CD setup took some configuration but now runs without intervention.

4.1.4. Dependency Management

Package manager is pnpm instead of npm. Faster installs, better disk usage, stricter dependency resolution. The pnpm-lock.yaml file ensures everyone gets identical versions. Ran into issues early when team members had different node module versions - the lockfile prevents that.

Updating dependencies requires caution. Major version bumps can break things. I learned to check changelogs before updating. Next.js 14 to 15 introduced breaking changes that took a day to resolve. Now I update incrementally and test thoroughly.

Security vulnerabilities show up periodically through npm audit. Most are in dev dependencies and don't affect production. Genuine vulnerabilities in production packages get immediate attention. Firebase dependencies sometimes lag behind, waiting for Google to release fixes.

Bundle size monitoring through the analyzer plugin. First production build was huge - over 2MB of JavaScript. Importing entire libraries instead of specific functions was the main culprit. Now every import gets scrutinized. Current bundle sits around 400KB after aggressive optimization.

4.1.5. Summary

The development environment exists to make coding easier, not harder. That sounds obvious but early setups violated this principle constantly. Inconsistent folder structures slowed me down. Missing type definitions caused runtime errors. Misconfigured builds failed mysteriously.

What works now came from repeatedly hitting problems and fixing them. The folder structure matches how I think about the application. Configuration files are documented with comments explaining why each setting exists. The workflow fits how I actually work rather than some ideal process.

New developers joining a project benefit most from this kind of setup. Everything has a predictable place. Commands work as expected. The environment doesn't fight you while you're trying to solve actual problems. Getting here took months of refinement, but the investment paid off in faster development once established.

## 4.2. Core Feature Implementation

The typing test page is where users spend most of their time. Everything else - authentication, history, settings - exists to support that core experience. Getting it right meant obsessing over milliseconds of delay and pixel-perfect character matching. Here's how the main features actually work under the hood.

4.2.1. Typing Engine Implementation

The typing engine lives primarily in app/test/page.tsx. At over 2000 lines, it's the largest file in the project. Probably too large, honestly. But splitting it created more problems than it solved - state management became messy when components couldn't see each other's data.

_Figure 10 Typing Test Activity Diagram_

State management uses React's useState and useRef hooks extensively. Core state includes the text to type, current user input, cursor position, error count, and timer status. Each keystroke triggers state updates that propagate through the component.

Character comparison happens on every input change. The userInput state gets compared character by character against textToType. When a mismatch occurs, the errors counter increments and a sound plays through the useKeyboardSound hook. Correct characters get highlighted in one color, errors in another. The cursor visually advances through the text.

The timer uses setInterval with a ref to store the interval ID. Status transitions matter - waiting means the timer hasn't started, running means the countdown is active, finished means time's up or the user completed the text. The useEffect cleanup function clears the interval to prevent memory leaks when the component unmounts.

_Figure 11 Typing Test State Machine Diagram_

Real-time WPM calculation updates continuously during the test. Standard formula: characters typed divided by five, divided by minutes elapsed. Net WPM subtracts errors from raw WPM. Both values display live so users see their performance as they type.

Focus management required careful handling. An invisible input field captures keystrokes. The inputRef stays focused throughout the test. If the user clicks outside, the component refocuses the input. This workaround solved issues with keyboard events not registering when focus wandered.

The results view appears after test completion. Final WPM, accuracy percentage, and error count display prominently. A button offers to restart with the same text or generate new content. Results get saved to Firestore through an API call that runs in the background.

4.2.2. Test Content Management

Three modes provide test content: practice mode with pre-made tests, AI mode with generated content, and simple mode with custom text.

Practice mode fetches pre-made tests from the /api/v1/tests endpoint. Pagination loads 20 tests at a time with a "load more" button. Filters for difficulty and time limit narrow results. The tests come from Firestore's premadeTests collection, created through admin scripts rather than manual entry.

AI mode calls the Gemini API through a Cloud Function. Users specify a topic and difficulty level. The generate request goes to /api/v1/generate, which wraps the Firebase callable function. Rate limiting checks happen server-side before the Gemini call. Generated content returns with a test ID for tracking.

The AI generation flow has multiple failure points. Network errors, API rate limits, content filtering, invalid JSON responses - each needs handling. The isGenerating state shows a loading spinner while the request processes. Error messages appear if generation fails, with suggestions to try again or switch to practice mode.

Simple mode lets users paste their own text. A textarea accepts input with a character limit. Basic validation checks for minimum length. When submitted, the text becomes the test content without any API calls. Useful for users who want to practice specific passages.

Tab switching between modes preserves state where possible. If a user generates an AI test, switches to practice mode, then returns to AI mode, the generated test reappears rather than requiring regeneration. This required careful state management to avoid losing user-generated content.

4.2.3. User Authentication Implementation

Authentication wraps the entire application through AuthProvider in context/AuthProvider.tsx. Every page can access user state through the useAuth hook without prop drilling.

Firebase Authentication handles the actual auth flows. Email/password registration, Google OAuth, password reset - Firebase provides all of these out of the box. The AuthProvider just listens for state changes and maintains user and profile objects in React context.

The auth state listener uses onAuthStateChanged from Firebase. When auth state changes - login, logout, token refresh - the callback updates local state. This keeps the UI synchronized with Firebase's auth state without manual refresh.

Profile management happens alongside auth. When a user authenticates, the provider checks Firestore for an existing profile document. If none exists, it creates one automatically. This handles edge cases where users authenticate before a profile gets created.

Real-time profile updates use Firestore's onSnapshot listener. If the user's profile changes elsewhere - admin panel, different browser tab - the local state updates immediately. The listener attaches after initial profile load and detaches on component unmount.

Loading state prevents UI flashing. While auth state resolves, isLoading stays true. Components can show loading spinners instead of incorrectly displaying unauthenticated state before Firebase responds.

Protected routes check authentication in page components. Dashboard, history, settings - these redirect to login if user is null after loading completes. The middleware.ts file handles some route protection, but most happens in individual pages.

4.2.4. Performance Metrics Calculation

WPM calculation follows the standard formula used by most typing test platforms. One word equals five characters including spaces. Characters typed divided by five gives words. Words divided by minutes elapsed gives WPM. Simple math, but getting it right matters.

Raw WPM counts every character typed regardless of accuracy. Net WPM subtracts errors. Different platforms use different error penalties - ZenType subtracts one word per error, matching MonkeyType's approach. This prevents users from mashing keys randomly to inflate scores.

Accuracy calculates as correct characters divided by total characters typed, expressed as a percentage. Characters are counted only up to the current position in the text. Typing beyond the text length doesn't count toward totals.

Time tracking starts on the first keystroke, not when the test loads. This matches user expectations - they don't want the timer ticking while they read the passage. A status of waiting means keystrokes will trigger the timer start. Once running, the countdown proceeds regardless of typing.

Results storage sends final metrics to Firestore through the API. The test result includes WPM, accuracy, errors, duration, text length, timestamp, and user ID. This data powers the history page and leaderboard features.

Consistency metrics weren't implemented in the initial version but could be added. Standard deviation of WPM across the test would show how steady the typing pace was. Some users type in bursts, others maintain consistent speed. The data for this exists in keystroke timing but isn't currently analyzed.

4.2.5. Summary

The core features work together as an integrated system. Authentication provides user identity. The typing engine captures input and calculates metrics. Content management delivers text to type. Results storage preserves performance data.

Building these features taught me how user experience depends on technical details users never see. A 50 millisecond delay on keystroke response feels laggy. State management bugs cause UI glitches that destroy trust. Error handling prevents frustrating dead ends.

The 2000-line test page is probably the biggest code smell in the project. It works, but modifications require understanding the entire file. Refactoring into smaller components remains on the to-do list, but the risk of breaking something functional keeps getting prioritized below new features. Technical debt accumulates.

## 4.3. Database Implementation

Working with Firestore felt different from traditional SQL databases I'd used before. No tables, no schemas to define upfront, no joins to worry about. Just throw data at it and figure out the structure later. That flexibility proved both liberating and dangerous during development.

4.3.1. Firestore Integration

The Firebase client SDK handles the heavy lifting of database connections. Initialization happens once in lib/firebase/client.ts, creating a singleton instance that every component shares. No connection pooling to manage, no credentials to rotate. Firebase handles all of that automatically based on the project configuration.

Database operations use Firestore's modular API. The import statements pull in specific functions rather than loading the entire library. Doc, getDoc, setDoc, updateDoc, collection, addDoc, query, where, orderBy. Each function does one thing. Composing them creates the exact operation needed without unnecessary overhead.

Reading a document looks like this conceptually. Create a reference with doc and the collection path. Call getDoc on that reference. Check if the snapshot exists. Extract the data. TypeScript interfaces ensure the data matches expected shapes, catching type mismatches at compile time rather than runtime.

Writing follows similar patterns. SetDoc creates or overwrites a document at a specific path. UpdateDoc modifies existing fields without touching others. AddDoc generates a unique ID and creates a new document. The choice depends on whether you need control over document IDs or whether auto-generated ones work fine.

Real-time listeners add complexity but enable powerful features. The onSnapshot function attaches a callback that fires whenever the underlying data changes. Authentication state in AuthProvider.tsx uses this pattern. When a user's profile updates anywhere - different browser tab, admin panel, background process - the local state refreshes automatically. No polling, no manual refresh buttons, no stale data issues.

The subscription model handles cleanup carefully. Each listener returns an unsubscribe function. Storing this function and calling it during component unmount prevents memory leaks. Forget the cleanup and you get listeners piling up, firing callbacks for components that no longer exist. React strict mode caught several of these during development by double-mounting components.

Error handling wraps every database operation. Try-catch blocks capture failures. Meaningful error messages help debugging. The console.log statements scattered throughout the codebase serve as a debugging trail during development. Most will get removed before production, but they've been invaluable for tracking down issues where data flows unexpectedly.

4.3.2. Data Access Patterns

Collection names live in a COLLECTIONS constant object. Profiles, testResults, aiGeneratedTests, test\_contents, leaderboard\_all\_time, leaderboard\_daily, leaderboard\_weekly, subscriptions, adminAuditLog. Using constants prevents typos from creating phantom collections that exist but contain nothing because the name was misspelled.

User profiles use the Firebase Auth UID as the document ID. This pattern simplifies access control. When I need your profile, I know exactly where it lives without querying. Doc db, profiles, uid. Done. No searching, no indexing needed, constant time access. Test results work differently since users have many results. Auto-generated IDs with userId as a field enable queries like "all results for this user" sorted by date.

Queries build progressively. Collection reference first, then where clauses filter results, orderBy sorts them, limit caps the count. The where clause constraint that Firestore enforces bit me several times. Certain query combinations require composite indexes. Firebase's error messages point to a URL that creates the missing index, which is helpful but also means queries that work in development might fail in production if the index wasn't deployed.

Pagination uses cursor-based approach rather than offset. Firestore doesn't support skip functionality efficiently. Instead, startAfter with the last document from the previous page handles continuation. The practice tests endpoint in the API implements this pattern, returning 20 tests at a time with a nextPageToken for subsequent requests.

Batch operations wrap multiple writes into atomic transactions. Either all succeed or none do. Creating a test result, updating the user's statistics, and updating leaderboard entries happen together. If any step fails, the entire batch rolls back. This prevents partially updated states that would require complex recovery logic.

The security rules layer prevents unauthorized access even if client code is compromised. Each collection has explicit read and write rules. Profiles allow reading and writing only when the authenticated user's UID matches the document ID. Leaderboards allow public reads but server-only writes. Admin collections block all client access entirely. These rules execute server-side, making them the true authorization boundary rather than just suggestions.

Write operations that modify user-facing data go through the API layer rather than direct client writes for sensitive collections. Subscription changes, admin actions, leaderboard updates. This pattern keeps business logic centralized and auditable. The client SDK could theoretically write to these collections if the rules allowed, but restricting them to server-side operations provides better control over what changes get made and when.

4.3.3. Summary

The database implementation prioritizes simplicity over optimization. Direct document access when IDs are known. Queries with minimal clauses when searching. Real-time listeners for frequently changing data. Server-side rules as the actual security boundary. Batch operations for multi-document consistency.

Looking back at early decisions, the collection structure held up reasonably well. Splitting leaderboards into daily, weekly, and all-time collections avoided complex queries. Using UIDs as document IDs for single-document-per-user collections simplified access. The subscription and audit collections being server-side only prevented entire categories of security issues.

What would change? Index planning should have happened earlier. Several times during development, a query failed because the required composite index didn't exist. Adding indexes requires deployment and time to build. Planning them upfront would have saved debugging sessions where "it worked yesterday" meant "the index finally finished building."

## 4.4. API Implementation

Building the API felt like constructing two parallel systems that needed to work together seamlessly. Next.js API Routes handle most client requests, but Firebase Cloud Functions take over whenever security requirements get serious. The split made sense once I understood why, but getting there took some false starts.

4.4.1. API Route Handlers

Next.js places API routes inside the app/api folder. Each route.ts file exports functions named after HTTP methods. Export a GET function, you handle GET requests. Export POST, you handle POST. The framework figures out the routing from the folder structure.

The v1/tests route demonstrates the pattern. It lives at app/api/v1/tests/route.ts and handles GET requests for practice tests. Query parameters come from request.nextUrl.searchParams. Difficulty, timeLimit, category - each parameter filters the Firestore query. Pagination uses cursor-based approach because offset pagination becomes expensive with large datasets.

Request handling follows a consistent flow. Extract parameters first, validate them, build the database query, execute it, transform the results, return JSON. Error handling wraps the entire sequence. If anything fails, the response includes an error message and appropriate HTTP status code.

Logging happens at key points throughout each handler. Request received, parameters extracted, query built, results returned. These logs became essential during debugging when requests failed mysteriously. The structured-logger module formats them consistently with correlation IDs that trace requests through the system.

Response structures stay consistent across endpoints. Success responses include the data and any pagination tokens. Error responses include error codes and human-readable messages. Clients can rely on these shapes without checking which endpoint they called.

CORS configuration lives at the framework level. Next.js API routes on Vercel are same-origin by default, which prevents cross-site request forgery without additional configuration. Firebase Cloud Functions handle their own CORS for the callable functions through Firebase's built-in mechanisms.

4.4.2. Cloud Functions

Some operations can't run in API routes. Anything that needs elevated permissions, writes to protected collections, or calls external APIs with secrets goes through Cloud Functions. The functions folder contains its own Node.js project with separate package.json and TypeScript configuration.

Firebase's onCall trigger creates callable functions that the client invokes through the Firebase SDK rather than raw HTTP requests. Authentication happens automatically - Firebase validates the JWT and provides the user's UID to the function. No manual token verification needed.

The AI test generation function demonstrates the pattern. Client calls it through the callable interface. Function receives context with the authenticated user's information. It checks rate limits by querying the subscriptions collection. If the user has remaining quota, it proceeds. If not, it throws an HttpsError with an appropriate code.

Secret management uses Firebase's defineSecret function. The Gemini API key never appears in code or version control. Firebase injects it at runtime based on environment configuration. Accessing the secret requires declaring it as a dependency when defining the function.

Error handling in Cloud Functions works differently than in API routes. Throwing HttpsError with specific codes like unauthenticated, invalid-argument, or resource-exhausted communicates the problem to clients in a structured way. The Firebase SDK on the client side interprets these codes and provides useful error messages.

The onDocumentCreated trigger runs whenever new documents appear in specified collections. Test results trigger leaderboard updates. Creating a result document automatically runs the function that recalculates rankings. This event-driven approach keeps the leaderboard current without requiring explicit API calls.

Global options at the top of the functions file set constraints. MaxInstances limits concurrent function invocations to control costs. Region setting places functions in europe-west4 for GDPR compliance, keeping data processing within European datacenters.

Deployment happens separately from the Next.js application. Firebase CLI deploys functions to Firebase's infrastructure. The two systems - Vercel hosting the Next.js app and Firebase running the functions - communicate through HTTP calls and database triggers.

4.4.3. Summary

The API architecture splits responsibilities based on trust and capability requirements. Public data queries go through Next.js API routes where authentication is optional and database access follows security rules. Protected operations requiring elevated permissions flow through Cloud Functions where server-side logic enforces business rules.

This hybrid approach emerged from practical needs. Early versions put everything in API routes, which worked until I needed to write to admin-only collections. Moving those operations to Cloud Functions solved the permission problem while keeping simple queries fast and straightforward in API routes.

The separation creates some complexity. Two deployment pipelines, two logging systems, two ways of handling errors. But the security guarantees make the tradeoff worthwhile. Users can't upgrade their own subscriptions by crafting malicious requests because subscription writes happen exclusively in Cloud Functions that verify admin claims.

## 4.5. AI Integration Implementation

Adding AI content generation sounded straightforward until I actually tried it. User types a topic, system calls an API, text comes back. But getting consistent, usable typing test content from a language model required iteration that I hadn't anticipated. The final system works reliably, though the path there involved multiple dead ends.

4.5.1. Gemini API Integration

Google's Gemini serves as the AI backbone. Specifically Gemini 2.0 Flash, chosen for speed over raw capability. Typing tests don't need the most sophisticated model - they need fast response times so users aren't staring at spinners.

The integration lives in functions/src/genkit\_functions.ts. GoogleGenerativeAI from the official SDK handles communication with Google's servers. The API key loads from environment configuration, never hardcoded, never committed to version control.

Prompt engineering took more experimentation than expected. The buildSystemPrompt function constructs instructions that tell Gemini exactly what kind of content to produce. Word count targets vary by time limit - 50 words for 30-second tests, 100 for one minute, 200 for two minutes, 500 for five. Getting these numbers right required testing. Too few words and fast typists finish early. Too many and the interface scrolls awkwardly.

Difficulty levels adjust vocabulary and sentence complexity. Easy mode uses simple words and straightforward structures. Hard mode incorporates specialized terminology and longer sentences with varied punctuation. The prompts describe these expectations explicitly because vague instructions produce inconsistent results.

The generation call includes safety settings that block harmful content. HarmBlockThreshold.BLOCK\_MEDIUM\_AND\_ABOVE filters harassment, hate speech, and explicit content. Users can't generate offensive typing tests even if they try creative prompt engineering. The safety filters run server-side before content ever reaches the client.

Temperature and top\_p parameters control output randomness. Temperature at 0.7 produces varied but coherent text. Lower values make output more deterministic and repetitive. Higher values increase creativity but risk nonsensical sentences. The current settings emerged from generating hundreds of test samples and evaluating which parameters produced the most engaging content.

4.5.2. Content Validation

Raw AI output can't go directly to users. The model sometimes includes formatting that breaks the typing interface - bullet points, headers, line breaks. Sometimes it ignores word count instructions entirely. Validation catches these issues before content reaches the frontend.

Word count verification happens first. The function counts words in the generated text and checks against the target. If the count falls outside acceptable range, the system can either reject the content or regenerate. Currently it accepts reasonable variations - asking for 100 words might get 95 or 110, and that's fine. Drastically wrong counts indicate the model misunderstood the prompt.

Format validation strips problematic characters. Line breaks get removed. Markdown symbols like asterisks and underscores get cleaned. The result should be a single continuous paragraph suitable for character-by-character typing comparison.

Error handling covers multiple failure modes. API timeouts occur when Gemini's servers are overloaded. Rate limits kick in if too many requests arrive too quickly. Content filtering blocks generation entirely for certain prompts. Each failure path returns a structured error that the frontend can display helpfully rather than crashing silently.

Logging captures generation metadata for debugging and analysis. Topic, difficulty, time limit, user ID, generation timestamp, word count achieved. These logs help identify patterns when users report issues. If one topic consistently produces poor content, the logs reveal it.

4.5.3. User Interface Integration

The frontend manages AI generation state alongside other test modes. aiTest state holds generated content. isGenerating controls the loading indicator. hasAiTest determines whether to show content or the generation form.

Tab switching preserves AI-generated content. Users can generate a test, switch to practice mode, then return to the AI tab and find their generated content still there. This required careful state management - early versions cleared the content when tabs changed, forcing users to regenerate repeatedly.

The generation handler wraps the Cloud Function call. httpsCallable creates a callable reference to the backend function. Input validation happens client-side first to provide instant feedback, but the real validation occurs server-side where it can't be bypassed.

Loading states give users feedback during the multi-second generation process. The button disables, a spinner appears, the interface signals that something is happening. Without these indicators, users click repeatedly thinking their first click didn't register.

Error messages translate technical failures into actionable guidance. Generic errors say "try again" or "try a different topic." Authentication errors redirect to login. Rate limit errors explain when the user can generate again. The goal is telling users what they can do, not what went wrong internally.

4.5.4. Summary

The AI integration demonstrates how wrapper services around external APIs provide better control than direct integration. The Cloud Function layer handles authentication, rate limiting, content validation, and error transformation. The frontend just calls a function and receives either clean content or a meaningful error.

What surprised me most was the prompt engineering effort. Getting reliable, appropriately-sized content from Gemini required explicit instructions that felt almost mechanical. Natural language prompts like "write a typing test about technology" produced wildly variable results. Structured prompts with specific requirements produced consistent output.

The system generates thousands of unique tests without manual content creation. Users can practice typing about any topic they choose, at any difficulty level, for any duration. That flexibility wouldn't be practical with manually curated content.

## 4.6. Security Implementation

Security wasn't something I implemented as an afterthought - it shaped my code from the very first commit. When I started writing ZenType's security layer, I kept thinking about the Firebase team's advice: treat your security rules like a fortress, not window dressing. That stuck with me.

Here's how I approached it: I built three distinct security layers that work together. The first layer is Firestore Security Rules - the database-level gatekeeper that runs on Firebase's servers. The second is my admin middleware - custom TypeScript code that validates tokens and checks permissions for API routes. And the third layer is the Next.js middleware that handles request tracing and correlation IDs for debugging security events.

4.6.1. Firestore Security Rules

The security rules file (firestore.rules) defines exactly who can read and write each collection. I organized them into four categories based on access patterns, and honestly, getting this structure right took several iterations.

My strictest category covers admin-only collections: adminLogs, errorLogs, analytics\_events, server\_config, and admin\_activity. These use allow read, write: if false - which means only the Firebase Admin SDK (running on my server) can touch them. Regular users can't even read these collections, let alone write to them.

For restricted write collections, I took a different approach. The subscriptions collection follows this pattern: allow read: if request.auth.uid == userId followed by allow write: if false. Users can view their own subscription status, but they can't modify it - that's handled entirely server-side to prevent billing manipulation.

The third category - user-accessible collections - is where things get more nuanced. For userProfiles, testResults, and aiGeneratedTests, I use allow read, write: if request.auth.uid == userId. This ownership check is straightforward: if your user ID matches the document path, you can access it. But I added an extra validation layer for writes to ensure required fields are present and data types match expectations.

What's interesting from a security perspective is my public read category. Collections like test\_contents and premade\_tests use allow read: if true combined with allow write: if false. That last one might seem odd for a typing test app, but I wanted people to try the tests without creating an account first. The friction of forced registration kills conversion rates. So test content is readable by anyone, but only admins can create or modify tests.

At the bottom of my rules file sits a catch-all: match /{document=\*\*} { allow read, write: if false; }. This denies access to anything I haven't explicitly allowed - a safety net in case I forgot to lock down a new collection.

4.6.2. API Security Measures

For my API routes, I built a custom middleware system in lib/admin-middleware.ts. This gave me granular control over who can access what, beyond what Firestore rules alone provide.

The middleware uses JWT verification through Firebase Admin SDK. Every admin request must include an Authorization header with a Bearer token. The extractToken function pulls the token from the header, then verifyAdminToken validates it against Firebase's servers. If the token is missing, expired, or invalid, the request dies right there with a 403 error.

I designed three levels of access checks. The first is requireAdmin - this is for basic admin dashboard access, viewing analytics, and reading user lists. It checks that the decoded token contains an admin: true claim. The second level, requireSuperAdmin, gates more dangerous operations like promoting users or modifying subscriptions. These operations need the superAdmin: true claim.

The third level is requirePermission, which lets me check specific capabilities. My AdminClaims interface includes booleans for canDeleteUsers and canManageSubscriptions. This way, I can grant an admin user-management powers without giving them subscription access, or vice versa.

Here's what the flow looks like in an actual route handler (simplified from my admin API):

const auth = await requireSuperAdmin(request);

if (!auth.authorized) {

return Response.json({ error: auth.error }, { status: 403 });

}

// proceed with protected operation

Every failed authorization attempt gets logged with the user ID and requested permission. This creates an audit trail - if someone's testing boundaries, I'll see it in my admin logs.

One thing I learned while building this: Next.js middleware (middleware.ts) runs at the edge, before requests hit my API routes. I use it for correlation ID generation - each request gets a unique identifier that flows through every log entry. When a security event occurs, I can trace the entire request journey using that correlation ID. It's not security enforcement per se, but it makes debugging security incidents much faster.

The combination of Firestore rules (server-enforced, can't be bypassed) plus API middleware (application-level, flexible) plus request tracing (observability layer) gives me defense in depth. If one layer fails, the others still provide protection. That's the security posture I wanted from the start.

## 4.7. GDPR Compliance Implementation

Honestly, I thought GDPR would be the easy part. Throw up a cookie banner, add a delete button somewhere, done. That's not how it works. When I dug into the actual regulation, I found myself reading about data portability, consent audit trails, and something called the Right to Erasure. Each one needed real implementation work, not just UI checkboxes.

4.7.1. Firebase Delete User Data Extension

Here's where I got lucky. Firebase has an extension called Delete User Data that handles most of the heavy lifting for account deletion. I initially tried building a manual deletion flow - query each collection, find matching documents, delete them one by one. That approach broke on my second test when I realized I'd forgotten about the subscriptions collection. Miss one collection and you're technically non-compliant.

So I installed the official extension instead. It runs in europe-west1 (Belgium), which matters because that's EU territory and my users are mostly European. When someone deletes their Firebase Auth account, the extension automatically triggers and wipes their data from Firestore.

The configuration took some thought. I pointed it at four paths: profiles/{UID}, testResults/{UID}, aiGeneratedTests/{UID}, and subscriptions/{UID}. But what about future collections? That's where auto-discovery comes in. I enabled it with depth 5, and told it to search for fields like userId, uid, and createdBy. If I add a new collection next month and forget to update the deletion config, the extension should still catch it.

Three Cloud Functions power this thing: clearData kicks off the process, handleSearch hunts for orphaned data, and handleDeletion actually removes documents. They run in parallel, which keeps deletion fast even for users with hundreds of test results.

4.7.2. User Self-Deletion Flow

The extension is great, but users need a way to trigger it. I put the delete button in Settings (app/settings/page.tsx) with several safeguards because account deletion is permanent and I really didn't want support emails from people who misclicked.

The first safeguard is dead simple: type DELETE to confirm. Can't accidentally fat-finger that one. The second safeguard is re-authentication. Password users enter their password, Google OAuth users go through a popup. I detect which type they are from user.providerData\[0\].providerId and show the right UI.

That re-authentication isn't just theatrics. My API checks the auth\_time claim on incoming tokens. If someone authenticated more than five minutes ago, the delete request fails. This blocks an attacker who somehow grabbed an old session token - they'd still need the actual password to complete deletion.

After re-authentication succeeds, the frontend calls my delete-account endpoint with a fresh ID token. Server-side, I verify everything again (never trust the client), log the action for GDPR audit purposes, then call getAuth(app).deleteUser(uid). That one call triggers the extension, and all the user's Firestore data disappears automatically.

I spent way too much time on error messages. Wrong password, too many attempts, popup closed, popup blocked - each case needed its own human-readable explanation. The goal was telling users what to do next, not just "Error occurred."

4.7.3. Cookie Consent System

My cookie banner follows CookieYes patterns that our IT department suggested. It shows up after a one-second delay - that pause prevents the page from shifting around while the banner loads.

I set up four consent categories: strictly necessary (always on, users can't disable it), functional (saves theme preferences), analytics (Google Analytics), and advertising (not used yet but the infrastructure exists). Users get three options: accept all, accept necessary only, or open settings and pick exactly what they want.

Consent saves to localStorage immediately so the banner disappears fast. When users are logged in, it also syncs to Firestore with a full audit trail: timestamp, IP address, user agent, and a version number for the consent schema. That trail proves when consent was granted and what exactly the user agreed to.

One thing I got right from day one: no pre-checked boxes for optional consent. GDPR explicitly prohibits that trick. Everything starts at false except strictly necessary.

4.7.4. Data Export

People have the right to download their own data - that's Article 15. My export endpoint (app/api/v1/user/export-data/route.ts) pulls from every relevant collection: profile, test results, AI-generated tests, consent records, even auth metadata like account creation date.

The response is a JSON file with extra GDPR fields: when the export happened, which regulation applies, legal basis for each data category, and info about the data processor (Google Cloud Platform running in EU). Content-Disposition forces the browser to download it as a file.

Security-wise, the endpoint only returns data where userId equals the authenticated user. You can't request someone else's export - the ID token check prevents that server-side.

4.7.5. Summary

Looking back, the Firebase extension saved me weeks of debugging. Cascading deletion, handling partial failures, finding orphaned documents - the extension deals with all of that.

Cookie consent and data export took longer than expected. Not because the code was complicated, but because getting the UX right is tricky. Clear explanations, helpful error messages, flows that actually make sense to users who've never heard of GDPR. That's where the real time went.

## 4.8. Testing and Quality Assurance

I'll be honest - I didn't write a massive automated test suite. The project timeline didn't allow for comprehensive unit test coverage of every component. But that doesn't mean quality took a backseat. I relied heavily on manual testing with Playwright MCP browser automation, which gave me something unit tests can't: real browser verification of actual user flows.

4.8.1. Testing Strategy

My approach was practical rather than textbook. Instead of striving for 80% code coverage with unit tests, I focused on testing the things that would actually break the user experience. That meant browser-based verification of core flows: login, test taking, result saving, theme switching, AI generation.

Playwright MCP became my main testing tool. It's a Model Context Protocol wrapper around Playwright that lets me automate browser actions and capture snapshots. Every time I made a significant change, I ran through the verification flow: load home page, click "Begin Your Practice," select a test, start typing, verify stats update, finish test, confirm results saved. That sequence caught more bugs than unit tests would have.

For API endpoints, I tested manually using curl and the browser's developer tools. Each endpoint got a basic verification: correct response shape, proper error codes for invalid input, authentication working as expected. The admin endpoints got extra attention since unauthorized access there would be a security issue.

Firebase emulators helped test database operations locally. I could verify that Firestore queries returned the right documents without hitting production data. This was especially useful for testing the delete-user-data extension configuration - I didn't want to discover bugs by accidentally deleting real user accounts.

4.8.2. Test Results Summary

The most thorough verification happened on October 28, 2025, after removing the virtual keyboard feature. I ran 12 distinct browser tests and all passed. The test sequence covered home page load, navigation to test page, practice test selection, test interface launch, theme switching during active test, font switching during active test, and screenshot verification of the final state.

A separate production test on November 3, 2025 revealed an issue I wouldn't have caught otherwise. The frontend was running outdated code while the backend had the latest changes. The virtual keyboard I'd supposedly removed was still visible in production. This kind of deployment synchronization problem doesn't show up in unit tests - you need actual browser verification against the live environment.

AI generation testing focused on the happy path and error cases. Generate a test with topic "technology," verify text appears, start typing. Generate with an invalid difficulty value, verify the error message is helpful. Push the rate limiter by generating 6 tests in quick succession (5 is the free tier limit), verify the 6th request fails with a clear rate-limit message.

GDPR features got their own verification pass. Account deletion: create test account, populate with data, delete account, verify Firestore is empty. Data export: log in, request export, verify the downloaded JSON includes test results and consent records. Cookie consent: clear localStorage, reload page, verify banner appears, accept cookies, reload, verify banner doesn't reappear.

4.8.3. Known Limitations

The test coverage has gaps. Complex components like the typing engine don't have automated tests verifying every edge case - what happens if the user pastes text instead of typing, what if they type faster than the timer updates, what if they have a flaky internet connection mid-test. These scenarios got manual testing but not repeatable automated verification.

The deployment synchronization issue from the production test taught me something important. Testing locally isn't enough. The same code can behave differently after Firebase App Hosting builds it. I've since added a deployment checklist that includes verifying the live site after every deploy, but that's still a manual step.

4.8.4. Lessons Learned

Playwright MCP turned out to be more valuable than I expected. The ability to script browser interactions and get accessibility snapshots caught UI bugs that would have slipped through pure API testing. When the theme selector stopped working after a React upgrade, the Playwright test failed immediately because the expected dropdown items weren't appearing.

One thing I'd do differently: invest time upfront in a proper staging environment. Testing directly in production, even with test accounts, adds risk. A staging environment with the same Firebase configuration but separate data would let me run destructive tests (like account deletion) without worrying about hitting real infrastructure.

## 4.9. Deployment

Getting ZenType from my laptop to a live URL was more complex than I expected. The Firebase ecosystem offers multiple deployment paths, and figuring out which components go where took some trial and error.

4.9.1. Firebase App Hosting Configuration

Firebase App Hosting handles the Next.js frontend. It's relatively new - Google's answer to Vercel for hosting React/Next.js applications. The service connects directly to my GitHub repository and triggers a build whenever I push to the master branch.

The configuration lives in apphosting.yaml. This file defines environment variables, Cloud Run settings, and secret references. Public variables like NEXT\_PUBLIC\_FIREBASE\_API\_KEY get their values directly in the YAML file. Secrets like GEMINI\_API\_KEY reference Cloud Secret Manager instead of storing sensitive values in git.

The runConfig section controls Cloud Run behavior. I set minInstances to 0, which means the service scales down completely when nobody's using it. That keeps costs minimal during development. The downside is cold starts - the first request after idle takes longer because Cloud Run needs to spin up an instance. For a typing test app where users spend most of their time actually typing, this tradeoff works fine.

Authentication between the frontend and Firebase services uses Application Default Credentials. In production, Firebase App Hosting automatically provides a service account that has the necessary permissions. My firebase-admin.ts file checks process.env.NODE\_ENV and skips credential configuration in production, relying on the built-in service account instead. This was cleaner than managing service account JSON files in secret storage.

Cloud Functions deploy separately using firebase deploy --only functions. They run in us-central1 while the frontend runs in europe-west4 (Netherlands). The geographic split isn't ideal, but Cloud Functions require regions that support all the features I use, and europe-west1 was having issues during my deployment window.

4.9.2. Production Verification

Every deployment gets a Playwright verification pass. I learned this lesson after a November 3rd deployment where the frontend and backend got out of sync. The virtual keyboard I'd removed locally was still visible in production because the frontend hadn't rebuilt.

The current production URL is zentype-v1--solotype-23c1f.europe-west4.hosted.app. That unwieldy domain is Firebase App Hosting's default - I'll eventually set up a custom domain, but for a thesis project the default works.

After each deployment, I run through the core flows: load home page, navigate to test, select practice test, verify stats update during typing, finish test, confirm results appear in history. The GDPR flows get tested too: cookie banner appearance, consent saving, data export, account deletion (on a test account).

CORS configuration bit me early on. Cloud Functions need explicit permission to accept requests from specific origins. When I created the zentype-v1 backend, the functions were still only allowing requests from zentype-v0. The fix was updating the CORS array in each function's deployment configuration to include both domains.

One deployment checklist item I added: verify that environment variables actually made it to production. The Firebase Console shows which secrets are configured, but it doesn't show if they have the right values. I check this by triggering an AI test generation - if the GEMINI\_API\_KEY is wrong, that request fails immediately.

4.9.3. Rollback Process

Firebase App Hosting keeps previous builds available. If a deployment breaks something, I can roll back to the previous version through the Firebase Console. I've used this twice - once when a Next.js upgrade broke server-side rendering, and once when I accidentally deleted a critical API route. Both times I was back to a working state within minutes.

Cloud Functions have their own rollback mechanism through function versions. Each deployment creates a new version, and I can revert to previous versions if needed. The functions console shows traffic allocation, making it possible to gradually shift traffic between versions rather than doing an all-or-nothing switch.

## 4.10. User and Administrator Guides

Documentation matters more than developers usually admit. I wrote these guides partly to fulfill thesis requirements, but they've already saved me time when testing new features - having a reference for how things should work beats trying to remember every flow.

4.10.1. User Guide

Getting Started

Anyone can try ZenType without an account. Visit the home page, click "Begin Your Practice," and you're immediately in the test selection screen. Pick any practice test and start typing. This guest mode helped me test anonymously and shows new visitors what the app does before asking them to register.

Creating an account unlocks more features: test history, progress charts, and AI-generated tests. The signup page offers two paths - email/password registration or Google OAuth. I recommend Google sign-in because it's faster and means one less password to remember. Either way, email verification isn't required - I wanted to reduce friction for new users.

Taking a Typing Test

The test page has three tabs: Practice, AI Generated, and History. Practice tests are pre-made content organized by topic (technology, nature, sports, science) and difficulty (easy, medium, hard). Select a test card to see details, then click "Start Typing" when ready.

The timer begins when you type the first character. Type the displayed text as accurately as possible. Correct characters appear green, mistakes appear red. The stats bar updates in real-time showing current WPM, accuracy percentage, and remaining time. When time expires or you finish the text, results save automatically.

AI Generated tests let you create custom content. Enter a topic (anything you want to practice), select difficulty and duration, then click "Generate AI Test." The system creates unique text matching your parameters. Premium users can generate unlimited tests; free users get five per day.

Understanding Your Results

After each test, check your dashboard for updated stats. The progress charts show WPM and accuracy trends over time. Average WPM, total tests completed, and current rank appear in the stats cards. Ranks progress from E (beginner) through D, C, B, A, to S (expert).

The history tab on the test page shows all previous attempts. Each entry displays the date, test type, WPM achieved, and accuracy. Clicking an entry reveals more details about that specific test.

Managing Your Account

Settings are available from the user menu in the header. Theme preferences (ten options from Matrix Code to Soft Lavender) and font choices (five monospace, five decorative) save to your profile. Toggle sound effects and visual feedback based on your preference.

Privacy settings live on a dedicated page. View your stored data by clicking "Export My Data" - this downloads a JSON file containing everything ZenType knows about you. To delete your account, navigate to the danger zone section in settings, type DELETE, re-authenticate with your password or Google popup, and confirm. All data disappears within minutes.

4.10.2. Administrator Guide

Admin access requires a special account with the admin claim set in Firebase. My setup uses two admin levels: regular admin (can view dashboards and user data) and super admin (can modify roles and delete users).

Admin Dashboard

The admin panel is accessible at /admin from the main navigation when logged in as an admin. The dashboard shows aggregate statistics: total users, tests taken today, AI tests generated this week, and subscription revenue if applicable.

User management lives under /admin/users. Search for users by email or username. Click a user card to see their complete profile: account creation date, last login, test history, subscription status, admin claims. Super admins can promote users to admin status or revoke existing admin access.

The analytics section displays usage patterns: peak hours, popular test topics, average session duration. These metrics help understand how people actually use the application.

Audit Logs

Every sensitive action gets logged. Navigate to /admin/audit-log to see the complete audit trail. Filter by action type (user signup, password change, account deletion), date range, or specific user. Each log entry includes timestamp, correlation ID, IP address, and action details.

The audit log is especially important for GDPR compliance. If a user requests information about their data processing, the audit log proves exactly what happened and when.

Content Management

Premade tests are managed through Firestore directly - there's no admin UI for test creation yet. To add a new practice test, insert a document into the test\_contents collection with content, difficulty, timeLimit, topic, and language fields. The test appears automatically in the practice tab.

AI generation parameters can be tuned in the Cloud Function configuration, but this requires code changes and redeployment. Adjusting word counts per duration or temperature settings affects all generated content.

Troubleshooting

Most issues stem from deployment sync problems. If users report features not working, first check that the frontend version matches expectations. The footer displays the build timestamp. If it's outdated, trigger a new deployment from Firebase App Hosting.

CORS errors in the browser console indicate misconfigured Cloud Functions. Verify the production URL appears in the allowed origins list for all functions. After updating, redeploy with firebase deploy --only functions.

## 4.11. Summary of Software Implementation Part

Honestly, when I compare the finished application to my original sketches, they're barely recognizable. The basic idea survived - people type, the app measures their speed, AI makes custom tests - but practically every technical choice got revised along the way.

The Good Stuff

Firebase turned out to be exactly what this project needed. I didn't want to babysit servers, and App Hosting just handles the Next.js stuff automatically. Firestore updates in real-time without me writing polling code, which made the typing feedback feel snappy. Cloud Functions gave me somewhere to hide the AI logic and admin operations where users can't mess with them. Once I figured out how all the Firebase pieces talk to each other, things clicked into place pretty fast.

Gemini 2.0 Flash surprised me. Before this project, I wasn't sure whether LLMs could reliably spit out typing practice content that actually flows well. Turns out, with the right prompts and some validation checks, it works better than I expected. The validation layer filters out the occasional weird output - random punctuation or repeated phrases - before anyone sees it.

Breaking things into modules saved my sanity during debugging. When something blew up, I could usually trace it to either a frontend component, an API route, or a Cloud Function. That isolation meant I could fix problems without accidentally breaking three other things.

The Rough Parts

CORS ate more of my debugging time than anything else in this entire project. Everything works fine on localhost because it's all the same origin. Then you deploy and suddenly the frontend and Cloud Functions live in different places, and nothing works. I kept forgetting to add CORS headers to new functions. Must've hit this same issue five or six times before it became automatic.

Authentication had these sneaky bugs that only showed up in weird situations. Someone logs in, clicks around, goes to grab coffee, comes back - and now Firebase says they're logged in but the UI missed the memo. The AuthProvider wrapper eventually fixed it, but tracking down why it happened in the first place was frustrating.

Building the admin panel taught me that privileged features are way more complicated than regular user stuff. Every admin action needs extra checks - not just "is this person logged in" but "do they specifically have permission for this exact operation right now." I didn't budget enough time for that complexity.

What I Learned

Writing things down matters more than I thought. The IKB folder where I documented decisions as I made them ended up saving hours of "wait, why did I do it this way?" moments. That habit's definitely carrying forward to future projects.

Security has to be baked in from the start. Trying to add Firestore rules and CORS settings after everything else was already built kept breaking stuff I thought was finished. Should've designed with security from day one.

You have to test where users actually use it. Bugs that never happened on my laptop appeared instantly after deployment. Running Playwright checks against the live site caught problems that would've hit real users otherwise. It's tedious but necessary.

What Got Built

The final application does everything it was supposed to: preset practice tests, AI-generated custom content, live WPM and accuracy stats, user dashboards with progress tracking, admin tools, GDPR features, cookie consent. Edge cases get handled properly. Error messages actually tell you what went wrong.

Pages load fast enough - under two seconds. Typing feels instant. AI tests usually generate in around four seconds. Good enough for what people need.

The code's organized well enough that adding features later won't require rewriting everything. TypeScript catches dumb mistakes before they ship.

What Didn't Make It

Some optimizations got cut. Caching popular AI test topics would save API costs. Smarter difficulty matching could personalize content better. More admin analytics dashboards would help. These aren't failures though - just the natural result of limited time. What shipped works correctly.

This project taught me more about web development than months of tutorials did. Real requirements, actual deployment headaches, genuine debugging sessions - that hands-on experience is probably worth more than the finished application itself.

# CONCLUSIONS

After spending months building ZenType from scratch, I can confidently say the project achieved what it set out to do - and taught me things I wasn't expecting to learn along the way.

1\. The first objective asked me to analyse existing typing test platforms and find opportunities for improvement. I spent weeks testing competitors like Monkeytype, TypingClub, and Keybr, documenting their features and limitations. What became clear pretty quickly was that none of them combined AI-generated custom content with proper GDPR compliance. Most either offered static test content or completely ignored European privacy regulations. That gap gave ZenType its purpose - being the platform that does both.

2\. For the second objective about GDPR requirements and security best practices, I dove deeper into privacy law than I ever expected to in a programming project. The examination covered all eight data subject rights, but implementing them was the real education. The right to erasure turned out to be the trickiest - you can't just delete a user record, you need to hunt down every piece of related data across multiple collections. Firebase's Delete User Data extension saved me from building that nightmare manually. Cookie consent, data export, and transparent privacy policies all made it into the final product.

3\. The architecture objective pushed me to actually design before coding, which honestly isn't my natural instinct. The three-layer serverless architecture - Next.js frontend, Firebase backend services, external AI integration - emerged through iteration rather than upfront planning. What started as "I'll figure it out as I go" became a documented system with RESTful APIs, Firestore security rules, role-based access control, and real-time data sync. The architecture now supports adding features without rewriting existing code, which tells me the design decisions were sound.

4\. Implementing the system using Next.js, Firebase, and TypeScript fulfilled the fourth objective, but the real story is what happened during development. Every feature - from the typing engine to AI test generation to admin dashboards - went through cycles of building, breaking, and rebuilding. TypeScript caught countless bugs at compile time. Firebase's ecosystem handled authentication, database, and hosting without me configuring servers. The emphasis on security showed up in Firestore rules, admin middleware, and input validation everywhere user data touches the system.

5\. Testing and evaluation against established criteria was supposed to be the final objective. The Playwright browser automation verified that core flows work correctly in production. The functionality comparison with existing solutions confirmed ZenType matches competitors on essential features while adding AI generation and GDPR compliance they lack.

But here's what I didn't anticipate: this project fundamentally changed how I think about development workflows. Working with AI-assisted coding tools throughout the process showed me that certain tasks don't need human attention at every step. Writing boilerplate, generating test cases, checking for common errors, documenting code - an AI can handle these efficiently while I focus on decisions that actually require judgment. The testing system we built could run verification passes without me watching, flagging problems only when human attention was genuinely needed.

That efficiency gain isn't just about saving time. It's about recognizing which parts of software development are mechanical and which require creative problem-solving. The mechanical parts can be delegated. The creative parts - architecture decisions, user experience design, figuring out why something fails in production but not locally - still need a human brain. This project taught me where that line sits, and that knowledge will shape how I approach every future project.

ZenType works. Users can take typing tests, track their progress, generate custom AI content, and delete their data whenever they want. But the lasting value isn't the application itself - it's understanding how to build things efficiently by letting automated systems handle what they're good at.

# RECOMMENDATIONS

Building ZenType showed me plenty of things I'd do differently next time, and features I wish I'd had time to finish. Here's what I'd tell anyone picking up this project - or starting something similar.

1\. The difficulty selection is too manual right now. Users pick easy, medium, or hard themselves. But the system already knows their WPM history and accuracy trends - so why not use that? Someone smashing 80 WPM on medium tests every day should automatically see harder content. The database is ready for this, it's just frontend work and tweaking the AI prompts.

2\. Caching would save real money. Every AI test costs API credits and takes around four seconds. If twenty people all want "technology" tests at medium difficulty in the same hour, that's twenty separate Gemini calls for essentially identical output. Storing popular combinations for a few hours - Redis, or even Firestore with expiration times - would cut costs and make things faster.

3\. The admin dashboard needs proper cohort tracking. Right now I can see total users and tests taken today. What I can't see is whether people stick around. How many folks who signed up in October are still using the app in December? Which test types keep people engaged? That kind of data would actually help decide what to build next.

4\. Mobile is basically broken. Desktop typing works great. Phone typing? Completely different beast. Touch keyboards behave differently, screens are smaller, people make different kinds of mistakes. A proper mobile version would mean redesigning the whole typing interface, not just shrinking the existing one.

5\. Set up AI-assisted workflows from day one on future projects. I stumbled into using AI tools for testing and documentation partway through - should've done it from the start. Writing test cases, checking for obvious bugs, generating boilerplate, keeping docs updated - all stuff that runs fine without me babysitting it. Next project, I'm budgeting setup time for this upfront.

6\. Multiplayer typing races would be fun. The leaderboard shows rankings, but people can't actually compete head-to-head. Firebase already handles real-time sync, so building race mode is mostly about coordinating test content and timing between players. Would add a social element the current version lacks.

7\. Other languages would expand the audience significantly. The AI can generate text in lots of languages - German, Spanish, French, whatever - but my prompts and validation only handle English properly. Supporting more languages means rewriting prompts, handling different character sets, maybe even calculating WPM differently for languages where "word" doesn't mean the same thing.

8\. The documentation system I built deserves its own writeup. Writing down decisions as I made them - instead of trying to remember everything at the end - saved me constantly during this thesis. Other developers could use the same approach. Maybe I'll open-source it as a template.

For anyone doing thesis work or similar projects: embrace the AI coding tools, seriously. They handle the boring mechanical stuff efficiently - test generation, error checking, documentation - which frees you up for the parts that actually need thinking. But figure out early which tasks benefit from automation versus which need a human brain. That distinction is the real skill. This project taught it to me through trial and error, and honestly that knowledge is more valuable than the app itself.

LIST OF REFERENCES

Official Technical Documentation:

1\. Firebase. (2024). Firebase Documentation. Google LLC. Retrieved from [https://firebase.google.com/docs](https://firebase.google.com/docs)

2\. Firebase. (2024). Firebase Authentication: Custom Claims and Security Rules. Google LLC. Retrieved from [https://firebase.google.com/docs/auth/admin/custom-claims](https://firebase.google.com/docs/auth/admin/custom-claims)

3\. Firebase. (2024). Cloud Firestore Security Rules. Google LLC. Retrieved from [https://firebase.google.com/docs/firestore/security/overview](https://firebase.google.com/docs/firestore/security/overview)

4\. Firebase. (2024). Firebase App Hosting Documentation. Google LLC. Retrieved from [https://firebase.google.com/docs/app-hosting](https://firebase.google.com/docs/app-hosting)

5\. Firebase. (2024). Delete User Data Extension (v0.1.25). Firebase Extensions. Retrieved from [https://extensions.dev/extensions/firebase/delete-user-data](https://extensions.dev/extensions/firebase/delete-user-data)

6\. Google Cloud. (2024). Gemini API Documentation. Google LLC. Retrieved from [https://ai.google.dev/docs](https://ai.google.dev/docs)

7\. Google Cloud. (2024). Google Cloud Audit Logs. Google LLC. Retrieved from [https://cloud.google.com/logging/docs/audit](https://cloud.google.com/logging/docs/audit)

8\. Google Cloud. (2024). Secret Manager Documentation. Google LLC. Retrieved from [https://cloud.google.com/secret-manager/docs](https://cloud.google.com/secret-manager/docs)

9\. Next.js. (2024). Next.js Documentation. Vercel. Retrieved from https://nextjs.org/docs

10\. Next.js. (2024). Next.js Production Checklist. Vercel. Retrieved from [https://nextjs.org/docs/app/guides/production-checklist](https://nextjs.org/docs/app/guides/production-checklist)

11\. TypeScript. (2024). TypeScript Documentation. Microsoft. Retrieved from [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/)

12\. Radix UI. (2024). Radix Primitives Documentation. WorkOS. Retrieved from [https://www.radix-ui.com/primitives/docs](https://www.radix-ui.com/primitives/docs)

13\. shadcn/ui. (2024). shadcn/ui Component Documentation. Retrieved from [https://ui.shadcn.com/docs](https://ui.shadcn.com/docs)

14\. 21st.dev. (2024). 21st.dev Component Library. Retrieved from [https://21st.dev](https://21st.dev)

15\. Recharts. (2024). Recharts Documentation. Retrieved from [https://recharts.org/en-US](https://recharts.org/en-US)

Legal and Regulatory Sources:

16\. European Parliament and Council of the European Union. (2016). [Regulation (EU) 2016/679 (General Data Protection Regulation - GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng). Official Journal of the European Union.

17\. Firebase. (2024). Firebase Terms of Service. Google LLC. Retrieved from [https://firebase.google.com/terms](https://firebase.google.com/terms)

18\. Firebase. (2024). Firebase Privacy Policy. Google LLC. Retrieved from [https://firebase.google.com/support/privacy](https://firebase.google.com/support/privacy)

19\. Firebase. (2024). Firebase Data Processing Terms. Google LLC. Retrieved from [https://firebase.google.com/terms/data-processing-terms](https://firebase.google.com/terms/data-processing-terms)

Industry Research and Statistics:

20\. National Skills Coalition. (2023). Closing the Digital Skill Divide: New Report Finds 92% of Jobs Require Digital Skills, One-Third of Workers Have Low or No Digital Skills. Retrieved from [https://nationalskillscoalition.org/news/press-releases/new-report-92-of-jobs-require-digital-skills-one-third-of-workers-have-low-or-no-digital-skills-due-to-historic-underinvestment-structural-inequities/](https://nationalskillscoalition.org/news/press-releases/new-report-92-of-jobs-require-digital-skills-one-third-of-workers-have-low-or-no-digital-skills-due-to-historic-underinvestment-structural-inequities/)

21\. Pew Research Center. (2023, March 30). About a third of U.S. workers who can work from home now do so all the time. Retrieved from [https://www.pewresearch.org/short-reads/2023/03/30/about-a-third-of-us-workers-who-can-work-from-home-do-so-all-the-time/](https://www.pewresearch.org/short-reads/2023/03/30/about-a-third-of-us-workers-who-can-work-from-home-do-so-all-the-time/)

22\. Tech.co. (2024). The Impact of Technology on the Workplace Report. Retrieved from [https://images.tech.co/wp-content/uploads/techco-impact-of-tech-workplace-report-2024.pdf](https://images.tech.co/wp-content/uploads/techco-impact-of-tech-workplace-report-2024.pdf)

23\. McKinsey & Company. (2024). The State of AI in Early 2024: Gen AI Adoption Spikes and Starts to Generate Value. McKinsey Global Survey on AI. Retrieved from [https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2024](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2024)

24\. Flexera. (2024). 2024 State of the Cloud Report: Cloud Computing Trends. Retrieved from [https://www.flexera.com/blog/finops/cloud-computing-trends-flexera-2024-state-of-the-cloud-report/](https://www.flexera.com/blog/finops/cloud-computing-trends-flexera-2024-state-of-the-cloud-report/)

25\. Krook, D. (2024). 20 Technology in the Workplace Statistics, Trends, and Predictions. Auvik FranklyIT Blog. Retrieved from [https://www.auvik.com/franklyit/blog/technology-in-the-workplace-statistics/](https://www.auvik.com/franklyit/blog/technology-in-the-workplace-statistics/)

Competitor Platform Analysis:

26\. Monkeytype. (2024). Monkeytype - Open Source Typing Test. Retrieved from [https://monkeytype.com/](https://monkeytype.com/)

27\. TypingClub. (2024). TypingClub Typing Practice. Retrieved from [https://www.typingclub.com/](https://www.typingclub.com/)

28\. Keybr. (2024). Keybr Typing Practice. Retrieved from [https://www.keybr.com/](https://www.keybr.com/)

29\. 10FastFingers. (2024). 10FastFingers Typing Test. Retrieved from [https://10fastfingers.com/](https://10fastfingers.com/)

Multimedia Learning Resources:

Firebase & Backend:

30\. Firebase. (2021). What is Firebase Authentication? \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=vBUk293QSKY](https://www.youtube.com/watch?v=vBUk293QSKY)

31\. Firebase. (2020). 15 Minutes to Learn Security Rules \[Podcast Episode\]. The Firebase Podcast. Retrieved from [https://firebasepodcast.libsyn.com/15-minutes-to-learn-security-rules](https://firebasepodcast.libsyn.com/15-minutes-to-learn-security-rules)

32\. Firebase. (2024). Security Rules deep dive \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=TglPc74M3DM](https://www.youtube.com/watch?v=TglPc74M3DM)

33\. Firebase. (2022). Introduction to Firebase Security Rules \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=QEuu9X9L-MU](https://www.youtube.com/watch?v=QEuu9X9L-MU)

34\. Swiftful Thinking. (2023). Firebase Security Rules Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=ysvmtLCYou0](https://www.youtube.com/watch?v=ysvmtLCYou0)

35\. Fireship. (2022). Firebase Ultimate Beginner's Guide \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=9kRgVxULbag](https://www.youtube.com/watch?v=9kRgVxULbag)

36\. Google Firebase. (2024). Cloud Functions V2 Complete Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=ibKlmoXYABs](https://www.youtube.com/watch?v=ibKlmoXYABs)

37\. Firebase. (2024). Deploy Next.js and Angular Apps with Firebase App Hosting \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=XEhd9a9YhSk](https://www.youtube.com/watch?v=XEhd9a9YhSk)

Next.js & React Framework:

38\. Code With Antonio. (2024). Full Stack Next.js 14 with Firebase Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=lkjrUW8fI40](https://www.youtube.com/watch?v=lkjrUW8fI40)

39\. ByteGrad. (2024). Next.js 14/15 App Router Crash Course \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=VL7cCTfFRGs](https://www.youtube.com/watch?v=VL7cCTfFRGs)

40\. Programming with Mosh. (2024). React Hooks Tutorial - 8 Hooks Explained \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=DfTTn6gKPG4](https://www.youtube.com/watch?v=DfTTn6gKPG4)

TypeScript & Validation:

41\. Coder One. (2024). TypeScript Full Course for Beginners \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=gieEQFIfgYc](https://www.youtube.com/watch?v=gieEQFIfgYc)

42\. Web Dev Simplified. (2023). Learn Zod In 30 Minutes \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=L6BE-U3oy80](https://www.youtube.com/watch?v=L6BE-U3oy80)

43\. Web Dev Simplified. (2022). Zod Makes TypeScript Even Better \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=9UVPk0Ulm6U](https://www.youtube.com/watch?v=9UVPk0Ulm6U)

44\. Stacky Patel. (2024). Zod Validation Tutorial for Beginners \[Full Course\] \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=IcyjtsAdKRs](https://www.youtube.com/watch?v=IcyjtsAdKRs)

UI Component Libraries:

45\. Lama Dev. (2025). Ultimate ShadCN Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=SjsQdfvxjL8](https://www.youtube.com/watch?v=SjsQdfvxjL8)

46\. freeCodeCamp.org. (2024). Shadcn Component Library Course \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=oidnyW71W0A](https://www.youtube.com/watch?v=oidnyW71W0A)

47\. Dave Gray. (2024). Build UI Component Library with shadcn/ui \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=v0\_AT8zaLo8](https://www.youtube.com/watch?v=v0_AT8zaLo8)

48\. Josh tried coding. (2024). Radix UI Tutorial - Create Customizable UI Components \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=D-NDIy6A1Zw](https://www.youtube.com/watch?v=D-NDIy6A1Zw)

49\. Radix UI. (2024). Introduction to Radix UI Primitives and Themes \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=eU4\_Ngt9FvY](https://www.youtube.com/watch?v=eU4_Ngt9FvY)

50\. Tim Takes Tech. (2024). Lucide Icons in React/Next.js Project \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=FncLJLfXRDM](https://www.youtube.com/watch?v=FncLJLfXRDM)

Styling & CSS:

51\. Tailwind Labs. (2024). Tailwind CSS Tutorial - From Zero to Hero \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=DenUCuq4G04](https://www.youtube.com/watch?v=DenUCuq4G04)

52\. Coding with Dawid. (2024). Complete Tailwind CSS Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=tS7upsfuxmo](https://www.youtube.com/watch?v=tS7upsfuxmo)

Data Visualization:

53\. CodeSnaps. (2022). Build Charts in React With Recharts in 7 Minutes \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=Fu\_YFp-9xoQ](https://www.youtube.com/watch?v=Fu_YFp-9xoQ)

54\. Monsterlessons Academy. (2023). React Charts with Recharts: Is It the Ultimate Tool? \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=CO8STI6kNwo](https://www.youtube.com/watch?v=CO8STI6kNwo)

55\. ui-code-tv. (2020). Recharts Tutorial: Create a Great Looking Line Chart \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=z1KuuHLOY9c](https://www.youtube.com/watch?v=z1KuuHLOY9c)

Testing & Automation:

56\. LambdaTest. (2024). Playwright Tutorial for Beginners \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=4\_m3HsaNwOE](https://www.youtube.com/watch?v=4_m3HsaNwOE)

57\. Testing Mini Bytes. (2024). Playwright Complete Course \[Video\]. YouTube. Retrieved from [https://www.youtube.com/playlist?list=PL9ok7C7Yn9A\_D19opBsqHLGMnJRQJcLh8](https://www.youtube.com/playlist?list=PL9ok7C7Yn9A_D19opBsqHLGMnJRQJcLh8)

AI & MCP Integration:

58\. Google for Developers. (2024). Gemini API Integration Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=P68moBUMFOg](https://www.youtube.com/watch?v=P68moBUMFOg)

59\. Cole Medin. (2024). Anthropic's Model Context Protocol (MCP) is a GAME CHANGER \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=VNb4tGAHgos](https://www.youtube.com/watch?v=VNb4tGAHgos)

60\. AICodeKing. (2024). Build Your First AI Agent with Claude MCP \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=2BBmymwJzIc](https://www.youtube.com/watch?v=2BBmymwJzIc)

61\. AI Explained. (2024). Model Context Protocol (MCP) Explained in 20 Minutes \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=N3vHJcHBS-w](https://www.youtube.com/watch?v=N3vHJcHBS-w)

62\. AI Hero. (2024). Get Started With The Model Context Protocol - 2 Minute Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=MC2BwMGFRx4](https://www.youtube.com/watch?v=MC2BwMGFRx4)

63\. Code With Vince. (2024). Firecrawl MCP Web Scraping Tutorial \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=2GHRDoFquOo](https://www.youtube.com/watch?v=2GHRDoFquOo)

Package Management & Build Tools:

64\. Coding in Public. (2022). Get Started with pnpm \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=MvbReZDSKHI](https://www.youtube.com/watch?v=MvbReZDSKHI)

65\. Theo - t3.gg. (2023). I Finally Changed Package Managers (npm vs pnpm) \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=ZIKDJBrk56k](https://www.youtube.com/watch?v=ZIKDJBrk56k)

66\. Software Developer Diaries. (2022). How JavaScript Package Managers Work: npm vs. yarn vs. pnpm \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=XyPNw\_3jsLY](https://www.youtube.com/watch?v=XyPNw_3jsLY)

Deployment & DevOps:

67\. CodeHelp - by Babbar. (2024). Deploy Your Front-End Web Application on VERCEL 2024 \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=b2bIdtSwDhc](https://www.youtube.com/watch?v=b2bIdtSwDhc)

68\. Guilherme Toti. (2024). How to Deploy a NEXT.JS App to Vercel in 2024 \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=Q7ma4yXGA\_s](https://www.youtube.com/watch?v=Q7ma4yXGA_s)

69\. Abraham E. Tavarez. (2024). Next.js 14 App Deployment (Vercel) 2024 \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=freAbXHN\_-k](https://www.youtube.com/watch?v=freAbXHN_-k)

GDPR & Privacy Implementation:

70\. Coding Tech. (2024). GDPR Practical Guide for Developers \[Video\]. YouTube. Retrieved from [https://www.youtube.com/watch?v=lGgw\_WReFKY](https://www.youtube.com/watch?v=lGgw_WReFKY)

Performance Optimization Resources:

71\. Jerry, H. (2024). Optimizing React Apps for Performance: A Comprehensive Guide. Dev.to. Retrieved from [https://dev.to/humjerry/optimizing-react-apps-for-performance-a-comprehensive-guide-2jff](https://dev.to/humjerry/optimizing-react-apps-for-performance-a-comprehensive-guide-2jff)

Project Internal Documentation (IKB - Internal Knowledge Base):

72\. ZenType IKB. (2025). MAIN.md - Central Documentation Index. docs/MAIN.md

73\. ZenType IKB. (2025). FIRESTORE\_SCHEMA.md - Database Schema Documentation. docs/FIRESTORE\_SCHEMA.md

74\. ZenType IKB. (2025). API\_DESIGN\_DOCUMENTATION.md - API Architecture. docs/API\_DESIGN\_DOCUMENTATION.md

75\. ZenType IKB. (2025). API\_ENDPOINTS.md - API Routes Reference. docs/API\_ENDPOINTS.md

76\. ZenType IKB. (2025). privacy/privacy.prd.md - GDPR Requirements. docs/privacy/privacy.prd.md

77\. ZenType IKB. (2025). privacy/gdpr-data-processing.md - Data Processing Documentation. docs/privacy/gdpr-data-processing.md

78\. ZenType IKB. (2025). account-deletion/account-deletion.prd.md - Account Deletion Requirements. docs/account-deletion/account-deletion.prd.md

79\. ZenType IKB. (2025). admin-panel/admin-panel.prd.md - Admin Panel Requirements. docs/admin-panel/admin-panel.prd.md

80\. ZenType IKB. (2025). admin-panel/admin-panel.scope.md - Admin Panel Scope. docs/admin-panel/admin-panel.scope.md

81\. ZenType IKB. (2025). admin-panel/admin-panel.current.md - Implementation Status. docs/admin-panel/admin-panel.current.md

82\. ZenType IKB. (2025). admin-panel/AUDIT\_LOGGING\_SPECIFICATION.md - Audit System. docs/admin-panel/AUDIT\_LOGGING\_SPECIFICATION.md

83\. ZenType IKB. (2025). theme-system/theme-system.prd.md - Theme System Requirements. docs/theme-system/theme-system.prd.md

84\. ZenType IKB. (2025). optimization/optimization.prd.md - Performance Optimization Plan. docs/optimization/optimization.prd.md

85\. ZenType IKB. (2025). optimization/OPTIMIZATION\_COMPLETE.md - Optimization Results. docs/optimization/OPTIMIZATION\_COMPLETE.md

86\. ZenType IKB. (2025). firebase-migration/migration.current.md - Firebase Migration Status. docs/firebase-migration/migration.current.md

87\. ZenType IKB. (2025). WPM\_ACCURACY\_ANALYSIS.md - WPM Calculation Documentation. docs/WPM\_ACCURACY\_ANALYSIS.md

88\. ZenType IKB. (2025). MONKEYTYPE\_BEHAVIOR\_FIX.md - Typing UX Documentation. docs/MONKEYTYPE\_BEHAVIOR\_FIX.md

89\. ZenType IKB. (2025). WORD\_BASED\_TYPING\_IMPLEMENTATION\_COMPLETE.md - Typing Engine. docs/WORD\_BASED\_TYPING\_IMPLEMENTATION\_COMPLETE.md

90\. ZenType IKB. (2025). MODAL\_SYSTEM\_IMPLEMENTATION.md - Error Handling System. docs/MODAL\_SYSTEM\_IMPLEMENTATION.md

91\. ZenType IKB. (2025). AI\_TEST\_GENERATION\_GUIDE.md - AI Generation Documentation. docs/AI\_TEST\_GENERATION\_GUIDE.md

92\. ZenType IKB. (2025). DEBUG\_GUIDE.md - Debugging System. docs/DEBUG\_GUIDE.md

93\. ZenType IKB. (2025). DEPLOYMENT\_GUIDE.md - Deployment Procedures. docs/DEPLOYMENT\_GUIDE.md

94\. ZenType IKB. (2025). FIREBASE\_APP\_HOSTING\_PRODUCTION\_DEPLOYMENT\_NOV\_2025.md - Production Deployment. docs/FIREBASE\_APP\_HOSTING\_PRODUCTION\_DEPLOYMENT\_NOV\_2025.md

Source Code Files Referenced:

95\. ZenType Source. (2025). lib/firebase-admin.ts - Firebase Admin SDK Configuration

96\. ZenType Source. (2025). lib/admin-middleware.ts - Admin Authorization Middleware

97\. ZenType Source. (2025). functions/src/index.ts - Cloud Functions (generateAiTest, submitTestResult)

98\. ZenType Source. (2025). functions/src/subscription-rate-limiter.ts - Rate Limiting Implementation

99\. ZenType Source. (2025). firestore.rules - Firestore Security Rules

100\. ZenType Source. (2025). app/login/page.tsx - Authentication Flow Implementation

101\. ZenType Source. (2025). app/settings/page.tsx - User Settings with Account Deletion

102\. ZenType Source. (2025). app/api/v1/user/export-data/route.ts - GDPR Data Export API

103\. ZenType Source. (2025). app/api/v1/user/delete-account/route.ts - Account Deletion API

104\. ZenType Source. (2025). components/privacy/cookie-consent-banner.tsx - Cookie Consent System

105\. ZenType Source. (2025). context/AuthProvider.tsx - Authentication Context

106\. ZenType Source. (2025). hooks/useUserPreferences.ts - Theme/Font System Hook

107\. ZenType Source. (2025). next.config.mjs - Next.js Configuration

108\. ZenType Source. (2025). apphosting.yaml - Firebase App Hosting Configuration

109\. ZenType Source. (2025). firebase.json - Firebase Project Configuration