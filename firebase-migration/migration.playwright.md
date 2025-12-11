# Firebase Account Migration - Playwright Automation Steps

**Feature:** Firebase & Google Cloud Account Migration  
**Document:** Playwright Automation for Console Setup  
**Created:** December 3, 2025  
**Last Updated:** December 3, 2025  
**Status:** 📋 READY FOR AUTOMATION

---

## 📋 Overview

This document contains step-by-step instructions for Microsoft Playwright MCP to automate Firebase Console and Google Cloud Console setup. The owner account must be logged in during the Playwright session.

**Important:** These steps are designed to be executed in order. Each section depends on previous sections being completed.

---

## 🔐 Pre-Requisites for Playwright Session

Before starting automation:
1. ✅ Owner account logged into browser (Google account with Firebase/GCP access)
2. ✅ Browser session has access to both:
   - `console.firebase.google.com`
   - `console.cloud.google.com`
3. ✅ Project already created: `zentype-65eb3`
4. ✅ Billing enabled on Google Cloud account (Blaze plan for Firebase)

---

## 🔥 PART 1: Firebase Console Setup

### 1.1 Navigate to Firebase Project
```
URL: https://console.firebase.google.com/project/zentype-65eb3/overview
WAIT FOR: Project dashboard to load
VERIFY: Project name shows "ZenType"
```

### 1.2 Enable Authentication - Email/Password
```
STEP 1: Click "Authentication" in left sidebar
        SELECTOR: [data-nav-item="auth"] OR text="Authentication"
        WAIT FOR: Authentication page to load

STEP 2: Click "Sign-in method" tab
        SELECTOR: [role="tab"]:has-text("Sign-in method") OR text="Sign-in method"
        WAIT FOR: Provider list to appear

STEP 3: Click "Email/Password" provider
        SELECTOR: [data-provider="password"] OR text="Email/Password"
        WAIT FOR: Configuration modal to appear

STEP 4: Enable "Email/Password" toggle
        SELECTOR: [aria-label="Enable Email/Password"] OR first toggle switch
        ACTION: Click to enable (if not already enabled)

STEP 5: Click "Save" button
        SELECTOR: button:has-text("Save")
        WAIT FOR: Success notification OR provider shows "Enabled"

VERIFY: Email/Password shows as "Enabled" in provider list
```

### 1.3 Enable Authentication - Google Sign-In
```
STEP 1: Still on Sign-in method page
        VERIFY: On Authentication > Sign-in method

STEP 2: Click "Google" provider
        SELECTOR: [data-provider="google.com"] OR text="Google"
        WAIT FOR: Configuration modal to appear

STEP 3: Enable "Google" toggle
        SELECTOR: [aria-label="Enable"] OR first toggle switch
        ACTION: Click to enable

STEP 4: Configure project public-facing name
        INPUT FIELD: "Project public-facing name"
        VALUE: "ZenType"

STEP 5: Select support email
        DROPDOWN: "Support email for project"
        ACTION: Select owner email from dropdown

STEP 6: Click "Save" button
        SELECTOR: button:has-text("Save")
        WAIT FOR: Success notification OR provider shows "Enabled"

VERIFY: Google shows as "Enabled" in provider list
```

### 1.4 Create Firestore Database
```
STEP 1: Click "Firestore Database" in left sidebar
        SELECTOR: [data-nav-item="firestore"] OR text="Firestore Database"
        WAIT FOR: Firestore page to load

STEP 2: Click "Create database" button
        SELECTOR: button:has-text("Create database")
        WAIT FOR: Database creation wizard to appear

STEP 3: Select "Start in production mode"
        SELECTOR: input[value="production"] OR radio button for "Production mode"
        ACTION: Select production mode

STEP 4: Click "Next" button
        SELECTOR: button:has-text("Next")
        WAIT FOR: Location selection screen

STEP 5: Select location "europe-west4" (Netherlands)
        SELECTOR: Dropdown or radio for location
        VALUE: "europe-west4" OR "Netherlands"
        NOTE: Match the App Hosting region from Firebase console

STEP 6: Click "Enable" or "Create" button
        SELECTOR: button:has-text("Enable") OR button:has-text("Create")
        WAIT FOR: Database provisioning (may take 30-60 seconds)
        VERIFY: Firestore console appears with empty database

VERIFY: Database shows as active with "europe-west4" location
```

### 1.5 Deploy Firestore Security Rules
```
STEP 1: In Firestore console, click "Rules" tab
        SELECTOR: [role="tab"]:has-text("Rules") OR text="Rules"
        WAIT FOR: Rules editor to load

STEP 2: Clear existing rules and paste new rules
        ACTION: Select all in editor (Ctrl+A / Cmd+A)
        ACTION: Delete selected text
        
STEP 3: Enter security rules (copy from firestore.rules file):
        PASTE THE FOLLOWING:
        ---
        rules_version = '2';
        service cloud.firestore {
          match /databases/{database}/documents {
            
            // Admin-only collections
            match /adminAuditLog/{logId} {
              allow read, write: if false;
            }
            match /adminUsers/{userId} {
              allow read, write: if false;
            }
            
            // Subscriptions - read only for owner
            match /subscriptions/{userId} {
              allow read: if request.auth != null && request.auth.uid == userId;
              allow write: if false;
            }
            
            // User profiles
            match /profiles/{userId} {
              allow read: if request.auth != null && request.auth.uid == userId;
              allow write: if request.auth != null && request.auth.uid == userId;
            }
            
            // Test results
            match /testResults/{resultId} {
              allow read: if request.auth != null && resource.data.userId == request.auth.uid;
              allow write: if request.auth != null && request.data.userId == request.auth.uid;
            }
            
            // AI Generated Tests
            match /aiGeneratedTests/{testId} {
              allow read: if request.auth != null && resource.data.userId == request.auth.uid;
              allow write: if request.auth != null && request.data.userId == request.auth.uid;
            }
            
            // Pre-made tests - public read
            match /test_contents/{testId} {
              allow read: if true;
              allow write: if false;
            }
            
            // Leaderboards - public read
            match /leaderboard_all_time/{userId} {
              allow read: if true;
              allow write: if false;
            }
            match /leaderboard_daily/{docId} {
              allow read: if true;
              allow write: if false;
            }
            match /leaderboard_weekly/{docId} {
              allow read: if true;
              allow write: if false;
            }
            
            // Rate limiter - server only
            match /generate_ai_test_limiter/{userId} {
              allow read, write: if false;
            }
            
            // Default deny
            match /{document=**} {
              allow read, write: if false;
            }
          }
        }
        ---

STEP 4: Click "Publish" button
        SELECTOR: button:has-text("Publish")
        WAIT FOR: Success notification "Rules updated"

VERIFY: Rules tab shows "Rules are up to date"
```

### 1.6 Enable Firebase Storage
```
STEP 1: Click "Storage" in left sidebar
        SELECTOR: [data-nav-item="storage"] OR text="Storage"
        WAIT FOR: Storage page to load

STEP 2: Click "Get started" button
        SELECTOR: button:has-text("Get started")
        WAIT FOR: Storage setup wizard

STEP 3: Select "Start in production mode"
        SELECTOR: input[value="production"] OR radio for production
        ACTION: Select production mode

STEP 4: Click "Next"
        SELECTOR: button:has-text("Next")
        WAIT FOR: Location selection

STEP 5: Confirm location (should default to project location)
        VERIFY: Location shows "europe-west4" or similar
        NOTE: May not be changeable if Firestore already set location

STEP 6: Click "Done" or "Enable"
        SELECTOR: button:has-text("Done") OR button:has-text("Enable")
        WAIT FOR: Storage console appears

VERIFY: Storage bucket is active
```

### 1.7 Configure App Hosting Environment Variables
```
STEP 1: Navigate to App Hosting
        URL: https://console.firebase.google.com/project/zentype-65eb3/apphosting
        WAIT FOR: App Hosting dashboard to load

STEP 2: Click on "zentype" backend
        SELECTOR: Click on the backend card/row named "zentype"
        WAIT FOR: Backend details page

STEP 3: Click "Settings" tab
        SELECTOR: [role="tab"]:has-text("Settings") OR text="Settings"
        WAIT FOR: Settings page to load

STEP 4: Find "Environment variables" section
        SCROLL TO: Environment variables section
        
STEP 5: Verify or add required environment variables:
        FOR EACH VARIABLE:
        - Click "Add variable" if not present
        - Enter variable name and value
        
        REQUIRED VARIABLES:
        | Variable Name | Value |
        |--------------|-------|
        | NEXT_PUBLIC_FIREBASE_API_KEY | AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc |
        | NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN | zentype-65eb3.firebaseapp.com |
        | NEXT_PUBLIC_FIREBASE_PROJECT_ID | zentype-65eb3 |
        | NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET | zentype-65eb3.firebasestorage.app |
        | NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID | 882644740092 |
        | NEXT_PUBLIC_FIREBASE_APP_ID | 1:882644740092:web:b53afb066dd2c4d9a43479 |

STEP 6: Save changes
        SELECTOR: button:has-text("Save")
        WAIT FOR: Success notification

VERIFY: All environment variables listed and saved
```

### 1.8 Set Up GEMINI_API_KEY Secret
```
STEP 1: In App Hosting Settings, find "Secrets" section
        SCROLL TO: Secrets section
        OR Navigate to: Google Cloud Console > Secret Manager

STEP 2: Click "Add secret reference" or "Create secret"
        SELECTOR: button:has-text("Add secret") OR similar
        
STEP 3: Create/reference GEMINI_API_KEY
        SECRET NAME: GEMINI_API_KEY
        SECRET VALUE: AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y
        
STEP 4: Grant access to App Hosting service account
        SERVICE ACCOUNT: firebase-app-hosting-compute@zentype-65eb3.iam.gserviceaccount.com
        ROLE: Secret Manager Secret Accessor

STEP 5: Add environment variable reference
        VARIABLE NAME: GEMINI_API_KEY
        TYPE: Secret reference
        SECRET: GEMINI_API_KEY (select from list)

STEP 6: Save configuration
        SELECTOR: button:has-text("Save")
        WAIT FOR: Success notification

VERIFY: GEMINI_API_KEY shows in environment variables with "secret" badge
```

---

## ☁️ PART 2: Google Cloud Console Setup

### 2.1 Navigate to Google Cloud Console
```
URL: https://console.cloud.google.com/apis/dashboard?project=zentype-65eb3
WAIT FOR: APIs & Services dashboard to load
VERIFY: Project shows "zentype-65eb3" in header
```

### 2.2 Enable Required APIs
```
FOR EACH API BELOW:
  STEP 1: Click "+ ENABLE APIS AND SERVICES" button
          SELECTOR: button:has-text("ENABLE APIS AND SERVICES")
          WAIT FOR: API Library page
          
  STEP 2: Search for API name
          INPUT: Search box
          VALUE: [API name from list]
          
  STEP 3: Click on API result
          SELECTOR: Card with matching API name
          WAIT FOR: API details page
          
  STEP 4: Click "Enable" button
          SELECTOR: button:has-text("Enable")
          WAIT FOR: API enabled confirmation
          NOTE: If already enabled, button shows "Manage"

REQUIRED APIs TO ENABLE:
---
1. Cloud Firestore API
   SEARCH: "Cloud Firestore API"
   VERIFY: Shows as "Enabled" after

2. Firebase Authentication API (Identity Toolkit API)
   SEARCH: "Identity Toolkit API"
   VERIFY: Shows as "Enabled" after

3. Firebase App Hosting API
   SEARCH: "Firebase App Hosting API"
   VERIFY: Shows as "Enabled" after

4. Cloud Functions API
   SEARCH: "Cloud Functions API"
   VERIFY: Shows as "Enabled" after
   
5. Cloud Build API
   SEARCH: "Cloud Build API"
   VERIFY: Shows as "Enabled" after

6. Cloud Run API
   SEARCH: "Cloud Run API"
   VERIFY: Shows as "Enabled" after

7. Secret Manager API
   SEARCH: "Secret Manager API"
   VERIFY: Shows as "Enabled" after

8. Generative Language API (Gemini)
   SEARCH: "Generative Language API"
   VERIFY: Shows as "Enabled" after

9. Cloud Logging API
   SEARCH: "Cloud Logging API"
   VERIFY: Shows as "Enabled" after

10. Cloud Storage API
    SEARCH: "Cloud Storage"
    VERIFY: Shows as "Enabled" after
---
```

### 2.3 Configure IAM Permissions
```
STEP 1: Navigate to IAM & Admin
        URL: https://console.cloud.google.com/iam-admin/iam?project=zentype-65eb3
        WAIT FOR: IAM page to load

STEP 2: Verify Firebase Admin SDK service account permissions
        FIND: firebase-adminsdk-fbsvc@zentype-65eb3.iam.gserviceaccount.com
        VERIFY ROLES INCLUDE:
        - Cloud Functions Admin
        - Firebase Admin SDK Administrator Service Agent
        - Firebase Authentication Admin
        - Firestore Service Agent
        - Service Account Token Creator
        
        IF MISSING ANY ROLE:
        - Click pencil icon (Edit)
        - Click "+ ADD ANOTHER ROLE"
        - Search and add missing role
        - Click "Save"

STEP 3: Verify App Hosting service account permissions
        FIND: firebase-app-hosting-compute@zentype-65eb3.iam.gserviceaccount.com
        VERIFY ROLES INCLUDE:
        - Developer Connect Read Token Accessor (Beta)
        - Firebase Admin SDK Administrator Service Agent
        - Firebase App Hosting Compute Runner (Beta)
        
        IF MISSING ANY ROLE:
        - Click pencil icon (Edit)
        - Click "+ ADD ANOTHER ROLE"
        - Search and add missing role
        - Click "Save"

STEP 4: Add Secret Manager access for App Hosting
        IF NOT PRESENT for App Hosting service account:
        - Click pencil icon (Edit)
        - Click "+ ADD ANOTHER ROLE"
        - Search: "Secret Manager Secret Accessor"
        - Add role
        - Click "Save"
```

### 2.4 Create GEMINI_API_KEY Secret in Secret Manager
```
STEP 1: Navigate to Secret Manager
        URL: https://console.cloud.google.com/security/secret-manager?project=zentype-65eb3
        WAIT FOR: Secret Manager page to load

STEP 2: Click "+ CREATE SECRET" button
        SELECTOR: button:has-text("CREATE SECRET")
        WAIT FOR: Secret creation form

STEP 3: Configure secret
        NAME: GEMINI_API_KEY
        SECRET VALUE: AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y
        REGION: Automatic (default)
        
STEP 4: Click "CREATE SECRET" button
        SELECTOR: button:has-text("CREATE SECRET")
        WAIT FOR: Secret created confirmation

STEP 5: Grant access to service account
        CLICK: On the newly created secret
        WAIT FOR: Secret details page
        
        CLICK: "PERMISSIONS" tab
        CLICK: "GRANT ACCESS" button
        
        NEW PRINCIPALS: firebase-app-hosting-compute@zentype-65eb3.iam.gserviceaccount.com
        ROLE: Secret Manager Secret Accessor
        
        CLICK: "Save"

VERIFY: Secret shows with correct permissions
```

---

## 🔌 PART 3: Firebase Extensions Setup

### 3.1 Install Delete User Data Extension (GDPR Compliance)
```
NOTE: This is typically done via Firebase CLI, but can be initiated from console

STEP 1: Navigate to Firebase Extensions
        URL: https://console.firebase.google.com/project/zentype-65eb3/extensions
        WAIT FOR: Extensions page to load

STEP 2: Click "Explore extensions" or browse extensions
        SELECTOR: Button or link to extension marketplace
        
STEP 3: Search for "Delete User Data"
        SEARCH: "delete user data"
        CLICK: On "Delete User Data" by Firebase
        
STEP 4: Click "Install" button
        SELECTOR: button:has-text("Install")
        WAIT FOR: Installation wizard

STEP 5: Configure extension
        CLOUD FIRESTORE PATHS: profiles/{UID},testResults/{UID},aiGeneratedTests/{UID}
        CLOUD STORAGE PATHS: (leave empty if not using storage for user data)
        REALTIME DATABASE PATHS: (leave empty)
        
STEP 6: Review and install
        CLICK: "Install extension"
        WAIT FOR: Installation complete (may take 2-3 minutes)

VERIFY: Extension shows as installed in Extensions list
```

---

## 🔗 PART 4: GitHub Repository Connection

### 4.1 Connect New GitHub Repository
```
STEP 1: Navigate to App Hosting
        URL: https://console.firebase.google.com/project/zentype-65eb3/apphosting
        
STEP 2: Find "zentype" backend
        CLICK: On backend card or settings
        
STEP 3: Navigate to source repository settings
        FIND: "Source repository" section
        CURRENT: imaginary-user-git-ZenType (old repo)
        
STEP 4: Change repository connection
        CLICK: "Manage" or "Edit" for source repository
        
STEP 5: Connect to new GitHub repository
        NOTE: May need to authorize Firebase to new GitHub account
        SELECT: New repository from new GitHub account
        BRANCH: master (or main)
        
STEP 6: Save configuration
        CLICK: Save/Confirm

VERIFY: Source repository shows new GitHub account/repo
```

---

## ✅ PART 5: Verification Steps

### 5.1 Verify Firebase Console Setup
```
CHECKLIST:
[ ] Authentication > Sign-in method > Email/Password = Enabled
[ ] Authentication > Sign-in method > Google = Enabled
[ ] Firestore Database > Created in europe-west4
[ ] Firestore Database > Rules = Published
[ ] Storage > Bucket active
[ ] App Hosting > Backend "zentype" active
[ ] App Hosting > Environment variables configured
[ ] Extensions > Delete User Data installed (if applicable)
```

### 5.2 Verify Google Cloud Console Setup
```
CHECKLIST:
[ ] APIs & Services > Cloud Firestore API = Enabled
[ ] APIs & Services > Identity Toolkit API = Enabled
[ ] APIs & Services > Firebase App Hosting API = Enabled
[ ] APIs & Services > Cloud Functions API = Enabled
[ ] APIs & Services > Cloud Build API = Enabled
[ ] APIs & Services > Cloud Run API = Enabled
[ ] APIs & Services > Secret Manager API = Enabled
[ ] APIs & Services > Generative Language API = Enabled
[ ] IAM > firebase-adminsdk service account has required roles
[ ] IAM > firebase-app-hosting-compute has required roles
[ ] Secret Manager > GEMINI_API_KEY secret exists
[ ] Secret Manager > GEMINI_API_KEY accessible by app hosting service account
```

---

## 🚨 Error Handling

### Common Issues and Solutions

**Issue: "Permission denied" when enabling APIs**
```
SOLUTION: Ensure logged-in account is project Owner
CHECK: IAM > Verify account has "Owner" role
```

**Issue: "Firestore database already exists"**
```
SOLUTION: Skip database creation step
VERIFY: Database location matches expected region
```

**Issue: "Secret already exists"**
```
SOLUTION: Update existing secret version instead
ACTION: Click secret > "+ NEW VERSION" > Enter new value
```

**Issue: "Service account not found"**
```
SOLUTION: Wait for Firebase to provision service accounts
ACTION: Refresh page after 2-3 minutes
```

---

## 📝 Notes for AI Agent

1. **Selector Flexibility**: If exact selector not found, try:
   - Text-based selectors: `text="Button Text"`
   - Aria labels: `[aria-label="Button"]`
   - Test IDs: `[data-testid="button"]`
   - Role-based: `[role="button"]`

2. **Wait States**: Always wait for:
   - Page loads (network idle)
   - Success notifications
   - UI transitions to complete

3. **Error Recovery**: If step fails:
   - Take screenshot
   - Log current URL and visible elements
   - Report to user for manual intervention

4. **Session Persistence**: 
   - Keep browser session alive
   - Don't navigate away during multi-step processes
   - Verify logged-in state before each major operation
