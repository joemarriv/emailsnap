# Privacy Policy for EmailSnap: AI Email Summarizer

**Effective Date:** October 25, 2025  
**Last Updated:** October 25, 2025

## Introduction

EmailSnap ("we", "our", "the Extension") is committed to protecting your privacy. This Privacy Policy explains how we collect, use, disclose, and safeguard your information when you use our Chrome extension.

## Information We Collect

### 1. Authentication Information
- **Google Account Email Address**: Collected when you sign in using Google OAuth
- **Google Profile Information**: Name and profile picture (optional, used for personalization)
- **Purpose**: User authentication, premium subscription management, and personalized experience

### 2. Usage Data
- **Daily Usage Count**: Number of email summaries generated per day
- **Device Identifier**: Anonymous unique identifier for device locking (premium users only)
- **Purpose**: Enforce free tier limits (5 summaries/day) and prevent premium account sharing

### 3. Email Content (Temporary Processing Only)
- **Email Subject and Body**: Extracted from your email provider when you click "Snap It"
- **Storage**: NOT stored on our servers. Content is:
  - Processed locally in your browser
  - Sent only to Groq API for AI summarization
  - Immediately discarded after processing
- **Purpose**: Generate AI summaries and email replies

### 4. Subscription Data
- **Ko-fi Email**: When you subscribe via Ko-fi ($4.99/month)
- **Premium Status**: Stored in Firebase Firestore
- **Purpose**: Manage premium subscriptions and unlock unlimited summaries

## How We Use Your Information

1. **Authentication & Account Management**
   - Verify your identity using Google OAuth
   - Manage your premium subscription status

2. **Usage Tracking & Limits**
   - Track daily usage for free tier users (5 summaries/day limit)
   - Email-based tracking works across all your devices
   - Device locking for premium users (one device per account)

3. **AI Processing**
   - Send email content to Groq AI API for summarization and reply generation
   - Groq's privacy policy: https://groq.com/privacy-policy/

4. **Service Improvement**
   - Monitor API usage to prevent abuse
   - Optimize performance and reliability

## Data Storage & Third-Party Services

### Firebase (Google)
- **What we store**: Email address, premium status, usage count, device ID
- **Purpose**: User authentication and subscription management
- **Security**: Protected by Firebase Security Rules, encrypted in transit and at rest
- **Privacy Policy**: https://firebase.google.com/support/privacy

### Groq AI API
- **What we send**: Email subject and body (only when you click "Snap It" or "Reply")
- **Purpose**: AI-powered email summarization and reply generation
- **Storage**: Groq does NOT store your email content permanently
- **Privacy Policy**: https://groq.com/privacy-policy/

### Ko-fi (Payment Processor)
- **What we receive**: Your email address when you subscribe
- **Purpose**: Activate premium subscription
- **Payment Processing**: Handled entirely by Ko-fi (we do NOT store credit card information)
- **Privacy Policy**: https://ko-fi.com/home/privacy

## Data Sharing & Disclosure

We do NOT sell, trade, or rent your personal information to third parties.

**We share data only with:**
1. **Groq AI**: Email content for summarization (temporary, not stored)
2. **Firebase/Google**: Authentication and subscription data (encrypted)
3. **Ko-fi**: Subscription webhook notifications (email only)

**We may disclose information if required by law** to comply with legal obligations, protect our rights, or prevent fraud.

## Data Retention

- **Email Content**: NOT stored. Processed in real-time and immediately discarded.
- **Usage Data**: Reset daily at midnight UTC
- **Account Data**: Retained while your account is active
- **Premium Subscription**: Retained until you cancel your Ko-fi membership

## Your Data Rights

You have the right to:

1. **Access**: View your stored data (email, premium status, usage count)
2. **Delete**: Remove your account and all associated data
3. **Export**: Request a copy of your data
4. **Opt-Out**: Uninstall the extension and sign out to stop data collection

### How to Delete Your Data
1. Sign out of EmailSnap
2. Uninstall the extension from Chrome
3. Email us at [your-email@example.com] to request account deletion from Firebase

## Security Measures

We implement industry-standard security practices:

- ✅ **OAuth 2.0 Authentication**: Secure Google sign-in (no password storage)
- ✅ **HTTPS Encryption**: All data transmitted over encrypted connections
- ✅ **Firebase Security Rules**: Prevent unauthorized database access
- ✅ **Server-Side API Keys**: Groq API key protected in Cloud Functions (not exposed to users)
- ✅ **Device Locking**: Prevents premium account sharing and abuse
- ✅ **No Local Storage of Email Content**: Emails processed in memory only

## Children's Privacy

EmailSnap is NOT intended for users under 13 years of age. We do not knowingly collect personal information from children under 13.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated "Last Updated" date.

**Continued use of the extension after changes constitutes acceptance of the updated policy.**

## Contact Us

If you have questions about this Privacy Policy or your data, please contact:

**Email**: rjoemar284@gmail.com  
**GitHub Issues**: https://github.com/joemarrv/emailsnap/issues  
**Ko-fi**: https://ko-fi.com/pay_ment

## Compliance

This extension complies with:
- ✅ Chrome Web Store Developer Program Policies
- ✅ Google API Services User Data Policy
- ✅ General Data Protection Regulation (GDPR) - EU
- ✅ California Consumer Privacy Act (CCPA) - USA

---

**Summary of Data Collection:**
- ✅ Email address (for authentication)
- ✅ Usage count (for free tier limits)
- ✅ Premium status (for subscription management)
- ✅ Device ID (for premium device locking)
- ❌ Email content is NOT stored
- ❌ Passwords are NOT collected
- ❌ No tracking cookies
- ❌ No analytics or advertising
