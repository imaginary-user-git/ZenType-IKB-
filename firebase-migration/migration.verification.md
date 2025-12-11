# Firebase Account Migration - Verification Checklist

**Feature:** Firebase & Google Cloud Account Migration  
**Document:** Verification & Testing Checklist  
**Created:** December 3, 2025  
**Last Updated:** December 3, 2025  
**Status:** 📋 READY FOR VERIFICATION

---

## 📋 Checklist Structure

Each phase has:
- **Pre-requisites** - What must be done before this phase
- **Verification Steps** - What to check
- **Success Criteria** - What "done" looks like
- **Troubleshooting** - Common issues and fixes

---

## 🔧 PHASE 0: Pre-Migration Checks

### 0.1 Local Environment Ready
| # | Check | Status | Notes |
|---|-------|--------|-------|
| 0.1.1 | Node.js version ≥18 (`node --version`) | ⬜ | |
| 0.1.2 | npm or pnpm installed | ⬜ | |
| 0.1.3 | Git repository clean (`git status`) | ⬜ | Commit or stash changes |
| 0.1.4 | Firebase CLI installed (`firebase --version`) | ⬜ | |
| 0.1.5 | Firebase CLI logged in (`firebase login`) | ⬜ | Owner account |

### 0.2 Access Verified
| # | Check | Status | Notes |
|---|-------|--------|-------|
| 0.2.1 | Firebase Console access verified | ⬜ | https://console.firebase.google.com |
| 0.2.2 | Google Cloud Console access verified | ⬜ | https://console.cloud.google.com |
| 0.2.3 | New GitHub account ready (if changing) | ⬜ | |
| 0.2.4 | Service account JSON available | ⬜ | zentype-65eb3-firebase-adminsdk-*.json |

---

## 🔥 PHASE 1: Firebase Console Setup

### 1.1 Authentication Setup
| # | Verification | Status | Notes |
|---|--------------|--------|-------|
| 1.1.1 | Navigate to Authentication in Firebase Console | ⬜ | |
| 1.1.2 | Email/Password provider enabled | ⬜ | |
| 1.1.3 | Google Sign-In provider enabled | ⬜ | |
| 1.1.4 | Support email configured for Google Sign-In | ⬜ | |
| 1.1.5 | Authorized domains include project domains | ⬜ | |

### 1.2 Firestore Database Setup
| # | Verification | Status | Notes |
|---|--------------|--------|-------|
| 1.2.1 | Firestore database created | ⬜ | |
| 1.2.2 | Database mode: Production | ⬜ | |
| 1.2.3 | Database location: europe-west4 | ⬜ | Match App Hosting region |
| 1.2.4 | Security rules deployed | ⬜ | |
| 1.2.5 | Rules allow authenticated user access | ⬜ | Test with a test user |

### 1.3 Firebase Storage Setup
| # | Verification | Status | Notes |
|---|--------------|--------|-------|
| 1.3.1 | Storage bucket created | ⬜ | |
| 1.3.2 | Storage in production mode | ⬜ | |
| 1.3.3 | Storage rules deployed (if needed) | ⬜ | |

### 1.4 App Hosting Configuration
| # | Verification | Status | Notes |
|---|--------------|--------|-------|
| 1.4.1 | Backend "zentype" exists | ⬜ | |
| 1.4.2 | Region: europe-west4 | ⬜ | |
| 1.4.3 | GitHub repository connected | ⬜ | |
| 1.4.4 | Environment variables configured | ⬜ | See env var checklist below |

### 1.5 Environment Variables Checklist
| # | Variable | Expected Value | Status |
|---|----------|----------------|--------|
| 1.5.1 | NEXT_PUBLIC_FIREBASE_API_KEY | AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc | ⬜ |
| 1.5.2 | NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN | zentype-65eb3.firebaseapp.com | ⬜ |
| 1.5.3 | NEXT_PUBLIC_FIREBASE_PROJECT_ID | zentype-65eb3 | ⬜ |
| 1.5.4 | NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET | zentype-65eb3.firebasestorage.app | ⬜ |
| 1.5.5 | NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID | 882644740092 | ⬜ |
| 1.5.6 | NEXT_PUBLIC_FIREBASE_APP_ID | 1:882644740092:web:b53afb066dd2c4d9a43479 | ⬜ |
| 1.5.7 | GEMINI_API_KEY | (secret reference) | ⬜ |

---

## ☁️ PHASE 2: Google Cloud Console Setup

### 2.1 Required APIs Enabled
| # | API Name | Status | Notes |
|---|----------|--------|-------|
| 2.1.1 | Cloud Firestore API | ⬜ | |
| 2.1.2 | Identity Toolkit API (Auth) | ⬜ | |
| 2.1.3 | Firebase App Hosting API | ⬜ | |
| 2.1.4 | Cloud Functions API | ⬜ | |
| 2.1.5 | Cloud Build API | ⬜ | |
| 2.1.6 | Cloud Run API | ⬜ | |
| 2.1.7 | Secret Manager API | ⬜ | |
| 2.1.8 | Generative Language API (Gemini) | ⬜ | |
| 2.1.9 | Cloud Logging API | ⬜ | |
| 2.1.10 | Cloud Storage API | ⬜ | |

### 2.2 IAM Service Account Permissions
| # | Service Account | Required Roles | Status |
|---|-----------------|----------------|--------|
| 2.2.1 | firebase-adminsdk-fbsvc@ | Cloud Functions Admin | ⬜ |
| 2.2.2 | firebase-adminsdk-fbsvc@ | Firebase Admin SDK Administrator | ⬜ |
| 2.2.3 | firebase-adminsdk-fbsvc@ | Firebase Authentication Admin | ⬜ |
| 2.2.4 | firebase-adminsdk-fbsvc@ | Firestore Service Agent | ⬜ |
| 2.2.5 | firebase-adminsdk-fbsvc@ | Service Account Token Creator | ⬜ |
| 2.2.6 | firebase-app-hosting-compute@ | Developer Connect Read Token Accessor | ⬜ |
| 2.2.7 | firebase-app-hosting-compute@ | Firebase Admin SDK Administrator | ⬜ |
| 2.2.8 | firebase-app-hosting-compute@ | Firebase App Hosting Compute Runner | ⬜ |
| 2.2.9 | firebase-app-hosting-compute@ | Secret Manager Secret Accessor | ⬜ |

### 2.3 Secret Manager Setup
| # | Secret | Status | Notes |
|---|--------|--------|-------|
| 2.3.1 | GEMINI_API_KEY secret created | ⬜ | |
| 2.3.2 | Secret value set correctly | ⬜ | AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y |
| 2.3.3 | App Hosting service account has accessor permission | ⬜ | |

---

## 📝 PHASE 3: Code Configuration Updates

### 3.1 Firebase Configuration Files
| # | File | Update Required | Status |
|---|------|-----------------|--------|
| 3.1.1 | .firebaserc | Change project to zentype-65eb3 | ⬜ |
| 3.1.2 | apphosting.yaml | Update all NEXT_PUBLIC_* values | ⬜ |
| 3.1.3 | firebase.json | Update backendId if needed | ⬜ |

### 3.2 Source Code Configuration
| # | File | Update Required | Status |
|---|------|-----------------|--------|
| 3.2.1 | lib/firebase/client.ts | Update fallback config values | ⬜ |
| 3.2.2 | lib/firebase-admin.ts | Update fallback projectId | ⬜ |
| 3.2.3 | functions/src/config.ts | Update fallback API key | ⬜ |

### 3.3 Local Environment Files
| # | File | Update Required | Status |
|---|------|-----------------|--------|
| 3.3.1 | .env.local (create) | Add all environment variables | ⬜ |
| 3.3.2 | functions/.env (create) | Add GEMINI_API_KEY | ⬜ |

---

## 🧪 PHASE 4: Local Development Testing

**⚠️ CRITICAL: All testing must be on port 3000**
- Command: `npm run dev`
- URL: http://localhost:3000
- NEVER create additional dev server sessions

### 4.1 Development Server
| # | Test | Expected Result | Status |
|---|------|-----------------|--------|
| 4.1.1 | `npm run dev` starts successfully | Server on port 3000 | ⬜ |
| 4.1.2 | No console errors on startup | Clean console | ⬜ |
| 4.1.3 | Homepage loads | / route works | ⬜ |
| 4.1.4 | No Firebase initialization errors | Check browser console | ⬜ |

### 4.2 Authentication Tests
| # | Test | Expected Result | Status |
|---|------|-----------------|--------|
| 4.2.1 | Sign up with email/password | New user created | ⬜ |
| 4.2.2 | Sign in with email/password | Login successful | ⬜ |
| 4.2.3 | Sign out | Logout successful | ⬜ |
| 4.2.4 | Sign in with Google | OAuth works | ⬜ |
| 4.2.5 | User profile created on first login | Profile in Firestore | ⬜ |

### 4.3 Firestore Tests
| # | Test | Expected Result | Status |
|---|------|-----------------|--------|
| 4.3.1 | User profile read works | Profile loads | ⬜ |
| 4.3.2 | User profile write works | Settings save | ⬜ |
| 4.3.3 | Test results write works | Complete a test | ⬜ |
| 4.3.4 | Test results read works | History loads | ⬜ |
| 4.3.5 | Pre-made tests read works | Practice tests load | ⬜ |

### 4.4 AI Test Generation Tests
| # | Test | Expected Result | Status |
|---|------|-----------------|--------|
| 4.4.1 | Gemini API responds | No API key errors | ⬜ |
| 4.4.2 | AI test generation works | Test content generated | ⬜ |
| 4.4.3 | Generated test is playable | Can complete test | ⬜ |

### 4.5 Build Test
| # | Test | Expected Result | Status |
|---|------|-----------------|--------|
| 4.5.1 | `npm run build` succeeds | Build completes | ⬜ |
| 4.5.2 | No TypeScript errors | Clean build | ⬜ |
| 4.5.3 | No ESLint blocking errors | Warnings OK | ⬜ |

---

## 🚀 PHASE 5: Production Deployment

### 5.1 Pre-Deployment Checks
| # | Check | Status | Notes |
|---|-------|--------|-------|
| 5.1.1 | All local tests pass | ⬜ | |
| 5.1.2 | Git changes committed | ⬜ | |
| 5.1.3 | GitHub repository pushed | ⬜ | |
| 5.1.4 | Firebase CLI logged in | ⬜ | |

### 5.2 Deployment
| # | Action | Status | Notes |
|---|--------|--------|-------|
| 5.2.1 | Push to GitHub triggers build | ⬜ | App Hosting auto-deploy |
| 5.2.2 | OR manual: `firebase deploy` | ⬜ | If using CLI |
| 5.2.3 | Build succeeds in Firebase | ⬜ | Check App Hosting logs |
| 5.2.4 | Rollout completes | ⬜ | |

### 5.3 Production Verification
| # | Test | Expected Result | Status |
|---|------|-----------------|--------|
| 5.3.1 | Production URL loads | Site accessible | ⬜ |
| 5.3.2 | HTTPS certificate valid | Green lock | ⬜ |
| 5.3.3 | Homepage renders | Content visible | ⬜ |
| 5.3.4 | Authentication works | Login/logout | ⬜ |
| 5.3.5 | Practice tests work | Can complete test | ⬜ |
| 5.3.6 | AI generation works | Gemini responds | ⬜ |
| 5.3.7 | Test results save | Firestore writes | ⬜ |
| 5.3.8 | No console errors | Clean console | ⬜ |

---

## 🛡️ PHASE 6: Post-Migration Security

### 6.1 Cleanup Tasks
| # | Task | Status | Notes |
|---|------|--------|-------|
| 6.1.1 | Service account JSON secured | ⬜ | Not in git |
| 6.1.2 | .gitignore updated | ⬜ | Include *.json, .env* |
| 6.1.3 | Old credentials removed from docs | ⬜ | |
| 6.1.4 | API keys not exposed in client code | ⬜ | Check build output |

### 6.2 Documentation Updates
| # | Task | Status | Notes |
|---|------|--------|-------|
| 6.2.1 | Update MAIN.md with new project ID | ⬜ | |
| 6.2.2 | Update DEPLOYMENT_GUIDE.md | ⬜ | |
| 6.2.3 | Archive old project references | ⬜ | Keep for history |

---

## 🔌 PHASE 7: Optional - Firebase Extensions

### 7.1 Delete User Data Extension (GDPR)
| # | Check | Status | Notes |
|---|-------|--------|-------|
| 7.1.1 | Extension installed | ⬜ | firebase/delete-user-data |
| 7.1.2 | Firestore paths configured | ⬜ | profiles, testResults, etc. |
| 7.1.3 | Auto-discovery enabled | ⬜ | Depth: 5, fields: userId, uid |
| 7.1.4 | Test deletion works | ⬜ | Create test user, delete |

---

## 👑 PHASE 8: Admin Setup (After Migration)

### 8.1 First Admin User
| # | Task | Status | Notes |
|---|------|--------|-------|
| 8.1.1 | Create first user account | ⬜ | |
| 8.1.2 | Set admin custom claim via CLI | ⬜ | Firebase Admin SDK |
| 8.1.3 | Verify admin panel access | ⬜ | /admin route |
| 8.1.4 | Test admin functions | ⬜ | User management |

---

## 📊 Migration Summary

### Quick Status Overview

| Phase | Description | Status | Blocker |
|-------|-------------|--------|---------|
| 0 | Pre-Migration Checks | ⬜ | |
| 1 | Firebase Console Setup | ⬜ | |
| 2 | Google Cloud Setup | ⬜ | |
| 3 | Code Configuration | ⬜ | |
| 4 | Local Testing | ⬜ | |
| 5 | Production Deployment | ⬜ | |
| 6 | Post-Migration Security | ⬜ | |
| 7 | Firebase Extensions | ⬜ | Optional |
| 8 | Admin Setup | ⬜ | After migration |

### Legend
- ⬜ = Not started
- 🔄 = In progress
- ✅ = Completed
- ❌ = Failed (see troubleshooting)
- ⏭️ = Skipped (not applicable)

---

## 🔧 Troubleshooting Quick Reference

### Firebase Authentication Issues
```
Error: "auth/configuration-not-found"
Fix: Ensure Authentication is enabled and providers configured

Error: "auth/unauthorized-domain"
Fix: Add domain to Authorized Domains in Firebase Console > Authentication > Settings
```

### Firestore Issues
```
Error: "permission-denied"
Fix: Check Firestore security rules, ensure user is authenticated

Error: "7 PERMISSION_DENIED"
Fix: Verify service account has Firestore permissions
```

### Gemini API Issues
```
Error: "GEMINI_API_KEY is not defined"
Fix: Check Secret Manager and environment variable reference

Error: "API key not valid"
Fix: Verify API key in Secret Manager matches Gemini console
```

### Build Issues
```
Error: "Module not found"
Fix: Run `npm install` to update dependencies

Error: TypeScript errors
Fix: Check for missing types, update imports
```

---

## ✅ Final Sign-Off

| Approver | Date | Signature |
|----------|------|-----------|
| Developer | | |
| Tester | | |
| Project Owner | | |

**Migration Completed:** ⬜ YES / ⬜ NO

**Production URL:** ________________________

**Notes:**
_______________________________________
_______________________________________
