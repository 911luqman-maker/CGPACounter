# 🎓 CGPA Counter Pro - User Manual

## 1. Introduction
CGPA Counter Pro is a mobile application designed to help students calculate, track, and plan their academic performance. It provides tools for semester-wise GPA calculation, cumulative CGPA tracking, visual progress charts, and target GPA planning.

## 2. Getting Started

### 2.1 Login and Registration
- **Registration**: Open the app and tap "Belum ada akaun? Daftar sini". Enter your email and password (minimum 6 characters).
- **Login**: Enter your registered email and password to access the app.
- **Secure Storage**: Your passwords are encrypted using SHA-256 hashing, and your session is stored securely using Android EncryptedSharedPreferences.

## 3. Core Features

### 3.1 📊 CGPA Calculator
- **Add Semester**: Tap the "TAMBAH SEMESTER" button to add a new semester card.
- **Enter Data**: Fill in your GPA (0.00 - 4.00) and the total credit hours for that semester.
- **Calculate**: Tap "KIRA CGPA" to see your cumulative CGPA and academic status (e.g., First Class, Second Class).
- **Reset**: Use the "RESET SEMUA" button to clear all inputs.

### 3.2 📈 Progress Chart
- View your performance visually through **Line Charts** and **Bar Charts**.
- The charts automatically update when you calculate your CGPA in the calculator tab.
- **Refresh**: Use the "REFRESH CHART" button to sync with the latest calculation.
- **Share**: Save a screenshot of your progress chart to your gallery.

### 3.4 📄 PDF Report Export
- After calculating your CGPA, you can generate a professional academic report.
- Tap **"DOWNLOAD LAPORAN PDF"** at the bottom of the Calculator tab.
- The app will generate a PDF containing your CGPA summary and semester breakdown.
- You can share this PDF via email, WhatsApp, or save it to your local storage.

## 4. Navigation
- Use the **Bottom Tabs** to switch between features.
- Use the **Side Navigation Drawer** (Hamburger menu) for quick access to specific modules or to **Logout**.

## 5. Security
- **Data Privacy**: Your data is stored locally in a secure SQLite database.
- **Session Management**: Secure logout ensures no unauthorized access to your academic data.


