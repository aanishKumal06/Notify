# Notify - Digital Journal Application

A cross-platform journal application built with .NET MAUI, enabling users to document their thoughts, track moods, and maintain a secure personal diary with rich features.

![App Icon](Notify/Resources/AppIcon/appicon.svg)

## Overview

Notify is a modern journaling application designed to help users maintain a daily diary with mood tracking, tagging, and rich text formatting capabilities. The application supports multiple platforms including Android, iOS, macOS, and Windows, providing a seamless experience across all devices.



## Key Features

- Journal Entry Management
- Rich Text/Markdown Writing
- Mood Tracking
- Tagging System
- Calendar Navigation
- Paginated Journal View
- Search & Filter
- Streak Tracking
- Theme Customization
- Dashboard Analytics & Insights
- Security & Privacy
- Export Journals

---

## Project Structure

```
Notify/
├── Components/           # Razor components for the UI
│   ├── Layout/          # Application layouts (Main, Empty)
│   └── Pages/           # Feature pages (Journal, Calendar, Moods, etc.)
├── Models/              # Data models (Journal, User, Mood, Tag)
├── Services/            # Business logic and database operations
├── ViewModels/          # MVVM view models
├── Platforms/           # Platform-specific code (Android, iOS, macOS, Windows)
├── Resources/           # Images, fonts, app icon, splash screen
└── wwwroot/            # Web assets and styles
```

## Technology Stack

- **Framework**: .NET MAUI (Multi-platform App UI)
- **Language**: C#
- **UI**: Razor Components
- **Database**: SQLite (via DatabaseService)
- **Styling**: CSS with light/dark theme support


## Prerequisites

- .NET 8.0 SDK or later
- Visual Studio 2022 or Visual Studio Code with C# extensions

## Screenshots

![Screenshot 1](images/1.png)
![Screenshot 2](images/2.png)
![Screenshot 3](images/3.png)

