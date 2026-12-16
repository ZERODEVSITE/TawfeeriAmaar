# توفيري | TAWFEERI

تطبيق Flutter (أندرويد) يعمل محلياً بالكامل بدون إنترنت لإدارة ميزانية الطعام، تخطيط الوجبات، المخزون المنزلي، وقوائم التسوق. يدعم العربية (RTL) والإنجليزية.

Fully local, offline Flutter app for food budgeting, meal planning, home inventory and shopping lists (Arabic RTL + English). No account, no cloud, no internet permission.

- Package: `com.zerodev.tawfeeri`
- Structure: `lib/` (all Dart + ARB files), `assets/`, `test/`, `android/`

```bash
flutter pub get
flutter run
```

Toolchain: Flutter 3.35.7, Java 17. CI (`.github/workflows/flutter-android.yml`) analyzes, tests and builds a release APK signed with the debug key.
