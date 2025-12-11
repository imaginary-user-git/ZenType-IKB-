# Firebase Account Migration - Error Tracking

**Feature:** Firebase & Google Cloud Account Migration  
**Document:** Error Tracking & Resolution Log  
**Created:** December 3, 2025  
**Last Updated:** December 3, 2025  
**Status:** 📋 READY FOR USE

---

## 📋 Error Log Format

Each error entry should include:
- **Error ID:** Unique identifier (ERR-XXX)
- **Date/Time:** When error occurred
- **Phase:** Which migration phase
- **Error Message:** Exact error text
- **Context:** What was being done
- **Root Cause:** Why it happened
- **Resolution:** How it was fixed
- **Lessons Learned:** Prevention for future

---

## 🚨 Critical Testing Reminders

### ⚠️ Port 3000 Only Rule
- **All testing MUST be on port 3000**
- **Command:** `npm run dev` (defaults to 3000)
- **URL:** http://localhost:3000
- **NEVER create additional dev server sessions**
- **If port 3000 is busy:** Stop existing process, don't use another port

### Check If Dev Server Running
```powershell
# Windows PowerShell - Check if port 3000 is in use
Get-NetTCPConnection -LocalPort 3000 -ErrorAction SilentlyContinue

# If running, navigate to existing browser tab
# If not running, start with: npm run dev
```

---

## 📝 Error Log Entries

### Template Entry
```
### ERR-XXX: [Error Title]

**Date/Time:** YYYY-MM-DD HH:MM
**Phase:** [0-8]
**Severity:** 🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low

**Error Message:**
```
[Exact error message here]
```

**Context:**
[What was being done when error occurred]

**Root Cause:**
[Why the error happened]

**Resolution:**
[Steps taken to fix]

**Lessons Learned:**
[How to prevent in future]

**Status:** ⬜ Open / 🔄 In Progress / ✅ Resolved / ❌ Won't Fix
```

---

## 🔴 Critical Errors (Service Breaking)

_No entries yet - add critical errors here as they occur_

---

## 🟠 High Priority Errors (Feature Breaking)

_No entries yet - add high priority errors here as they occur_

---

## 🟡 Medium Priority Errors (Degraded Experience)

_No entries yet - add medium priority errors here as they occur_

---

## 🟢 Low Priority Errors (Minor Issues)

_No entries yet - add low priority errors here as they occur_

---

## 📚 Known Issues & Workarounds

### Firebase CLI Issues

#### Issue: Firebase login session expired
```
Error: "Authentication Error: Your credentials are no longer valid"

Workaround:
1. Run: firebase logout
2. Run: firebase login
3. Complete browser authentication
4. Verify: firebase projects:list
```

#### Issue: Firebase CLI can't find project
```
Error: "Project 'zentype-65eb3' is not a Firebase project"

Workaround:
1. Verify project exists in Firebase Console
2. Run: firebase use zentype-65eb3
3. If fails, check: firebase projects:list
4. May need to accept project invite in console
```

### Google Cloud API Issues

#### Issue: API not enabled
```
Error: "API [api-name] has not been used in project before or it is disabled"

Workaround:
1. Go to: https://console.cloud.google.com/apis/library?project=zentype-65eb3
2. Search for the API
3. Click "Enable"
4. Wait 2-3 minutes for propagation
```

#### Issue: Insufficient permissions
```
Error: "PERMISSION_DENIED: The caller does not have permission"

Workaround:
1. Go to: IAM & Admin in Google Cloud Console
2. Find the service account in question
3. Click "Edit" (pencil icon)
4. Add required role
5. Save and wait 5 minutes
```

### Firestore Issues

#### Issue: Firestore rules deny access
```
Error: "Missing or insufficient permissions"

Debug Steps:
1. Check user is authenticated (Firebase Auth)
2. Verify rules in Firestore Console
3. Check rule logic matches document structure
4. Test in Firestore Console "Rules Playground"
```

#### Issue: Firestore index required
```
Error: "The query requires an index"

Workaround:
1. Click the link in error message (auto-creates index)
2. OR manually create in Firestore Console > Indexes
3. Wait for index to build (can take 5-10 minutes)
```

### Secret Manager Issues

#### Issue: Secret not accessible
```
Error: "Permission denied on resource project [project-id]"

Workaround:
1. Go to Secret Manager in Google Cloud Console
2. Click on the secret
3. Go to "Permissions" tab
4. Add the service account with "Secret Manager Secret Accessor" role
```

#### Issue: Secret version not found
```
Error: "Secret version 'projects/.../secrets/.../versions/latest' not found"

Workaround:
1. Verify secret exists in Secret Manager
2. Check secret has at least one enabled version
3. If using specific version, verify version number
```

### Build Issues

#### Issue: Next.js build fails with module errors
```
Error: "Module not found: Can't resolve '@/lib/...' "

Workaround:
1. Check tsconfig.json paths configuration
2. Verify file exists at expected location
3. Run: npm install
4. Clear .next folder: rm -rf .next
5. Retry build: npm run build
```

#### Issue: TypeScript type errors on build
```
Error: "Type 'X' is not assignable to type 'Y'"

Workaround:
1. Check if types changed in dependency update
2. Verify imports match expected types
3. Add type assertion if confident about type
4. Update type definitions if schema changed
```

### Authentication Issues

#### Issue: Google Sign-In popup blocked
```
Error: Popup blocked or closed immediately

Workaround:
1. Add domain to Authorized Domains in Firebase Console
2. Ensure popup blockers aren't interfering
3. Try different browser
4. Check authDomain matches Firebase config
```

#### Issue: Auth state not persisting
```
Error: User logged out unexpectedly

Workaround:
1. Check browser allows cookies/localStorage
2. Verify Firebase config correct (especially authDomain)
3. Check for competing Auth instances
4. Clear browser cache and retry
```

### Deployment Issues

#### Issue: App Hosting build fails
```
Error: Build failed during deployment

Debug Steps:
1. Check App Hosting > Rollouts for error logs
2. Verify build works locally: npm run build
3. Check environment variables are set
4. Verify GitHub webhook is configured
```

#### Issue: App Hosting environment variables not loading
```
Error: "NEXT_PUBLIC_FIREBASE_* is undefined"

Workaround:
1. Verify variables in App Hosting Settings
2. Check variable names exactly match (case-sensitive)
3. Trigger new deployment after changes
4. Check for typos in apphosting.yaml
```

---

## 📊 Error Statistics

| Category | Count | Last Occurrence |
|----------|-------|-----------------|
| Firebase Auth | 0 | - |
| Firestore | 0 | - |
| Google Cloud APIs | 0 | - |
| Secret Manager | 0 | - |
| Build/Deploy | 0 | - |
| Other | 0 | - |

---

## 🔄 Resolution History

| Error ID | Date Resolved | Resolver | Time to Fix |
|----------|---------------|----------|-------------|
| - | - | - | - |

---

## 📌 Quick Fix Commands

### Reset Firebase CLI
```powershell
firebase logout
firebase login
firebase use zentype-65eb3
firebase projects:list
```

### Clear Next.js Cache
```powershell
Remove-Item -Recurse -Force .next
npm run build
```

### Check Port 3000
```powershell
Get-NetTCPConnection -LocalPort 3000 -ErrorAction SilentlyContinue
```

### Verify Environment Variables
```powershell
# In project root
Get-Content .env.local
# Should show all NEXT_PUBLIC_FIREBASE_* variables
```

### Test Firebase Connection
```powershell
firebase firestore:indexes --project zentype-65eb3
# Should list indexes without auth error
```

---

## 📝 Notes

_Add any additional notes or observations here during migration_
