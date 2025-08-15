# 🚀 Flutter Portfolio - Ziad Ehap

A modern, responsive Flutter portfolio website showcasing skills, projects, and professional experience. Built with Flutter Web and featuring smooth animations, dark theme, and email integration.

## ✨ Features

- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Modern UI/UX**: Dark theme with gradient effects and smooth animations
- **Interactive Sections**:
  - Hero section with animated introduction
  - Skills showcase with hover effects
  - Project gallery with detailed cards
  - Contact form with EmailJS integration
  - About, Education, and Experience sections
- **Smooth Navigation**: Animated scroll-to-section navigation
- **Email Integration**: Working contact form using EmailJS
- **Cross-platform**: Runs on Web, Android, iOS, Windows, macOS, and Linux

## 🛠️ Tech Stack

- **Framework**: Flutter 3.7.2+
- **State Management**: GetX
- **Animations**: Flutter Animate
- **HTTP Requests**: HTTP package
- **Email Service**: EmailJS
- **UI Components**: Custom widgets with Material Design

## 📱 Sections

1. **Home**: Hero section with introduction and call-to-action
2. **About**: Personal information and professional summary
3. **Skills**: Technical skills organized by categories:
   - Languages (Flutter, Dart, SQL, PHP)
   - Developer Tools (VS Code, Android Studio, Git, GitHub)
   - Frameworks (Riverpod, BLoC, Cubit, GetX)
   - APIs & Backend (RESTful APIs, Firebase, Supabase, MySQL)
   - Architecture (MVVM, MVC, Database Design, SDKs)
   - Storage (SQLite, SharedPreferences, Offline Storage, AdMob)
4. **Education**: Academic background and certifications
5. **Experience**: Professional work experience
6. **Projects**: Portfolio of completed projects including:
   - Elsafty App (Medical platform)
   - Sports Fields Booking App
   - E-Commerce App
   - Task Manager App
   - AI Chatbot
7. **Contact**: Contact form and social media links

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (3.7.2 or higher)
- Dart SDK
- IDE (VS Code, Android Studio, or IntelliJ)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/flutter-portfolio.git
   cd flutter-portfolio
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   # For web
   flutter run -d chrome
   
   # For mobile (with device/emulator connected)
   flutter run
   
   # For desktop
   flutter run -d windows  # or macos/linux
   ```

### Email Configuration

To enable the contact form functionality:

1. Create an account at [EmailJS](https://www.emailjs.com/)
2. Set up your email service and template
3. Update the email configuration in `lib/core/person.dart`:
   ```dart
   emailVerify: EmailVerifyModel(
     serviceId: "your_service_id",
     templateId: "your_template_id",
     publicKey: "your_public_key",
   ),
   ```

## 📁 Project Structure

```
lib/
├── core/
│   ├── colors_manager.dart      # App color scheme
│   └── person.dart              # Data models and personal info
├── home_screen/
│   ├── widgets/
│   │   ├── about_widget.dart
│   │   ├── appbar_widget.dart
│   │   ├── background_widget.dart
│   │   ├── contact_widget.dart
│   │   ├── education_widget.dart
│   │   ├── experience_widget.dart
│   │   ├── home_widget.dart
│   │   ├── projects_widget.dart
│   │   └── skills_widget.dart
│   └── home_screen.dart         # Main screen layout
├── widgets/
│   └── reveal_on_scroll.dart    # Scroll animations
└── main.dart                    # App entry point
```

## 🎨 Customization

### Personal Information

Update your personal information in `lib/core/person.dart`:

```dart
static PersonModel ziad = PersonModel(
  name: "Your Name",
  nickName: 'Your Nickname',
  age: 25,
  // Update skills, projects, contact info, etc.
);
```

### Colors and Theme

Modify the color scheme in `lib/core/colors_manager.dart`:

```dart
class AppColors {
  static const Color primary = Color(0xFF6C63FF);
  static const Color secondary = Color(0xFF03DAC6);
  // Update other colors...
}
```

### Adding Projects

Add new projects to the `projectsList` in `person.dart`:

```dart
ProjectModel(
  title: 'Your Project',
  description: 'Project description',
  icon: Icons.your_icon,
  skills: ['Flutter', 'Dart', 'Firebase'],
  color: Colors.blue,
  buttons: [
    ProjectButton(
      icon: Icons.web,
      label: 'Live Demo',
      url: 'https://your-demo-url.com',
      color: Colors.green,
    ),
  ],
),
```

## 📦 Dependencies

```yaml
dependencies:
  flutter: sdk: flutter
  cupertino_icons: ^1.0.8
  simple_gradient_text: ^1.3.0
  get: ^4.7.2
  flutter_animate: ^4.5.2
  url_launcher: ^6.3.2
  visibility_detector: ^0.4.0+2
  http: ^1.5.0
```

## 🌐 Deployment

### Web Deployment

1. **Build for web**
   ```bash
   flutter build web --release
   ```

2. **Deploy to hosting service** (GitHub Pages, Netlify, Vercel, etc.)
   - Upload the `build/web` folder contents
   - Configure your domain and SSL

### Mobile Deployment

1. **Android**
   ```bash
   flutter build apk --release
   # or
   flutter build appbundle --release
   ```

2. **iOS**
   ```bash
   flutter build ios --release
   ```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

**Moemen Rady** 
- Email: moemen.elbidak@gmail.com
- Phone: +201221228088
- GitHub: [@moemenrady](https://github.com/moemenrady)
- LinkedIn: [moemen-rady](https://www.linkedin.com/in/moemen-rady)

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Material Design for UI guidelines
- EmailJS for email service integration
- All open-source contributors

---

⭐ **Star this repository if you found it helpful!**
