# Authentication & Session Management — AssetLink

This document details the user authentication lifecycle, Supabase Auth integration, session state management, and profile hydration in AssetLink.

---

## 1. Authentication Engine Overview

AssetLink relies on **Supabase Auth** for identity management. Authentication states are handled globally using React Context in `dashboard/src/lib/AuthContext.jsx`.

### Supported Authentication Methods
1. **Email & Password Authentication**: Standard email and password sign-up / sign-in.
2. **OAuth Provider Integration**: Google OAuth sign-in capability.
3. **Password Recovery**: Secure password reset flow via magic link email tokens.

---

## 2. Authentication Lifecycle & Flow

```
   ┌────────────────────────────────────────────────────────┐
   │                  App Initialization                    │
   │           supabase.auth.getSession() in AuthContext     │
   └───────────────────────────┬────────────────────────────┘
                               │
                               ▼
                   Is session present?
                   ├── NO ──► currentUser = null ──► Redirect to /login
                   │
                   └── YES
                        │
                        ▼
            Set initial temp state: { role: 'loading' }
                        │
                        ▼
            Hydrate user profile from 'profiles' table
                        │
                        ├─ Profile status === 'rejected'
                        │   └── Sign Out ──► Redirect to /login
                        │
                        ├─ Profile role missing/null
                        │   └── Redirect to /role-selection
                        │
                        ├─ Profile status === 'pending' (and not admin/principal)
                        │   └── Render Pending Approval Notice
                        │
                        └── Profile status === 'approved'
                            └── Render Role Dashboard
```

---

## 3. Implementation Details

### 3.1 Auth Provider Context (`AuthContext.jsx`)
The `AuthProvider` wraps the entire application (`App.jsx`), providing the following context properties:

- `user` / `currentUser`: Hydrated user object containing auth data and DB profile attributes (`id`, `email`, `role`, `status`, `full_name`, `avatar_url`).
- `isAuthenticated`: Boolean indicating active valid session.
- `isLoadingAuth`: Boolean indicating whether session or profile hydration is in progress.
- `logout()`: Function triggering `supabase.auth.signOut()` and clearing local user state.
- `refreshProfile()`: Asynchronous function to force refetch profile data from Supabase.

### 3.2 User Profile Hydration (`buildUser`)
When a user authenticates, `buildUser(supabaseUser)` queries the `profiles` table:

```javascript
const { data: profile, error } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', supabaseUser.id)
    .single();
```

- **Avatar Sync**: If OAuth metadata supplies `avatar_url`, `AuthContext` asynchronously updates `profiles.avatar_url` in the background.

### 3.3 Auth Event Listener (`onAuthStateChange`)
The auth provider listens for state events (`SIGNED_IN`, `SIGNED_OUT`, `PASSWORD_RECOVERY`, `TOKEN_REFRESHED`):

```javascript
supabase.auth.onAuthStateChange(async (event, session) => {
    if (event === 'PASSWORD_RECOVERY') {
        window.location.assign('/reset-password');
        return;
    }
    // Update user state...
});
```

---

## 4. Auth Pages Inventory

- **`Login.jsx` (`/login`)**: Handles email/password authentication, error display, and redirect to role dashboard upon success.
- **`Register.jsx` (`/register`)**: Captures user registration details (Email, Password, Full Name, School, Employee ID) and inserts a initial record in `profiles`.
- **`RoleSelection.jsx` (`/role-selection`)**: Mandatory onboarding step for new users to select their functional role (`Teacher`, `Principal`, `Maintenance`).
- **`ResetPassword.jsx` (`/reset-password`)**: Handles password updates following email reset tokens.
