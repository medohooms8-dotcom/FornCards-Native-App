# FornCards — Android Native (Java)

## فتح المشروع
1. فك ضغط `FornCards_Android.zip`.
2. افتح مجلد `FornCards_Android` من Android Studio عبر **Open**.
3. انتظر Gradle Sync.
4. شغّل التطبيق على Emulator أو هاتف Android مع تفعيل USB debugging.

## بيانات الدخول الافتراضية
- PIN: `1234`

## الوظائف
- شاشة PIN.
- لوحة رئيسية وإحصائيات.
- عرض وبحث وإضافة وتعديل وحذف وإيقاف البطاقات.
- صرف الأرغفة مع منع الصرف للبطاقة الموقوفة أو تجاوز الحصة.
- تقارير اليوم والأسبوع والشهر.
- سجل العمليات والتراجع عن آخر عملية.
- الوضع الليلي وتفعيل قفل PIN وتغيير الرقم.
- نسخ احتياطي واستعادة.
- تصدير CSV عبر قائمة المشاركة في Android.

## ملاحظات
- التطبيق Native Java ولا يستخدم WebView أو HTML.
- البيانات محفوظة محلياً في SharedPreferences بصيغة JSON.
- المشروع يحتاج Android Studio وAndroid SDK 35، وGradle سيجلب Android Gradle Plugin عند أول Sync.


## بناء APK تلقائيًا من GitHub

1. ارفع محتويات هذا المشروع إلى مستودع GitHub.
2. بعد رفع الملفات إلى فرع `main` أو `master`، افتح تبويب **Actions**.
3. انتظر انتهاء مهمة **Build FornCards APK** وظهور علامة النجاح.
4. افتح نتيجة التشغيل (workflow run)، ثم انزل إلى **Artifacts**.
5. نزّل `FornCards-debug-apk.zip` وفك ضغطه لتحصل على `app-debug.apk`.
6. انقل ملف APK إلى هاتف Android وثبّته. قد يطلب الهاتف السماح بالتثبيت من هذا المصدر.

يمكن أيضًا تشغيل البناء يدويًا من **Actions → Build FornCards APK → Run workflow**.
