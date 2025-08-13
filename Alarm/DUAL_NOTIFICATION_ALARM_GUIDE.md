# 🔔 E-Prana Dual Notification & Alarm System

## Overview
The E-Prana app now features a **dual-purpose reminder system** with separate functionalities for simple notifications and continuous alarms. Users can choose between gentle notifications or persistent alarms based on their needs.

## 🚀 Key Features

### 📱 **Notifications (Simple Reminders)**
- **Single Alert**: Shows once and can be dismissed
- **Gentle Reminder**: Uses default system notification sound
- **Non-Intrusive**: Doesn't interrupt user's current activity
- **Perfect For**: General reminders, appointment alerts, check-ins

### 🚨 **Alarms (Continuous Alerts)**
- **Persistent Sound**: Continues until user dismisses or snoozes
- **Full-Screen Interface**: Takes over the screen with visual effects
- **Custom Ringtones**: Support for user's custom ringtone.mp3
- **Snooze Options**: 5 or 10-minute snooze functionality
- **Perfect For**: Critical medication reminders, urgent alerts

## 🎯 User Interface

### **Time Selection Section**
```
📅 Select Date & Time
┌─────────────────────────────────┐
│ Date: [August 10, 2025        ] │
│ Time: [2:30 PM                ] │
│                                 │
│ Alarm Ringtone:                │
│ [Default Sound] [Custom Ringtone]│
└─────────────────────────────────┘
```

### **Action Buttons**
```
┌─────────────────────────────────┐
│ 📱 Set Notification              │
│ Simple notification that shows once│
└─────────────────────────────────┘

┌─────────────────────────────────┐
│ 🚨 Set Alarm                    │
│ Continuous alarm until dismissed │
│ with [selected] ringtone        │
└─────────────────────────────────┘
```

### **Separate Lists**
- **📱 Your Notifications** - Green theme, simple toggles
- **🚨 Your Alarms** - Red theme, shows ringtone type

## 🔧 Technical Implementation

### **File Structure**
```
app/store/alarmStore.js          - Dual state management
├── notifications[]              - Simple notification array
├── alarms[]                    - Continuous alarm array
├── addNotification()           - Create simple notification
├── addAlarm()                  - Create continuous alarm
└── separate toggle/delete methods

services/
├── ContinuousAlarmService.js   - Enhanced for custom ringtones
└── NotificationService.js      - Handles both types

components/
├── ActiveAlarmModal.jsx        - Full-screen alarm interface
└── AlarmDebugUtils.jsx         - Enhanced debugging tools
```

### **Custom Ringtone Integration**
```javascript
// In ContinuousAlarmService.js
async loadAlarmSound(useCustomRingtone = false) {
  if (useCustomRingtone) {
    // Load user's ringtone.mp3 from assets folder
    const { sound } = await Audio.Sound.createAsync(
      require('../assets/ringtone.mp3'),
      { isLooping: true, volume: 1.0 }
    );
    return sound;
  }
  // Fall back to notification-based alarm
}
```

## 📂 Setup Instructions

### **1. Add Custom Ringtone (Optional)**
```bash
# Place your custom ringtone file in the assets folder
assets/
└── ringtone.mp3    # Your custom alarm sound
```

### **2. Ringtone Requirements**
- **Format**: MP3 (recommended)
- **Length**: 10-30 seconds (will loop)
- **Quality**: 128kbps or higher
- **File Size**: < 5MB for best performance

### **3. Testing**
1. **Test Notification**: Use debug "Test Notification (5s)"
2. **Test Alarm**: Use debug "Test Continuous Alarm"
3. **Test Custom Ringtone**: Set alarm with "Custom Ringtone" selected
4. **Verify Persistence**: Close app and wait for alarm

## 🎨 Visual Design

### **Color Coding**
- **🟢 Green**: Notifications (gentle, non-urgent)
- **🔴 Red**: Alarms (urgent, persistent)
- **🔵 Blue**: Time selection and settings
- **🟡 Yellow**: Debug tools (development only)

### **Icons & Emojis**
- **📱**: Simple notifications
- **🚨**: Continuous alarms
- **🎵**: Ringtone settings
- **⏰**: Time display
- **🔔**: General alarm indicator

## 🔄 User Workflows

### **Setting a Simple Notification**
1. Select date and time
2. Tap "📱 Set Notification"
3. Notification appears at scheduled time
4. User sees it once, then it's done

### **Setting a Continuous Alarm**
1. Select date and time
2. Choose ringtone (Default or Custom)
3. Tap "🚨 Set Alarm"
4. At scheduled time:
   - Notification triggers alarm system
   - Full-screen modal appears
   - Continuous sound/vibration starts
   - User must dismiss or snooze

### **Managing Reminders**
- **Toggle**: Switch individual items on/off
- **Delete**: Remove with confirmation dialog
- **View**: Separate lists show different types clearly

## 🧪 Debug & Testing Features

### **Development Tools** (shown only in development mode)
```
🔧 Debug Utils
├── Test Notification (5s)      - Quick notification test
├── Test Continuous Alarm       - Immediate full alarm test
├── Stop Continuous Alarm       - Force stop any active alarm
├── Check Permissions           - Verify notification access
├── Show Scheduled             - List all pending items
└── Clear All                  - Remove everything
```

### **Status Display**
- Shows count of notifications and alarms
- Real-time updates as items are added/removed

## 📊 Data Structure

### **Notification Object**
```javascript
{
  id: "unique_id",
  type: "notification",
  date: Date,
  time: Date,
  title: "E-Prana Notification",
  message: "Reminder message",
  ringtone: "default",
  enabled: true,
  notificationId: "expo_notification_id"
}
```

### **Alarm Object**
```javascript
{
  id: "unique_id",
  type: "alarm",
  date: Date,
  time: Date,
  title: "E-Prana Alarm",
  message: "ALARM message",
  ringtone: "default|custom",
  enabled: true,
  notificationId: "expo_notification_id"
}
```

## 🔍 Troubleshooting

### **Custom Ringtone Not Playing**
1. Check file exists: `assets/ringtone.mp3`
2. Verify file format (MP3 recommended)
3. Check file size (< 5MB)
4. Test on physical device (simulators may not support custom audio)

### **Notifications Not Showing**
1. Check device notification permissions
2. Verify app notification settings
3. Test on physical device
4. Check battery optimization settings (Android)

### **Alarms Not Persistent**
1. Ensure background app refresh enabled
2. Check battery optimization whitelist
3. Verify expo-av installation
4. Test continuous alarm service

## 🎉 Usage Examples

### **Medication Reminders**
- **Morning Vitamins**: Simple notification (gentle reminder)
- **Critical Medication**: Continuous alarm with custom ringtone
- **Evening Pills**: Simple notification

### **Appointment Alerts**
- **Reminder (1 hour before)**: Simple notification
- **Time to Leave**: Continuous alarm
- **Follow-up**: Simple notification

### **Health Check-ins**
- **Blood Pressure Check**: Simple notification
- **Emergency Medication**: Continuous alarm with urgent ringtone
- **Daily Weigh-in**: Simple notification

## 🚀 Future Enhancements

### **Planned Features**
- **Recurring Schedules**: Daily, weekly, monthly repeats
- **Multiple Custom Ringtones**: Choose from library
- **Voice Messages**: Record personal reminders
- **Smart Snoozing**: AI-suggested snooze times
- **Integration**: Connect with health apps and calendars

### **Advanced Options**
- **Escalating Alarms**: Start gentle, become more urgent
- **Location-Based**: Trigger based on location
- **Contact Integration**: Notify family members if missed
- **Analytics**: Track adherence and patterns

---

## 📋 Quick Reference

### **When to Use Notifications**
- ✅ General reminders
- ✅ Gentle check-ins
- ✅ Non-critical alerts
- ✅ Daily routine items

### **When to Use Alarms**
- ✅ Critical medications
- ✅ Time-sensitive appointments
- ✅ Emergency reminders
- ✅ Important health checks

### **File Locations**
```
assets/ringtone.mp3              - Your custom alarm sound
app/store/alarmStore.js          - State management
services/ContinuousAlarmService.js - Alarm engine
components/ActiveAlarmModal.jsx   - Full-screen interface
```

**The dual notification/alarm system gives users the perfect balance of gentle reminders and urgent alerts for their healthcare needs!** 🏥💊

## 🔗 Quick Start
1. Install dependencies: Already done ✅
2. Add custom ringtone: Place `ringtone.mp3` in `assets/` folder
3. Test notifications: Use green "📱 Set Notification" button
4. Test alarms: Use red "🚨 Set Alarm" button  
5. Experience difference: Notifications are gentle, alarms are persistent!

Ready for production use with comprehensive dual functionality! 🎯
