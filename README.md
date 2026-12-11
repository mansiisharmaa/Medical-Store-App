# Medical Store Inventory

An offline-first Flutter app for managing a pharmacy's medicine, supplier, and billing records. The app stores records on the device using SQFlite and validates data during record changes.

## Screenshots

| Inventory · Demo data | Dashboard |
| --- | --- |
| <img src="medical-store-inventory-demo.jpg" alt="Medical Store inventory with five fictional medicine records" width="300"> | <img src="medical-store.jpg" alt="Medical Store dashboard" width="300"> |

Captured from the running Flutter web build at a phone-sized viewport. Inventory quantities and prices are sample values stored in the local demo database.

<details>
  <summary>Play GIF preview</summary>
  <p><img src="medical-store-preview.gif" alt="Medical Store dashboard and demo inventory" width="320"></p>
  <p>Slideshow of screenshots from the running Flutter app.</p>
</details>

## Try the offline workflow

1. On an Android device or emulator, open the app and turn off network access.
2. Add a sample medicine or supplier, then edit the record.
3. Close and reopen the app and check that the saved record is still present.

## Run locally

Install Flutter with a Dart version that meets the constraint in [`pubspec.yaml`](pubspec.yaml), and connect an Android device or start an emulator. From the project root, run:

```sh
flutter pub get
flutter run
```

The entry point is [`lib/main.dart`](lib/main.dart). The Android offline workflow uses a local SQLite database and requires no Firebase setup.

[View the developer portfolio](https://mansiisharmaa.github.io/myportfolio/#projects)


