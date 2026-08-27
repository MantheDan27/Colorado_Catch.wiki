Colorado Catch is a cross-platform (Android + iOS) Flutter app for finding and tracking fishing spots around Colorado, built on Firebase.

## MVP features

- **Auth** — email/password and Google Sign-In (`lib/services/auth_service.dart`)
- **User profiles** — Firestore-backed profile doc per user (`lib/screens/profile_screen.dart`)
- **Firestore database** — profiles, chat messages, catches, and map pins (`lib/services/firestore_service.dart`)
- **Maps** — Google Map showing Colorado fishing waters (rivers/lakes/ponds, Gold Medal streams, boat ramps) pulled from a baked CPW Fishing Atlas snapshot, with species-filter chips and per-water Spot pages (bite windows, Directions button)
- **Catch logging** — capture a photo, get an AI species suggestion (or enter manually), set a length, and log the catch; scoring is length x a species rarity multiplier
- **Leaderboard** — a Board tab (podium + rows) ranking players by score, plus a personal Log tab of past catches
- **Badges** — a small rule-based set (first catch, first rare-or-better catch, catch-count milestones)
- **Push notifications** — FCM token registration + foreground/background handlers (`lib/services/push_service.dart`)
- **Analytics** — Firebase Analytics events for login/sign-up (`lib/services/analytics_service.dart`)
- **Chat** — a global chat room backed by a Firestore-streamed message list (`lib/screens/chat_screen.dart`); still in the codebase but currently unreferenced from the nav

## Project structure

```
lib/
main.dart              # Firebase init, FCM background handler, runApp
app.dart                # MaterialApp, DI (Provider), auth-gated routing
firebase_options.dart   # Placeholder — regenerate with `flutterfire configure`
config.dart             # API credential placeholders (Fishial.AI, etc.)
theme/                  # Colorado Catch visual language (forest-green/amber/paper palette)
models/                 # Plain data classes (UserProfile, etc.)
services/               # Firebase-facing services (auth, firestore, storage, push, analytics, fish ID)
screens/                # Login, Home (tab shell), Profile, Map, Chat, Catch capture, Board, Log
widgets/                # Shared small widgets
data/                   # Species rarity tiers, badge definitions
utils/                  # Points calculator, etc.
assets/data/            # colorado_fishing_areas.geojson — baked CPW Fishing Atlas snapshot
tool/                   # fetch_fishing_data.py — regenerates the geojson from CPW
android/, ios/          # Flutter platform scaffolding
```

## Before you can run it

This repo has the full Flutter scaffolding and app code, but it points at placeholder Firebase/Maps/Fishial.AI credentials. See **[SETUP.md](https://github.com/MantheDan27/Colorado_Catch/blob/main/SETUP.md)** in the repo root for the one-time steps to wire it up to a real Firebase project. Highlights of what that doc covers:

- Firebase project (`colorado-catch`) already created on the free Spark plan, with Auth and Firestore live
- Cloud Storage is intentionally *not* provisioned yet (requires upgrading to Blaze) — profile/catch photo upload is stubbed out for now
- Google Maps API keys and an Android SHA-1 fingerprint for Google Sign-In still need to be generated and set
- Fishial.AI credentials (used for AI fish species ID from a photo) still need to be signed up for and set in `lib/config.dart`
- Firestore rules/indexes for the `catches` collection and leaderboard need deploying

## Quick start

After completing the setup steps above:

```
flutter pub get
flutter analyze
flutter test
flutter run   # pick an Android emulator or iOS simulator
```

## Further reading

- [SETUP.md](https://github.com/MantheDan27/Colorado_Catch/blob/main/SETUP.md) — full one-time setup walkthrough and current project status
- [Repository](https://github.com/MantheDan27/Colorado_Catch) — source code