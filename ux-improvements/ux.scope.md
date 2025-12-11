# UX Improvements - Scope Definition

**Feature:** User Experience Improvements  
**Document:** Scope Definition  
**Created:** December 4, 2025  
**Last Updated:** December 4, 2025

---

## ✅ WHAT IS IN SCOPE

### Files CREATED (P1 Complete)

| File | Purpose | Status |
|------|---------|--------|
| `app/api/v1/user/audit-activity/route.ts` | API for signup/password change audit logging | ✅ Complete |

### Files MODIFIED (P1 Complete)

| File | Purpose | Changes | Status |
|------|---------|---------|--------|
| `lib/types/audit.ts` | Audit types | Added USER_SIGNED_UP, USER_PASSWORD_CHANGED, UCP_ACTIONS | ✅ Complete |
| `lib/admin-audit-logger.ts` | Audit logging utility | Updated logUserSelfAction() with dynamic category/severity | ✅ Complete |
| `app/api/v1/user/delete-account/route.ts` | User self-deletion API | Added audit log call before deletion | ✅ Complete |
| `app/signup/page.tsx` | Signup page | Added audit logging for email + Google signup | ✅ Complete |
| `app/admin/audit-log/page.tsx` | Audit log admin page | Added UCP Actions filter + GDPR filter | ✅ Complete |
| `app/terms-of-service/page.tsx` | Terms of Service | Added audit logging disclosure for non-repudiation | ✅ Complete |

### Files CREATED (P2 Complete)

| File | Purpose | Status |
|------|---------|--------|
| `app/forgot-password/page.tsx` | Password reset request form | ✅ Complete |

### Files MODIFIED (P2 Complete)

| File | Purpose | Changes | Status |
|------|---------|---------|--------|
| `app/login/page.tsx` | Login page | Added "Forgot Password?" link | ✅ Complete |

### Firebase Console (Optional)

| Task | Location | Status |
|------|----------|--------|
| Customize password reset email | Authentication → Templates | 🟡 Optional (uses Firebase default) |

---

## 🚫 WHAT IS NOT IN SCOPE

### Do NOT Modify

| File/Area | Reason |
|-----------|--------|
| `lib/firebase/client.ts` | Firebase config is finalized |
| `lib/firebase-admin.ts` | Admin SDK config is finalized |
| `functions/*` | Cloud Functions are deployed and working |
| `apphosting.yaml` | Environment variables are set |
| Core typing test logic | Out of scope for UX improvements |
| Subscription/payment logic | Separate feature |
| Admin user management APIs | Already working |

### Do NOT Change

- Firebase project settings
- Authentication providers configuration
- Firestore security rules
- Cloud Functions code
- GDPR Delete User Data extension

---

## ⚠️ CRITICAL AREAS

### HIGH RISK: Audit Log Integrity

**Files:** `lib/admin-audit-logger.ts`, `app/api/v1/user/delete-account/route.ts`

**Warning:** Audit logs must be created BEFORE user deletion. If created after, the user data will already be gone and context may be lost.

**Order of operations:**
1. Validate user authentication
2. Create audit log entry (with userId, email, timestamp)
3. Delete user from Firebase Auth
4. Extension deletes Firestore data automatically

### MEDIUM RISK: Password Reset Email

**Warning:** Email must be sent to the correct email address. Use Firebase Auth's built-in method which handles this securely.

---

## 🔗 INTERCONNECTED FEATURES

### Audit Logging System
- **Depends on:** `lib/admin-audit-logger.ts`
- **Used by:** Admin panel audit log page
- **Firestore collection:** `adminAuditLog`

### Firebase Authentication
- **Client SDK:** `lib/firebase/client.ts`
- **Admin SDK:** `lib/firebase-admin.ts`
- **Used for:** Password reset, user deletion

---

## 📁 FILES TO REFERENCE

### For Audit Logging
- `lib/admin-audit-logger.ts` - Existing audit logger
- `app/api/v1/admin/users/[uid]/delete/route.ts` - Example of admin-initiated deletion

### For Password Reset
- `app/login/page.tsx` - Login page UI pattern
- `app/signup/page.tsx` - Similar form pattern
- Firebase Auth docs: https://firebase.google.com/docs/auth/web/manage-users

### For Styling
- `components/ui/*` - Existing UI components
- `app/globals.css` - Global styles
- Tailwind classes used throughout

---

## 📋 Acceptance Criteria

### ✅ P1: Audit Log for Self-Deletion & UCP Actions - COMPLETE
- [x] New action type `USER_SELF_DELETED` added
- [x] New action type `USER_SIGNED_UP` added
- [x] New action type `USER_PASSWORD_CHANGED` added
- [x] New category `UCP_ACTIONS` added (User Control Panel)
- [x] Audit entry created before deletion
- [x] Audit entry created on account signup (email + Google)
- [x] Entry contains: userId, email, timestamp, IP, userAgent
- [x] Entry marked as UCP action for non-repudiation
- [x] Entry marked as GDPR compliance action (for deletion)
- [x] Visible in Admin → Audit Log
- [x] Entry persists after user data deleted
- [x] UCP Actions filter added to admin audit log page
- [x] GDPR Self-Deletions filter added to admin audit log page
- [x] Terms of Service updated with audit logging disclosure

### ✅ P2: Password Reset - COMPLETE
- [x] `/forgot-password` page accessible
- [x] Form accepts email input
- [x] Calls Firebase `sendPasswordResetEmail`
- [x] Shows success message after sending
- [x] Shows "Try another email" button after success
- [x] Security: Non-existent emails show success (prevents enumeration)
- [x] "Forgot Password?" link on login page
- [x] "Back to Login" link on forgot password page
- [ ] Email template customized with ZenType branding (Optional - uses Firebase default)

---

**Scope Version:** 1.2  
**Last Updated:** December 4, 2025
