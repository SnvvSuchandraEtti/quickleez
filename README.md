# QuickLeez — Flutter Rental Onboarding Prototype

**Type:** Mobile UI Prototype · Flutter / Dart

QuickLeez is an early Flutter prototype exploring onboarding, authentication flows (`splash`, `onboarding`, `login`, `signup`, `reset`, `terms`), and home view scaffolding for the **Leez** peer-to-peer rental concept.

For the full team-built rental marketplace with an Express + MongoDB REST API, see **[`SnvvSuchandraEtti/leez`](https://github.com/SnvvSuchandraEtti/leez)**.

## Included Screens (`lib/`)

```text
quickleez/
├── lib/
│   ├── main.dart
│   ├── auth/
│   │   ├── splash.dart          # Launch splash screen
│   │   ├── onboarding.dart      # Multi-slide intro flow
│   │   ├── login.dart           # Sign-in UI (demo prototype)
│   │   ├── signup.dart          # Registration UI (demo prototype)
│   │   ├── reset.dart           # Password reset UI
│   │   ├── terms.dart           # Terms screen
│   │   └── models/              # bloc.dart, events.dart, state.dart, login_provider.dart
│   └── views/
│       └── MyHomePage.dart      # Initial marketplace home scaffold
├── assets/logo/                 # Brand marks (quickleez.png, quickleez_1.png, ql.png)
└── pubspec.yaml                 # Flutter dependencies (Firebase, Lottie, Shimmer, Iconsax, etc.)
```

## Run Locally

```bash
flutter pub get
flutter run
```

> **Note:** Auth flows rely on Firebase packages declared in `pubspec.yaml`; supply your own local `firebase_options.dart` if testing live sign-in. Original repository state is tagged `original-before-upgrade`.
