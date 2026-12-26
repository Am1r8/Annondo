# Annondo

A phone app for school announcements. Teachers post the announcements of the day, and students who missed them read them later.

Built in 2022 for Thornhill Secondary School in Ontario, with Flutter and Firebase.

https://user-images.githubusercontent.com/68626539/167960448-b966af8e-a30f-40b6-85ca-c2db49590d6f.mp4

## How it works

- The app shows one week of announcements, Monday to Friday
- A school is opened with its password
- Teachers sign in with their own account and change the text for each day

## Is it still running?

Version 1.0 from May 2022 was still on the [App Store](https://apps.apple.com/ca/app/annondo/id1623010127) in December 2026. It's no longer on Google Play. One of the sign-in servers in the code is offline, so don't count on being able to log in.

## Run the code

You need [Flutter](https://docs.flutter.dev/get-started/install), the [Firebase command line tools](https://firebase.google.com/docs/cli) and your own Firebase project.

```
git clone https://github.com/Am1r8/Annondo
cd Annondo
dart pub global activate flutterfire_cli
flutterfire configure
flutter pub get
flutter run
```

`flutterfire configure` connects the app to your project. In that project, turn on email sign-in, Firestore and Realtime Database.

The app was made with Flutter 2.10. It wasn't tested on a current version, and these steps weren't tried in December 2026.
