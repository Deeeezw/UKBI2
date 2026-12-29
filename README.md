# Quiro

A Flutter quiz app for practising Bahasa Indonesia, named and themed around the UKBI (Uji Kemahiran Berbahasa Indonesia) proficiency test. We built it as Group 6 for a Mobile Programming course.

The project is abandoned for now. Single player quizzes are the finished part. Multiplayer isn't.

## What's in it

- Sign up and sign in with email or Google, through Firebase Auth.
- Quizzes and questions loaded from Firestore.
- One timer for the whole quiz. You start with 25 seconds, gain 2 for a right answer and lose 2 for a wrong one, up to a maximum of 30.
- Mods you can switch on before a quiz:

  | Mod | What it does | Score |
  |---|---|---|
  | Double Time | the timer runs twice as fast | +50% |
  | Perfectionist | one wrong answer ends the quiz | +100% |
  | No Time | no timer | -20% |
  | One More Try | one extra life, only useful with Perfectionist | no change |

- A profile with your stats, and a leaderboard of the top 50 players by total score.

## What doesn't work

- **Multiplayer:** creating, joining and waiting in a room is live through Firestore, but the match isn't. Each phone makes up the other players' scores at random, and the mods you pick in the lobby are ignored. From the code, the host also stays in the lobby after pressing Start.
- **UKBI level and rank:** everyone stays at Pemula and Unranked. The code that works out a level is in `firebase_leaderboard_service.dart`, but nothing calls it.
- **Reset password:** the screens are there, but they don't change anything.
- **Logout:** it goes back to the welcome page without signing out of Firebase, so you're signed in again the next time the app opens.
- **Create quiz and Settings:** both only say "Coming Soon".
- **Tests:** `test/widget_test.dart` is still the Flutter counter template and doesn't match this app.

## Running it

You need Flutter with Dart 3.9 or newer, and an Android device or emulator. There's no iOS project.

```bash
git clone https://github.com/Deeeezw/UKBI2.git
cd UKBI2
flutter pub get
flutter run
```

The app is set up for our own Firebase project. Google sign-in only works in builds signed with a key registered there, so on your own machine you'll need email sign-in or your own project.

To use your own Firebase project, replace `android/app/google-services.json` and the `serverClientId` in `lib/services/firebase_auth_service.dart`. Then add your quizzes to Firestore:

```
quizzes/{id}                 title, author, description, difficulty, questionCount, imagePath
quizzes/{id}/questions/{id}  question, options (list of strings), correctAnswer (same text as one option)
```

`imagePath` is the path of an image in `assets/`. If a quiz has no questions in Firestore, the app shows placeholder ones from `lib/QuizModel.dart`. The room list also needs a Firestore index on `status` and `createdAt`.

## Code

Everything is in `lib/`. Screens are at the top level, state is in `providers/` (using the `provider` package), and Firebase calls are mostly in `services/`. The mod rules are in `QuizMod.dart`.

[Deeeezw/Quiro](https://github.com/Deeeezw/Quiro) is a copy of the same app from the December 2025 beta. The history is in this repo.
