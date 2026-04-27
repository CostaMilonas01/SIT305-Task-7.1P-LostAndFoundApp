# Lost and Found App (SIT305)

This project is an Android application developed for SIT331. The purpose of the app is to allow users to create, view, and manage lost and found item listings using a local SQLite database.

## Features

- Create lost or found adverts
- Upload an image for each advert
- Store data using SQLite database
- View all adverts in a list
- Filter adverts by category
- View detailed information of each advert
- Remove adverts once resolved
- Timestamp for each listing

## Technologies Used

- Kotlin
- Android Studio
- SQLite (SQLiteOpenHelper)
- Android SDK

## How the App Works

The application allows users to enter details about a lost or found item, including category, description, location, and an image. This information is stored locally in a SQLite database.

Users can then:
- View all adverts
- Filter adverts by category
- Click on an advert to see full details
- Remove adverts when no longer needed

## Project Structure

- `MainActivity` – Entry point of the app
- `CreateAdvertActivity` – Handles user input and advert creation
- `AdvertListActivity` – Displays all adverts and filtering functionality
- `AdvertDetailActivity` – Shows full advert details and removal option
- `DatabaseHelper` – Manages SQLite database operations

## How to Run

1. Open the project in Android Studio
2. Build the project
3. Run the app on an emulator or physical Android device
4. Create a new advert and test the functionality

## Requirements

- Android Studio
- Android SDK
- Emulator or Android device

## Author

Costa Milonas

## Notes

This project was developed as part of SIT331 Task 7.1P. All core requirements including image upload, filtering, and database storage have been implemented.
