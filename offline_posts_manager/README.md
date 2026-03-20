# Offline Posts Manager

A Flutter application that stores and manages posts locally using SQLite. Built for staff members of a media company to manage posts even without internet connectivity.

## Features

- **View All Posts** — Browse all posts stored locally, ordered by most recent
- **Read Post Details** — Tap any post to see its full content, author, and date
- **Add New Post** — Create posts with title, content, and author fields
- **Edit Existing Post** — Update any post's information
- **Delete Post** — Remove posts with a confirmation dialog
- **Offline Storage** — All data persists locally using SQLite
- **Error Handling** — Comprehensive exception handling for all database operations
- **Form Validation** — Input validation on all form fields

## Tech Stack

- **Flutter** (Dart)
- **sqflite** — SQLite plugin for local database
- **path** — File path utilities for database location
- **intl** — Date formatting

## Project Structure

```
lib/
├── models/
│   └── post.dart              # Post data model
├── database/
│   └── database_helper.dart   # SQLite CRUD operations
├── screens/
│   ├── posts_list_screen.dart     # Home screen - list all posts
│   ├── post_detail_screen.dart    # View single post
│   └── add_edit_post_screen.dart  # Add/edit post form
└── main.dart                  # App entry point
```

## Getting Started

### Prerequisites
- Flutter SDK (3.0+)
- Android Studio or VS Code with Flutter extension
- An Android emulator or physical device

### Setup & Run

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/offline_posts_manager.git
cd offline_posts_manager

# Install dependencies
flutter pub get

# Run the app
flutter run
```

## Screenshots

| Posts List | Post Detail | Add Post |
|---|---|---|
| Home screen with all posts | Full post content view | Create new post form |

## License
This project is for educational purposes — Flutter Lab 5 Assignment.
