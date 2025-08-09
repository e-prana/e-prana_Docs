# SuperAdmin Controller API Documentation

## Overview
The SuperAdmin controller provides comprehensive APIs for hospital administrators to manage their hospital's operations, including compounder management, patient oversight, analytics, and hospital information management.

## Base URL
```
/api/super-admin
```

## Authentication
All endpoints require authentication with `SUPER_ADMIN` role.
- **Security Requirement**: Bearer Token Authentication
- **Authorization**: `@PreAuthorize("hasRole('SUPER_ADMIN')")`

---

## API Endpoints

### 1. Super Admin Management

#### Create Super Admin
- **POST** `/api/super-admin`
- **Description**: Creates a new super admin with existing account
- **Request Body**: `CreateSuperAdminDto`
- **Response**: `SuperAdminResponseDto`

#### Create Super Admin with Account
- **POST** `/api/super-admin/with-account`
- **Description**: Creates both account and super admin in a single operation
- **Request Body**: `CreateSuperAdminWithAccountDto`
- **Response**: `SuperAdminResponseDto`

#### Get Super Admin by ID
- **GET** `/api/super-admin/{id}`
- **Parameters**: `id` (Path) - Super admin ID
- **Response**: `SuperAdminResponseDto`

#### Get All Super Admins
- **GET** `/api/super-admin`
- **Response**: `List<SuperAdminResponseDto>`

#### Update Super Admin
- **PUT** `/api/super-admin/{id}`
- **Parameters**: `id` (Path) - Super admin ID
- **Request Body**: `UpdateSuperAdminDto`
- **Response**: `SuperAdminResponseDto`

#### Delete Super Admin
- **DELETE** `/api/super-admin/{id}`
- **Parameters**: `id` (Path) - Super admin ID
- **Response**: Success message with timestamp

### 2. Compounder Management

#### Get Compounders
- **GET** `/api/super-admin/compounders`
- **Description**: Get all compounders for super admin's hospital
- **Response**: `List<CompounderResponseDto>`

#### Create Compounder
- **POST** `/api/super-admin/compounders`
- **Request Body**: `CreateCompounderDto`
- **Response**: `CompounderResponseDto`

#### Create Compounder with Account
- **POST** `/api/super-admin/compounders/with-account`
- **Request Body**: `CreateCompounderWithAccountDto`
- **Response**: `CompounderResponseDto`

#### Update Compounder
- **PUT** `/api/super-admin/compounders/{id}`
- **Parameters**: `id` (Path) - Compounder ID
- **Request Body**: `UpdateCompounderDto`
- **Response**: `CompounderResponseDto`

#### Delete Compounder
- **DELETE** `/api/super-admin/compounders/{id}`
- **Parameters**: `id` (Path) - Compounder ID
- **Response**: Success message

#### Search Compounders
- **GET** `/api/super-admin/compounders/search`
- **Parameters**: `keyword` (Query) - Search keyword
- **Response**: `List<CompounderResponseDto>`

### 3. Patient Management

#### Get Patients
- **GET** `/api/super-admin/patients`
- **Description**: Get all patients for super admin's hospital
- **Response**: `List<PatientResponseDto>`

#### Create Patient
- **POST** `/api/super-admin/patients`
- **Request Body**: `CreatePatientDto`
- **Response**: `PatientResponseDto`

#### Update Patient
- **PUT** `/api/super-admin/patients/{id}`
- **Parameters**: `id` (Path) - Patient ID
- **Request Body**: `UpdatePatientDto`
- **Response**: `PatientResponseDto`

#### Delete Patient
- **DELETE** `/api/super-admin/patients/{id}`
- **Parameters**: `id` (Path) - Patient ID
- **Response**: Success message

#### Search Patients
- **GET** `/api/super-admin/patients/search`
- **Parameters**: `keyword` (Query) - Search keyword
- **Response**: `List<PatientResponseDto>`

### 4. Hospital Information Management

#### Get Hospital Information
- **GET** `/api/super-admin/hospital-info`
- **Parameters**: `hospitalId` (Query) - Hospital ID
- **Response**: `HospitalResponseDto`

#### Update Hospital Information
- **PUT** `/api/super-admin/hospital-info/{hospitalId}`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Request Body**: `UpdateHospitalDto`
- **Response**: `HospitalResponseDto`

#### Get My Hospital
- **GET** `/api/super-admin/my-hospital`
- **Description**: Get hospital information for currently authenticated super admin
- **Response**: `HospitalResponseDto`

### 5. Analytics and Dashboard

#### Get Analytics
- **GET** `/api/super-admin/analytics`
- **Parameters**: `hospitalId` (Query, Optional) - Hospital ID for specific analytics
- **Response**: `SuperAdminAnalyticsDto`

#### Get Dashboard Summary
- **GET** `/api/super-admin/dashboard-summary`
- **Parameters**: `hospitalId` (Query, Optional) - Hospital ID
- **Response**: `DashboardSummaryDto`

#### Get Hospital Analytics
- **GET** `/api/super-admin/hospital/{hospitalId}/analytics`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Response**: `HospitalAnalyticsDto`

#### Get Counts Summary
- **GET** `/api/super-admin/counts`
- **Parameters**: `hospitalId` (Query, Optional) - Hospital ID
- **Response**: `Map<String, Long>` - Various count statistics

#### Get Hospital Summary
- **GET** `/api/super-admin/hospital/{hospitalId}/summary`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Response**: Summary information including counts and hospital details

### 6. Hospital-Specific Queries

#### Get Compounders by Hospital
- **GET** `/api/super-admin/hospital/{hospitalId}/compounders`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Response**: `List<CompounderResponseDto>`

#### Get Patients by Hospital
- **GET** `/api/super-admin/hospital/{hospitalId}/patients`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Response**: `List<PatientResponseDto>`

#### Get Super Admins by Hospital
- **GET** `/api/super-admin/hospital/{hospitalId}/super-admins`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Response**: `List<SuperAdminResponseDto>`

#### Get Hospital Counts
- **GET** `/api/super-admin/hospital/{hospitalId}/counts`
- **Parameters**: `hospitalId` (Path) - Hospital ID
- **Response**: `Map<String, Long>` - Hospital-specific counts

### 7. Search and Activity

#### Search Super Admins
- **GET** `/api/super-admin/search`
- **Parameters**: `keyword` (Query) - Search keyword
- **Response**: `List<SuperAdminResponseDto>`

#### Get Activity Logs
- **GET** `/api/super-admin/activity-logs`
- **Parameters**: 
  - `hospitalId` (Query, Optional) - Hospital ID
  - `limit` (Query, Default: 20) - Number of activities to return
- **Response**: `List<ActivityDto>`

---

## Data Transfer Objects (DTOs)

### SuperAdminDto Classes
- `CreateSuperAdminDto`: Hospital ID, Full name, Account ID
- `CreateSuperAdminWithAccountDto`: Hospital ID, Full name, Email, Phone, Username, Password
- `UpdateSuperAdminDto`: Hospital ID (optional), Full name (optional), Account ID (optional)
- `SuperAdminResponseDto`: ID, Hospital ID, Full name, Account ID, timestamps, nested Hospital and Account objects

### AnalyticsDto Classes
- `SuperAdminAnalyticsDto`: Complete analytics with monthly stats and activities
- `DashboardSummaryDto`: Summary for dashboard display
- `HospitalAnalyticsDto`: Hospital-specific comprehensive analytics
- `MonthlyStatDto`: Monthly statistics data
- `ActivityDto`: Activity log entries

---

## Additional APIs Suggested Based on Frontend Requirements

### 1. Prescription Management (To be implemented)
```
GET    /api/super-admin/prescriptions
POST   /api/super-admin/prescriptions
GET    /api/super-admin/prescriptions/active
GET    /api/super-admin/prescriptions/hospital/{hospitalId}
```

### 2. Appointment Management (To be implemented)
```
GET    /api/super-admin/appointments
GET    /api/super-admin/appointments/pending
GET    /api/super-admin/appointments/hospital/{hospitalId}
PUT    /api/super-admin/appointments/{id}/approve
PUT    /api/super-admin/appointments/{id}/reschedule
```

### 3. Medication Reminder Management (To be implemented)
```
GET    /api/super-admin/reminders
GET    /api/super-admin/reminders/missed
POST   /api/super-admin/reminders/bulk-send
GET    /api/super-admin/reminders/stats
```

### 4. User Activity Tracking (To be implemented)
```
GET    /api/super-admin/user-logs
GET    /api/super-admin/compounder-logs
GET    /api/super-admin/patient-logs
GET    /api/super-admin/system-logs
```

### 5. Notification Management (To be implemented)
```
POST   /api/super-admin/notifications/send
GET    /api/super-admin/notifications/history
PUT    /api/super-admin/notifications/settings
```

### 6. Report Generation (To be implemented)
```
GET    /api/super-admin/reports/daily
GET    /api/super-admin/reports/weekly
GET    /api/super-admin/reports/monthly
GET    /api/super-admin/reports/custom
```

---

## Frontend Integration Notes

Based on your Zustand store, these APIs directly support:

### Frontend Store Methods → API Endpoints
- `fetchCompounders()` → `GET /api/super-admin/compounders`
- `addCompounder()` → `POST /api/super-admin/compounders`
- `updateCompounder()` → `PUT /api/super-admin/compounders/{id}`
- `deleteCompounder()` → `DELETE /api/super-admin/compounders/{id}`
- `fetchPatients()` → `GET /api/super-admin/patients`
- `addPatient()` → `POST /api/super-admin/patients`
- `updatePatient()` → `PUT /api/super-admin/patients/{id}`
- `deletePatient()` → `DELETE /api/super-admin/patients/{id}`
- `fetchAnalytics()` → `GET /api/super-admin/analytics`
- `fetchHospitalInfo()` → `GET /api/super-admin/hospital-info`
- `updateHospitalInfo()` → `PUT /api/super-admin/hospital-info/{hospitalId}`

### Search Functionality
- `searchCompounders()` → `GET /api/super-admin/compounders/search?keyword={term}`
- `searchPatients()` → `GET /api/super-admin/patients/search?keyword={term}`

---

## Implementation Status

### ✅ Implemented
- SuperAdmin CRUD operations
- Compounder management for Super Admin
- Patient management for Super Admin
- Analytics and dashboard endpoints
- Hospital information management
- Search functionality
- Count and summary endpoints

### 🚧 Partially Implemented
- Hospital context mapping (requires authentication integration)
- Activity logging (placeholder implementation)
- Complete analytics (basic structure in place)

### ❌ To Be Implemented
- Prescription management
- Appointment scheduling and management
- Medication reminder system
- User activity tracking
- Notification system
- Report generation
- Real-time updates and WebSocket integration

---

## Security Considerations

1. **Role-Based Access**: All endpoints are protected with `@PreAuthorize("hasRole('SUPER_ADMIN')")`
2. **Hospital Context**: Super admins should only access data from their assigned hospital
3. **Data Validation**: All DTOs use Jakarta validation annotations
4. **Error Handling**: Comprehensive error handling with appropriate HTTP status codes
5. **Audit Logging**: Should be implemented for all critical operations

---

## Next Steps for Full Implementation

1. **Authentication Integration**: Implement hospital context from authenticated user
2. **Prescription System**: Create Prescription entity, repository, service, and controller
3. **Appointment System**: Create Appointment entity and related components
4. **Reminder System**: Implement medication reminder scheduling and notifications
5. **Activity Tracking**: Implement comprehensive audit logging
6. **Real-time Features**: Add WebSocket support for real-time updates
7. **Batch Operations**: Add bulk operations for efficiency
8. **Advanced Analytics**: Implement complex analytics with historical data
9. **Export Functionality**: Add data export capabilities (CSV, PDF, Excel)
10. **Integration Testing**: Comprehensive API testing
