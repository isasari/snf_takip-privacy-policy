# Privacy Policy

Last updated: March 4, 2026

App name: Sinif Takip  
Application ID: `com.isaen.siniftakip`  
Developer contact: `isasari@gmail.com`

## 1) Overview

Sinif Takip is an education/class management app for teachers.

The app does not operate a backend account system and does not upload student records to developer-owned servers.

## 2) Data the app stores on device

The app stores data locally on your device (SQLite / SharedPreferences), such as:

- Student names and class data
- Exam, homework, and attendance records
- App configuration and preferences

## 3) Camera and file processing

The app can use camera-based scanning features (OCR/document scanning) when the user chooses those features.

- Camera permission is requested only for scanning flows.
- Imported/exported files (for example backup, PDF, Excel) are user-initiated actions.
- Shared/exported files are sent only to apps explicitly selected by the user through Android share sheet.

## 4) Network usage

The app may fetch non-personal public calendar/reference data from:

- `https://raw.githubusercontent.com/isaen/diyanet-data/main/religious_days.json`

The app does not send student names, grades, attendance, or similar educational records to that endpoint.

## 5) Permissions currently declared in Android release manifest

- `android.permission.CAMERA`
- `android.permission.INTERNET`

Legacy storage/audio permissions are explicitly removed in manifest merge.

## 6) Third-party SDKs/libraries

The app uses common mobile libraries (for example camera, OCR, file picker, printing, sharing, local database).  
No advertising SDK is integrated.  
No in-app analytics SDK is integrated.

## 7) Data security

- App data is stored locally on the device.
- Data transmission performed by the app (public JSON fetch) uses HTTPS.
- You can remove local data by uninstalling the app or replacing data with restore flows.

## 8) Children

The app is intended for teacher use.  
Any student-related information entered into the app is controlled by the teacher/user on their own device.

## 9) Contact

For privacy questions: `isasari@gmail.com`
