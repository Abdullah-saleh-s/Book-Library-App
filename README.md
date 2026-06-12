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
Shows personalized greeting, continue reading card with progress bar, and top-rated/free books sections with carousel navigation.

### 2. Browse & Categories (Light Theme)
Grid view of books with cover images, titles, authors, and ratings. Shows various book categories and collections.

### 3. Book Details Page
Comprehensive book information including cover image, title, author, category, ratings (4.9 with 1100 reviews), price ($39.99), and purchase/preview options.

### 4. Book Details with Purchase Card
Close-up view of book card showing pricing options and "Buy for 39.99$" button.

### 5. Login Screen
Beautiful dark theme login interface with email and password fields, password recovery link, and sign-up option.

### 6. Registration Screen - Part 1
User registration form with full name and email fields for new account creation.

### 7. Registration Screen - Part 2
Complete registration form with password confirmation field and create account button.

### 8. Navigation Drawer
Side menu showing user profile, all navigation options, settings, dark mode toggle, and logout button.

## Project Architecture

This project follows **Clean Architecture** with three main layers:

```
lib/
├── presentation/
│   ├── pages/
│   │   ├── home/
│   │   ├── book_details/
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── library/
│   │   ├── reader/
│   │   └── profile/
│   ├── widgets/
│   ├── state_management/
│   └── theme/
├── domain/
│   ├── entities/
│   │   ├── book.dart
│   │   ├── user.dart
│   │   └── review.dart
│   ├── repositories/
│   └── usecases/
└── data/
    ├── datasources/
    ├── models/
    └── repositories/
```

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

### Configuration

1. **Firebase Setup** (if using Firebase):
   - Create a Firebase project
   - Add Android and iOS apps to your project
   - Download `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
   - Place them in respective directories

2. **Localization Setup**:
   - Configure supported languages in `pubspec.yaml`
   - Place translation files in `lib/l10n/` directory

3. **API Configuration**:
   - Set API endpoints in environment configuration
   - Configure payment gateway credentials

## Dependencies

Key packages used in this project:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.0.0
  firebase_core: ^2.0.0
  cloud_firestore: ^4.0.0
  firebase_auth: ^4.0.0
  get_it: ^7.0.0
  intl: ^0.18.0
  flutter_localizations:
    sdk: flutter
```

## Features Roadmap

- [x] User authentication (Login/Register)
- [x] Browse books by categories
- [x] Book details page with pricing
- [x] Bilingual support (Arabic/English)
- [x] Dark mode
- [ ] Book purchasing system
- [ ] Reading progress tracking
- [ ] Wishlist functionality
- [ ] Book recommendations based on reading history
- [ ] Social sharing of reading progress
- [ ] Offline reading support
- [ ] Bookmark and highlight functionality
- [ ] Reading statistics and insights
- [ ] Rating and review system
- [ ] User book collections

## Project Structure Details

### Presentation Layer
- `pages/`: Complete screens (home, book details, auth, etc.)
- `widgets/`: Reusable UI components (book card, buttons, etc.)
- `state_management/`: Provider models and state classes
- `theme/`: Theme configuration and styling

### Domain Layer
- `entities/`: Business logic models
- `repositories/`: Abstract repository interfaces
- `usecases/`: Business logic implementation

### Data Layer
- `datasources/`: Remote (API) and local (SQLite/Firestore) data sources
- `models/`: Data transfer objects
- `repositories/`: Repository implementations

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

### Build iOS
```bash
flutter build ios --release
```

### Build Web
```bash
flutter build web --release
```

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

**Abdullah Saleh**
- GitHub: [@Abdullah-saleh-s](https://github.com/Abdullah-saleh-s)
- Email: [Your Email]

## Support

For support, email or open an issue on the GitHub repository.

---

**Project Name**: Kitabi - Your Gateway to Knowledge  
**Last Updated**: June 2026  
**App Version**: 1.0.0
