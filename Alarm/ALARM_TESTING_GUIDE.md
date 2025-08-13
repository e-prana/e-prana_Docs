# Alarm & Notification Testing Guide

## Quick Testing Steps

### 1. Test Notifications (Simple)
1. Open the Alarm tab
2. Set a time 1-2 minutes from now
3. Click "Set Notification" (green button)
4. Wait for the scheduled time
5. Should receive a standard notification

### 2. Test Alarms (Continuous)
1. Set a time 1-2 minutes from now
2. Select "Custom Ringtone" if you want to test your ringtone.mp3
3. Click "Set Alarm" (red button)
4. Wait for the scheduled time
5. Should get persistent alarm with continuous sound

### 3. Debug Tools
- Use the debug panel at the bottom of the alarm screen
- "Test Notification (2s)" - Quick notification test
- "Check Permissions" - Verify notification permissions
- "Show Scheduled" - See all pending notifications/alarms

## Common Issues & Solutions

### Issue 1: Notifications/Alarms Not Firing
**Symptoms**: Scheduled notifications don't appear at the set time
**Solutions**:
1. Check device permissions (use "Check Permissions" button)
2. Ensure app isn't killed by battery optimization
3. Check console logs for scheduling errors
4. Use "Show Scheduled" to verify notifications are actually scheduled

### Issue 2: Custom Ringtone Not Playing
**Symptoms**: Alarm uses default sound instead of custom ringtone.mp3
**Solutions**:
1. Verify ringtone.mp3 is in /assets/ folder
2. Check console for audio loading errors
3. Test with default ringtone first to isolate issue
4. Ensure audio file is a valid MP3

### Issue 3: Continuous Alarm Not Working
**Symptoms**: Alarm notification appears but doesn't play continuous sound
**Solutions**:
1. Check if expo-av is properly installed
2. Verify audio permissions
3. Test with both custom and default ringtones
4. Check background app permissions

### Issue 4: Time Scheduling Problems
**Symptoms**: Alarms fire at wrong time or not at all
**Solutions**:
1. Check device timezone settings
2. Verify date/time picker values in console logs
3. Test with very short intervals (1-2 minutes)

## Console Debugging Commands

Open your app's console and look for these log messages:

```javascript
// Scheduling logs
"Scheduling notification for: [timestamp]"
"Scheduling alarm for: [timestamp]"
"Trigger in seconds: [number]"

// Audio logs
"Custom ringtone loaded successfully"
"Custom ringtone loading failed"
"Playing custom alarm ringtone"

// Error logs
"Error adding notification:"
"Error adding alarm:"
"Failed to initialize audio:"
```

## Manual Testing Checklist

- [ ] App requests notification permissions on first launch
- [ ] Date/time pickers work correctly
- [ ] "Set Notification" creates entry in notifications list
- [ ] "Set Alarm" creates entry in alarms list
- [ ] Simple notifications appear at scheduled time
- [ ] Alarms trigger continuous sound
- [ ] Custom ringtone plays when selected
- [ ] Debug tools show correct scheduled count
- [ ] Toggle switches enable/disable correctly
- [ ] Delete buttons remove items properly

## Performance Testing

1. **Multiple Notifications**: Set 5-10 notifications with different times
2. **Multiple Alarms**: Set 3-5 alarms with different ringtones
3. **Mixed Load**: Set both notifications and alarms simultaneously
4. **Background Testing**: Minimize app and test if alarms still fire

## File Locations

- Main alarm screen: `app/(tabs)/alarm.jsx`
- State management: `app/store/alarmStore.js`
- Continuous alarm service: `services/ContinuousAlarmService.js`
- Notification handler: `services/NotificationService.js`
- Custom ringtone: `assets/ringtone.mp3`
- Debug utilities: `components/AlarmDebugUtils.jsx`

## Next Steps if Issues Persist

1. Check expo-notifications version compatibility
2. Verify all required permissions in app.json
3. Test on different devices/platforms
4. Check for conflicts with other notification apps
5. Review Expo documentation for platform-specific requirements
