# Email Configuration Setup for e-Prana

This guide explains how to configure email functionality for the e-Prana Hospital Management System.

## 📧 Gmail Configuration

### Prerequisites
1. A Gmail account
2. 2-Step Verification enabled on your Google account
3. An App Password generated for your application

### Step 1: Enable 2-Step Verification
1. Go to your Google Account settings: https://myaccount.google.com/
2. Navigate to Security → 2-Step Verification
3. Follow the prompts to enable 2-Step Verification

### Step 2: Generate App Password
1. In Google Account settings, go to Security → 2-Step Verification
2. Scroll down to "App passwords"
3. Click on "App passwords"
4. Select "Mail" for the app and "Windows Computer" (or other) for the device
5. Google will generate a 16-character password
6. Copy this password for use in your application.properties

### Step 3: Update application.properties
Replace the placeholder values in `src/main/resources/application.properties`:

```properties
# Replace with your actual Gmail address
spring.mail.username=your-email@gmail.com
# Replace with the 16-character app password from Step 2
spring.mail.password=your-generated-app-password
# Replace with your actual email for the 'from' field
eprana.mail.from=your-email@gmail.com
```

## 🔐 Security Best Practices

### Environment Variables (Recommended)
Instead of hardcoding credentials, use environment variables:

1. Remove the email credentials from application.properties
2. Set environment variables:
   ```bash
   SPRING_MAIL_USERNAME=your-email@gmail.com
   SPRING_MAIL_PASSWORD=your-app-password
   EPRANA_MAIL_FROM=your-email@gmail.com
   ```

3. Update application.properties to use environment variables:
   ```properties
   spring.mail.username=${SPRING_MAIL_USERNAME}
   spring.mail.password=${SPRING_MAIL_PASSWORD}
   eprana.mail.from=${EPRANA_MAIL_FROM}
   ```

### Production Deployment
For production, consider using:
- AWS SES (Simple Email Service)
- SendGrid
- Azure Communication Services
- Other enterprise email services

## 📧 Email Features

### Automatic Welcome Emails
When a new account is created, the system automatically sends a welcome email containing:
- Username and password
- Account role
- Login instructions
- Support contact information

### Available Email Templates
1. **Welcome Email** - Sent when accounts are created
2. **Password Reset Email** - For password reset functionality
3. **Account Status Email** - For account status updates

### Testing Email Functionality
Use the Email Controller endpoints (requires DEVELOPER role):

```bash
# Test simple email
POST /api/email/test-simple
{
    "to": "test@example.com",
    "subject": "Test Subject",
    "message": "Test message"
}

# Test welcome email
POST /api/email/test-welcome
{
    "to": "test@example.com",
    "username": "testuser",
    "password": "testpass",
    "role": "DOCTOR"
}
```

## 🚀 Frontend Integration

Update the URLs in EmailService.java to match your frontend:
- `loginUrl`: Update to your actual login page URL
- `resetUrl`: Update to your password reset page URL

## 📋 Troubleshooting

### Common Issues
1. **Authentication Failed**: Ensure you're using the App Password, not your regular Gmail password
2. **Email Not Sending**: Check your Gmail settings and ensure 2-Step Verification is enabled
3. **Template Not Found**: Ensure template files are in `src/main/resources/templates/`

### Logs
Check application logs for email-related errors:
```bash
tail -f logs/eprana.log | grep -i email
```

## 📞 Support
For technical support, contact the development team or refer to the main project documentation.
