# BooksBound - Book Store Mobile Application

https://img.shields.io/badge/Flutter-3.19.0-blue?logo=flutter
https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black
https://img.shields.io/badge/Dart-2.19.0-blue?logo=dart
https://img.shields.io/badge/State%2520Management-Provider-orange
https://img.shields.io/badge/License-MIT-green
https://img.shields.io/badge/Platform-Android%2520%257C%2520iOS-lightgrey


## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
](https://img.shields.io/badge/Flutter-3.19.0-blue?logo=flutter
https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black
https://img.shields.io/badge/Dart-2.19.0-blue?logo=dart
https://img.shields.io/badge/State%2520Management-Provider-orange
https://img.shields.io/badge/License-MIT-green
https://img.shields.io/badge/Platform-Android%2520%257C%2520iOS-lightgrey

A professional, feature-rich cross-platform mobile application for browsing, purchasing, and managing books. Built with Flutter and powered by Firebase, booksBound delivers a seamless e-commerce experience with modern architecture, scalable design, and comprehensive admin capabilities.

📋 Table of Contents
Features

Tech Stack

Project Structure

Installation

Configuration

Architecture

Screenshots

Demo

API Reference

Testing

Deployment

Contributing

Support

License

Acknowledgements

✨ Features
🎯 User Features
Feature	Description	Status
Authentication	Secure login with Email/Password & Social providers	✅ Implemented
Book Catalog	Browse by genre, author, bestsellers, new arrivals	✅ Implemented
Advanced Search	Real-time search with filters and sorting	✅ Implemented
Shopping Cart	Persistent cart with quantity management	✅ Implemented
Order Management	Order history, tracking, and status updates	✅ Implemented
Wishlist	Save books for future purchases	✅ Implemented
Reviews & Ratings	Rate books, write reviews, like others' reviews	✅ Implemented
Profile Management	Edit profile, change password, manage addresses	✅ Implemented
👨‍💼 Admin Features
Feature	Description	Status
Book Management	Full CRUD operations for books	✅ Implemented
User Management	View and manage user accounts	✅ Implemented
Review Moderation	Approve/delete user reviews	✅ Implemented
Analytics Dashboard	Sales insights and user statistics	✅ Implemented
Order Management	Process and update order statuses	✅ Implemented
🛠️ Tech Stack
Frontend
https://img.shields.io/badge/Flutter-3.19.0-02569B?logo=flutter
https://img.shields.io/badge/Dart-2.19.0-0175C2?logo=dart

Backend & Infrastructure
https://img.shields.io/badge/Firebase-Authentication-FFCA28?logo=firebase
https://img.shields.io/badge/Firestore-Database-FFCA28?logo=firebase
https://img.shields.io/badge/Storage-FFCA28?logo=firebase

State Management & Architecture
https://img.shields.io/badge/Provider-6.1.1-orange
https://img.shields.io/badge/Architecture-Feature--Based-blue

Development Tools
https://img.shields.io/badge/IDE-VS%2520Code-007ACC?logo=visual-studio-code
https://img.shields.io/badge/Version%2520Control-Git-F05032?logo=git
https://img.shields.io/badge/API%2520Testing-Postman-FF6C37?logo=postman

📁 Project Structure
plaintext
booksbound/
│
├── core/                          # Core application components
│   ├── constants/                 # App-wide constants and configurations
│   │   ├── app_constants.dart    # App strings, keys, and enums
│   │   └── firebase_constants.dart # Firebase configurations
│   ├── theme/                     # UI Theme and styling
│   │   ├── app_theme.dart        # Theme data and colors
│   │   └── text_styles.dart      # Typography system
│   └── utils/                     # Utility functions
│       ├── validators.dart       # Form validations
│       ├── helpers.dart          # Helper functions
│       └── extensions.dart       # Dart extensions
│
├── features/                      # Feature-based modules (Clean Architecture)
│   ├── auth/                      # Authentication flow
│   │   ├── screens/              # Login, Register, Forgot Password
│   │   ├── providers/            # Auth state management
│   │   └── services/             # Auth-related services
│   │
│   ├── admin/                     # Admin functionalities
│   │   ├── analytics/            # Sales analytics dashboard
│   │   │   ├── screens/          # Analytics UI
│   │   │   ├── providers/        # Analytics state
│   │   │   └── services/         # Analytics data fetching
│   │   ├── manageBooks/          # Book CRUD operations
│   │   ├── manageReviews/        # Review moderation
│   │   └── manageUsers/          # User management
│   │       ├── screens/          # User management UI
│   │       ├── providers/        # User state
│   │       └── services/         # User data operations
│   │
│   ├── home/                     # Home screen with listings
│   ├── bookDetails/              # Book detail page
│   ├── cart/                     # Shopping cart
│   ├── search/                   # Search functionality
│   ├── profile/                  # User profile
│   ├── editProfile/              # Profile editing
│   ├── changePassword/           # Password change
│   ├── wishlist/                 # Wishlist management
│   ├── splash/                   # Splash screen
│   └── layout/                   # App layout (navigation, drawers)
│
├── models/                       # Data models
│   ├── book_model.dart          # Book data structure
│   ├── user_model.dart          # User data structure
│   ├── order_model.dart         # Order data structure
│   └── review_model.dart        # Review data structure
│
├── providers/                    # Global state providers
│   ├── auth_provider.dart       # Global auth state
│   ├── cart_provider.dart       # Global cart state
│   └── theme_provider.dart      # Theme switching
│
├── routes/                       # Navigation and routing
│   ├── app_router.dart          # Route definitions
│   └── route_names.dart         # Route constants
│
├── services/                     # Global services
│   ├── firebase_service.dart    # Firebase initialization
│   ├── auth_service.dart        # Authentication service
│   └── database_service.dart    # Firestore operations
│
├── widgets/                      # Reusable UI components
│   ├── common/                  # Common widgets
│   ├── book/                    # Book-related widgets
│   └── forms/                   # Form widgets
│
├── assets/                       # Static assets
│   ├── images/                  # App images
│   ├── icons/                   # App icons
│   └── fonts/                   # Custom fonts
│
├── test/                         # Test files
├── docs/                         # Documentation
└── scripts/                      # Build and deployment scripts
⚙️ Installation
Prerequisites
Flutter SDK (>= 3.19.0) - Download

Dart SDK (>= 2.19.0) - Bundled with Flutter

Firebase Account - Create Project

Android Studio / VS Code with Flutter extensions

Physical Device or Emulator

Step 1: Clone Repository
bash
git clone https://github.com/your-username/booksBound.git
cd booksBound
Step 2: Install Dependencies
bash
flutter pub get
Step 3: Firebase Setup
Android Configuration
Create Firebase project at console.firebase.google.com

Add Android app with package name: com.example.booksbound

Download google-services.json

Place in: android/app/google-services.json

iOS Configuration
Add iOS app in Firebase console

Download GoogleService-Info.plist

Place in: ios/Runner/GoogleService-Info.plist

Step 4: Enable Firebase Services
Enable these services in Firebase Console:

Authentication → Enable Email/Password

Firestore Database → Create database in test mode

Storage → Create storage bucket

Step 5: Configure Environment Variables
Create .env file in root directory:

env
# Firebase Configuration
FIREBASE_API_KEY=your_api_key_here
FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_STORAGE_BUCKET=your-project.appspot.com
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id

# App Configuration
APP_NAME=booksBound
APP_VERSION=1.0.0
SUPPORT_EMAIL=support@booksbound.com
Step 6: Run the Application
bash
# For development
flutter run --debug

# For production profile
flutter run --profile

# Specific device
flutter run -d "device_name"
🔧 Configuration
Firebase Security Rules
Update your Firestore rules in Firebase Console:

javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Public read access for books
    match /books/{bookId} {
      allow read: if true;
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.isAdmin == true;
    }
    
    // User-specific data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Orders - users can read their own, admins can read all
    match /orders/{orderId} {
      allow read: if request.auth != null && 
        (resource.data.userId == request.auth.uid || 
         get(/databases/$(database)/documents/users/$(request.auth.uid)).data.isAdmin == true);
      allow create: if request.auth != null && request.auth.uid == request.resource.data.userId;
      allow update: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.isAdmin == true;
    }
    
    // Reviews
    match /reviews/{reviewId} {
      allow read: if true;
      allow write: if request.auth != null;
      allow delete: if request.auth != null && 
        (request.auth.uid == resource.data.userId || 
         get(/databases/$(database)/documents/users/$(request.auth.uid)).data.isAdmin == true);
    }
  }
}
Storage Security Rules
javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /book_covers/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null && 
        request.resource.size < 5 * 1024 * 1024 && 
        request.resource.contentType.matches('image/.*');
    }
    
    match /user_profiles/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null && 
        request.auth.uid == userId;
    }
  }
}
🏗️ Architecture
Architecture Overview
text
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│  (Screens, Widgets, Providers - features/ directory)    │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                   Business Logic Layer                   │
│       (Providers, Services - providers/, services/)      │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                      Data Layer                          │
│       (Firebase Services, Models - models/)             │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    External Services                     │
│               (Firebase, APIs, Storage)                  │
└─────────────────────────────────────────────────────────┘
State Management Flow
dart
// Example Provider Structure
class BookProvider with ChangeNotifier {
  final BookService _bookService;
  List<Book> _books = [];
  bool _isLoading = false;
  
  // Constructor with dependency injection
  BookProvider(this._bookService);
  
  // Business logic methods
  Future<void> fetchBooks() async {
    _isLoading = true;
    notifyListeners();
    
    try {
      _books = await _bookService.getBooks();
    } catch (e) {
      // Error handling
    }
    
    _isLoading = false;
    notifyListeners();
  }
  
  // Getters
  List<Book> get books => _books;
  bool get isLoading => _isLoading;
}
Dependency Injection
dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        ChangeNotifierProvider(create: (_) => CartProvider()),
        ChangeNotifierProvider(create: (_) => ThemeProvider()),
        // Feature providers
        ChangeNotifierProvider(create: (_) => BookProvider(BookService())),
      ],
      child: MyApp(),
    ),
  );
}
📸 Screenshots
Home Screen	Book Details	Shopping Cart	Admin Dashboard
https://docs/screenshots/home.png	https://docs/screenshots/details.png	https://docs/screenshots/cart.png	https://docs/screenshots/admin.png
User Profile	Search	Wishlist	Checkout
https://docs/screenshots/profile.png	https://docs/screenshots/search.png	https://docs/screenshots/wishlist.png	https://docs/screenshots/checkout.png
🎥 Demo
Live Demo Video
https://img.shields.io/badge/Watch-Demo_Video-red?logo=youtube

Demo Credentials
User Account
text
Email: demo.user@booksbound.com
Password: Demo@123
Admin Account
text
Email: admin@booksbound.com
Password: Admin@123
📚 API Reference
Firebase Firestore Collections
Collection	Description	Structure
books	Book catalog	{id, title, author, description, price, category, rating, imageUrl, stock, createdAt}
users	User profiles	{uid, email, name, phone, address, isAdmin, createdAt, cart, wishlist}
orders	User orders	{id, userId, items, total, status, shippingAddress, paymentMethod, createdAt}
reviews	Book reviews	{id, bookId, userId, rating, comment, likes, createdAt}
categories	Book categories	{id, name, description, imageUrl}
Authentication Endpoints
FirebaseAuth.instance.signInWithEmailAndPassword()

FirebaseAuth.instance.createUserWithEmailAndPassword()

FirebaseAuth.instance.signInWithGoogle()

FirebaseAuth.instance.sendPasswordResetEmail()

🧪 Testing
Unit Tests
bash
# Run all unit tests
flutter test

# Run specific test file
flutter test test/unit/auth_provider_test.dart

# Generate test coverage report
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
Widget Tests
bash
# Run widget tests
flutter test test/widget_test.dart
Integration Tests
bash
# Run integration tests
flutter drive --target=test_driver/app.dart
Test Structure
text
test/
├── unit/                    # Unit tests
│   ├── providers/          # Provider tests
│   ├── services/           # Service tests
│   └── models/             # Model tests
├── widget/                 # Widget tests
└── integration/            # Integration tests
🚀 Deployment
Android Deployment
Configure Keystore

bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
Update android/app/build.gradle

gradle
android {
    ...
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
Build APK

bash
flutter build apk --release
Build App Bundle

bash
flutter build appbundle --release
iOS Deployment
Update iOS Configuration

bash
cd ios
pod install
Configure App in Xcode

Update bundle identifier

Set version and build number

Configure signing certificates

Build for Distribution

bash
flutter build ios --release
Upload to App Store Connect

Use Xcode or Transporter app

🤝 Contributing
We welcome contributions! Please follow these steps:

Development Workflow
Fork the Repository

Create Feature Branch

bash
git checkout -b feature/amazing-feature
Commit Changes

bash
git commit -m 'Add amazing feature'
Push to Branch

bash
git push origin feature/amazing-feature
Open Pull Request

Code Style Guidelines
Follow Dart Style Guide

Use meaningful variable and function names

Add comments for complex logic

Write tests for new features

Update documentation accordingly

Pull Request Template
markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Screenshots (if applicable)

## Related Issues
Closes #(issue number)
📞 Support
Technical Support
Primary Contact: Shazil Mahmood

Email: shazilm239@gmail.com

Secondary Email: digistrikes299@gmail.com

Phone: +92 313 1267143

Office Hours: 9:00 AM - 5:00 PM (PKT)

Issue Reporting
GitHub Issues: Create New Issue

Email Support: Send detailed issue description with:

Device information

Steps to reproduce

Screenshots/videos

Error logs

Documentation
User Guide: docs/user-guide.md

Admin Manual: docs/admin-manual.md

API Documentation: docs/api-reference.md

FAQ: docs/faq.md

Community
Discord Server: Join Community

Stack Overflow: Tag questions with [booksbound]

Twitter: @booksbound_app

📄 License
text
MIT License

Copyright (c) 2024 booksBound

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
See the LICENSE file for details.

🙏 Acknowledgements
Development Team
Project Lead: Shazil Mahmood

UI/UX Design: Design Team

Backend Architecture: Firebase Team

Quality Assurance: Testing Team

Special Thanks
Aptech eProjects Team for guidance and support

Flutter Community for excellent documentation

Firebase Team for robust backend solutions

Open Source Contributors for amazing packages

Technologies Used
Flutter Framework by Google

Firebase by Google

Provider for state management

Various open-source packages from pub.dev

📊 Project Status
https://img.shields.io/github/last-commit/your-username/booksBound
https://img.shields.io/github/issues/your-username/booksBound
https://img.shields.io/github/issues-pr/your-username/booksBound
https://img.shields.io/github/stars/your-username/booksBound

Current Version: 1.0.0
Next Release: 1.1.0 (Scheduled: Q2 2024)
Active Development: Yes
Maintenance: Regular updates and bug fixes

⭐ Support the Project
If you find this project useful, please consider:

Give a Star ⭐ on GitHub

Share with your network

Contribute to the codebase

Report issues and suggestions

Donate to support development

Built with ❤️ by Muhammad Shazil | Part of Aptech eProject Program

For educational purposes and professional development


)
