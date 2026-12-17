## فارسی

نسخهٔ **۱.۰.۱** اپلیکیشن **اپ‌اوریجین (AppOrigin)**:

۱. **بهینه‌سازی و کاهش چشمگیر حجم فایل نصبی (R8)**:
- فعال‌سازی فشرده‌سازی کد و منابع (`isMinifyEnabled` و `isShrinkResources`) برای کاهش حجم APK و بهبود سرعت اجرا.

۲. **پشتیبانی از بیلد تکرارپذیر (Reproducible Builds)**:
- غیرفعال‌سازی بلوک متادیتای وابستگی‌های گوگل‌پلی (`dependenciesInfo`) و اطلاعات VCS در نسخهٔ نهایی برای سازگاری کامل با بیلد تکرارپذیر در مخزن F-Droid.

۳. **تکمیل متادیتای Fastlane**:
- افزودن تاریخچهٔ تغییرات نسخه‌ها (Changelog) به دو زبان فارسی و انگلیسی.

---

## English

**1.0.1** release of **AppOrigin**:

- **R8 Code & Resource Shrinking**: Enabled `isMinifyEnabled` and `isShrinkResources` for a significantly smaller and faster release APK.
- **Reproducible Builds Support**: Disabled Play dependency metadata (`dependenciesInfo`) and VCS info blocks so F-Droid can verify and distribute the APK signed with the official release key.
- **Fastlane Metadata Enhancements**: Added localized per-version changelogs (`en-US` and `fa-IR`).

---

## Downloads

- **Cafe Bazaar Build**: `apporigin-bazaar-v1.0.1.apk` & `.aab`
- **Myket Build**: `apporigin-myket-v1.0.1.apk` & `.aab`

Both artifacts are signed with the project official release key (`SHA-256: 543ceb6123d8415978e8b5027ab36b8144dad27429be1c98aae187eb2d7fa274`).

`com.afrouzi.apporigin` · versionName 1.0.1 · versionCode 2 · minSdk 26 · targetSdk 35

---

Full documentation: [فارسی](https://github.com/mostafaafrouzi/app-origin-android/blob/main/README.md) · [English](https://github.com/mostafaafrouzi/app-origin-android/blob/main/README.en.md)

Built by [Mostafa Afrouzi](https://afrouzi.ir/?utm_source=github&utm_medium=release_notes&utm_campaign=apporigin)
