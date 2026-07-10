# 🎓 CGPA Counter

> **Mobile Application for Cumulative Grade Point Average Calculation**
> 
> Developed for: **CLO 2 - Digital Skills in Mobile Application Development**
> 
> MOHE LO 6: Digital Skills
> Develop By : Luqman(2024228706)

---

## 📱 About The Project

**CGPA Counter** is a comprehensive Android mobile application designed to help university students calculate, track, and analyze their Cumulative Grade Point Average (CGPA). The app features a user-friendly interface with dynamic semester management, visual charts, target calculator, and PDF report generation.

### 🎯 Key Features

- 📊 **CGPA Calculator** - Dynamic semester addition/removal with real-time calculation
- 📈 **Visual Charts** - Line chart & bar chart for CGPA progression tracking
- 🎯 **Target Calculator** - Calculate required GPA to achieve target CGPA
- 📤 **PDF Export** - Generate & share comprehensive academic reports
- 🔐 **User Authentication** - Secure login/register system (SQLite)
- 🎨 **Adaptive Theme** - Dynamic color scheme based on CGPA performance
- 🌐 **Bahasa Melayu** - Full Malay language support
- 📱 **Responsive UI** - Optimized for both phones and tablets

---

## 🖼️ Screenshots

| Login Screen | Calculator | Charts | Target |
|:---:|:---:|:---:|:---:|
| ![Login](screenshots/login.png) | ![Calculator](screenshots/calculator.png) | ![Chart](screenshots/chart.png) | ![Target](screenshots/target.png) |

---

## 🛠️ Built With

| Technology 		| 		Purpose	 			|
|---------------------	|-----------------------------------------------|						|
| **Java** 		| 	Primary programming language 		|
| **Android Studio** 	| 	IDE (Hedgehog 2023.1) 			|
| **SQLite** 		| 	Local database for user authentication 	|
| **SharedPreferences** | 	Session management 			|
| **MPAndroidChart**	| 	Chart visualization library 		|	
| **iTextPDF** 		| 	PDF report generation 			|
| **Material Design 3** | 	UI/UX design system 			|
| **ViewPager2** 	| 	Tab navigation 				|
| **CardView** 		| 	UI components 				|

---

## 📋 System Requirements

### Development Environment
- Android Studio Hedgehog 2023.1 or later
- Java Development Kit (JDK) 17
- Gradle 8.7
- Android Gradle Plugin 8.2.0
- Minimum SDK: API 24 (Android 7.0)
- Target SDK: API 34 (Android 14)

### Device Requirements
- Android 7.0 (Nougat) or higher
- Minimum 2GB RAM
- 50MB free storage space
- No internet required (offline capable)

---

## 📥 Installation

### Method 1: Install APK Directly
1. Download `CGPACounter_v1.0_release.apk` from the [Releases](https://github.com/911luqman-maker/CGPACounter/releases) section
2. Enable **"Install from Unknown Sources"** in device settings
3. Open the APK file and tap **Install**
4. Launch the app

### Method 2: Build from Source
1. Clone the repository:
   ```bash
   git clone https://github.com/911luqman-maker/CGPACounter.git