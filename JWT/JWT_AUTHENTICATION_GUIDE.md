# e-Prana JWT Authentication Setup

## Overview
The e-Prana backend now includes OAuth2 JWT authentication system integrated with your existing Account model and infrastructure.

## Key Features Added

### 1. Security Configuration
- **JWT Token-based authentication** using RSA keys
- **Role-based access control** (SUPER_ADMIN, COMPOUNDER, PATIENT)
- **CORS support** for frontend on `http://localhost:5173`
- **Stateless sessions** - no server-side session storage

### 2. Authentication Endpoints

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "your_username",
  "password": "your_password"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJSUzI1NiJ9...",
  "type": "Bearer",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "phone": "+1234567890",
    "role": "COMPOUNDER",
    "createdAt": "2025-01-01T10:00:00"
  }
}
```

#### Register
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "new_user",
  "email": "user@example.com",
  "phone": "+1234567890",
  "password": "secure_password",
  "role": "PATIENT"
}
```

#### Get Current User
```
GET /api/auth/me
Authorization: Bearer YOUR_JWT_TOKEN
```

### 3. Protected Endpoints

All your existing API endpoints are now protected:

- **Super Admin only**: `/api/compounders/**`
- **Super Admin & Compounder**: `/api/accounts/**`, `/api/hospitals/**`, `/api/patients/**`
- **Public**: `/api/auth/**`, `/swagger-ui/**`, `/api/quotas/status`

### 4. Using JWT Tokens

Once you get a token from login, include it in all API requests:

```
Authorization: Bearer YOUR_JWT_TOKEN
```

**Example cURL:**
```bash
curl -X GET http://localhost:8080/api/accounts \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9..."
```

### 5. Token Information

- **Expiry**: 24 hours
- **Algorithm**: RS256 (RSA with SHA-256)
- **Claims**: userId, role, email, scope
- **Issuer**: e-prana

## Frontend Integration

Your React/Vue frontend (on `localhost:5173`) can now:

1. **Login** → Store JWT token in localStorage/sessionStorage
2. **API Calls** → Include token in Authorization header
3. **Role-based UI** → Use role from token to show/hide features
4. **Auto-logout** → Handle 401 responses when token expires

### JavaScript Example:

```javascript
// Login
const response = await fetch('http://localhost:8080/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ username: 'user', password: 'pass' })
});
const { token, user } = await response.json();
localStorage.setItem('token', token);

// API Call with token
const accountsResponse = await fetch('http://localhost:8080/api/accounts', {
  headers: { 'Authorization': `Bearer ${localStorage.getItem('token')}` }
});
```

## Testing the System

### 1. Create a test account first:
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com", 
    "phone": "+1234567890",
    "password": "password123",
    "role": "COMPOUNDER"
  }'
```

### 2. Login to get token:
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "password123"}'
```

### 3. Use token to access protected endpoint:
```bash
curl -X GET http://localhost:8080/api/accounts \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

## Security Notes

- Passwords are hashed using BCrypt
- JWT tokens are signed with RSA private key
- Tokens contain user role for authorization
- CORS is configured for your frontend domain
- All endpoints except auth are protected by default

## Development Notes

- RSA keys are stored in `src/main/resources/certs/`
- Token service can be extended for refresh tokens
- Role hierarchy can be customized in SecurityConfig
- Additional claims can be added to JWT tokens

The system is now ready for production use with your existing e-Prana application!
