# WhatsApp UI Clone

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Material%20Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white" alt="Material Design" />
</p>

A Flutter UI practice project inspired by WhatsApp. It recreates selected messaging app screens and navigation using local sample data and bundled image assets.

> This repository focuses on the user interface. It does not implement real-time messaging or a connected chat backend.

## Screens and Features

- Bottom navigation between Chats, Updates, and Calls screens.
- Chat list populated from local Dart model data.
- Chat screen layout with contact name and call/video action icons.
- Status and calls screen layouts.
- App drawer with a profile image and settings entry.
- Search-style header and floating action button on the chats screen.
- Reusable widgets and model classes for displaying sample content.

## Technology Stack

| Technology | Usage |
| --- | --- |
| Flutter & Dart | Cross-platform UI development |
| Material & Cupertino widgets | Interface components |
| Local Dart models | Sample chat and screen data |
| Asset images | Local interface imagery |

## Getting Started

### Requirements

- Flutter SDK
- Dart SDK compatible with the project's `pubspec.yaml`
- Android Studio, VS Code, or another Flutter-supported IDE

### Run locally

```bash
git clone https://github.com/elghamry55/WhatsApp-UI-.git
cd WhatsApp-UI-
flutter pub get
flutter run
```

## Project Structure

The UI code is organized under `lib/core/feature/home/`, with separate model, view, and widget folders.

## Developer

**Mahmoud Elghamry** · Flutter Developer
