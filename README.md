# SafeWalk

An iOS app that helps people walk home more safely. Users pick a destination, compare walking routes using community ratings of lighting, crowd and safety, and share their walk live with trusted contacts who can follow along and be alerted if something goes wrong.

Built with **SwiftUI** and **Firebase**, using an **MVC architecture with a separate Service layer**.

## Features

- **Sign up / sign in** with email and password (Firebase Authentication)
- **Route comparison**: shows up to three walking routes and scores each one from community ratings; the best-rated route is selected by default
- **Community ratings**: the map is divided into small grid squares (about 165 m). Users rate a square on lighting, crowd and safety (1 to 5), and can rate squares manually from the Community tab or rate the whole route after a walk
- **Trusted contacts**: add up to 5 contacts; each gets a 6-character invite code and must accept it themselves
- **Live walk sharing**: location is saved to Firestore every 8 seconds; contacts follow the walk in the app
- **Off-route and arrival detection**: alerts when the walker strays more than 100 m from the route, and detects arrival within 30 m of the destination
- **Timed check-ins**: the app asks "are you OK?" every 5 minutes; a missed check-in is flagged to the circle
- **Emergency SOS**: sends the walker's live location to the circle, offers a one-tap emergency call, and supports cancelling a false alarm

## Screenshots

| Home | Active walk | Emergency SOS |
|---|---|---|
| <img src="01-home.jpg" width="220" alt="Home screen with destination search"> | <img src="02-active-walk.jpg" width="220" alt="Active walk with live sharing and check-in timer"> | <img src="03-sos.jpg" width="220" alt="Emergency SOS screen"> |

| Rate your walk | Walk ended | Community map |
|---|---|---|
| <img src="04-rate-walk.jpg" width="220" alt="Post-walk rating for lighting, crowd and safety"> | <img src="05-walk-ended.jpg" width="220" alt="Walk ended screen"> | <img src="06-community-map.jpg" width="220" alt="Community map with rated grid squares"> |

## How the route score works

1. The map is split into grid squares: `cellId = floor(lat / 0.0015)_floor(lon / 0.0015)`.
2. Each route is sampled every 50 m to find the squares it passes through.
3. Each square's score is the average of its ratings for lighting, crowd and safety.
4. A route gets a score only if at least 30% of its squares have ratings. Its score is the average of its rated squares.
5. Combined score = (lighting + crowd + safety) / 3. A combined score below 3.5 is shown as a low-score route.

## Tech stack

| Area | Technology |
|---|---|
| Language / UI | Swift, SwiftUI |
| Maps and location | MapKit, CoreLocation |
| Reactive state | Combine (`@Published`, `ObservableObject`) |
| Auth | Firebase Authentication |
| Database | Cloud Firestore (real-time snapshot listeners) |
| Web pages | Firebase Hosting (invite and walk pages) |
| Tools | Xcode, Git and GitHub |

## Project structure

```
safewalkapp/
├── Models/        Plain data types (AppUser, Walk, RouteOption, CellScore, ...)
├── Views/         SwiftUI screens
├── Controllers/   State and logic, exposed to views with @Published
├── Services/      The only layer that talks to Firebase (Auth, Walk, Rating, Invite, ...)
└── Auth/          Sign in and sign up flow
web/               Static pages for Firebase Hosting (join.html, walk.html)
firestore.rules    Firestore security rules
Manipal.gpx        Sample location for testing in the simulator
```

## Firestore data

| Collection | Purpose |
|---|---|
| `users` | Profile for each account |
| `invites` | Invite codes for the trusted circle |
| `ratings` | Anonymous grid-square ratings (no user id stored) |
| `walks` | Live walk status and last location |
| `walks/{id}/points` | Trail points, readable only by the walk owner |

## Getting started

### Requirements

- A Mac with Xcode installed and about 15 GB of free disk space
- An Apple ID (a free one is enough to run on your own device; apps expire after 7 days)
- A Firebase project

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/A251-tech/safewalkapp.git
   cd safewalkapp
   open safewalkapp.xcodeproj
   ```
2. In the Firebase Console, add an **iOS app** to your project using your own bundle identifier.
3. Download `GoogleService-Info.plist` and drag it into the `safewalkapp` folder in Xcode (tick *Copy items if needed* and the app target). The file name must be exactly `GoogleService-Info.plist`. It is not stored in the repository.
4. In Xcode, open **Signing & Capabilities**, pick your Team and set the same bundle identifier you used in Firebase.
5. Enable **Email/Password** under Firebase Authentication, and create a Firestore database.
6. Publish `firestore.rules` in the Firestore **Rules** tab (publish it once, as a single copy).
7. Replace `YOUR-PROJECT-ID` in `AppConfig` and in the `web/` files with your Firebase project id.
8. Choose an iPhone, simulator or iPad as the run destination (not "My Mac") and press **Cmd + R**.

To deploy the web pages:

```bash
firebase deploy --only hosting
```

### Testing the location in the simulator

In Xcode, **Edit Scheme → Run → Options**, tick *Allow Location Simulation* and choose **Manipal**, or use **Features → Location → Custom Location** in the simulator.

## Known limitations

- SMS to contacts is composed by the app but the user must press Send (iOS does not allow silent sending).
- No push notifications (needs a paid Apple Developer account).
- SOS does not contact emergency services automatically; it offers a one-tap call.
- Anyone with a walk's private link can view that walk.
- Ratings are anonymous, so one person can rate the same square more than once.
- A route's score gives each rated square equal weight regardless of how many ratings it has.
- Contacts see the walker's latest position as a marker, not the full trail.

