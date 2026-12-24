# ہنرمند پاکستان — Flutter Android App

اردو (RTL) انٹرفیس کے ساتھ کاریگروں کی ڈائریکٹری، رجسٹریشن، بکنگ اور ایڈمن پینل۔

## اس پیکج میں کیا بہتر کیا گیا ہے؟

- GitHub Actions workflow شامل کیا گیا ہے جو Android platform files خود generate کرتا ہے۔
- Flutter dependencies install، formatting check، static analysis اور release APK build خودکار ہیں۔
- APK کو GitHub Actions کے Artifacts میں محفوظ کیا جاتا ہے۔
- `.gitignore` کو Flutter، Dart، Android/Gradle اور IDE فائلوں کے مطابق مرتب کیا گیا ہے۔
- `main.dart` سے غیر استعمال شدہ imports ہٹائے گئے اور موجودہ Flutter Material API کے مطابق `CardThemeData` استعمال کیا گیا ہے۔

## GitHub سے APK بنانے کا طریقہ

1. اس فولڈر کے تمام مواد کو اپنے GitHub repository کی root میں upload کریں۔
2. GitHub میں **Actions** کھولیں۔
3. **Build Android APK** workflow منتخب کریں۔
4. **Run workflow** دبائیں، یا `main` / `master` branch پر push کریں۔
5. کامیاب build کے بعد workflow run کھولیں اور **Artifacts** سے `hunarmand-pakistan-release-apk` ڈاؤن لوڈ کریں۔

Workflow Android project files خود بناتا ہے، کیونکہ اصل ZIP میں Android platform scaffold شامل نہیں تھا۔

## Firebase لازمی سیٹنگ

ایپ Firebase استعمال کرتی ہے۔ APK compile ہو سکتی ہے، لیکن Firebase سے رابطے کے لیے اپنا Firebase project configure کرنا ضروری ہے:

1. Firebase Console میں project بنائیں۔
2. Android app register کریں۔ Package/application ID یہ رکھیں:
   `pk.hunarmand.hunarmand_pakistan`
3. Firebase Authentication میں Email/Password فعال کریں۔
4. Cloud Firestore بنائیں۔
5. Firebase Console سے `google-services.json` ڈاؤن لوڈ کریں اور اسے `android/app/google-services.json` میں رکھیں۔
6. Android Gradle configuration میں Google Services plugin فعال کریں، یا FlutterFire CLI استعمال کرکے configuration مکمل کریں۔
7. `firebase/firestore.rules` کے قواعد Firestore Rules میں publish کریں۔
8. `firebase/starter_categories.json` کی categories کو Firestore کے `categories` collection میں شامل کریں۔

**اہم:** اس ZIP میں کسی Firebase project کی credentials یا `google-services.json` شامل نہیں۔ اپنی credentials عوامی GitHub repository میں commit نہ کریں۔ Firebase configuration کے بغیر ایپ build تو ہو سکتی ہے مگر Firebase initialization/runtime پر کام نہیں کرے گی۔

## مقامی build

Flutter SDK اور Android SDK والے کمپیوٹر پر:

```bash
flutter create --platforms=android --org pk.hunarmand --project-name hunarmand_pakistan .
flutter pub get
dart format lib
flutter analyze
flutter build apk --release
```

APK کا راستہ:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## ایڈمن اکاؤنٹ

1. Firebase Authentication میں Email/Password user بنائیں۔
2. اس user کا UID کاپی کریں۔
3. Firestore میں `admins` collection کے اندر اسی UID کے نام سے document بنائیں۔
4. document میں `active: true` field رکھیں۔

## Firestore collections

- `workers`: کاریگروں کے پروفائل اور منظوری کی حالت
- `categories`: ہنر کی فہرست
- `bookings`: صارفین کی کام کی درخواستیں
- `admins`: مجاز ایڈمن اکاؤنٹس

## حفاظتی نوٹ

یہ سورس کوڈ ہے، پہلے سے تیار APK نہیں۔ Production میں استعمال سے پہلے Firestore rules کی مکمل جانچ، Firebase App Check، abuse/rate limiting، input validation، privacy policy اور حقیقی Android device testing ضروری ہے۔ موجودہ rules کو اپنے استعمال کے مطابق security review کے بغیر production-ready نہ سمجھیں۔
