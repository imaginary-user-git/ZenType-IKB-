# Firebase Account Migration - Scope Definition

**Feature:** Firebase & Google Cloud Account Migration  
**Version:** 1.0  
**Status:** 📋 PLANNING PHASE  
**Created:** December 3, 2025  
**Last Updated:** December 3, 2025  

---

## ⚠️ CRITICAL: 99% Certainty Rule Enforcement

Before ANY change, you MUST:
1. ✅ Read this scope file completely
2. ✅ Verify file is IN SCOPE (listed below)
3. ✅ Check PROTECTED AREAS (do not touch)
4. ✅ Review INTERCONNECTED FEATURES
5. ✅ Test locally on port 3000 ONLY before committing

**If <99% certain change is safe → STOP and ask user**

---

## 📋 Migration Overview

### What We're Doing
Migrating ZenType from the OLD Firebase/Google Cloud account (`solotype-23c1f`) to a NEW Firebase/Google Cloud account (`zentype-65eb3`) while:
- Preserving ALL existing application functionality
- Not changing any app features or behavior
- Only updating credentials and project references
- Setting up fresh infrastructure on the new account

### Old Account (DEPRECATED)
- **Project ID:** `solotype-23c1f`
- **API Key:** `AIzaSyAipHBANeyyXgq1n9h2G33PAwtuXkMRu-w`
- **Auth Domain:** `solotype-23c1f.firebaseapp.com`
- **Storage Bucket:** `solotype-23c1f.firebasestorage.app`
- **Messaging Sender ID:** `39439361072`
- **App ID:** `1:39439361072:web:27661c0d7e4e341a02b9f5`
- **Status:** ❌ Access Lost - No longer accessible

### New Account (TARGET)
- **Project ID:** `zentype-65eb3`
- **API Key:** `AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc`
- **Auth Domain:** `zentype-65eb3.firebaseapp.com`
- **Storage Bucket:** `zentype-65eb3.firebasestorage.app`
- **Messaging Sender ID:** `882644740092`
- **App ID:** `1:882644740092:web:b53afb066dd2c4d9a43479`
- **Measurement ID:** `G-EPEB3T44XL`
- **Gemini API Key:** `AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y`
- **Region:** `europe-west4` (per Firebase console)
- **Service Account:** `firebase-adminsdk-fbsvc@zentype-65eb3.iam.gserviceaccount.com`
- **Status:** ✅ Fresh account, ready for setup

---

## ✅ IN SCOPE - Safe to Modify

### Phase 1: Configuration Files (Credential Updates)

#### Files to MODIFY (Update credentials ONLY)
```
.firebaserc                           ✅ MODIFY - Change project reference
apphosting.yaml                       ✅ MODIFY - Update ALL environment variables
firebase.json                         ✅ MODIFY - Update backend ID if needed
lib/firebase/client.ts                ✅ MODIFY - Update fallback Firebase config
lib/firebase-admin.ts                 ✅ MODIFY - Update fallback project ID
functions/src/config.ts               ✅ MODIFY - Update fallback API key
generate-premade-tests.js             ✅ MODIFY - Update Firebase config (if still needed)
recreate-firestore-collections.js     ✅ MODIFY - Update Firebase config (if still needed)
```

#### Files to CREATE
```
.env.local                            ✅ CREATE - Local development environment variables
functions/.env                        ✅ CREATE - Functions local environment variables
docs/firebase-migration/              ✅ CREATE - This documentation folder
```

#### Files to DELETE (Old credentials)
```
zentype-65eb3-firebase-adminsdk-*.json  ⚠️ KEEP SECURE - Move to .gitignore after setup
```

### Phase 2: Firebase Console Setup (Manual/Playwright)

These require Firebase Console UI interactions:
- ✅ Enable Authentication providers (Email/Password, Google)
- ✅ Create Firestore Database (production mode, europe-west4)
- ✅ Deploy Firestore security rules
- ✅ Enable Firebase Storage
- ✅ Set up Firebase App Hosting backend
- ✅ Configure environment variables in App Hosting
- ✅ Set up GEMINI_API_KEY secret in Secret Manager

### Phase 3: Google Cloud Console Setup (Manual/Playwright)

These require Google Cloud Console UI interactions:
- ✅ Enable required APIs (see API list below)
- ✅ Configure IAM permissions for service accounts
- ✅ Set up Secret Manager secrets
- ✅ Configure Cloud Functions (if using)

### Phase 4: Firebase Extensions (Manual)

- ✅ Install `firebase/delete-user-data` extension for GDPR compliance

---

## ❌ NOT IN SCOPE - DO NOT TOUCH

### 🚫 Application Logic (PROTECTED)
These files contain core application logic - NO MODIFICATIONS:

```
app/**/*.tsx                      ❌ DO NOT MODIFY (except imports if paths change)
components/**/*.tsx               ❌ DO NOT MODIFY
context/AuthProvider.tsx          ❌ DO NOT MODIFY (uses client.ts correctly)
lib/firebase/firestore.ts         ❌ DO NOT MODIFY (uses client.ts correctly)
lib/types/database.ts             ❌ DO NOT MODIFY
lib/ai/genkit_functions.ts        ❌ DO NOT MODIFY (reads env vars correctly)
hooks/**/*                        ❌ DO NOT MODIFY
middleware.ts                     ❌ DO NOT MODIFY
```

### 🚫 Typing Engine (CRITICAL PATH)
```
components/dashboard/*            ❌ CRITICAL - Typing test UI
app/test/**/*                     ❌ CRITICAL - Test page
app/dashboard/**/*                ❌ CRITICAL - User dashboard
```

### 🚫 Admin Panel (CRITICAL)
```
app/admin/**/*                    ❌ DO NOT MODIFY
app/api/v1/admin/**/*             ❌ DO NOT MODIFY
lib/admin-middleware.ts           ❌ DO NOT MODIFY
lib/admin-audit-logger.ts         ❌ DO NOT MODIFY
```

### 🚫 API Routes (Logic Protected)
```
app/api/v1/**/*                   ❌ DO NOT MODIFY (they use imports correctly)
```

### 🚫 Documentation (Keep Existing)
```
docs/**/*.md                      ❌ DO NOT DELETE (may reference old project)
                                  ⚠️ Only UPDATE references if explicitly needed
```

---

## 🔄 What Changes vs What Stays

### ✅ CHANGES (Credential/Config Only)
| Item | Old Value | New Value |
|------|-----------|-----------|
| Project ID | `solotype-23c1f` | `zentype-65eb3` |
| API Key | `AIzaSyAipHBANeyyXgq1n9h2G33PAwtuXkMRu-w` | `AIzaSyDnfUYqlEWULKF-m5rpV-pHWJkHfLPTbQc` |
| Auth Domain | `solotype-23c1f.firebaseapp.com` | `zentype-65eb3.firebaseapp.com` |
| Storage Bucket | `solotype-23c1f.firebasestorage.app` | `zentype-65eb3.firebasestorage.app` |
| Messaging Sender ID | `39439361072` | `882644740092` |
| App ID | `1:39439361072:web:27661c0d7e4e341a02b9f5` | `1:882644740092:web:b53afb066dd2c4d9a43479` |
| Gemini API Key | (old key) | `AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y` |
| GitHub Repo | `imaginary-user-git/ZenType` | (new GitHub account - TBD) |
| Region | `europe-west4` | `europe-west4` (same) |

### ❌ NO CHANGES (Preserved)
| Item | Reason |
|------|--------|
| App name | ZenType - brand stays same |
| All UI components | No functional changes |
| Firestore schema | Same collections structure |
| API endpoints | Same routes and logic |
| Authentication flow | Same providers (Email, Google) |
| WPM calculation | MonkeyType formula unchanged |
| Theme/Font system | All settings preserved |
| Admin panel features | Full functionality preserved |
| GDPR compliance | Same implementation |

---

## 🛡️ Security Considerations

### Secrets to Configure
1. **GEMINI_API_KEY** - Store in Google Cloud Secret Manager
   - Value: `AIzaSyA4oJKfolJAZWyt2pHcp7naSAwQM3Rz88Y`
   - Access: Grant to Firebase App Hosting service account

2. **Service Account Key** - For local development only
   - File: `zentype-65eb3-firebase-adminsdk-fbsvc-91b7b8d926.json`
   - ⚠️ NEVER commit to Git (already in .gitignore pattern)

### .gitignore Verification
Ensure these patterns exist:
```
*.json  # Service account keys
.env
.env.local
.env.*.local
functions/.env
```

---

## 🧪 Testing Strategy

### All Testing on Port 3000 ONLY
- **Command:** `npm run dev` (starts on localhost:3000)
- **NEVER create additional dev server instances**
- **If already running:** Check existing session, don't restart

### Verification Checkpoints
1. **Local Build Test:** `npm run build` - must pass
2. **Authentication Test:** Login/logout with Email and Google
3. **Firestore Test:** Create profile, save test results
4. **AI Test Generation:** Verify Gemini API works
5. **Practice Tests:** Verify test content loads
6. **Admin Panel:** Verify admin access still works

---

## 📝 Rollback Plan

If migration fails:
1. **Code Rollback:** Git revert to pre-migration commit
2. **No Data Loss:** Fresh database means no data migration needed
3. **Documentation:** Keep old project references in docs as historical record

---

## ✅ Migration Completion Criteria

- [ ] All configuration files updated with new credentials
- [ ] Firebase Console fully configured
- [ ] Google Cloud APIs enabled and IAM configured
- [ ] Local development works (`npm run dev` on port 3000)
- [ ] Production build succeeds (`npm run build`)
- [ ] Authentication works (Email + Google)
- [ ] Firestore reads/writes work
- [ ] AI test generation works (Gemini API)
- [ ] Practice tests load from Firestore
- [ ] Firebase App Hosting deploys successfully
- [ ] Production site accessible
- [ ] No console errors in browser
- [ ] Admin panel accessible (after setting up admin user)

---

## 🔗 Related Documentation

- `migration.playwright.md` - Playwright automation steps
- `migration.verification.md` - Verification checklist
- `migration.errors.md` - Error tracking
- `migration.guide.md` - Step-by-step execution guide
