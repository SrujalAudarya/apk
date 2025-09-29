# 🌿 BlueCarbon NGO Mobile App

The BlueCarbon Mobile Application is an Android tool for NGOs engaged in ecological restoration. The app allows field agents to track and verify their projects, such as planting mangroves, and facilitates the transparent process of earning carbon credits.

---

## ✨ Features

* **Authentication:** Secure login and registration using **Email/Password** and **Google Sign-In**. The app includes a dedicated profile setup page for new users.
* **Profile Management:** A Profile screen displays user details, and an **Update Profile** page allows for editing information and changing the profile picture.
* **Data Capture & Upload:** Users can upload **multiple photos and videos** of plantation sites. The app captures essential project data, including **Project Title, Species/Quantity, and GPS Location**.
* **Dashboard Metrics:** The home screen provides a quick overview of key metrics, such as **Total Plantations Uploaded** and **Carbon Credits Earned**.
* **Onboarding Flow:** A three-screen walkthrough for new users explains the app's core functions: **Plant, Upload, and Earn**.

---

## 🛠️ Technology Stack

* **Platform:** Android (Java)
* **Authentication:** Firebase Authentication
* **Database:** Firebase Realtime Database
* **UI:** Material Design Components

---

## ⚙️ Setup and Configuration

To run this project, you must set up your Firebase project:

1.  Create a new project in the **Firebase Console**.
2.  Enable **Firebase Authentication** (Email/Password and Google).
3.  Set up **Realtime Database**.
4.  Copy your `google-services.json` file into the `app/` directory of the project.
