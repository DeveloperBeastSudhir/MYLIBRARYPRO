# MYLIBRARYPRO
Privacy Policy for My Library Pro
Privacy Policy for My Library Pro
Last Updated: August 18, 2026
Effective Date: August 18, 2026
1. Introduction
Welcome to My Library Pro ("we," "our," or "us"). We are committed to protecting your privacy and ensuring the security of your personal information. This Privacy Policy explains how our mobile application collects, uses, stores, and protects your information when you use the My Library Pro application (the "App").
By installing, accessing, or using the App, you agree to the collection and use of information in accordance with this Privacy Policy. If you do not agree with any part of this policy, please do not use the App.
2. Developer & Contact Information
• Application Name: My Library Pro
• Developer / Administrator: Sudhir Verma
• Contact Email: vermasudhir74386@gmail.com
• Application ID: com.aistudio.librarysaas.pmlxqz
3. Information We Collect and How We Use It
A. Personal Information (Account & Membership Data)
• What We Collect: Full Name, Email Address, Phone Number, Assigned Library Code, Seat Number, Shift Schedule, and Username.
• Purpose:
• User authentication, account creation, and role-based access control (Super Admin, Library Owner, or Member).
• Managing member rosters, seat reservations, and attendance tracking.
• Generating fee payment receipts, recording dues, and sending renewal reminders.
• Storage & Security: Account records are stored locally in an encrypted on-device database (Room ORM) and synchronized securely with Google Firebase Firestore using encrypted HTTPS/TLS connections.
B. Device Identity & Hardware Identifiers
• What We Collect: A randomly generated, anonymized unique installation identifier (Hardware UUID).
• Purpose: To enforce single-device active session limits per user and maintain a 5-day secure offline lease without collecting permanent hardware device identifiers like IMEI or MAC addresses.
• Storage: Kept in private, sandboxed app storage.
C. Wi-Fi Network & Location Information
• What We Collect: Connected Wi-Fi Network Name (SSID) and BSSID.
• Why Location Permission is Required: Under Android operating system policies (Android 8.0 through Android 15+), reading the connected Wi-Fi SSID requires ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION permissions.
• Purpose:
• To verify that a student member is physically connected to the library's designated Wi-Fi router for automated check-in and check-out.
• Important Disclosure: We DO NOT track, record, store, or share your GPS coordinates, geographic routes, or real-time location history. Location permission is used strictly as an Android technical requirement to verify the Wi-Fi network name.
D. Camera & Media Images (Optical Character Recognition / Translation)
• What We Collect: Photos captured via the camera or selected from the photo gallery.
• Purpose:
• To extract text from physical study materials, books, and notes using on-device Optical Character Recognition (OCR) and translate it into selected languages.
• Processing: Images are processed either entirely on-device or ephemerally during active translation. Photos captured for OCR are NEVER uploaded, shared, sold, or used for training AI models without your consent.
E. Device Storage & PDF Documents
• What We Access: PDF documents selected through the Android Storage Access Framework (SAF).
• Purpose: To render documents inside the built-in enterprise PDF viewer, enable search, bookmarking, night/sepia reading modes, and in-place document translation.
• Storage: Documents remain stored locally on your device storage.
4. Background Services and Notifications
A. Foreground Service (FOREGROUND_SERVICE_CONNECTED_DEVICE)
The App operates a low-power background foreground service with a visible, ongoing notification while a member is checked into the library. This service monitors the connection status of the library Wi-Fi to:
• Maintain accurate presence records.
• Automatically record check-out when the user leaves library coverage.
B. Push Notifications (POST_NOTIFICATIONS)
With your permission, the App sends local device notifications for:
• Daily attendance check-in / check-out confirmations.
• Library announcements and notice board updates.
• Upcoming monthly fee payment reminders.
You may enable or disable notifications at any time in your device's System Settings.
5. Third-Party Services and SDKs
To provide secure authentication, real-time database synchronization, and translation features, the App integrates the following trusted third-party services:
• Google Firebase (Firestore, Auth, App Check): For cloud database synchronization and security authentication.
• Google Privacy Policy
• Google Play In-App Updates: To notify users when critical bug fixes or new app versions are available.
• Google ML Kit: For on-device optical character recognition and natural language translation.
We do not sell, trade, or rent your personal identification information to any third parties or data brokers.
6. Data Retention and Deletion Policy
• Data Retention: We retain your account, attendance, and fee history for as long as your library membership remains active or as required by your library administrator.
• Data Deletion Rights:
• You have the right to request deletion of your account and associated personal data at any time.
• To request complete deletion of your data, please contact your Library Administrator or email the developer at vermasudhir74386@gmail.com with the subject "Data Deletion Request - My Library Pro". Your records will be permanently purged within 30 business days.
7. Children's Privacy (COPPA Compliance)
Our App is designed for students, library members, and administrators aged 13 and above. We do not knowingly collect personally identifiable information from children under the age of 13. If we discover that a child under 13 has provided us with personal data, we will delete it immediately.
8. Security Measures
We implement standard technical, organizational, and physical security safeguards to protect your personal data against unauthorized access, loss, alteration, or disclosure. All cloud communications utilize industry-standard Transport Layer Security (TLS/HTTPS) and SHA-256 cryptographic hashing for stored user passwords.
9. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. Any changes will be posted on this page with an updated "Last Updated" date. Continued use of the App after modifications signifies your acceptance of the updated terms.
10. Contact Us
If you have any questions, concerns, or inquiries regarding this Privacy Policy or our data handling practices, please contact:
• Developer: Sudhir Verma
• Email: vermasudhir74386@gmail.com
• App Name: My Library Pro
• Package Name: com.aistudio.librarysaas.pmlxqz
