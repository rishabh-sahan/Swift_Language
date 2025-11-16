# Swift Programming Language - iOS Development Learning Repository

A comprehensive collection of iOS applications and educational projects built with Swift and SwiftUI, demonstrating various concepts from basic UI components to advanced machine learning implementations.

## 📋 Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Featured Projects](#featured-projects)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Project Categories](#project-categories)
- [Requirements](#requirements)
- [Usage](#usage)
- [Author](#author)

## 🎯 Overview

This repository serves as a comprehensive learning resource for iOS development using Swift and SwiftUI. It contains 48+ independent projects ranging from simple UI component examples to production-ready applications with backend integration, machine learning capabilities, and advanced iOS features.

**Repository Statistics:**
- **Total Projects:** 48+
- **Primary Language:** Swift 6.0
- **UI Framework:** SwiftUI
- **Repository Size:** 802 MB
- **Development Environment:** Xcode 15+

## 📁 Repository Structure

The repository is organized into several categories of projects, each focusing on different aspects of iOS development:

```
Swift-Programming-Language/
├── Complete Applications/
│   ├── campus-connect/          # Campus connectivity app (Active Development)
│   ├── Project/                 # Student Management System with Firebase
│   ├── WeatherApp/              # Weather app with API integration
│   ├── MvvmOfWeatherApi/        # Weather app with MVVM architecture
│   └── JokesApp/                # Jokes app with API
│
├── Machine Learning Projects/
│   ├── ImageClassification/     # ML model training
│   ├── CatAndDogClassification.mlproj/  # CreateML project
│   ├── ImageClassificationTestCatandDog/
│   ├── IDCardDataExtract/       # OCR for ID card data extraction
│   └── VisionKitDocumentEXtract/
│
├── UI Component Examples/
│   ├── Animation Examples/      # 4 animation projects
│   ├── Chart Examples/          # 4 chart implementation projects
│   └── UI Controls/             # Alert, Popover, Switch, Slider, etc.
│
├── Learning Resources/
│   ├── SwiftNotes.swiftpm/      # Swift fundamentals with playground
│   ├── Learning App/            # Educational content
│   └── ImageClassification.playground/
│
└── Architecture & Patterns/
    ├── MVVMDesignPattern/       # MVVM demonstration
    ├── StateAndBindings/        # SwiftUI state management
    └── NavigationController/    # Navigation patterns
```

## 🌟 Featured Projects

### 1. Campus Connect
**Path:** `/campus-connect/CampusConnect`
- **Status:** Active Development
- **Description:** Campus connectivity and management application
- **Type:** Complete iOS app with Xcode workspace

### 2. Student Management System
**Path:** `/Project`
- **Backend:** Firebase (Authentication, Database, Storage)
- **Features:**
  - User authentication (Login/Signup/Password Recovery)
  - Student profile management
  - Search functionality
  - CRUD operations for student records
- **Tech Stack:** SwiftUI + Firebase

### 3. Weather Application Suite
**Paths:** `/WeatherApp` and `/MvvmOfWeatherApi`
- **API Integration:** OpenWeatherMap API
- **Architecture:** MVVM (Model-View-ViewModel)
- **Features:**
  - Current weather display
  - Temperature and wind speed
  - Hourly forecasts
- **Demonstrates:** Clean architecture, API integration, reactive programming

### 4. ID Card Data Extraction
**Path:** `/IDCardDataExtract`
- **Technology:** Vision Framework + OCR
- **Features:**
  - Image selection from Photos
  - Text recognition (VNRecognizeTextRequest)
  - Intelligent parsing with regex patterns
  - Extract: Name, Branch, USN from ID cards
- **Demonstrates:** Computer Vision, ML in production apps

### 5. Image Classification (ML)
**Paths:** `/ImageClassification`, `/CatAndDogClassification.mlproj`
- **Framework:** CreateML
- **Model:** CatsDogsClassifier.mlmodel (binary classifier)
- **Dataset:** Training/Testing data in `/DataSet`
- **Features:**
  - Custom ML model training
  - Image classification testing
  - Dataset management

## 🛠 Technology Stack

### Core Technologies
- **Language:** Swift 6.0
- **UI Framework:** SwiftUI (declarative UI)
- **Build System:** Xcode with `.xcodeproj` files
- **Package Manager:** Swift Package Manager (`.swiftpm`)

### Apple Frameworks
- **AVFoundation** - Audio/Video playback
- **MapKit** - Location and mapping features
- **PhotosUI** - Photo library access
- **Vision** - Computer Vision and OCR
- **VisionKit** - Document scanning
- **CreateML** - Machine learning model training
- **Combine** - Reactive programming

### Backend & APIs
- **Firebase:**
  - Authentication
  - Realtime Database
  - Cloud Storage
- **OpenWeatherMap API** - Weather data
- **REST APIs** - Various integrations

### Architecture Patterns
- **MVVM** (Model-View-ViewModel)
- **SwiftUI State Management** (@State, @Published, @Binding)
- **MainActor** for concurrency
- **Combine** for reactive streams

## 🚀 Getting Started

### Requirements

- **macOS:** Ventura (13.0) or later
- **Xcode:** 15.0 or later
- **iOS Target:** iOS 16.0+
- **Swift:** 6.0
- **Apple Developer Account:** For device testing (optional)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Swift-Programming-Language
   ```

2. **Choose a project to run:**
   Navigate to any project directory and open the `.xcodeproj` file:
   ```bash
   cd WeatherApp
   open WeatherApp.xcodeproj
   ```

3. **For Swift Package projects:**
   ```bash
   cd SwiftNotes.swiftpm
   open Package.swift
   ```

4. **Build and Run:**
   - Select a simulator or connected device
   - Press `Cmd + R` to build and run
   - For previews: `Cmd + Option + P`

### Firebase Setup (for Student Management System)

1. Navigate to `/Project/Project/Project/`
2. The project includes `GoogleService-Info.plist` (Project ID: `pesce-project`)
3. For your own Firebase project:
   - Create a project at [Firebase Console](https://console.firebase.google.com)
   - Download your `GoogleService-Info.plist`
   - Replace the existing file
   - Enable Authentication and Realtime Database

### Weather API Setup

1. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)
2. Update the API key in the Weather app service file
3. Build and run

## 📚 Project Categories

### Complete Applications (7 projects)
Full-featured apps with backend integration and production-ready code:
- Campus Connect
- Student Management System
- Weather App (2 versions)
- Jokes App
- Audio Player
- Video Player
- Map View

### UI Component Examples (14 projects)
Learn SwiftUI components through hands-on examples:
- **Animations:** BigAndSmall, Rotation, Scaling, ShowAndHide
- **Charts:** Bar Charts, Line Charts, Pie Charts (with variations)
- **Controls:** Alert, Popover, Switch, Slider, Stepper, SegmentController

### Data & Navigation (11 projects)
Patterns for data handling and navigation:
- List View (with and without navigation)
- Text Fields (with data binding)
- Form Data Display
- Stack Layouts
- Tab Bar View
- Navigation Controller
- Presentation Controller
- State and Bindings
- Confirmation Dialogs

### Machine Learning & Vision (4 projects)
Computer Vision and ML integration:
- Image Classification Training
- Cat/Dog Classifier Testing
- ID Card OCR
- Document Scanning with VisionKit

### Architecture Patterns (2 projects)
Production-ready architecture examples:
- MVVM Design Pattern (Todo List)
- MVVM with Weather API

### Notifications (2 projects)
- Local Notifications
- Push Notifications

### Assignments (4 projects)
Coursework and exercises:
- Assignment 1, 2, 3
- Remainder Assignment
- Welcome Project

### Learning Resources (3 projects)
Educational materials and playgrounds:
- Swift Notes (Playground & Swift Package)
- Image Classification Playground
- Learning App

## 💡 Usage

### For Learners

1. **Start with UI Components:** Begin with simple examples like `AlertExample`, `ListView`
2. **Progress to State Management:** Explore `StateAndBindings`
3. **Learn Architecture:** Study `MVVMDesignPattern` and `MvvmOfWeatherApi`
4. **Advanced Topics:** Move to ML projects and Firebase integration

### For Developers

1. **Reference Implementations:** Use as reference for SwiftUI patterns
2. **Code Samples:** Copy and adapt code for your projects
3. **Architecture Examples:** See production MVVM implementation
4. **ML Integration:** Learn CreateML and Vision framework usage

### Running Individual Projects

Each project is independent:
```bash
# Navigate to project
cd <project-name>

# Open in Xcode
open <project-name>.xcodeproj

# Or use Xcode from menu
# File > Open > Select project folder
```

### Swift Playgrounds

For interactive learning:
```bash
# Open playground
open SwiftNotes.playground

# Or
open ImageClassification.playground
```

### Swift Package Projects

```bash
cd SwiftNotes.swiftpm
swift build    # Build the package
swift run      # Run if executable
```

## 🎓 Learning Path

### Beginner Level
1. **SwiftNotes.playground** - Learn Swift fundamentals
2. **UI Component Examples** - Understand SwiftUI basics
3. **StateAndBindings** - Learn state management
4. **ListView** - Master list-based UIs

### Intermediate Level
5. **NavigationController** - Navigation patterns
6. **FormDataDisplay** - Complex UI layouts
7. **WeatherApp** - API integration
8. **LocalNotification** - iOS features

### Advanced Level
9. **MVVMDesignPattern** - Architecture patterns
10. **Student Management System** - Firebase integration
11. **ID Card Data Extract** - Computer Vision
12. **Image Classification** - Machine Learning

## 📖 Key Concepts Covered

- **SwiftUI Fundamentals:** Views, Modifiers, Containers
- **State Management:** @State, @Binding, @Published, @ObservedObject
- **Navigation:** NavigationStack, NavigationLink, Sheets, Popovers
- **Data Persistence:** UserDefaults, Firebase, SwiftData
- **Networking:** URLSession, async/await, API integration
- **Architecture:** MVVM pattern, Clean Architecture
- **Concurrency:** async/await, @MainActor, Task
- **Machine Learning:** CreateML, Vision Framework, Core ML
- **Animations:** Implicit and explicit animations
- **Charts:** Data visualization with Swift Charts

## 🔧 Troubleshooting

### Common Issues

**Build Errors:**
- Ensure Xcode 15+ is installed
- Check iOS deployment target (iOS 16.0+)
- Clean build folder: `Cmd + Shift + K`

**Firebase Issues:**
- Verify `GoogleService-Info.plist` is in the project
- Check Firebase console for enabled services
- Ensure bundle identifier matches Firebase project

**API Issues:**
- Verify API keys are valid
- Check network permissions in Info.plist
- Enable "Allow Arbitrary Loads" for HTTP (development only)

**Simulator Issues:**
- Reset simulator: `Device > Erase All Content and Settings`
- Choose appropriate simulator for iOS 16.0+

## 🤝 Contributing

This is a learning repository. Feel free to:
- Fork and experiment
- Create your own variations
- Add new examples
- Improve existing code

## 📝 License

This repository is for educational purposes. Please respect any third-party licenses for frameworks and APIs used.

## 👨‍💻 Author

**BATCH03L1**
**Rishabh Jain H**
- Educational Repository for iOS Development
- Created: September - October 2025

## 📞 Support

For questions or issues:
- Review the code comments in individual projects
- Check Apple's official [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- Explore [Swift.org](https://swift.org) for language reference

## 🎯 Future Enhancements

Potential areas for expansion:
- [ ] Core Data integration examples
- [ ] Widget development
- [ ] WatchOS companion apps
- [ ] Unit testing examples
- [ ] CI/CD pipeline setup
- [ ] SwiftUI animations library
- [ ] Advanced Combine patterns

---

**Note:** This repository contains multiple independent projects. Each project can be opened and run separately in Xcode. There are no shared dependencies between projects unless explicitly noted.

**Happy Coding! 🚀**