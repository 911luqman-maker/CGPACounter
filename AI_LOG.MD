# 🤖 AI Contribution Log (AI_LOG.MD)

**Project Name:** CGPA Counter Pro
**Developer:** Luqman
**AI Assistant:** Android Studio AI (Gemini-based)

This log documents the collaboration between the developer and the AI assistant in the development of the CGPA Counter Pro mobile application.

## 🛠️ Technical Improvements & Bug Fixes

### 1. Database & Persistence
- **Fixed Duplicate Constructor**: Resolved a compilation error in `DatabaseHelper.java` where multiple constructors were defined. Unified database initialization and default user creation logic.
- **Improved Data Integrity**: Moved test user creation to the `onCreate` lifecycle method to ensure consistent database state.

### 2. UI/UX & Navigation
- **Fixed Chart Rendering**: Resolved an issue where `ChartFragment` showed no output. Implemented a data persistence mechanism to handle `ViewPager2` fragment recreation and improved fragment-to-fragment communication using correct Fragment tags.
- **Enhanced Navigation**:
    - Integrated `MaterialToolbar` with `MainActivity`.
    - Implemented a functional `NavigationView` (Side Drawer) with links to all modules.
    - Added a functional Logout system with a confirmation dialog.
- **Tabbed Interface**: Wired `ViewPager2` with `TabLayout` for smooth navigation between Calculator, Charts, and Target modules.
- **PDF Report Generation**: Integrated the `iTextPDF` library to allow users to export their academic results into a professional PDF report, fulfilling the requirement for third-party API integration.

### 3. Security & Compliance (CLO 2 Requirements)
- **Secure Authentication**: Upgraded `SessionManager` to use `EncryptedSharedPreferences` for storing user session data, protecting it from being read by other apps.
- **Password Hashing**: Implemented SHA-256 hashing for user passwords in `DatabaseHelper.java` to ensure passwords are never stored in plain text.

### 4. Build System & Modernization
- **Java 17 Migration**: Updated `sourceCompatibility` and `targetCompatibility` to Java 17 to resolve obsolescence warnings and improve performance.
- **SDK Update**: Upgraded `compileSdk` to 35 to support the latest Android features and dependency requirements.
- **Jetifier Removal**: Disabled the deprecated Jetifier tool to modernize the build process and reduce build times.

## 📝 Documentation Support
- **User Manual**: Assisted in generating a comprehensive user manual detailing app features and security protocols.
- **Project Structure**: Analyzed and optimized the project structure to meet course submission requirements.

---
*Generated for submission of CLO 2: Mobile Application Development*
