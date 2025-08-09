# SuperAdmin API Testing Guide

## Overview
This guide helps you test the new SuperAdmin APIs using the provided Postman collections for the e-Prana hospital management system.

## Files Created
1. **e-Prana-SuperAdmin-APIs.postman_collection.json** - Comprehensive SuperAdmin API collection
2. **e-Prana-Backend-API-Updated.postman_collection.json** - Updated main collection with SuperAdmin features
3. **e-Prana-Development-Extended.postman_environment.json** - Extended environment with additional variables

## Setup Instructions

### 1. Import Collections and Environment
1. Open Postman
2. Import all three JSON files:
   - Main collection (Updated)
   - SuperAdmin-specific collection
   - Extended environment file
3. Select the "e-Prana Development (Extended)" environment

### 2. Initial Authentication
Execute these requests in order:

#### Step 1: Login as Developer
```
POST {{base_url}}/api/auth/login
{
  "username": "Deepak",
  "password": "dev123456"
}
```
- Stores `developer_token` in environment

#### Step 2: Login as SuperAdmin
```
POST {{base_url}}/api/auth/login
{
  "username": "praneeth_sa",
  "password": "comp123456"
}
```
- Stores `super_admin_token` in environment

#### Step 3: Get Hospital ID (if needed)
```
GET {{base_url}}/api/hospitals
Authorization: Bearer {{developer_token}}
```
- Updates `test_hospital_id` automatically

## API Testing Workflows

### 1. Analytics & Dashboard Testing
Test the dashboard and analytics functionality:

1. **Get SuperAdmin Analytics**
   ```
   GET {{base_url}}/api/super-admin/analytics?hospitalId={{test_hospital_id}}
   Authorization: Bearer {{super_admin_token}}
   ```

2. **Get Dashboard Summary**
   ```
   GET {{base_url}}/api/super-admin/dashboard-summary?hospitalId={{test_hospital_id}}
   Authorization: Bearer {{super_admin_token}}
   ```

3. **Get Counts**
   ```
   GET {{base_url}}/api/super-admin/counts?hospitalId={{test_hospital_id}}
   Authorization: Bearer {{super_admin_token}}
   ```

### 2. Compounder Management Testing
Test CRUD operations for compounders:

1. **Create Compounder**
   ```
   POST {{base_url}}/api/super-admin/compounders
   Authorization: Bearer {{super_admin_token}}
   {
     "hospitalId": {{test_hospital_id}},
     "fullname": "Dr. Test Compounder",
     "qualification": "PharmD",
     "experience": "5 years",
     "accountId": {{test_account_id}}
   }
   ```

2. **Get All Compounders**
   ```
   GET {{base_url}}/api/super-admin/compounders
   Authorization: Bearer {{super_admin_token}}
   ```

3. **Search Compounders**
   ```
   GET {{base_url}}/api/super-admin/compounders/search?keyword=pharmacy
   Authorization: Bearer {{super_admin_token}}
   ```

4. **Update Compounder**
   ```
   PUT {{base_url}}/api/super-admin/compounders/{{created_compounder_id}}
   Authorization: Bearer {{super_admin_token}}
   {
     "experience": "Updated experience details"
   }
   ```

### 3. Patient Management Testing
Test patient-related operations:

1. **Create Patient**
   ```
   POST {{base_url}}/api/super-admin/patients
   Authorization: Bearer {{super_admin_token}}
   {
     "hospitalId": {{test_hospital_id}},
     "fullname": "Test Patient",
     "dateOfBirth": "1985-06-15",
     "gender": "MALE",
     "address": "123 Test Street",
     "emergencyContact": "9876543210",
     "medicalHistory": "No significant history",
     "accountId": {{test_account_id}}
   }
   ```

2. **Get All Patients**
   ```
   GET {{base_url}}/api/super-admin/patients
   Authorization: Bearer {{super_admin_token}}
   ```

3. **Search Patients**
   ```
   GET {{base_url}}/api/super-admin/patients/search?keyword=test
   Authorization: Bearer {{super_admin_token}}
   ```

### 4. Hospital Information Testing
Test hospital-related endpoints:

1. **Get Hospital Info**
   ```
   GET {{base_url}}/api/super-admin/hospital-info?hospitalId={{test_hospital_id}}
   Authorization: Bearer {{super_admin_token}}
   ```

2. **Get Hospital-specific Analytics**
   ```
   GET {{base_url}}/api/super-admin/hospital/{{test_hospital_id}}/analytics
   Authorization: Bearer {{super_admin_token}}
   ```

## Environment Variables

### Automatic Variables (Set by Tests)
- `developer_token` - Developer JWT token
- `super_admin_token` - SuperAdmin JWT token  
- `created_compounder_id` - ID of last created compounder
- `created_patient_id` - ID of last created patient
- `test_hospital_id` - Hospital ID for testing

### Manual Variables (Update as needed)
- `base_url` - Backend server URL (default: http://localhost:8080)
- `test_account_id` - Account ID for linking entities
- `default_password` - Default password for test accounts

## Collection Structure

### Main Collection (Updated)
```
🔐 Authentication
🏥 SuperAdmin Management
  📊 Analytics & Dashboard
  👨‍⚕️ Compounder Management  
  👤 Patient Management
  🏥 Hospital Information
👥 Account Management
🏥 Hospital Management
👤 Patient Management
🔧 Developer Tools
🧪 Security Tests
🌐 Public Endpoints
```

### SuperAdmin-Specific Collection
```
🏥 SuperAdmin Management
👨‍⚕️ Compounder Management
👤 Patient Management
🏥 Hospital Information
📊 Analytics & Dashboard
🔍 Hospital-Specific Queries
👨‍⚕️ Compounder APIs (Direct)
🧪 Integration Tests
🔒 Security Tests
```

## Test Scenarios

### Scenario 1: Complete Dashboard Workflow
1. Login as SuperAdmin
2. Get Analytics
3. Get Dashboard Summary
4. Get Counts
5. Verify all data is consistent

### Scenario 2: Compounder Management Workflow
1. Create new compounder
2. Verify creation in list
3. Search for compounder
4. Update compounder details
5. Delete compounder

### Scenario 3: Patient Management Workflow
1. Create new patient
2. Verify creation in list
3. Search for patient
4. Update patient information

### Scenario 4: Security Testing
1. Test unauthorized access (no token)
2. Test invalid token
3. Test wrong role access
4. Test SuperAdmin-specific endpoints

## Expected API Responses

### Analytics Response
```json
{
  "totalCompounders": 15,
  "totalPatients": 142,
  "averagePatientsPerCompounder": 9.47,
  "monthlyStats": [
    {
      "month": "2024-12",
      "compounders": 15,
      "patients": 142,
      "appointments": 89
    }
  ],
  "recentActivities": [
    {
      "type": "PATIENT_CREATED",
      "description": "New patient registered: John Doe",
      "timestamp": "2024-12-15T10:30:00Z"
    }
  ],
  "lastUpdated": "2024-12-15T10:30:00Z"
}
```

### Dashboard Summary Response
```json
{
  "totalCompounders": 15,
  "totalPatients": 142,
  "recentActivities": [...],
  "timestamp": "2024-12-15T10:30:00Z"
}
```

### Counts Response
```json
{
  "compounders": 15,
  "patients": 142
}
```

## Troubleshooting

### Common Issues

1. **401 Unauthorized**
   - Check if token is valid
   - Re-login to refresh token
   - Verify Authorization header format

2. **403 Forbidden**
   - Check user role permissions
   - Ensure using correct token (SuperAdmin vs Developer)

3. **404 Not Found**
   - Verify endpoint URL
   - Check if server is running
   - Confirm API base path

4. **Environment Variables Not Set**
   - Check if login tests ran successfully
   - Manually set required variables
   - Verify environment selection in Postman

### Debug Tips
1. Enable Postman Console to see detailed logs
2. Check test results in Test Results tab
3. Verify environment variables are populated
4. Use the "Complete Workflow Test" for end-to-end validation

## Integration with Frontend

The APIs are designed to match your Zustand store methods:

- `fetchCompounders()` → GET `/api/super-admin/compounders`
- `addCompounder()` → POST `/api/super-admin/compounders`
- `fetchPatients()` → GET `/api/super-admin/patients`
- `fetchAnalytics()` → GET `/api/super-admin/analytics`
- `fetchCounts()` → GET `/api/super-admin/counts`

All endpoints return data in the exact format expected by your frontend application.

## Next Steps

1. Run the collections to validate all endpoints work
2. Test with your actual data
3. Integrate with your React/Next.js frontend
4. Add additional test cases as needed
5. Set up automated testing pipeline

---

**Note**: This testing setup provides comprehensive coverage of all SuperAdmin functionalities and follows the same patterns as your existing API collection for consistency.
