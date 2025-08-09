# Store Integration Guide

This guide shows how to use the updated stores with your Postman API collection.

## 🔧 Setup

The stores have been updated to work with your backend API at `http://localhost:8080` and use JWT token authentication as specified in your Postman collection.

### Key Changes Made:

1. **Base URL**: Updated from `localhost:5000` to `localhost:8080`
2. **Authentication**: Changed from cookie-based to JWT token-based auth
3. **API Endpoints**: Aligned with your Postman collection structure
4. **Token Management**: Automatic token handling with localStorage

## 🚀 Usage Examples

### Authentication

```javascript
import { useAuthStore } from './stores';

const LoginComponent = () => {
  const { login, isLoading, error, user } = useAuthStore();
  
  const handleLogin = async () => {
    try {
      // Matches Postman login request
      const result = await login('username', 'password');
      console.log('Login successful:', result);
    } catch (error) {
      console.error('Login failed:', error);
    }
  };
  
  // Component JSX...
};
```

### Developer Dashboard

```javascript
import { useDeveloperStore } from './stores';

const DeveloperDashboard = () => {
  const { 
    fetchDashboard, 
    fetchAccounts, 
    addSuperAdmin, 
    dashboard, 
    accounts,
    isLoading 
  } = useDeveloperStore();
  
  useEffect(() => {
    // Initialize developer data
    fetchDashboard();
    fetchAccounts();
  }, []);
  
  const handleAddSuperAdmin = async (superAdminData) => {
    try {
      // Matches Postman "Add SuperAdmin" endpoint
      await addSuperAdmin({
        email: "saipraneethboni0904@gmail.com",
        phone: "9515339842",
        username: "praneeth_sa",
        password: "comp123456",
        role: "SUPER_ADMIN"
      });
    } catch (error) {
      console.error('Failed to add super admin:', error);
    }
  };
};
```

### API Configuration

The stores now use a centralized API configuration:

```javascript
import { API_CONFIG, apiClient, tokenUtils } from './stores';

// Direct API calls using the configured client
const customApiCall = async () => {
  try {
    const response = await apiClient.get('/api/custom-endpoint');
    return response.data;
  } catch (error) {
    console.error('API call failed:', error);
  }
};

// Token management
const currentUser = tokenUtils.getUser();
const currentToken = tokenUtils.getToken();
```

## 🔑 Authentication Flow

1. **Login**: User provides username/password
2. **Token Storage**: JWT token stored in localStorage
3. **Auto-inclusion**: Token automatically added to all API requests
4. **Token Refresh**: Invalid tokens trigger logout and cleanup

## 📋 Available Endpoints

Based on your Postman collection, the following endpoints are available:

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/register-developer` - Developer registration (Developer only)
- `GET /api/auth/me` - Get current user

### Account Management
- `GET /api/accounts` - Get all accounts
- `GET /api/accounts/:id` - Get account by ID

### Hospital Management
- `GET /api/hospitals` - Get all hospitals
- Hospital CRUD operations (to be implemented)

### Patient Management
- `GET /api/patients` - Get all patients
- Patient CRUD operations (to be implemented)

### Developer Tools
- `GET /api/developers/dashboard` - Developer dashboard
- `POST /api/developers/super-admins` - Add super admin

## 🛠 Environment Variables

The stores automatically detect the environment and use:

- **Development**: `http://localhost:8080`
- **Production**: Relative URLs

## 🔒 Role-Based Access

```javascript
import { USER_ROLES, getCurrentUserRole } from './stores';

const currentRole = getCurrentUserRole();

if (currentRole === USER_ROLES.DEVELOPER) {
  // Developer-specific logic
} else if (currentRole === USER_ROLES.SUPER_ADMIN) {
  // Super Admin-specific logic
}
```

## 🐛 Error Handling

All stores include comprehensive error handling:

```javascript
const { error, clearError } = useAuthStore();

useEffect(() => {
  if (error) {
    // Display error to user
    toast.error(error);
    // Clear error after displaying
    clearError();
  }
}, [error, clearError]);
```

## 🔄 State Management

Each store provides:
- **Loading states**: `isLoading`
- **Error states**: `error`
- **Data**: Relevant data for the store
- **Actions**: Functions to interact with the API
- **Utilities**: Helper functions for filtering, searching, etc.

## 🧪 Testing with Postman

You can test the integration by:

1. Using the provided login credentials from Postman
2. Checking token storage in browser localStorage
3. Verifying API calls match Postman collection endpoints

## 📝 Notes

- All stores use the same axios instance with interceptors
- Tokens are automatically managed
- Error responses trigger appropriate UI updates
- The API configuration can be easily modified for different environments
