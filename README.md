# Vibe Coding Project 2: EMIC for Android

This project is the native Android implementation of the **English Movies In Indian Cinemas (EMIC)** frontend. It leverages the existing, highly scalable serverless backend hosted on Azure to deliver a fast, dedicated mobile experience.

## 🎯 Goal

The primary goal of this mobile app is to provide a clean, native interface for public users to quickly track and filter English movie releases in India by year.

## ✨ Features

| Feature | Implementation Detail | Status |
| :--- | :--- | :--- |
| **Movie List Display** | Shows a list of all retrieved movie releases using native list components. | In Progress |
| **Year Filtering** | Users can select a year (e.g., 2025, 2024) from a native dropdown/picker to filter the displayed results. | In Progress |
| **Native Performance** | Built using React Native for a faster, smoother user experience than a web-wrapped application. | In Progress |

## 🏗️ Architecture Stack

The architecture follows a standard mobile client/server pattern, keeping the backend infrastructure completely separate and reusable.

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Frontend (Mobile)** | **React Native / JavaScript** | The entire UI, logic, and presentation layer. This code compiles to native Android code. |
| **Backend (API)** | **Azure Functions (Node.js)** | The existing serverless API endpoint. It receives requests and queries the database. |
| **Database** | **Azure Cosmos DB (NoSQL API)** | Persistent storage for all movie release entries. |

## ⚙️ Local Development Setup (React Native)

To run this project locally, you must have the React Native environment properly configured, including Node.js and the Android SDK via Android Studio.

1.  **Clone the Repository:**
    ```bash
    git clone [your-new-repo-url]
    cd EMICMobilePublic
    ```
2.  **Install Dependencies:**
    ```bash
    npm install 
    ```
3.  **Configure API Endpoint:**
    * Find the live URL for your Azure Function (e.g., `https://emic-api-live.azurewebsites.net/api/get-movies`).
    * Create a simple configuration file (e.g., `src/config.js`) to store this base URL.
    * Ensure your data service calls use this configured URL.
4.  **Run on Android:**
    * Start an Android Emulator via Android Studio.
    * Run the application from the command line:
        ```bash
        npx react-native run-android
        ```

## 🚀 Deployment

The final application will be compiled into an Android App Bundle (`.aab`) via Android Studio's build tools and submitted to the Google Play Store.

---
*Created with Gemini AI*