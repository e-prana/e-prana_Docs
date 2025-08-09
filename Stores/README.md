# Zustand Stores Documentation

This directory contains all Zustand stores for the e-Prana frontend application. Each store is designed to manage state for specific dashboard types and authentication.

## Store Structure

### 1. Auth Store (`authStore.js`)
Manages authentication state and actions.

**State:**
- `user`: Current user object
- `isLoading`: Loading state for auth operations
- `error`: Error message if any
- `isAuthenticated`: Boolean indicating if user is logged in
- `isCheckingAuth`: Boolean for initial auth check
- `data`: Additional user data

**Actions:**
- `signup(email, password, name)`: Register new user
- `login(email, password)`: Login user
- `logout()`: Logout user
- `verifyemail(code)`: Verify email with code
- `checkauth()`: Check current authentication status
- `sendResetLink(email)`: Send password reset link
- `resetPassword(token, password)`: Reset password with token

### 2. Developer Store (`developerStore.js`)
Manages state for the developer dashboard.

**State:**
- `hospitals[]`: Array of hospital objects
- `superAdmins[]`: Array of super admin objects
- `compounders[]`: Array of compounder objects
- `stats`: Object with system statistics
- `isLoading`: Loading state
- `error`: Error message

**Actions:**
- Hospital CRUD: `fetchHospitals()`, `addHospital()`, `updateHospital()`, `deleteHospital()`
- Super Admin CRUD: `fetchSuperAdmins()`, `addSuperAdmin()`, `updateSuperAdmin()`
- Compounder management: `fetchCompounders()`
- Statistics: `fetchStats()`
- Search utilities: `searchHospitals()`, `searchSuperAdmins()`

### 3. Super Admin Store (`superAdminStore.js`)
Manages state for the super admin dashboard.

**State:**
- `compounders[]`: Array of compounders under management
- `patients[]`: Array of patients
- `analytics`: Analytics data object
- `hospitalInfo`: Hospital information
- `isLoading`: Loading state
- `error`: Error message

**Actions:**
- Compounder CRUD: `fetchCompounders()`, `addCompounder()`, `updateCompounder()`, `deleteCompounder()`
- Patient CRUD: `fetchPatients()`, `addPatient()`, `updatePatient()`, `deletePatient()`
- Analytics: `fetchAnalytics()`
- Hospital info: `fetchHospitalInfo()`, `updateHospitalInfo()`
- Search utilities: `searchCompounders()`, `searchPatients()`

### 4. Compounder Store (`compounderStore.js`)
Manages state for the compounder dashboard.

**State:**
- `prescriptions[]`: Array of prescriptions to handle
- `patients[]`: Array of patients
- `medications[]`: Array of available medications
- `profile`: Compounder profile information
- `analytics`: Analytics data for compounder performance
- `isLoading`: Loading state
- `error`: Error message

**Actions:**
- Prescription management: `fetchPrescriptions()`, `updatePrescriptionStatus()`, `addPrescriptionNotes()`
- Patient management: `fetchPatients()`, `getPatientHistory()`
- Medication management: `fetchMedications()`, `searchMedications()`, `checkMedicationAvailability()`
- Profile management: `fetchProfile()`, `updateProfile()`
- Analytics: `fetchAnalytics()`
- Search utilities: `searchPrescriptions()`, `searchPatients()`

## Usage Examples

### Basic Usage

```jsx
import { useAuthStore, useDeveloperStore } from '../stores';

function LoginComponent() {
  const { login, isLoading, error } = useAuthStore();
  
  const handleLogin = async (email, password) => {
    try {
      await login(email, password);
    } catch (error) {
      console.error('Login failed:', error);
    }
  };
  
  return (
    <div>
      {error && <div className="error">{error}</div>}
      {isLoading && <div>Loading...</div>}
      {/* Login form */}
    </div>
  );
}
```

### Developer Dashboard Usage

```jsx
import { useDeveloperStore } from '../stores';
import { useEffect } from 'react';

function HospitalsPage() {
  const { 
    hospitals, 
    isLoading, 
    error, 
    fetchHospitals, 
    addHospital,
    searchHospitals 
  } = useDeveloperStore();
  
  useEffect(() => {
    fetchHospitals();
  }, [fetchHospitals]);
  
  const handleAddHospital = async (hospitalData) => {
    try {
      await addHospital(hospitalData);
    } catch (error) {
      console.error('Failed to add hospital:', error);
    }
  };
  
  return (
    <div>
      {isLoading && <div>Loading hospitals...</div>}
      {error && <div className="error">{error}</div>}
      {hospitals.map(hospital => (
        <div key={hospital.id}>{hospital.name}</div>
      ))}
    </div>
  );
}
```

### Super Admin Dashboard Usage

```jsx
import { useSuperAdminStore } from '../stores';
import { useEffect } from 'react';

function CompoundersPage() {
  const { 
    compounders, 
    isLoading, 
    fetchCompounders, 
    addCompounder 
  } = useSuperAdminStore();
  
  useEffect(() => {
    fetchCompounders();
  }, [fetchCompounders]);
  
  return (
    <div>
      {isLoading && <div>Loading compounders...</div>}
      {compounders.map(compounder => (
        <div key={compounder.id}>{compounder.name}</div>
      ))}
    </div>
  );
}
```

### Compounder Dashboard Usage

```jsx
import { useCompounderStore } from '../stores';
import { useEffect } from 'react';

function PrescriptionsPage() {
  const { 
    prescriptions, 
    isLoading, 
    fetchPrescriptions, 
    updatePrescriptionStatus,
    getPendingPrescriptions 
  } = useCompounderStore();
  
  useEffect(() => {
    fetchPrescriptions();
  }, [fetchPrescriptions]);
  
  const pendingPrescriptions = getPendingPrescriptions();
  
  const handleStatusUpdate = async (prescriptionId, status) => {
    try {
      await updatePrescriptionStatus(prescriptionId, status);
    } catch (error) {
      console.error('Failed to update status:', error);
    }
  };
  
  return (
    <div>
      <h2>Pending Prescriptions: {pendingPrescriptions.length}</h2>
      {prescriptions.map(prescription => (
        <div key={prescription.id}>
          {prescription.patientName} - {prescription.medicationName}
          <button onClick={() => handleStatusUpdate(prescription.id, 'Completed')}>
            Mark Complete
          </button>
        </div>
      ))}
    </div>
  );
}
```

## Error Handling

All stores include error handling. Errors are stored in the `error` state and can be cleared using `clearError()`:

```jsx
const { error, clearError } = useAuthStore();

useEffect(() => {
  if (error) {
    // Show error notification
    console.error(error);
    // Clear error after showing
    setTimeout(() => clearError(), 5000);
  }
}, [error, clearError]);
```

## Data Initialization

Each dashboard store includes an initialization method to load all required data:

```jsx
// In your dashboard component
useEffect(() => {
  initializeDeveloperData(); // or initializeSuperAdminData(), initializeCompounderData()
}, []);
```

## API Configuration

All stores are configured to work with both development and production environments:
- Development: `http://localhost:5000/api/[store-type]`
- Production: `/api/[store-type]`

Cookies are enabled for authentication across all requests.

## Best Practices

1. **Use selectors**: Only subscribe to the data you need
2. **Error handling**: Always handle errors appropriately
3. **Loading states**: Show loading indicators during async operations
4. **Clear errors**: Clear errors after displaying them to users
5. **Initialize data**: Call initialization methods in dashboard components
6. **Search functionality**: Use provided search utilities for better performance
