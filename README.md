<p align="center">
  <img src="assets/hero-banner.svg" alt="QuickLeez — Archived Mobile Prototype" width="100%" />
</p>

<p align="center">
  <strong>Early Flutter Onboarding &amp; Auth Prototype</strong><br />
  <sub>For the complete rental marketplace &amp; Express/MongoDB API, visit <a href="https://github.com/SnvvSuchandraEtti/leez"><strong>SnvvSuchandraEtti/leez</strong></a>.</sub>
</p>

---

## What It Is

**QuickLeez** is an early Flutter prototype exploring launch splash, onboarding slides, sign-in/sign-up/reset auth flows, and an initial home scaffold for the **Leez** peer-to-peer rental concept.

## Brand Marks (Repo Assets)

| QuickLeez Primary | Alternate Mark | Compact QL Mark |
| :---: | :---: | :---: |
| <img src="assets/logo/quickleez.png" alt="QuickLeez logo" width="120" /> | <img src="assets/logo/quickleez_1.png" alt="QuickLeez alternate logo" width="120" /> | <img src="assets/logo/ql.png" alt="QL mark" width="84" /> |

## What It Has &amp; Does

- **Auth &amp; Onboarding Flows (`lib/auth/`):** `splash.dart`, `onboarding.dart`, `login.dart`, `signup.dart`, `reset.dart`, and `terms.dart`.
- **State Scaffolding (`lib/auth/models/`):** `bloc.dart`, `events.dart`, `state.dart`, and `login_provider.dart`.
- **Marketplace Home Draft (`lib/views/MyHomePage.dart`).**

```mermaid
flowchart LR
    Splash["splash.dart"] --> Onboard["onboarding.dart"]
    Onboard --> Auth["login.dart / signup.dart\n/ reset.dart"]
    Auth --> Home["MyHomePage.dart"]
```

## Run Locally

```bash
flutter pub get
flutter run
```

> **Note:** Auth flows reference Firebase packages in `pubspec.yaml`; supply your own local `firebase_options.dart` if testing live sign-in. Original repository state is tagged `original-before-upgrade`.
