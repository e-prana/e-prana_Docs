# 🏥 E-Prana React Native Mobile App - Comprehensive Development Prompt

## 📋 **Project Overview**

Build a complete React Native mobile application for the E-Prana Hospital Management System that serves as the primary interface for **PATIENTS** to interact with their healthcare providers, manage appointments, track medications, and receive healthcare notifications.

### **🎯 Core Objectives**
- Create an intuitive, senior-friendly mobile app that accommodates users aged 18-80+
- Implement real-time medication reminders and appointment notifications
- Enable seamless patient-healthcare provider communication
- Support dynamic theming and multi-language functionality per hospital
- Ensure offline capability for critical features
- Provide comprehensive health tracking and adherence monitoring

---

## 🛠️ **Technology Stack & Dependencies**

### **Framework & Core**
```json
{
  "expo": "~53.0.20",
  "react": "19.0.0",
  "react-native": "0.79.5",
  "expo-router": "^5.1.4"
}
```

### **Essential Dependencies to Install**
```json
{
  "dependencies": {
    "@expo/vector-icons": "^14.0.0",
    "@react-native-async-storage/async-storage": "^2.1.0",
    "@react-native-community/datetimepicker": "^8.2.0",
    "@react-native-picker/picker": "^2.9.0",
    "axios": "^1.7.7",
    "expo": "~53.0.20",
    "expo-app-loading": "^2.1.1",
    "expo-constants": "~17.0.3",
    "expo-device": "~7.0.1",
    "expo-font": "~13.0.1",
    "expo-linear-gradient": "~14.0.1",
    "expo-linking": "~7.0.3",
    "expo-localization": "~16.0.0",
    "expo-notifications": "~0.30.1",
    "expo-permissions": "~15.0.0",
    "expo-router": "^5.1.4",
    "expo-secure-store": "~14.0.0",
    "expo-splash-screen": "~0.30.1",
    "expo-status-bar": "~2.2.3",
    "expo-system-ui": "~4.0.4",
    "i18n-js": "^4.4.3",
    "lottie-react-native": "^7.1.0",
    "moment": "^2.30.1",
    "nativewind": "^4.1.23",
    "react": "19.0.0",
    "react-native": "0.79.5",
    "react-native-calendars": "^1.1307.0",
    "react-native-chart-kit": "^6.12.0",
    "react-native-gesture-handler": "~2.22.1",
    "react-native-reanimated": "~4.4.2",
    "react-native-safe-area-context": "^5.5.2",
    "react-native-svg": "^16.8.2",
    "tailwindcss": "^3.4.17",
    "zustand": "^5.0.7"
  }
}
```

---

## 🏗️ **Application Architecture**

### **Directory Structure**
```
app/
├── (auth)/
│   ├── login.jsx
│   ├── register.jsx
│   ├── forgot-password.jsx
│   └── _layout.jsx
├── (tabs)/
│   ├── home.jsx
│   ├── appointments.jsx
│   ├── medications.jsx
│   ├── profile.jsx
│   ├── notifications.jsx
│   └── _layout.jsx
├── (modals)/
│   ├── appointment-booking.jsx
│   ├── medication-details.jsx
│   ├── emergency-contact.jsx
│   └── hospital-selector.jsx
├── onboarding/
│   ├── welcome.jsx
│   ├── hospital-selection.jsx
│   └── permissions.jsx
├── _layout.jsx
└── index.jsx

components/
├── ui/
│   ├── Button.jsx
│   ├── Card.jsx
│   ├── Input.jsx
│   ├── Modal.jsx
│   ├── LoadingSpinner.jsx
│   ├── ProgressBar.jsx
│   ├── SeniorFriendlyText.jsx
│   └── AccessibilityWrapper.jsx
├── forms/
│   ├── LoginForm.jsx
│   ├── AppointmentBookingForm.jsx
│   ├── ProfileUpdateForm.jsx
│   └── EmergencyContactForm.jsx
├── cards/
│   ├── MedicationCard.jsx
│   ├── AppointmentCard.jsx
│   ├── ReminderCard.jsx
│   └── HealthStatsCard.jsx
├── navigation/
│   ├── TabBar.jsx
│   └── HeaderBar.jsx
└── notifications/
    ├── PushNotificationHandler.jsx
    ├── AlarmScheduler.jsx
    └── NotificationCenter.jsx

stores/
├── authStore.js
├── userStore.js
├── hospitalStore.js
├── appointmentStore.js
├── medicationStore.js
├── notificationStore.js
├── themeStore.js
└── languageStore.js

services/
├── api/
│   ├── authService.js
│   ├── patientService.js
│   ├── appointmentService.js
│   ├── medicationService.js
│   ├── hospitalService.js
│   └── notificationService.js
├── storage/
│   ├── secureStorage.js
│   └── asyncStorage.js
├── notifications/
│   ├── pushNotifications.js
│   ├── localNotifications.js
│   └── alarmScheduler.js
└── utils/
    ├── dateUtils.js
    ├── validationUtils.js
    ├── accessibilityUtils.js
    └── healthCalculations.js

utils/
├── constants/
│   ├── api.js
│   ├── colors.js
│   ├── fonts.js
│   ├── images.js
│   └── translations.js
├── hooks/
│   ├── useAuth.js
│   ├── useNotifications.js
│   ├── useTheme.js
│   ├── useLanguage.js
│   └── useAccessibility.js
└── helpers/
    ├── formatters.js
    ├── validators.js
    └── permissions.js

assets/
├── images/
├── icons/
├── fonts/
├── animations/
└── sounds/
    ├── medication-alert.mp3
    ├── appointment-reminder.mp3
    └── emergency-alarm.mp3
```

---

## 🎨 **UI/UX Design Principles**

### **Senior-Friendly Design Guidelines**

#### **Typography & Readability**
```javascript
// Senior-friendly text sizes
const fontSizes = {
  tiny: 14,      // For secondary info
  small: 16,     // For body text
  medium: 18,    // For primary content
  large: 22,     // For headings
  xlarge: 26,    // For main titles
  huge: 32,      // For emergency/critical info
};

// High contrast color ratios (WCAG AAA compliance)
const colors = {
  text: {
    primary: '#1A1A1A',     // 4.5:1 contrast ratio minimum
    secondary: '#4A4A4A',   // For less important text
    disabled: '#999999',    // For inactive elements
    error: '#D32F2F',       // For error messages
    success: '#2E7D32',     // For success messages
  }
};
```

#### **Touch Targets & Spacing**
```javascript
// Minimum 44px touch targets for senior accessibility
const touchTargets = {
  minimum: 44,        // iOS/Android accessibility guidelines
  comfortable: 56,    // Recommended for seniors
  large: 72,         // For primary actions
};

// Generous spacing for easy navigation
const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
  xxl: 48,          // Extra space for senior-friendly design
};
```

#### **Component Design Patterns**
```jsx
// Example: Senior-friendly button component
const SeniorButton = ({ 
  title, 
  onPress, 
  variant = 'primary',
  size = 'large',
  icon,
  disabled = false 
}) => {
  return (
    <TouchableOpacity
      style={[
        styles.button,
        styles[variant],
        styles[size],
        disabled && styles.disabled
      ]}
      onPress={onPress}
      disabled={disabled}
      accessibilityRole="button"
      accessibilityLabel={title}
      accessibilityHint="Tap to perform action"
    >
      {icon && <Icon name={icon} size={24} style={styles.icon} />}
      <Text style={[styles.buttonText, styles[`${variant}Text`]]}>
        {title}
      </Text>
    </TouchableOpacity>
  );
};
```

---

## 🔐 **Authentication & Security**

### **Authentication Flow**
```jsx
// AuthStore using Zustand
const useAuthStore = create((set, get) => ({
  user: null,
  isAuthenticated: false,
  hospital: null,
  theme: null,
  language: null,
  
  // Login with hospital-specific theming
  login: async (credentials) => {
    try {
      const response = await authService.login(credentials);
      const { user, token, hospital } = response.data;
      
      // Store secure token
      await SecureStore.setItemAsync('authToken', token);
      
      // Apply hospital theme and language
      set({ 
        user, 
        isAuthenticated: true, 
        hospital: hospital,
        theme: hospital.theme,
        language: hospital.language 
      });
      
      // Initialize notifications for this user
      await notificationService.registerForPushNotifications(user.id);
      
      return { success: true };
    } catch (error) {
      return { success: false, error: error.message };
    }
  },
  
  logout: async () => {
    await SecureStore.deleteItemAsync('authToken');
    await notificationService.unregisterPushNotifications();
    set({ user: null, isAuthenticated: false, hospital: null });
  },
}));
```

---

## 🏥 **Hospital-Specific Theming System**

### **Dynamic Theme Implementation**
```jsx
// ThemeStore with hospital-specific themes
const useThemeStore = create((set, get) => ({
  currentTheme: null,
  defaultTheme: {
    primary: '#2563EB',
    secondary: '#10B981',
    accent: '#F59E0B',
    background: '#F8FAFC',
    surface: '#FFFFFF',
    error: '#DC2626',
    success: '#059669',
    warning: '#D97706',
  },
  
  applyHospitalTheme: (hospital) => {
    if (hospital?.theme) {
      const hospitalTheme = {
        primary: hospital.theme.primaryColor,
        secondary: hospital.theme.secondaryColor,
        accent: hospital.theme.accentColor,
        // ... apply hospital-specific colors
      };
      set({ currentTheme: hospitalTheme });
      
      // Update NativeWind theme
      updateTailwindTheme(hospitalTheme);
    }
  },
  
  // Support for high contrast mode for seniors
  enableHighContrast: () => {
    const highContrastTheme = {
      primary: '#000000',
      secondary: '#FFFFFF',
      accent: '#FFD700',
      background: '#FFFFFF',
      surface: '#F5F5F5',
      text: '#000000',
    };
    set({ currentTheme: highContrastTheme });
  },
}));

// Theme Provider Component
const ThemeProvider = ({ children }) => {
  const { currentTheme, applyHospitalTheme } = useThemeStore();
  const { hospital } = useAuthStore();
  
  useEffect(() => {
    if (hospital) {
      applyHospitalTheme(hospital);
    }
  }, [hospital]);
  
  return (
    <ThemeContext.Provider value={currentTheme}>
      {children}
    </ThemeContext.Provider>
  );
};
```

---

## 🌍 **Multi-Language Support**

### **i18n Implementation**
```jsx
// Language Store
const useLanguageStore = create((set, get) => ({
  currentLanguage: 'en',
  availableLanguages: [],
  translations: {},
  
  setLanguage: async (languageCode) => {
    try {
      const translations = await loadTranslations(languageCode);
      set({ 
        currentLanguage: languageCode, 
        translations: translations 
      });
      
      // Store preference
      await AsyncStorage.setItem('selectedLanguage', languageCode);
      
      // Update moment locale for date formatting
      moment.locale(languageCode);
    } catch (error) {
      console.error('Failed to load language:', error);
    }
  },
  
  // Load hospital-specific language
  loadHospitalLanguage: (hospital) => {
    if (hospital?.language) {
      get().setLanguage(hospital.language.code);
    }
  },
}));

// Translation Hook
const useTranslation = () => {
  const { currentLanguage, translations } = useLanguageStore();
  
  const t = (key, params = {}) => {
    let translation = translations[key] || key;
    
    // Replace parameters in translation
    Object.keys(params).forEach(param => {
      translation = translation.replace(`{{${param}}}`, params[param]);
    });
    
    return translation;
  };
  
  return { t, currentLanguage };
};

// Language files structure
// translations/en.json
{
  "common": {
    "cancel": "Cancel",
    "save": "Save",
    "loading": "Loading...",
    "error": "Error occurred",
    "success": "Success"
  },
  "auth": {
    "login": "Login",
    "username": "Username",
    "password": "Password",
    "forgotPassword": "Forgot Password?",
    "loginError": "Invalid credentials"
  },
  "medications": {
    "takeMedicine": "Take Medicine",
    "timeToTakeMedicine": "Time to take {{medicineName}}",
    "medicationReminder": "Medication Reminder",
    "dosage": "Dosage: {{dose}}",
    "instructions": "Instructions: {{instruction}}"
  }
  // ... more translations
}
```

---

## 📱 **Core Features Implementation**

### **1. Home Dashboard**
```jsx
const HomeDashboard = () => {
  const { t } = useTranslation();
  const { user } = useAuthStore();
  const [todayMedications, setTodayMedications] = useState([]);
  const [upcomingAppointments, setUpcomingAppointments] = useState([]);
  
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView showsVerticalScrollIndicator={false}>
        {/* Welcome Header */}
        <View style={styles.header}>
          <SeniorFriendlyText size="large" weight="bold">
            {t('dashboard.welcome', { name: user?.fullname })}
          </SeniorFriendlyText>
          <SeniorFriendlyText size="medium" color="secondary">
            {moment().format('MMMM DD, YYYY')}
          </SeniorFriendlyText>
        </View>
        
        {/* Quick Actions */}
        <View style={styles.quickActions}>
          <QuickActionCard
            title={t('dashboard.bookAppointment')}
            icon="calendar-plus"
            onPress={() => router.push('/appointment-booking')}
          />
          <QuickActionCard
            title={t('dashboard.emergencyContact')}
            icon="phone"
            onPress={handleEmergencyCall}
            urgent
          />
        </View>
        
        {/* Today's Medications */}
        <MedicationSection
          title={t('dashboard.todayMedications')}
          medications={todayMedications}
          onMedicationPress={handleMedicationPress}
        />
        
        {/* Upcoming Appointments */}
        <AppointmentSection
          title={t('dashboard.upcomingAppointments')}
          appointments={upcomingAppointments}
          onAppointmentPress={handleAppointmentPress}
        />
        
        {/* Health Progress */}
        <HealthProgressCard />
      </ScrollView>
    </SafeAreaView>
  );
};
```

### **2. Medication Management**
```jsx
const MedicationScreen = () => {
  const { t } = useTranslation();
  const [medications, setMedications] = useState([]);
  const [todayLogs, setTodayLogs] = useState([]);
  
  const markMedicationTaken = async (medicineLogId) => {
    try {
      await medicationService.markTaken(medicineLogId);
      // Update local state
      updateMedicationStatus(medicineLogId, 'TAKEN');
      
      // Show success feedback
      showToast(t('medications.markedAsTaken'), 'success');
    } catch (error) {
      showToast(t('medications.errorMarkingTaken'), 'error');
    }
  };
  
  return (
    <View style={styles.container}>
      <SectionHeader title={t('medications.todayMedications')} />
      
      {/* Today's Medication Schedule */}
      <FlatList
        data={todayLogs}
        keyExtractor={(item) => item.id.toString()}
        renderItem={({ item }) => (
          <MedicationCard
            medication={item}
            onTakePress={() => markMedicationTaken(item.id)}
            onSkipPress={() => markMedicationSkipped(item.id)}
            onSnoozePress={() => snoozeMedication(item.id)}
          />
        )}
        showsVerticalScrollIndicator={false}
      />
      
      {/* Weekly Adherence Chart */}
      <AdherenceChart data={medicationAdherence} />
    </View>
  );
};
```

### **3. Appointment Booking System**
```jsx
const AppointmentBooking = () => {
  const { t } = useTranslation();
  const { user, hospital } = useAuthStore();
  const [selectedDoctor, setSelectedDoctor] = useState(null);
  const [selectedDate, setSelectedDate] = useState(new Date());
  const [availableSlots, setAvailableSlots] = useState([]);
  const [selectedSlot, setSelectedSlot] = useState(null);
  
  const bookAppointment = async () => {
    try {
      const appointmentData = {
        patientId: user.id,
        compounderId: selectedDoctor.id,
        hospitalSlotId: selectedSlot.id,
        date: selectedDate,
        time: selectedSlot.startTime,
        type: 'CONSULTATION',
        patientMessage: appointmentMessage,
      };
      
      const response = await appointmentService.bookSlot(appointmentData);
      
      if (response.success) {
        showToast(t('appointments.bookingSuccess'), 'success');
        router.back();
      }
    } catch (error) {
      showToast(t('appointments.bookingError'), 'error');
    }
  };
  
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView>
        {/* Doctor Selection */}
        <SectionHeader title={t('appointments.selectDoctor')} />
        <DoctorSelector
          doctors={hospital.compounders}
          selectedDoctor={selectedDoctor}
          onSelect={setSelectedDoctor}
        />
        
        {/* Date Selection */}
        <SectionHeader title={t('appointments.selectDate')} />
        <Calendar
          onDayPress={(day) => setSelectedDate(new Date(day.dateString))}
          minDate={moment().format('YYYY-MM-DD')}
          maxDate={moment().add(30, 'days').format('YYYY-MM-DD')}
          theme={calendarTheme}
        />
        
        {/* Time Slot Selection */}
        {selectedDoctor && selectedDate && (
          <>
            <SectionHeader title={t('appointments.selectTime')} />
            <TimeSlotGrid
              slots={availableSlots}
              selectedSlot={selectedSlot}
              onSelect={setSelectedSlot}
            />
          </>
        )}
        
        {/* Booking Button */}
        <SeniorButton
          title={t('appointments.confirmBooking')}
          onPress={bookAppointment}
          disabled={!selectedSlot}
          size="large"
        />
      </ScrollView>
    </SafeAreaView>
  );
};
```

---

## 🔔 **Advanced Notification System**

### **Push Notifications with Expo**
```jsx
// Push Notification Service
class PushNotificationService {
  static async initialize() {
    // Register for push notifications
    const { status } = await Notifications.requestPermissionsAsync();
    if (status !== 'granted') {
      throw new Error('Push notification permissions not granted');
    }
    
    // Get push token
    const token = (await Notifications.getExpoPushTokenAsync()).data;
    
    // Send token to backend
    await this.registerTokenWithBackend(token);
    
    // Configure notification behavior
    await Notifications.setNotificationHandler({
      handleNotification: async () => ({
        shouldShowAlert: true,
        shouldPlaySound: true,
        shouldSetBadge: true,
      }),
    });
    
    return token;
  }
  
  static async scheduleLocalNotification(notification) {
    return await Notifications.scheduleNotificationAsync({
      content: {
        title: notification.title,
        body: notification.message,
        data: notification.data,
        sound: notification.sound || 'default',
        priority: Notifications.AndroidNotificationPriority.HIGH,
      },
      trigger: notification.trigger,
    });
  }
  
  static async cancelNotification(notificationId) {
    await Notifications.cancelScheduledNotificationAsync(notificationId);
  }
}

// Medication Reminder Scheduler
const useMedicationReminders = () => {
  const scheduleReminder = async (medicine, reminder) => {
    // Schedule multiple notifications for persistent reminding
    const notifications = [];
    
    // Primary notification
    const primaryNotification = await PushNotificationService.scheduleLocalNotification({
      title: `💊 ${medicine.dose}`,
      message: `Time to take your ${medicine.dose}. ${medicine.instruction}`,
      trigger: {
        date: new Date(reminder.reminderDate + 'T' + reminder.reminderTime),
      },
      data: {
        type: 'MEDICATION',
        medicineId: medicine.id,
        reminderId: reminder.id,
        action: 'TAKE_MEDICINE',
      },
      sound: 'medication-alert.mp3',
    });
    
    // Follow-up notification (5 minutes later)
    const followUpNotification = await PushNotificationService.scheduleLocalNotification({
      title: `⏰ Medication Reminder`,
      message: `Don't forget: ${medicine.dose} is still pending`,
      trigger: {
        date: new Date(new Date(reminder.reminderDate + 'T' + reminder.reminderTime).getTime() + 5 * 60000),
      },
      data: {
        type: 'MEDICATION_FOLLOWUP',
        medicineId: medicine.id,
        reminderId: reminder.id,
      },
    });
    
    return { primaryNotification, followUpNotification };
  };
  
  return { scheduleReminder };
};

// Notification Handler Component
const NotificationHandler = () => {
  const responseListener = useRef();
  const notificationListener = useRef();
  
  useEffect(() => {
    // Handle notification received while app is open
    notificationListener.current = Notifications.addNotificationReceivedListener(
      (notification) => {
        const { data } = notification.request.content;
        handleNotificationReceived(data);
      }
    );
    
    // Handle notification tap
    responseListener.current = Notifications.addNotificationResponseReceivedListener(
      (response) => {
        const { data } = response.notification.request.content;
        handleNotificationTap(data);
      }
    );
    
    return () => {
      Notifications.removeNotificationSubscription(notificationListener.current);
      Notifications.removeNotificationSubscription(responseListener.current);
    };
  }, []);
  
  const handleNotificationTap = (data) => {
    switch (data.type) {
      case 'MEDICATION':
        router.push(`/medications/${data.medicineId}`);
        break;
      case 'APPOINTMENT':
        router.push(`/appointments/${data.appointmentId}`);
        break;
      default:
        router.push('/notifications');
    }
  };
  
  return null;
};
```

### **Alarm & Persistent Reminders**
```jsx
// Alarm Scheduler for Critical Medications
const AlarmScheduler = {
  scheduleAlarm: async (reminder) => {
    // For critical medications, use more aggressive notifications
    const alarmTime = new Date(reminder.reminderDate + 'T' + reminder.reminderTime);
    
    // Schedule multiple alarms at intervals
    const intervals = [0, 2, 5, 10, 15]; // minutes
    const scheduledAlarms = [];
    
    for (const interval of intervals) {
      const alarmDateTime = new Date(alarmTime.getTime() + interval * 60000);
      
      const alarm = await Notifications.scheduleNotificationAsync({
        content: {
          title: '🚨 URGENT: Take Your Medicine',
          body: `${reminder.medicine.dose} - This is important for your health!`,
          sound: 'emergency-alarm.mp3',
          priority: Notifications.AndroidNotificationPriority.MAX,
          sticky: true,
        },
        trigger: { date: alarmDateTime },
      });
      
      scheduledAlarms.push(alarm);
    }
    
    return scheduledAlarms;
  },
  
  cancelAlarms: async (alarmIds) => {
    for (const alarmId of alarmIds) {
      await Notifications.cancelScheduledNotificationAsync(alarmId);
    }
  },
};
```

---

## 🗄️ **Database Integration & API Services**

### **API Service Layer**
```jsx
// Base API Service
class ApiService {
  constructor() {
    this.baseURL = 'http://localhost:8080/api';
    this.token = null;
  }
  
  async setAuthToken(token) {
    this.token = token;
  }
  
  async request(method, endpoint, data = null) {
    const config = {
      method,
      url: `${this.baseURL}${endpoint}`,
      headers: {
        'Content-Type': 'application/json',
        ...(this.token && { Authorization: `Bearer ${this.token}` }),
      },
      ...(data && { data }),
    };
    
    try {
      const response = await axios(config);
      return { success: true, data: response.data };
    } catch (error) {
      return { 
        success: false, 
        error: error.response?.data?.message || error.message 
      };
    }
  }
}

// Patient Service
class PatientService extends ApiService {
  // Get patient profile
  async getProfile(patientId) {
    return this.request('GET', `/patients/${patientId}`);
  }
  
  // Update patient profile
  async updateProfile(patientId, data) {
    return this.request('PUT', `/patients/${patientId}`, data);
  }
  
  // Get patient appointments
  async getAppointments(patientId) {
    return this.request('GET', `/patients/${patientId}/appointments`);
  }
  
  // Get medication adherence
  async getAdherence(patientId) {
    return this.request('GET', `/patients/${patientId}/adherence`);
  }
  
  // Get medication logs
  async getMedicationLogs(patientId) {
    return this.request('GET', `/patients/${patientId}/medication-logs`);
  }
}

// Medication Service
class MedicationService extends ApiService {
  // Get patient medications
  async getPatientMedications(patientId) {
    return this.request('GET', `/medicine-logs/patient/${patientId}`);
  }
  
  // Get today's medications
  async getTodayMedications(patientId) {
    return this.request('GET', `/medicine-logs/patient/${patientId}/today`);
  }
  
  // Mark medication as taken
  async markTaken(medicineLogId) {
    return this.request('POST', `/medicine-logs/${medicineLogId}/mark-taken`);
  }
  
  // Mark medication as missed
  async markMissed(medicineLogId) {
    return this.request('POST', `/medicine-logs/${medicineLogId}/mark-missed`);
  }
}

// Appointment Service
class AppointmentService extends ApiService {
  // Get available hospital slots
  async getAvailableSlots(hospitalId, date) {
    return this.request('GET', `/hospital-slots/available?hospitalId=${hospitalId}&date=${date}`);
  }
  
  // Book appointment slot
  async bookSlot(appointmentData) {
    return this.request('POST', '/appointments/book-slot', appointmentData);
  }
  
  // Get patient appointments
  async getPatientAppointments(patientId) {
    return this.request('GET', `/patients/${patientId}/appointments`);
  }
  
  // Cancel appointment
  async cancelAppointment(appointmentId) {
    return this.request('PUT', `/appointments/${appointmentId}/status`, { status: 'CANCELLED' });
  }
}

// Reminder Service
class ReminderService extends ApiService {
  // Get patient reminders
  async getPatientReminders(patientId) {
    return this.request('GET', `/reminders/patient/${patientId}`);
  }
  
  // Get pending reminders
  async getPendingReminders() {
    return this.request('GET', '/reminders/pending');
  }
  
  // Toggle reminder
  async toggleReminder(reminderId) {
    return this.request('POST', `/reminders/${reminderId}/toggle`);
  }
}
```

### **Offline Storage & Sync**
```jsx
// Offline Storage Service
class OfflineStorageService {
  // Store critical data locally
  static async storeCriticalData(key, data) {
    try {
      await AsyncStorage.setItem(key, JSON.stringify({
        data,
        timestamp: Date.now(),
        version: '1.0'
      }));
    } catch (error) {
      console.error('Failed to store offline data:', error);
    }
  }
  
  // Retrieve offline data
  static async getCriticalData(key, maxAge = 24 * 60 * 60 * 1000) {
    try {
      const stored = await AsyncStorage.getItem(key);
      if (!stored) return null;
      
      const parsed = JSON.parse(stored);
      const isExpired = Date.now() - parsed.timestamp > maxAge;
      
      return isExpired ? null : parsed.data;
    } catch (error) {
      console.error('Failed to retrieve offline data:', error);
      return null;
    }
  }
  
  // Queue API calls for when online
  static async queueApiCall(method, endpoint, data) {
    const queue = await AsyncStorage.getItem('apiQueue') || '[]';
    const queueArray = JSON.parse(queue);
    
    queueArray.push({
      id: Date.now(),
      method,
      endpoint,
      data,
      timestamp: Date.now()
    });
    
    await AsyncStorage.setItem('apiQueue', JSON.stringify(queueArray));
  }
  
  // Process queued API calls when online
  static async processQueuedCalls() {
    const queue = await AsyncStorage.getItem('apiQueue');
    if (!queue) return;
    
    const queueArray = JSON.parse(queue);
    const processedIds = [];
    
    for (const call of queueArray) {
      try {
        await apiService.request(call.method, call.endpoint, call.data);
        processedIds.push(call.id);
      } catch (error) {
        console.error('Failed to process queued call:', error);
      }
    }
    
    // Remove processed calls
    const remainingQueue = queueArray.filter(call => !processedIds.includes(call.id));
    await AsyncStorage.setItem('apiQueue', JSON.stringify(remainingQueue));
  }
}
```

---

## 📊 **Health Tracking & Analytics**

### **Medication Adherence Tracking**
```jsx
const MedicationAdherenceChart = ({ patientId }) => {
  const [adherenceData, setAdherenceData] = useState(null);
  const [timeframe, setTimeframe] = useState('week'); // week, month, year
  
  useEffect(() => {
    loadAdherenceData();
  }, [timeframe]);
  
  const loadAdherenceData = async () => {
    const data = await medicationService.getAdherenceData(patientId, timeframe);
    setAdherenceData(data);
  };
  
  return (
    <View style={styles.chartContainer}>
      <SectionHeader title="Medication Adherence" />
      
      {/* Time Period Selector */}
      <SegmentedControl
        values={['Week', 'Month', 'Year']}
        selectedIndex={timeframes.indexOf(timeframe)}
        onChange={(event) => {
          setTimeframe(timeframes[event.nativeEvent.selectedSegmentIndex]);
        }}
      />
      
      {/* Adherence Chart */}
      <LineChart
        data={adherenceData}
        width={screenWidth - 32}
        height={220}
        chartConfig={{
          backgroundColor: '#ffffff',
          backgroundGradientFrom: '#ffffff',
          backgroundGradientTo: '#ffffff',
          decimalPlaces: 0,
          color: (opacity = 1) => `rgba(37, 99, 235, ${opacity})`,
          labelColor: (opacity = 1) => `rgba(0, 0, 0, ${opacity})`,
          style: {
            borderRadius: 16,
          },
        }}
        style={{
          marginVertical: 8,
          borderRadius: 16,
        }}
      />
      
      {/* Adherence Statistics */}
      <View style={styles.statsContainer}>
        <StatCard
          title="Overall Adherence"
          value={`${adherenceData?.overall || 0}%`}
          icon="chart-line"
          color={getAdherenceColor(adherenceData?.overall)}
        />
        <StatCard
          title="Streak"
          value={`${adherenceData?.streak || 0} days`}
          icon="fire"
          color="orange"
        />
      </View>
    </View>
  );
};
```

### **Health Progress Dashboard**
```jsx
const HealthProgressDashboard = () => {
  const { user } = useAuthStore();
  const [healthStats, setHealthStats] = useState(null);
  
  return (
    <ScrollView style={styles.container}>
      <SectionHeader title="Health Progress" />
      
      {/* Weekly Overview */}
      <Card style={styles.overviewCard}>
        <SeniorFriendlyText size="large" weight="bold">
          This Week's Progress
        </SeniorFriendlyText>
        
        <View style={styles.progressGrid}>
          <ProgressCard
            title="Medications Taken"
            current={healthStats?.medicationsTaken || 0}
            total={healthStats?.totalMedications || 0}
            color="green"
          />
          <ProgressCard
            title="Appointments Attended"
            current={healthStats?.appointmentsAttended || 0}
            total={healthStats?.totalAppointments || 0}
            color="blue"
          />
        </View>
      </Card>
      
      {/* Medication Adherence Trends */}
      <MedicationAdherenceChart patientId={user?.id} />
      
      {/* Upcoming Health Goals */}
      <HealthGoalsCard goals={healthStats?.goals || []} />
      
      {/* Recent Activity Timeline */}
      <ActivityTimeline activities={healthStats?.recentActivities || []} />
    </ScrollView>
  );
};
```

---

## 🔧 **Accessibility & Senior-Friendly Features**

### **Accessibility Implementation**
```jsx
// Accessibility Hook
const useAccessibility = () => {
  const [isScreenReaderEnabled, setIsScreenReaderEnabled] = useState(false);
  const [isHighContrastEnabled, setIsHighContrastEnabled] = useState(false);
  const [fontSize, setFontSize] = useState('medium');
  
  useEffect(() => {
    // Check accessibility settings
    checkAccessibilitySettings();
  }, []);
  
  const checkAccessibilitySettings = async () => {
    // Check if screen reader is enabled
    const screenReader = await AccessibilityInfo.isScreenReaderEnabled();
    setIsScreenReaderEnabled(screenReader);
    
    // Check stored preferences
    const storedFontSize = await AsyncStorage.getItem('fontSize');
    const storedHighContrast = await AsyncStorage.getItem('highContrast');
    
    if (storedFontSize) setFontSize(storedFontSize);
    if (storedHighContrast === 'true') setIsHighContrastEnabled(true);
  };
  
  return {
    isScreenReaderEnabled,
    isHighContrastEnabled,
    fontSize,
    setFontSize,
    setIsHighContrastEnabled,
  };
};

// Accessible Text Component
const SeniorFriendlyText = ({
  children,
  size = 'medium',
  weight = 'normal',
  color = 'primary',
  style,
  accessibilityLabel,
  ...props
}) => {
  const { fontSize } = useAccessibility();
  const theme = useTheme();
  
  const getFontSize = () => {
    const sizeMultiplier = {
      small: 1,
      medium: 1.2,
      large: 1.5,
    }[fontSize] || 1;
    
    const baseSizes = {
      tiny: 14,
      small: 16,
      medium: 18,
      large: 22,
      xlarge: 26,
    };
    
    return baseSizes[size] * sizeMultiplier;
  };
  
  return (
    <Text
      style={[
        {
          fontSize: getFontSize(),
          fontWeight: weight,
          color: theme.colors.text[color],
          lineHeight: getFontSize() * 1.4, // Better line spacing
        },
        style,
      ]}
      accessibilityLabel={accessibilityLabel || children}
      accessibilityRole="text"
      {...props}
    >
      {children}
    </Text>
  );
};

// Voice Navigation Support
const VoiceNavigationProvider = ({ children }) => {
  const [isListening, setIsListening] = useState(false);
  
  const startVoiceNavigation = async () => {
    // Implement voice commands for seniors
    const commands = {
      'go home': () => router.push('/home'),
      'show medications': () => router.push('/medications'),
      'book appointment': () => router.push('/appointment-booking'),
      'call emergency': () => handleEmergencyCall(),
      'take medicine': () => markCurrentMedicationTaken(),
    };
    
    // Voice recognition implementation would go here
  };
  
  return (
    <VoiceContext.Provider value={{ startVoiceNavigation, isListening }}>
      {children}
    </VoiceContext.Provider>
  );
};
```

---

## 🚨 **Emergency Features**

### **Emergency Contact System**
```jsx
const EmergencyContactService = {
  // Quick emergency call
  makeEmergencyCall: async () => {
    const { user } = useAuthStore.getState();
    const emergencyNumber = user?.emergencyContact || '911';
    
    Alert.alert(
      'Emergency Call',
      `Calling ${emergencyNumber}`,
      [
        { text: 'Cancel', style: 'cancel' },
        {
          text: 'Call Now',
          style: 'destructive',
          onPress: () => {
            Linking.openURL(`tel:${emergencyNumber}`);
            // Log emergency call
            this.logEmergencyCall(user.id);
          },
        },
      ]
    );
  },
  
  // Send emergency alert to hospital
  sendEmergencyAlert: async (alertType, message) => {
    try {
      const { user } = useAuthStore.getState();
      
      const alertData = {
        patientId: user.id,
        type: alertType,
        message: message,
        location: await getCurrentLocation(),
        timestamp: new Date().toISOString(),
      };
      
      await patientService.sendEmergencyAlert(alertData);
      
      // Show confirmation
      showToast('Emergency alert sent to hospital', 'success');
    } catch (error) {
      showToast('Failed to send emergency alert', 'error');
    }
  },
  
  // SOS button with GPS location
  activateSOS: async () => {
    const location = await getCurrentLocation();
    
    // Send location to emergency contacts
    await this.sendLocationToEmergencyContacts(location);
    
    // Call emergency services
    await this.makeEmergencyCall();
    
    // Alert hospital
    await this.sendEmergencyAlert('SOS', 'SOS activated by patient');
  },
};

// Emergency Button Component
const EmergencyButton = () => {
  const [isPressed, setIsPressed] = useState(false);
  const [countdown, setCountdown] = useState(null);
  
  const handleLongPress = () => {
    setIsPressed(true);
    setCountdown(3);
    
    const timer = setInterval(() => {
      setCountdown(prev => {
        if (prev <= 1) {
          clearInterval(timer);
          EmergencyContactService.activateSOS();
          setIsPressed(false);
          return null;
        }
        return prev - 1;
      });
    }, 1000);
  };
  
  return (
    <TouchableOpacity
      style={[styles.emergencyButton, isPressed && styles.emergencyButtonPressed]}
      onLongPress={handleLongPress}
      onPressOut={() => {
        setIsPressed(false);
        setCountdown(null);
      }}
      accessibilityLabel="Emergency SOS button"
      accessibilityHint="Long press to activate emergency services"
    >
      <Icon name="phone" size={32} color="white" />
      <SeniorFriendlyText size="small" color="white" weight="bold">
        {countdown ? `SOS ${countdown}` : 'SOS'}
      </SeniorFriendlyText>
    </TouchableOpacity>
  );
};
```

---

## 🧪 **Testing Strategy**

### **Testing Implementation**
```jsx
// __tests__/components/MedicationCard.test.js
import React from 'react';
import { render, fireEvent } from '@testing-library/react-native';
import MedicationCard from '../components/cards/MedicationCard';

describe('MedicationCard', () => {
  const mockMedication = {
    id: 1,
    dose: 'Aspirin 100mg',
    time: '08:00',
    status: 'PENDING',
    instruction: 'Take with food',
  };
  
  it('renders medication information correctly', () => {
    const { getByText } = render(
      <MedicationCard medication={mockMedication} />
    );
    
    expect(getByText('Aspirin 100mg')).toBeTruthy();
    expect(getByText('08:00')).toBeTruthy();
    expect(getByText('Take with food')).toBeTruthy();
  });
  
  it('calls onTakePress when take button is pressed', () => {
    const mockOnTakePress = jest.fn();
    const { getByTestId } = render(
      <MedicationCard
        medication={mockMedication}
        onTakePress={mockOnTakePress}
      />
    );
    
    fireEvent.press(getByTestId('take-button'));
    expect(mockOnTakePress).toHaveBeenCalled();
  });
  
  it('has proper accessibility labels', () => {
    const { getByLabelText } = render(
      <MedicationCard medication={mockMedication} />
    );
    
    expect(getByLabelText('Take Aspirin 100mg')).toBeTruthy();
  });
});

// Accessibility testing
describe('Accessibility Tests', () => {
  it('all interactive elements have accessibility labels', () => {
    const { getAllByRole } = render(<App />);
    const buttons = getAllByRole('button');
    
    buttons.forEach(button => {
      expect(button.props.accessibilityLabel).toBeTruthy();
    });
  });
  
  it('text elements have proper contrast ratios', () => {
    // Test color contrast ratios meet WCAG guidelines
  });
});
```

---

## 📦 **Deployment & Distribution**

### **Build Configuration**
```json
// app.json
{
  "expo": {
    "name": "E-Prana Patient App",
    "slug": "eprana-patient",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "automatic",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "assetBundlePatterns": [
      "**/*"
    ],
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.eprana.patient",
      "buildNumber": "1.0.0"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#FFFFFF"
      },
      "package": "com.eprana.patient",
      "versionCode": 1,
      "permissions": [
        "NOTIFICATIONS",
        "VIBRATE",
        "WAKE_LOCK",
        "ACCESS_FINE_LOCATION",
        "CALL_PHONE"
      ]
    },
    "web": {
      "favicon": "./assets/favicon.png"
    },
    "plugins": [
      [
        "expo-notifications",
        {
          "icon": "./assets/notification-icon.png",
          "color": "#ffffff",
          "sounds": [
            "./assets/sounds/medication-alert.wav",
            "./assets/sounds/appointment-reminder.wav",
            "./assets/sounds/emergency-alarm.wav"
          ]
        }
      ],
      "expo-localization",
      "expo-secure-store"
    ]
  }
}
```

---

## 🎯 **Success Metrics & KPIs**

### **Key Performance Indicators**
```javascript
const appMetrics = {
  userEngagement: {
    dailyActiveUsers: 0,
    sessionDuration: 0,
    screenTime: {},
  },
  
  healthOutcomes: {
    medicationAdherence: 0, // Target: >80%
    appointmentAttendance: 0, // Target: >90%
    userSatisfaction: 0, // Target: >4.5/5
  },
  
  technicalPerformance: {
    appCrashRate: 0, // Target: <1%
    loadTime: 0, // Target: <3 seconds
    notificationDeliveryRate: 0, // Target: >95%
  },
  
  accessibility: {
    screenReaderCompatibility: true,
    contrastRatioCompliance: true,
    touchTargetCompliance: true,
  },
};
```

---

## 📝 **Development Phases & Timeline**

### **Phase 1: Core Foundation (4-6 weeks)**
- [ ] Project setup and basic architecture
- [ ] Authentication and security implementation
- [ ] Hospital-specific theming system
- [ ] Multi-language support
- [ ] Basic UI components and navigation

### **Phase 2: Core Features (6-8 weeks)**
- [ ] Medication management and tracking
- [ ] Appointment booking system
- [ ] Push notification infrastructure
- [ ] Patient profile management
- [ ] Offline functionality

### **Phase 3: Advanced Features (4-6 weeks)**
- [ ] Health analytics and reporting
- [ ] Emergency contact system
- [ ] Voice navigation support
- [ ] Advanced accessibility features
- [ ] Comprehensive testing

### **Phase 4: Polish & Deployment (3-4 weeks)**
- [ ] Performance optimization
- [ ] Security audit
- [ ] App store preparation
- [ ] Beta testing with seniors
- [ ] Final deployment

---

## 🛡️ **Security & Privacy**

### **Data Protection Implementation**
```jsx
// Secure data handling
const SecureDataService = {
  // Encrypt sensitive data before storage
  encryptData: async (data) => {
    const key = await SecureStore.getItemAsync('encryptionKey');
    return encrypt(JSON.stringify(data), key);
  },
  
  // Decrypt data after retrieval
  decryptData: async (encryptedData) => {
    const key = await SecureStore.getItemAsync('encryptionKey');
    const decrypted = decrypt(encryptedData, key);
    return JSON.parse(decrypted);
  },
  
  // Secure token storage
  storeAuthToken: async (token) => {
    await SecureStore.setItemAsync('authToken', token);
  },
  
  // Biometric authentication
  authenticateWithBiometrics: async () => {
    const biometricAuth = await LocalAuthentication.authenticateAsync({
      promptMessage: 'Authenticate to access E-Prana',
      fallbackLabel: 'Use PIN',
    });
    
    return biometricAuth.success;
  },
};

// Privacy compliance
const PrivacyService = {
  // HIPAA compliance logging
  logDataAccess: async (action, dataType, userId) => {
    const logEntry = {
      timestamp: new Date().toISOString(),
      action,
      dataType,
      userId,
      deviceId: await getDeviceId(),
    };
    
    await SecureDataService.encryptAndStore('accessLog', logEntry);
  },
  
  // Data anonymization for analytics
  anonymizeUserData: (userData) => {
    const anonymized = { ...userData };
    delete anonymized.fullname;
    delete anonymized.email;
    delete anonymized.phone;
    delete anonymized.address;
    
    // Hash sensitive identifiers
    anonymized.userId = hashString(userData.id);
    
    return anonymized;
  },
};
```

---

## 📱 **Final Implementation Checklist**

### **Essential Features Checklist**
- [ ] **Authentication & Security**
  - [ ] JWT token authentication
  - [ ] Biometric authentication option
  - [ ] Secure token storage
  - [ ] Session management
  
- [ ] **Hospital Integration**
  - [ ] Dynamic theme application
  - [ ] Multi-language support
  - [ ] Hospital-specific configurations
  - [ ] API integration with backend
  
- [ ] **Medication Management**
  - [ ] Today's medication display
  - [ ] Medication status tracking
  - [ ] Adherence statistics
  - [ ] Prescription history
  
- [ ] **Appointment System**
  - [ ] Doctor/compounder selection
  - [ ] Available slot browsing
  - [ ] Appointment booking
  - [ ] Appointment history
  - [ ] Cancellation functionality
  
- [ ] **Notification System**
  - [ ] Push notification setup
  - [ ] Local notification scheduling
  - [ ] Medication reminders
  - [ ] Appointment reminders
  - [ ] Emergency alerts
  
- [ ] **Senior-Friendly Design**
  - [ ] Large touch targets (44px+)
  - [ ] High contrast colors
  - [ ] Large, readable fonts
  - [ ] Simple navigation
  - [ ] Voice commands support
  
- [ ] **Accessibility Features**
  - [ ] Screen reader compatibility
  - [ ] Accessibility labels
  - [ ] Color contrast compliance
  - [ ] Font size adjustment
  - [ ] Voice navigation
  
- [ ] **Offline Functionality**
  - [ ] Critical data caching
  - [ ] Offline medication tracking
  - [ ] Sync when online
  - [ ] Queue failed API calls
  
- [ ] **Emergency Features**
  - [ ] SOS button
  - [ ] Emergency contact calling
  - [ ] Location sharing
  - [ ] Hospital alert system
  
- [ ] **Health Analytics**
  - [ ] Medication adherence charts
  - [ ] Health progress tracking
  - [ ] Activity timeline
  - [ ] Statistics dashboard

### **Testing Requirements**
- [ ] Unit testing for components
- [ ] Integration testing for API calls
- [ ] Accessibility testing
- [ ] Performance testing
- [ ] Security testing
- [ ] User acceptance testing with seniors

### **Deployment Requirements**
- [ ] App store assets (icons, screenshots)
- [ ] Privacy policy and terms
- [ ] App store descriptions
- [ ] Beta testing deployment
- [ ] Production deployment

---

## 🎉 **Success Criteria**

The E-Prana Patient Mobile App will be considered successful when:

1. **Senior users (65+) can navigate the app independently** within 15 minutes of first use
2. **Medication adherence rates improve by 25%** among app users
3. **Appointment no-show rates decrease by 30%** through better reminders
4. **User satisfaction scores consistently above 4.5/5** stars
5. **App crash rate remains below 1%** during normal usage
6. **Notification delivery rate exceeds 95%** for critical reminders
7. **Load times under 3 seconds** for all major screens
8. **100% accessibility compliance** with WCAG 2.1 AA standards

---

This comprehensive prompt provides everything needed to build a complete, production-ready React Native mobile application for the E-Prana hospital management system, with particular emphasis on senior accessibility, robust notification systems, and seamless healthcare provider integration.
