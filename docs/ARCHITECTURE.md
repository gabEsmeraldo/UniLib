# UniLib — Architecture

UniLib is a native Android app written in Kotlin with classic **Activities + XML layouts** (no Compose, no Jetpack Navigation). Firebase is the whole backend: **Firebase Authentication** for accounts and **Cloud Firestore** for every piece of data. There is no custom server.

```
app/src/main/java/com/example/unilib/
├── activities/   # one Activity per screen + *ModalHelper bottom-sheet dialogs, adapters, nav-bar helpers, utils
├── models/       # Book (Firestore POJO) and LibraryLocationConfig (sectors/shelves → map coordinates)
└── repository/   # Firestore access: Book, Loan, Reservation, User, Notification repositories (Kotlin objects)
```

## High-level diagram

```mermaid
flowchart TD
    Start[StartPage<br/>launcher] --> Login[LoginPage]
    Start --> Signup[CadastroPage]
    Login -->|users/{uid}.admin == false| UHome[UserHomePage]
    Login -->|users/{uid}.admin == true| AHome[AdminHomePage]

    subgraph Student [Student area · NavBarHelper]
      UHome --> USearch[UserSearchPage] --> BDetails[BookDetails] --> Map[map_page<br/>shelf on library map]
      UHome --> Loans[emprestimo_page<br/>loans & reservations]
      UHome --> Account[user_account / UserEditPage]
    end

    subgraph Admin [Admin area · AdminNavBarHelper]
      AHome --> ASearch[AdminSearchPage] --> ABook[admin_book_details]
      AHome --> AAdd[AdminAddBook]
      AHome --> APending[emprestimo_admin_page<br/>pending reservations]
      AHome --> AActive[emprestimo_admin_page_ativos<br/>active/late loans]
      AHome --> AUsers[AdminUsersPage] --> AUser[AdminUserDetailsPage]
    end

    Student --> Repos
    Admin --> Repos
    Repos[repository/*<br/>BookRepository · ReservationRepository · LoanRepository<br/>UserRepository · NotificationRepository]
    Repos --> Auth[(Firebase Auth)]
    Repos --> FS[(Cloud Firestore)]
```

## Screens and navigation

* `StartPage` is the launcher (`MAIN`/`LAUNCHER` in `AndroidManifest.xml`) and offers login or sign-up.
* `LoginPage` signs in with `FirebaseAuth`, reads `users/{uid}` and routes on the boolean `admin` field to `UserHomePage` or `AdminHomePage`.
* Navigation is explicit `startActivity(Intent(...))`. The bottom bars are shared helpers: `NavBarHelper` (student) and `AdminNavBarHelper` (admin).
* Dialogs (confirm loan/return, reserve, edit title/author/synopsis/tags/quantity/image, password reset, notifications…) are bottom sheets built by small `*ModalHelper` objects, each inflating one `modal_*.xml` layout.
* Lists use `RecyclerView` (`SearchBookAdapter`, `item_book_card.xml`).

## Data model (Firestore)

| Collection | Contents |
|---|---|
| `books` | `Book`: title, author, isbn, tags, synopsis, `quantity`, `available`, `lentCount`, `imageUrl` (Base64 JPEG), `sectorCode`/`shelfCode`/`shelfLevel`, `createdAt` |
| `users` | profile fields and the `admin` flag; sub-collection `notifications` (`content`, `type`, `read`, `time_sent`) |
| `user_reserves_book` | reservation: user & book references, 6-char code, `status` (`PENDING` → `APPROVED` / `CANCELLED` / `EXPIRED`), `expires_at` |
| `user_lents_book` | loan: user & book references, `end_date`, `status` (`ACTIVE` → `LATE` → `RETURNED`), `late_days`, `fine_value` |

## Core flow: reserve → pick up → return

1. **Reserve** (`ReservationRepository.createReservation*`): a Firestore **transaction** checks `available > 0`, decrements it and creates a `PENDING` reservation with a random 6-character code that expires in **30 minutes**.
2. **Expiry**: there is no Cloud Function. When reservations are listed, `filterAndExpireStale` marks overdue ones `EXPIRED` in a background transaction and gives the copy back to `available`.
3. **Pick-up** (`approveReservationWithCode`): the librarian types the student's code. A transaction validates it and turns the reservation into an `ACTIVE` loan with a **7-day** `end_date`.
4. **Lateness and fines** (`LoanRepository`): when loans load, `updateLoanStatusIfLate` moves overdue loans to `LATE` and works out `late_days` × **R$ 0,50**. `createDueSoonNotificationsForCurrentUser` writes a notification when 2 days or fewer remain.
5. **Return** (`confirmReturn`): a transaction sets `RETURNED`, stores the final fine and adds the copy back to `available`.

Deleting a user (`UserRepository.deleteUserWithCascade`) cancels the user's reservations and returns their open loans first, so book stock stays consistent.

## Notable implementation details

* **Images without Firebase Storage**: covers are taken from the camera or gallery, cropped with **uCrop**, resized to 600 px wide, JPEG-compressed and stored as **Base64** in the book document (`ImageUtils`). **Palette** takes a dominant colour from the cover to theme the details screen.
* **Library map**: `LibraryLocationConfig` lists 7 sectors (A–G: Technology, Finance, Literature, Law, Health, Engineering, Education) with 4 shelves each, and turns a shelf code into dp coordinates. `map_page` uses them to place a pin on `mapa_biblioteca.jpg`.
* **Consistency**: every stock change (`available`) goes through `db.runTransaction`, so two students cannot take the last copy at the same time.
* SDK: `minSdk 28`, `targetSdk/compileSdk 36`, AGP 8.10, Kotlin 2.2, Firebase BoM.
