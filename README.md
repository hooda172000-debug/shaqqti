# مصاريف شقتي - APK

## الطريقة 1: بدون Android Studio (الأسهل)
1. اعمل repo جديد على GitHub وارفع كل محتويات المجلد ده (فرع main).
2. روح تبويب Actions، هتلاقي "Build APK" بيشتغل لوحده (أو اضغط Run workflow).
3. بعد ما يخلص (3-5 دقايق) افتح التشغيل ونزّل app-debug-apk من Artifacts.
4. فك الضغط وابعت app-debug.apk لموبايلك وثبّته (فعّل "التثبيت من مصادر غير معروفة").

## الطريقة 2: على جهازك
محتاج Node 20 و Java 17 و Android Studio:
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android
وفي Android Studio: Build > Build APK(s).

## تعديل التطبيق
عدّل www/index.html وبعدين npx cap sync android وابني تاني.

## نقل بياناتك
في النسخة القديمة اضغط "نسخ بياناتي"، وفي التطبيق الجديد الصق واضغط "استرجاع".
