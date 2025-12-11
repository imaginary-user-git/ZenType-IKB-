# Firebase Account Migration - Step-by-Step Guide

**Feature:** Firebase & Google Cloud Account Migration  
**Document:** Execution Guide for AI Agent  
**Created:** December 3, 2025  
**Last Updated:** December 3, 2025  
**Status:** 📋 READY FOR EXECUTION

---

## 🎯 Mission Overview

Migrate ZenType from `solotype-23c1f` (inaccessible) to `zentype-65eb3` (new account).

### Key Credentials (NEW)
```
Project ID:          zentype-65eb3
API Key:             AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc
Auth Domain:         zentype-65eb3.firebaseapp.com
Storage Bucket:      zentype-65eb3.firebasestorage.app
Messaging Sender ID: 882644740092
App ID:              1:882644740092:web:b53afb066dd2c4d9a43479
Measurement ID:      G-EPEB3T44XL
Gemini API Key:      AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y
Region:              europe-west4
```

---

## 📋 Execution Order

Execute phases in order. Do NOT skip phases. Mark each step complete.

---

## 🔧 PHASE 1: Update Configuration Files

### Step 1.1: Update .firebaserc
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\.firebaserc`

**Change FROM:**
```json
{
  "projects": {
    "default": "solotype-23c1f"
  },
  "targets": {},
  "etags": {}
}
```

**Change TO:**
```json
{
  "projects": {
    "default": "zentype-65eb3"
  },
  "targets": {},
  "etags": {}
}
```

---

### Step 1.2: Update apphosting.yaml
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\apphosting.yaml`

**Replace ALL environment variable values:**

```yaml
# Settings for Backend (on Cloud Run).
runConfig:
  minInstances: 0

# Environment variables and secrets.
env:
  # Firebase Configuration - NEW PROJECT
  - variable: NEXT_PUBLIC_FIREBASE_API_KEY
    value: AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc
  - variable: NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN
    value: zentype-65eb3.firebaseapp.com
  - variable: NEXT_PUBLIC_FIREBASE_PROJECT_ID
    value: zentype-65eb3
  - variable: NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET
    value: zentype-65eb3.firebasestorage.app
  - variable: NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID
    value: "882644740092"
  - variable: NEXT_PUBLIC_FIREBASE_APP_ID
    value: 1:882644740092:web:b53afb066dd2c4d9a43479

  # Gemini API Key - Secret Reference
  - variable: GEMINI_API_KEY
    secret: GEMINI_API_KEY
```

---

### Step 1.3: Update lib/firebase/client.ts
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\lib\firebase\client.ts`

**Update the fallback config values:**

```typescript
// lib/firebase/client.ts

import { initializeApp, getApps, getApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import { getFunctions } from 'firebase/functions';

const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY || "AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc",
  authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN || "zentype-65eb3.firebaseapp.com",
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID || "zentype-65eb3",
  storageBucket: process.env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET || "zentype-65eb3.firebasestorage.app",
  messagingSenderId: process.env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID || "882644740092",
  appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID || "1:882644740092:web:b53afb066dd2c4d9a43479",
  measurementId: process.env.NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID || "G-EPEB3T44XL",
};

// Initialize Firebase
const app = !getApps().length ? initializeApp(firebaseConfig) : getApp();

const auth = getAuth(app);
const db = getFirestore(app);
const functions = getFunctions(app, 'europe-west4');

export { app, auth, db, functions };
```

---

### Step 1.4: Update lib/firebase-admin.ts
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\lib\firebase-admin.ts`

**Update the fallback projectId references:**

Find all occurrences of `"solotype-23c1f"` and replace with `"zentype-65eb3"`:
- Line ~19: `projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID || "zentype-65eb3",`
- Line ~49: `projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID || "zentype-65eb3",`
- Line ~54: `projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID || "zentype-65eb3",`
- Line ~68: `projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID || "zentype-65eb3",`

---

### Step 1.5: Update functions/src/config.ts
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\functions\src\config.ts`

**Update the fallback Gemini API key:**

```typescript
// Export environment variables
export const GEMINI_API_KEY = process.env.GEMINI_API_KEY || 
  process.env.GOOGLE_GENAI_API_KEY || 
  'AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y';
```

---

### Step 1.6: Create .env.local for Local Development
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\.env.local`

**Create new file with content:**

```env
# Firebase Configuration - NEW PROJECT (zentype-65eb3)
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=zentype-65eb3.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=zentype-65eb3
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=zentype-65eb3.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=882644740092
NEXT_PUBLIC_FIREBASE_APP_ID=1:882644740092:web:b53afb066dd2c4d9a43479
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=G-EPEB3T44XL

# Gemini API Key
GEMINI_API_KEY=AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y
NEXT_PUBLIC_GEMINI_API_KEY=AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y

# Firebase Admin SDK (for local development)
# Point to service account JSON file
FIREBASE_SERVICE_ACCOUNT_KEY=./zentype-65eb3-firebase-adminsdk-fbsvc-91b7b8d926.json

# Development Mode
NODE_ENV=development
```

---

### Step 1.7: Create functions/.env
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\functions\.env`

**Create new file with content:**

```env
# Gemini API Key for Cloud Functions
GEMINI_API_KEY=AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y
GOOGLE_GENAI_API_KEY=AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y
```

---

### Step 1.8: Update firebase.json (if needed)
**File:** `c:\Users\jayma\Documents\GitHub\ZenType\firebase.json`

**Check and update backendId if different:**

```json
{
  "functions": [
    {
      "source": "functions",
      "codebase": "default",
      "ignore": [
        "node_modules",
        ".git",
        "firebase-debug.log",
        "firebase-debug.*.log",
        "*.local"
      ],
      "predeploy": [
        "npm --prefix \"$RESOURCE_DIR\" run build"
      ]
    }
  ],
  "firestore": {
    "rules": "firestore.rules"
  },
  "hosting": {
    "public": "out",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  },
  "apphosting": {
    "backendId": "zentype",
    "rootDir": "/",
    "ignore": [
      "node_modules",
      ".git",
      "firebase-debug.log",
      "firebase-debug.*.log",
      "functions"
    ]
  }
}
```

---

### Step 1.9: Update utility scripts (if still needed)

#### generate-premade-tests.js
Find and replace Firebase config:
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc",
  authDomain: "zentype-65eb3.firebaseapp.com",
  projectId: "zentype-65eb3",
  storageBucket: "zentype-65eb3.firebasestorage.app",
  messagingSenderId: "882644740092",
  appId: "1:882644740092:web:b53afb066dd2c4d9a43479"
};
```

#### recreate-firestore-collections.js
Same Firebase config update as above.

---

## 🌐 PHASE 2: Firebase Console Setup (Manual/Playwright)

After code changes, use Playwright automation or manual steps from `migration.playwright.md`:

1. ✅ Enable Authentication (Email/Password + Google)
2. ✅ Create Firestore Database (europe-west4, production mode)
3. ✅ Deploy Firestore security rules
4. ✅ Enable Firebase Storage
5. ✅ Configure App Hosting environment variables
6. ✅ Set up GEMINI_API_KEY in Secret Manager

---

## ☁️ PHASE 3: Google Cloud Console Setup (Manual/Playwright)

Use Playwright automation or manual steps from `migration.playwright.md`:

1. ✅ Enable all required APIs (10 APIs listed)
2. ✅ Configure IAM permissions for service accounts
3. ✅ Create and configure GEMINI_API_KEY secret

---

## 🧪 PHASE 4: Local Testing

### Step 4.1: Install Dependencies
```powershell
cd c:\Users\jayma\Documents\GitHub\ZenType
npm install
```

### Step 4.2: Start Dev Server (Port 3000 ONLY!)
```powershell
npm run dev
# Server should start on http://localhost:3000
```

### Step 4.3: Run Test Checklist
Use `migration.verification.md` Phase 4 checklist:
- [ ] Homepage loads
- [ ] Authentication works
- [ ] Firestore reads/writes work
- [ ] AI generation works

### Step 4.4: Build Test
```powershell
npm run build
# Should complete without errors
```

---

## 🚀 PHASE 5: Production Deployment

### Step 5.1: Commit Changes
```powershell
git add .
git commit -m "chore: migrate to new Firebase project zentype-65eb3"
```

### Step 5.2: Push to GitHub
```powershell
git push origin master
```

### Step 5.3: Monitor Deployment
- Check Firebase Console > App Hosting > Rollouts
- Verify build succeeds
- Test production URL

---

## 🔌 PHASE 6: Post-Migration Tasks

### Step 6.1: Populate Firestore Data
Run the premade tests generator:
```powershell
node generate-premade-tests.js
```

### Step 6.2: Set Up First Admin User
After creating a user account, set admin claim via Firebase CLI or Admin SDK.

### Step 6.3: Install Firebase Extensions (Optional)
```powershell
firebase ext:install firebase/delete-user-data --project=zentype-65eb3
```

---

## 📝 Files Modified Summary

| File | Action | Purpose |
|------|--------|---------|
| .firebaserc | MODIFY | Change project ID |
| apphosting.yaml | MODIFY | Update all env vars |
| lib/firebase/client.ts | MODIFY | Update fallback config |
| lib/firebase-admin.ts | MODIFY | Update fallback projectId |
| functions/src/config.ts | MODIFY | Update fallback API key |
| .env.local | CREATE | Local dev environment |
| functions/.env | CREATE | Functions environment |
| firebase.json | VERIFY | Check backendId |
| generate-premade-tests.js | MODIFY | Update Firebase config |
| recreate-firestore-collections.js | MODIFY | Update Firebase config |

---

## ⚠️ Important Reminders

1. **Port 3000 Only**: All testing on localhost:3000
2. **No App Changes**: Only configuration/credential changes
3. **Preserve Features**: All functionality must work after migration
4. **Secure Secrets**: Never commit API keys to Git
5. **Test Thoroughly**: Complete verification checklist before deploying

---

## 🆘 If Something Goes Wrong

1. **Rollback Code**: `git checkout .` to revert file changes
2. **Check Errors**: See `migration.errors.md` for troubleshooting
3. **Verify Console**: Check Firebase/GCP console for issues
4. **Ask User**: If <99% certain, stop and ask

---

## ✅ Migration Complete When

- [ ] All config files updated
- [ ] Firebase Console fully configured
- [ ] Google Cloud APIs enabled
- [ ] Local development works
- [ ] Build succeeds
- [ ] Production deployment successful
- [ ] All features functional
- [ ] Documentation updated
