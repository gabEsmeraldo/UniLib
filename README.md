# UniLib

**A university library app for Android: search the catalogue, find the shelf on a map, reserve a book, and pick it up with a code.**

UniLib is a native Android app (Kotlin + Firebase) built for the Mobile Development course at Unifor. It has two roles in one app: **students**, who browse and reserve books, and **librarians (admins)**, who manage the collection and run loans and returns.

## Features

**Student**
- Sign up / sign in with e-mail and password (Firebase Auth), with password reset
- Search the catalogue by title, author or tag; book details with cover, synopsis and live availability
- **"Where is it?"**: shows the book's sector and shelf as a pin on the library floor map
- Reserve a copy: you get a 6-character pick-up code, and the reservation expires after 30 minutes
- "My loans": active, late and returned loans, with due dates and late fees (R$ 0,50/day)
- In-app notifications (reservation created, loan due in 2 days or less…)
- Edit your profile

**Admin (librarian)**
- Dashboard with collection and loan metrics
- Add books (camera/gallery cover with crop), edit title, author, synopsis, tags, quantity, cover and shelf location
- Pending reservations: confirm pick-up by typing the student's code, which turns it into a 7-day loan
- Active and late loans: confirm returns, with the fine worked out automatically
- Manage users: details, edit, grant or remove admin, delete (cancels reservations and returns loans in cascade)

## Screenshots

> Screenshots will go in [`docs/screenshots/`](docs/screenshots/). They need a device or emulator and a Firebase project (see below). To capture:
> `start.png` · `login.png` · `user_home.png` · `search.png` · `book_details.png` · `map.png` · `loans.png` · `admin_home.png` · `admin_reservations.png` · `admin_add_book.png`

## Tech stack

| | |
|---|---|
| Language | Kotlin 2.2 |
| UI | Android Views: Activities + XML layouts, Material Components, ConstraintLayout, RecyclerView |
| Backend | Firebase Authentication, Cloud Firestore (Firebase BoM) |
| Images | uCrop (cropping), AndroidX Palette (cover colours); covers stored as Base64 in Firestore |
| Build | Gradle (Kotlin DSL, version catalog), AGP 8.10, `minSdk 28`, `targetSdk 36` |

Architecture, data model and the reserve → loan → return flow are in **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Build and run

Requirements: Android Studio (or the Android SDK command-line tools) and JDK 17+.

1. Create a Firebase project and add an Android app with package name `com.example.unilib`.
2. Turn on **Authentication → Email/Password** and **Cloud Firestore**.
3. Download `google-services.json` into `app/`. It is git-ignored, and the build needs it.
4. Build the debug APK (`app/build/outputs/apk/debug/`), then run it from Android Studio on a device or emulator:

```bash
./gradlew assembleDebug
```

5. Create an account in the app. To get an admin, set `admin: true` on that user's document in the `users` collection in the Firestore console.

> **Note:** without `app/google-services.json`, the build stops at `:app:processDebugGoogleServices` with *"File google-services.json is missing"*. That is expected: every developer brings their own Firebase project.

## Team

Built for Unifor's Mobile Development course by [@gabEsmeraldo](https://github.com/gabEsmeraldo), [@JanylsonFilho](https://github.com/JanylsonFilho), [@Cauettt](https://github.com/Cauettt), [@matheustgcarvalho](https://github.com/matheustgcarvalho) and [@gs0703036-maker](https://github.com/gs0703036-maker). The original project write-up is in `Unifor-UniLib_03_06.docx`.
