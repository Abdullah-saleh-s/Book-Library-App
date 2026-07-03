# Kitabi - Book Library App

A Flutter mobile application built with clean architecture principles for managing and browsing a collection of books. The app is called **"Kitabi"** (Your Gateway to Knowledge) and supports multiple languages (Arabic & English) with a beautiful dark theme UI.

## Overview

Kitabi is a comprehensive book management and e-commerce application that allows users to:
- Browse and search for books
- View detailed book information with ratings and reviews
- Manage your personal book library
- Track reading progress
- Purchase books with in-app pricing
- Access free book previews
- Organize books by categories
- Support for bilingual interface (Arabic & English)
- User authentication and profile management

## Key Features

### 🏠 Home Screen
- Personalized greeting based on time of day ("Good Evening")
- Continue Reading section with progress tracking
- Display reading progress with visual indicators
- Top-rated books section with star ratings (4.9★)
- Free books collection
- Quick access to search and notifications
- Bottom navigation for easy access to main features

### 🔍 Browse & Search
- Search functionality to find books by title or author
- Browse books by multiple categories
- View detailed book information
- Star ratings and review counts display
- New books section (الكتب الجديدة)
- Top-rated books section (الكتب الأعلى تقييما)
- Free books section (الكتب المجانية)

### 📚 Book Details Page
- Book cover image with high-quality display
- Wishlist/favorite functionality (heart icon)
- Book title, subtitle, and author information
- Category tags (e.g., "PROGRAMMING")
- Star rating with review count
- Pricing information with free preview option
- "Buy" button for purchases
- Back navigation
- Responsive design for different screen sizes

### 💳 Purchase & Preview System
- Free preview option for sample content
- Purchase button with price display (e.g., $39.99, 45.0$)
- Integration for seamless book acquisition
- Pricing flexibility for different markets

### 📖 Book Reader
- In-app reading capability
- View book content with proper formatting
- Academic and technical books support
- Digital circuit diagrams and technical content display
- Responsive page navigation

### 👤 User Authentication & Profile

**Login Screen:**
- Email input field
- Password input field with visibility toggle
- "Forgot Password?" link
- Sign-in button
- Sign-up redirect link for new users

**Registration Screen:**
- Full name input field
- Email input field
- Password input field with visibility toggle
- Password confirmation field with visibility toggle
- Create account button
- Already have an account? login link

### ⚙️ Settings & Navigation Drawer
- User profile management
- Dark mode toggle
- Language selection (Arabic/English)
- Logout functionality
- Menu items:
  - الرئيسية (Home)
  - استكشف (Explore)
  - مكتبتي (My Library)
  - الملف الشخصي (Profile)
  - الإعدادات (Settings)
  - الوضع الليلي (Dark Mode)
  - تسجيل خروج (Logout)

## Screenshots

### 1. Home Screen (Dark Theme)
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 12 PM (2)" src="https://github.com/user-attachments/assets/43424bb1-373c-4907-8855-962c7f098918" />

### 2. Browse & Categories (Light Theme)
Grid view of books with cover images, titles, authors, and ratings. Shows various book categories and collections.
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 13 PM" src="https://github.com/user-attachments/assets/1142a548-67d3-4539-afff-f389a91ed262" />

### 3. Book Details Page
Comprehensive book information including cover image, title, author, category, ratings (4.9 with 1100 reviews), price ($39.99), and purchase/preview options.
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 14 PM" src="https://github.com/user-attachments/assets/9d3da41d-5fa2-4c5f-9a80-346d0fb38561" />

### 4. Book Details with Purchase Card
Close-up view of book card showing pricing options and "Buy for 39.99$" button.
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 13 PM (2)" src="https://github.com/user-attachments/assets/88ea2460-8288-4dc1-ab6d-0025319c9131" />

### 5. Login Screen
Beautiful dark theme login interface with email and password fields, password recovery link, and sign-up option.
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 11 PM" src="https://github.com/user-attachments/assets/0b0a5a8a-5377-44d1-aba3-2ebd5261cfc2" />

### 6. Registration Screen - Part 1
User registration form with full name and email fields for new account creation.
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 12 PM (1)" src="https://github.com/user-attachments/assets/24e5a95e-d71e-4c92-a66f-57ca4beaf9f3" />

### 8. Navigation Drawer
Side menu showing user profile, all navigation options, settings, dark mode toggle, and logout button.
<img width="540" height="1230" alt="screenshot Image 2026-06-12 at 7 24 12 PM" src="https://github.com/user-attachments/assets/d8169d33-7f94-4948-b890-61d43c355775" />


## Technologies Used

- **Flutter**: Cross-platform mobile development framework
- **Dart**: Programming language
- **Clean Architecture**: Structural design pattern
- **Localization**: Multi-language support (Arabic & English)
  - `intl` package for internationalization
  - `flutter_localizations` for localized widgets
- **Dark Mode Support**: Theme management with provider
- **State Management**: Provider / BLoC / GetX
- **Authentication**: Firebase Authentication or custom backend
- **Database**: Firebase Firestore or SQLite for local storage
- **Payment Integration**: Stripe or local payment gateway
- **API Integration**: REST API for book data and operations

## UI/UX Features

- **Modern Dark Theme**: Eye-friendly dark color scheme
- **Bilingual Support**: Full Arabic and English interface with RTL support
- **Responsive Design**: Optimized for different screen sizes
- **Intuitive Navigation**: Bottom navigation bar + drawer menu
- **Progress Tracking**: Visual progress indicators for reading
- **Rich Content**: Support for diagrams, tables, and formatted text
- **Smooth Animations**: Transitions and interactions
- **Accessibility**: Proper labeling and gesture support

## Getting Started

### Prerequisites
- Flutter SDK (v3.0+)
- Dart SDK (v3.0+)
- Android Studio / Xcode
- Android Emulator / iOS Simulator (optional)
- Git

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/Abdullah-saleh-s/Book-Library-App.git
cd Book-Library-App
```

2. **Install dependencies:**
```bash
flutter pub get
```

3. **Generate localization files (if using intl):**
```bash
flutter gen-l10n
```

4. **Run the application:**
```bash
flutter run
```


## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Code Style

- Follow Dart conventions and style guides
- Use meaningful variable and function names
- Add comments for complex logic
- Maintain consistent formatting with `dart format`

## Testing

```bash
# Run unit tests
flutter test

# Run integration tests
flutter test integration_test
```

## Build & Release

### Build APK (Android)
```bash
flutter build apk --release
```



## Developers

### **Abdullah Saleh**
### **Bashar Galal**
### **Aymen Adnan**
### **Khaled Saeed**
### **Hamza Abdulmotaleb**

- GitHub: [@Abdullah-saleh-s](https://github.com/Abdullah-saleh-s)

---

**Project Name**: Kitabi - Your Gateway to Knowledge  
**Last Updated**: June 2026  
**App Version**: 1.0.0
