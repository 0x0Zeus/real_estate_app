# Estate App - React Native Real Estate Application

A modern React Native mobile application for real estate discovery and property browsing, built with Expo and TypeScript.

## 📱 Overview

Estate App is a mobile application designed to help users discover and explore real estate properties. The app features a clean, modern UI with property listings, agent profiles, city-based property searches, and categorized property types.

## ✨ Features

### 🏠 Property Discovery
- **Staff Picks**: Curated selection of featured properties with pricing and specifications
- **Property Categories**: Browse properties by type (Forest, Store, Warehouse, Rain, Office, Beach)
- **City-based Search**: Explore properties in different cities (Jakarta Selatan, Bandung, Bekasi)

### 👥 Agent Profiles
- **Best Agents**: View top-performing real estate agents
- **Agent Statistics**: See agent performance metrics (properties sold)
- **Agent Profiles**: Browse agent photos and contact information

### 🎨 User Interface
- **Modern Design**: Clean, intuitive interface with custom styling
- **Custom Fonts**: Poppins font family for enhanced typography
- **Responsive Layout**: Optimized for mobile devices
- **Tab Navigation**: Easy navigation between different sections

### 📱 Navigation
- **Bottom Tab Navigation**: Home, Favorites, TV News, and Settings tabs
- **Smooth Transitions**: Seamless navigation experience
- **Custom Icons**: Tailored icons for each navigation section

## 🛠️ Technology Stack

- **Framework**: React Native 0.72.6
- **Platform**: Expo ~49.0.15
- **Language**: TypeScript 5.1.3
- **Navigation**: React Navigation 6.x
- **Fonts**: Custom Poppins font family
- **Styling**: React Native StyleSheet

## 📦 Dependencies

### Core Dependencies
- `react`: 18.2.0
- `react-native`: 0.72.6
- `expo`: ~49.0.15
- `typescript`: ^5.1.3

### Navigation
- `@react-navigation/native`: ^6.1.9
- `@react-navigation/bottom-tabs`: ^6.5.11

### Expo Modules
- `expo-font`: ~11.4.0
- `expo-splash-screen`: ~0.20.5
- `expo-status-bar`: ~1.6.0

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (`npm install -g @expo/cli`)
- iOS Simulator (for iOS development)
- Android Studio (for Android development)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd estate-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   expo start
   ```

4. **Run on specific platforms**
   ```bash
   # iOS
   npm run ios
   # or
   expo start --ios

   # Android
   npm run android
   # or
   expo start --android

   # Web
   npm run web
   # or
   expo start --web
   ```

## 📁 Project Structure

```
estate-app/
├── app/
│   └── home.jsx              # Main home screen component
├── assets/
│   ├── fonts/                # Custom Poppins fonts
│   ├── icons/                # App icons and UI icons
│   └── images/               # Property and agent images
├── components/
│   ├── agents.jsx            # Agent profiles component
│   ├── categories.jsx        # Property categories component
│   ├── cities.jsx            # City listings component
│   ├── discovers.jsx         # Staff picks component
│   └── header.jsx            # App header component
├── constant/
│   ├── icons.js              # Icon imports
│   └── theme.js              # Font theme configuration
├── data/
│   └── utils.ts              # Mock data for properties, agents, cities
├── styles/
│   └── homepage.style.js     # Main styling definitions
├── App.js                    # Main app component with navigation
├── app.json                  # Expo configuration
├── package.json              # Dependencies and scripts
└── tsconfig.json             # TypeScript configuration
```

## 🎨 Design System

### Colors
- **Primary Background**: #FAFAFA
- **Card Background**: #FFFFFF
- **Text Primary**: #151619
- **Text Secondary**: #6B6978
- **Accent**: #F7AF4B
- **Icon Background**: #F7F6F9

### Typography
- **Font Family**: Poppins
- **Weights**: Regular, Medium, SemiBold, Bold
- **Sizes**: 8px - 24px

### Components
- **Cards**: Rounded corners (8-10px radius)
- **Buttons**: Circular design for categories
- **Images**: Consistent aspect ratios and rounded corners

## 📱 Screens

### Home Screen
- App header with title and notification bell
- Property categories horizontal scroll
- Staff picks property cards
- Best agents horizontal list
- Cities vertical list

### Navigation Tabs
- **Home**: Main property discovery interface
- **Favorites**: Saved properties (placeholder)
- **TV News**: News and updates (placeholder)
- **Settings**: App settings (placeholder)

## 🔧 Configuration

### Expo Configuration (`app.json`)
- App name: "7days-reactnative"
- Version: 1.0.0
- Orientation: Portrait
- Supported platforms: iOS, Android, Web

### TypeScript Configuration
- Extends Expo's base TypeScript configuration
- Supports modern TypeScript features

## 🚀 Deployment

### Building for Production

1. **Configure app.json** with your app details
2. **Build the app**:
   ```bash
   expo build:android
   expo build:ios
   ```

3. **Publish updates**:
   ```bash
   expo publish
   ```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is private and proprietary.

## 📞 Support

For support and questions, please contact the development team.

---

**Note**: This is a demo application built as part of a 7-day React Native development challenge. Some features may be placeholder implementations ready for future development.
