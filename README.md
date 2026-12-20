# Parete — Neighborhood Digital Service Platform

An integrated neighborhood service platform designed to connect residents and local administrators through a web-based administration system and a Flutter mobile application.

Parete digitizes everyday neighborhood services by centralizing resident data, public announcements, document requests, complaint management, and administrative activities in one connected ecosystem.

## Overview

Parete consists of two interconnected applications:

- **Web Admin:** A centralized dashboard for neighborhood administrators to manage residents, publish announcements, handle complaints, and process document requests.
- **Mobile App:** An application for residents to access neighborhood information, submit complaints, request administrative documents, and manage their profiles.

Both applications communicate through a REST API powered by Laravel, with MongoDB as the primary database.

## Key Features

### 1. Web Admin Dashboard

- Administrative dashboard and activity overview.
- Resident data management (CRUD).
- Resident data export to PDF.
- Neighborhood profile management.
- Admin account registration and management.

### 2. Information & Announcements

- Create, update, and delete neighborhood announcements.
- Publish public information for residents.
- Display announcement details and supporting images.

### 3. Complaint Management

- View and manage resident complaints.
- Review complaint details.
- Update complaint status.
- Track complaint submissions and responses.

### 4. Document Management

- Manage administrative documents.
- Upload and organize document files.
- Handle resident document requests.
- Review and respond to document applications.
- Provide downloadable documents and response letters.

### 5. Resident Mobile Application

- Resident authentication and login.
- Personalized home dashboard.
- Browse neighborhood announcements.
- View announcement details and images.
- Submit and track complaints.
- Access administrative documents.
- Submit and monitor document requests.
- Search neighborhood information.
- Manage resident profiles.
- Change account passwords.
- Access help and support information.

## System Architecture

```text
                 PARETE PLATFORM
                        |
          +-------------+-------------+
          |                           |
     WEB ADMIN                    MOBILE APP
       Laravel                      Flutter
          |                           |
          +-------------+-------------+
                        |
                    REST API
                        |
                     Laravel
                        |
                    MongoDB
                        |
              Neighborhood Data
```

### Application Structure

| Application | Technology | Purpose |
|---|---|---|
| Web Admin | Laravel 13 | Neighborhood administration |
| Mobile App | Flutter & Dart | Resident services |
| API | Laravel REST API | Communication between applications |
| Database | MongoDB | Centralized data storage |

## Tech Stack

### Backend
- PHP 8.3
- Laravel 13
- Laravel MongoDB
- REST API

### Web Frontend
- Blade Templates
- Tailwind CSS 4
- JavaScript
- Vite 8

### Mobile Development
- Flutter
- Dart
- Provider
- Dio
- Shared Preferences
- Intl
- File Picker
- URL Launcher
- Share Plus

### Database & Storage
- MongoDB
- Laravel Storage

### Development Tools
- Git & GitHub
- Composer
- npm
- VS Code
- Android Studio

## Project Structure

```text
parete/
│
├── parete-web/
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/
│   │   │   └── Middleware/
│   │   ├── Models/
│   │   └── Support/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   ├── public/
│   ├── resources/
│   │   ├── css/
│   │   ├── js/
│   │   └── views/
│   ├── routes/
│   │   ├── api.php
│   │   └── web.php
│   ├── tests/
│   ├── composer.json
│   └── package.json
│
├── parete-mobile/
│   ├── android/
│   ├── assets/
│   ├── ios/
│   ├── lib/
│   │   ├── app/
│   │   ├── core/
│   │   └── features/
│   ├── test/
│   ├── web/
│   ├── pubspec.yaml
│   └── README.md
│
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have installed:

- PHP >= 8.3
- Composer
- Node.js and npm
- Flutter SDK
- Dart SDK
- MongoDB
- Android Studio or an Android emulator

### 1. Clone the Repository

```bash
git clone https://github.com/lianadna/parete.git
cd parete
```

### 2. Set Up the Backend

Navigate to the web application directory:

```bash
cd parete-web
```

Install PHP dependencies:

```bash
composer install
```

Install frontend dependencies:

```bash
npm install
```

Configure the environment:

```bash
cp .env.example .env
```

Generate the Laravel application key:

```bash
php artisan key:generate
```

Configure your MongoDB connection in `.env` according to your local database setup.

Run database migrations:

```bash
php artisan migrate
```

Create the public storage link:

```bash
php artisan storage:link
```

Build frontend assets:

```bash
npm run build
```

Start the backend server:

```bash
php artisan serve --host=0.0.0.0
```

The backend will be available at:

```text
http://localhost:8000
```

### 3. Set Up the Mobile Application

Open another terminal and navigate to the mobile directory:

```bash
cd parete-mobile
```

Install Flutter dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

### 4. Configure API Connection

The mobile application connects to the Laravel backend through a configurable API URL.

The default configuration supports:

| Environment | API URL |
|---|---|
| Android Emulator | `http://10.0.2.2:8000` |
| iOS Simulator | `http://127.0.0.1:8000` |
| Physical Device | `http://YOUR-LAPTOP-IP:8000` |

You can override the API URL using:

```bash
flutter run --dart-define=PARETE_API_URL=http://10.0.2.2:8000
```

For physical devices, make sure both devices are connected to the same network and the backend is accessible from your local network.

## Development Commands

### Web Application

Start Laravel:

```bash
php artisan serve
```

Start Vite:

```bash
npm run dev
```

Build production assets:

```bash
npm run build
```

Run tests:

```bash
php artisan test
```

### Mobile Application

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

Analyze the code:

```bash
flutter analyze
```

Run tests:

```bash
flutter test
```

Build Android APK:

```bash
flutter build apk --release
```

## API Modules

The Laravel backend provides API endpoints for the mobile application.

| Module | Endpoint | Description |
|---|---|---|
| Authentication | `/api/auth` | Login, logout, and account management |
| Dashboard | `/api/dashboard` | Resident dashboard data |
| Profile | `/api/profile` | Resident profile information |
| Information | `/api/informasi` | Neighborhood announcements |
| Documents | `/api/dokumen` | Document access and downloads |
| Complaints | `/api/pengaduan` | Complaint submission and tracking |
| Document Requests | `/api/permohonan-dokumen` | Administrative document applications |
| Media | `/api/media` | Image and media access |

Authenticated endpoints are protected by custom resident authentication middleware.

## Project Goals

Parete aims to:

- Improve accessibility to neighborhood administrative services.
- Simplify communication between residents and administrators.
- Digitalize resident data and administrative workflows.
- Improve transparency in complaint handling.
- Reduce manual processes in neighborhood administration.
- Provide a centralized and connected digital service experience.

---

**Parete** — Bringing neighborhood services closer through technology.
