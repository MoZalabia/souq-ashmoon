# سوق سيارات أشمون

موقع إعلانات سيارات محلي مبني بـ HTML وCSS وJavaScript وFirebase.

## الملفات
- `index.html`: واجهة الموقع.
- `firestore.rules`: قواعد أمان قاعدة بيانات Firestore.

## إعداد Firebase قبل التشغيل
الصفحة لا تزال تحتوي على قيم تجريبية في `firebaseConfig`، لذلك لن تتصل بقاعدة البيانات حتى تستبدلها بإعدادات تطبيق الويب من Firebase Console.

1. أنشئ مشروع Firebase أو افتح مشروعك الحالي.
2. أضف Web App وانسخ إعدادات Firebase كاملة.
3. استبدل القيم التجريبية داخل `index.html` في كائن `firebaseConfig`.
4. فعّل Email/Password من Authentication.
5. أنشئ Cloud Firestore database.
6. استبدل `ADMIN_EMAIL` في `index.html` و`firestore.rules` بالبريد الإلكتروني الذي سيستخدم حساب المدير.
7. انشر محتوى `firestore.rules` في Firestore Rules.
8. اختبر إنشاء حساب، تسجيل الدخول، نشر إعلان، وطلب تواصل قبل مشاركة الموقع.

## تنبيه أمني
لا تضع كلمات مرور أو مفاتيح خدمة Firebase Admin أو مفاتيح خاصة في ملفات الموقع. إعدادات Firebase Web العادية مخصصة للواجهة الأمامية، ويجب الاعتماد على قواعد Firestore لتحديد الصلاحيات. لا تعتبر الموقع جاهزًا للإطلاق قبل استبدال القيم التجريبية واختبار القواعد.

## النشر
يمكن تفعيل GitHub Pages من إعدادات المستودع: Settings → Pages، ثم اختيار Deploy from a branch والفرع `main` والمجلد `/(root)`.
