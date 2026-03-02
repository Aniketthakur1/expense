Expense Tracker Application

A modern Flutter-based Expense Tracker App that helps users manage their daily expenses, monitor spending habits, and visualize financial data using charts. The app uses Firebase for authentication and cloud storage.

📱 Features

User authentication (Login / Signup)

Add, edit, and delete expenses

Categorized expense tracking

Real-time database sync

Graphical spending insights

Responsive UI design

🛠️ Tech Stack

Frontend: Flutter (Dart)

State Management: Provider

Backend: Firebase Authentication + Cloud Firestore

Charts: fl_chart package

📂 Project Structure
lib/
 ├── models/
 ├── providers/
 ├── screens/
 ├── widgets/
 └── main.dart
⚙️ Installation & Setup

1️⃣ Clone Repository

git clone https://github.com/Aniketthakur1/expense.git

cd your-repo-name
2️⃣ Install Dependencies
flutter pub get
3️⃣ Firebase Setup

Create Firebase project

Enable Authentication (Email/Password)

Create Firestore Database

Download config files:

Android → google-services.json

iOS → GoogleService-Info.plist

Place them in respective directories.

4️⃣ Run App
flutter run
