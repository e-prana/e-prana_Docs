# Protected Routes Usage Examples

## Quick Implementation Guide

### 1. Basic App Setup

```jsx
// App.jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import { ProtectedRoute, PublicRoute, AuthGuard } from "./components";

function App() {
  return (
    <BrowserRouter>
      <AuthGuard>
        <Routes>
          {/* Public Routes */}
          <Route path="/" element={<PublicRoute><HomePage /></PublicRoute>} />
          <Route path="/login" element={<PublicRoute><Login /></PublicRoute>} />
          
          {/* Role-Based Protected Routes */}
          <Route path="/admin/*" element={
            <ProtectedRoute allowedRoles={['developer', 'superadmin']}>
              <AdminDashboard />
            </ProtectedRoute>
          } />
          
          <Route path="/dev/*" element={
            <ProtectedRoute allowedRoles={['developer']}>
              <DeveloperDashboard />
            </ProtectedRoute>
          } />
        </Routes>
      </AuthGuard>
    </BrowserRouter>
  );
}
```

### 2. Using RoleGuard in Components

```jsx
// DashboardComponent.jsx
import { RoleGuard } from '../components';

const Dashboard = () => {
  return (
    <div>
      <h1>Dashboard</h1>
      
      {/* Show different content based on roles */}
      <RoleGuard allowedRoles={['developer']}>
        <DeveloperTools />
      </RoleGuard>
      
      <RoleGuard 
        allowedRoles={['superadmin', 'developer']} 
        fallback={<div>You need admin access to see this.</div>}
      >
        <AdminPanel />
      </RoleGuard>
      
      {/* Content for all authenticated users */}
      <RoleGuard requireAuth={true}>
        <UserProfile />
      </RoleGuard>
    </div>
  );
};
```

### 3. Using the useRole Hook

```jsx
// AnyComponent.jsx
import { useRole } from '../hooks';

const MyComponent = () => {
  const { 
    userRole, 
    isDeveloper, 
    isSuperAdmin, 
    hasRole, 
    hasAnyRole 
  } = useRole();

  // Conditional logic based on roles
  if (isDeveloper) {
    return <DeveloperInterface />;
  }

  if (hasRole('superadmin')) {
    return <SuperAdminInterface />;
  }

  if (hasAnyRole(['compounder', 'patient'])) {
    return <StandardInterface />;
  }

  return <DefaultInterface />;
};
```

### 4. Navigation with Role Checks

```jsx
// Navigation.jsx
import { Link } from 'react-router-dom';
import { useRole } from '../hooks';

const Navigation = () => {
  const { isDeveloper, isSuperAdmin, isCompounder } = useRole();

  return (
    <nav>
      {isDeveloper && (
        <Link to="/dev/dashboard">Developer Dashboard</Link>
      )}
      
      {isSuperAdmin && (
        <Link to="/sa/dashboard">Super Admin Dashboard</Link>
      )}
      
      {isCompounder && (
        <Link to="/co/dashboard">Compounder Dashboard</Link>
      )}
    </nav>
  );
};
```

### 5. Handling Authentication State

```jsx
// LoginComponent.jsx
import { useAuthStore } from '../stores/authStore';
import { useNavigate } from 'react-router-dom';

const Login = () => {
  const { login, isLoading, error } = useAuthStore();
  const navigate = useNavigate();

  const handleLogin = async (credentials) => {
    try {
      await login(credentials.username, credentials.password);
      // Navigation will be handled automatically by PublicRoute
    } catch (error) {
      console.error('Login failed:', error);
    }
  };

  // ... rest of component
};
```

## Common Patterns

### 1. Route Structure

```
/                    → Landing page (public)
/login               → Login page (public only)
/dev/*               → Developer dashboard (developer only)
/sa/*                → Super admin dashboard (superadmin only)  
/co/*                → Compounder dashboard (compounder only)
/profile             → User profile (any authenticated user)
```

### 2. Error Boundaries

```jsx
// Add error boundaries for better error handling
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary fallback={<ErrorPage />}>
  <ProtectedRoute allowedRoles={['developer']}>
    <DeveloperDashboard />
  </ProtectedRoute>
</ErrorBoundary>
```

### 3. Loading States

```jsx
// Custom loading component
const LoadingSpinner = () => (
  <div className="flex items-center justify-center min-h-screen">
    <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-500"></div>
  </div>
);
```

## Testing the Implementation

1. **Test Authentication:**
   - Try accessing protected routes without logging in
   - Verify redirect to login page works

2. **Test Role-Based Access:**
   - Log in with different roles
   - Verify users can only access their designated dashboards
   - Test that wrong roles get redirected appropriately

3. **Test Navigation:**
   - Check that authenticated users can't access login page
   - Verify role-based dashboard redirects work correctly

4. **Test Token Expiry:**
   - Wait for token to expire or manually clear it
   - Verify automatic logout and redirect to login

## Troubleshooting

### Common Issues:

1. **"Cannot read properties of undefined" errors:**
   - Check that AuthGuard is wrapping your routes
   - Ensure auth store is properly initialized

2. **Infinite redirects:**
   - Verify PublicRoute and ProtectedRoute are used correctly
   - Check role detection logic matches your user object structure

3. **Routes not working:**
   - Ensure you're using nested routes properly with `/*` for parent routes
   - Check that all route paths are correctly defined

4. **Role detection not working:**
   - Verify your user object has the expected role properties
   - Check the role detection logic in `getUserRole` function
