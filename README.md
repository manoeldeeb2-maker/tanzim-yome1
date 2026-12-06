# تنظيم المال

تطبيق لتسجيل الدخل والمصروفات ومتابعة الرصيد وأهداف الادخار. واجهة عربية داكنة، والبيانات محفوظة على الجهاز.

## بناء ملف APK

كل push على فرع `main` بيشغّل GitHub Actions ويبني ملف APK. تقدر كمان تشغله يدوياً من تبويب Actions ثم "Run workflow".

بعد ما ينتهي البناء افتح التشغيل من تبويب Actions ونزّل الملف `tanzim-almal-debug-apk` من قسم Artifacts. هيتحمّل ملف zip، فك ضغطه وثبّت `app-debug.apk` على الموبايل.

## هيكل المشروع

- `www/index.html`: التطبيق كله (HTML وCSS وJavaScript).
- `capacitor.config.json`: إعدادات التغليف كتطبيق أندرويد.
- `.github/workflows/build-apk.yml`: خطوات بناء الـ APK.
