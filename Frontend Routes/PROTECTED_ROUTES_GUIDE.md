# Protected Routes Documentation

This documentation explains the protected routes implementation for the e-Prana frontend application.

## Overview

The protected routes system ensures that:
1. Only authenticated users can access protected dashboards
2. Users are redirected to appropriate dashboards based on their roles
3. Unauthorized access attempts are handled gracefully
4. Authentication state is properly managed across the application

## Components

### 1. AuthGuard (`src/components/AuthGuard.jsx`)

The main authentication guard that wraps the entire application to handle auth initialization.

**Features:**
- Initializes authentication state from localStorage
- Verifies tokens with the backend
- Shows loading screen during auth checks
- Must wrap the entire routing structure

**Usage:**
```jsx
<BrowserRouter>
  <AuthGuard>
    <Routes>
      {/* Your routes here */}
    </Routes>
  </AuthGuard>
</BrowserRouter>
```

### 2. ProtectedRoute (`src/components/ProtectedRoute.jsx`)

Protects routes that require authentication and specific roles.

**Props:**
- `children`: The component to render if access is granted
- `allowedRoles`: Array of roles that can access this route (e.g., `['developer', 'superadmin']`)
- `requireAuth`: Boolean indicating if authentication is required (default: true)

**Features:**
- Redirects unauthenticated users to `/login`
- Redirects users with wrong roles to their appropriate dashboard
- Handles authentication state checking
- Shows loading spinner during auth verification

**Usage:**
```jsx
<Route path="/dev/*" element={
  <ProtectedRoute allowedRoles={['developer']}>
    <Dev />
  </ProtectedRoute>
}>
```

### 3. PublicRoute (`src/components/PublicRoute.jsx`)

For routes that should only be accessible to non-authenticated users (like login page).

**Props:**
- `children`: The component to render if user is not authenticated
- `redirectPath`: Path to redirect authenticated users (default: '/')

**Features:**
- Redirects authenticated users to their role-based dashboard
- Shows loading screen during auth checks

**Usage:**
```jsx
<Route path="/login" element={
  <PublicRoute>
    <Login />
  </PublicRoute>
} />
```

### 4. RoleGuard (`src/components/RoleGuard.jsx`)

For conditional rendering based on user roles within components.

**Props:**
- `allowedRoles`: Array of roles that can see the content
- `children`: Content to show if user has required role
- `fallback`: Content to show if user doesn't have required role (default: null)
- `requireAuth`: Boolean indicating if authentication is required (default: true)

**Usage:**
```jsx
<RoleGuard allowedRoles={['developer', 'superadmin']} fallback={<div>Access Denied</div>}>
  <AdminPanel />
</RoleGuard>
```

## Hooks

### useRole (`src/hooks/useRole.js`)

Custom hook for role-based logic in components.

**Returns:**
- `userRole`: Current user's role string
- `hasRole(role)`: Function to check if user has specific role
- `hasAnyRole(roles)`: Function to check if user has any of the specified roles
- `isDeveloper`: Boolean for developer role
- `isSuperAdmin`: Boolean for superadmin role  
- `isCompounder`: Boolean for compounder role
- `isPatient`: Boolean for patient role
- `isAuthenticated`: Boolean for authentication status
- `user`: Current user object

**Usage:**
```jsx
const { isDeveloper, hasRole, userRole } = useRole();

if (isDeveloper) {
  // Developer-specific logic
}

if (hasRole('superadmin')) {
  // Superadmin-specific logic
}
```

## Role System

### Supported Roles
- `developer`: System developers with full access
- `superadmin`: Hospital administrators
- `compounder`: Pharmacy compounders
- `patient`: End users/patients

### Role Detection Logic
The system checks user object properties in this order:
1. `user.role`
2. `user.userType`
3. `user.type`
4. Inferred from boolean flags: `isDeveloper`, `isSuperAdmin`, `isCompounder`, `isPatient`
5. Inferred from ID fields: `developer_id`, `super_admin_id`, `compounder_id`, `patient_id`
6. Default fallback: `patient`

### Route Structure

```
/ (Public - Landing page)
/login (Public - Login page)

/dev/* (Developer only)
├── /dashboard
├── /hospitals
├── /superadmins
├── /requests
├── /settings
└── /hospitals/add

/sa/* (Super Admin only)
├── /dashboard
├── /compounder
├── /patients
├── /analytics
└── /setting

/co/* (Compounder only)
├── /dashboard
├── /patients
├── /prescriptions
├── /reminders
└── /appointments
```

## Authentication Flow

1. **App Initialization:**
   - `AuthGuard` initializes auth state from localStorage
   - If token exists, verifies with backend via `checkAuth()`
   - Shows loading screen during verification

2. **Route Access:**
   - `ProtectedRoute` checks authentication and role requirements
   - Unauthenticated users → redirected to `/login`
   - Wrong role → redirected to appropriate dashboard

3. **Login:**
   - User authenticates via `Login` component
   - Token and user data stored in localStorage
   - Auth store updated with user information
   - User redirected to role-based dashboard

4. **Dashboard Access:**
   - Each dashboard is wrapped with role-specific `ProtectedRoute`
   - Only users with correct role can access

## Error Handling

- **Token Expiry:** Automatic logout and redirect to login
- **Invalid Roles:** Redirect to appropriate dashboard
- **Network Errors:** Graceful fallback with error messages
- **Loading States:** Loading spinners during auth checks

## Security Features

- JWT token-based authentication
- Role-based access control (RBAC)
- Automatic token validation
- Secure logout (clears all auth data)
- Protected API endpoints via interceptors

## Best Practices

1. **Always wrap the app with AuthGuard**
2. **Use ProtectedRoute for authenticated pages**
3. **Use PublicRoute for login/signup pages**
4. **Use RoleGuard for conditional rendering**
5. **Use useRole hook for role-based logic**
6. **Handle loading and error states properly**
7. **Keep role detection logic consistent**

## Example Implementation

```jsx
// App.jsx
function App() {
  return (
    <BrowserRouter>
      <AuthGuard>
        <Routes>
          {/* Public Routes */}
          <Route path="/" element={<PublicRoute><Landpage /></PublicRoute>} />
          <Route path="/login" element={<PublicRoute><Login /></PublicRoute>} />
          
          {/* Protected Routes */}
          <Route path="/dev/*" element={
            <ProtectedRoute allowedRoles={['developer']}>
              <Dev />
            </ProtectedRoute>
          }>
            <Route path="dashboard" element={<DashBoard />} />
            {/* More nested routes */}
          </Route>
        </Routes>
      </AuthGuard>
    </BrowserRouter>
  );
}
```

## Troubleshooting

### Common Issues:

1. **Infinite Loading:** Check if `AuthGuard` is properly wrapping routes
2. **Role Detection:** Verify user object structure matches role detection logic
3. **Redirect Loops:** Ensure PublicRoute and ProtectedRoute configurations are correct
4. **Token Issues:** Check localStorage and API endpoint configurations
