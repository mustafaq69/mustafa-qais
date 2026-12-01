# شيف الثلاجة 🥕

تطبيق أندرويد: صوّر الخضراوات ومحتويات الثلاجة، فيتعرّف على المكوّنات ويقترح أكلات مع السعرات والقيم الغذائية وطريقة العمل، مع البحث في جوجل.

## التشغيل
1. ثبّت ملف `fridge-chef.apk` على الهاتف.
2. افتح ⚙️ الإعدادات وألصق مفتاح Gemini مجاني من https://aistudio.google.com/apikey

## البناء
- تلقائيًا: كل دفع (push) إلى فرع `fridge-chef` يبني ملف APK عبر GitHub Actions وينشره في Releases.
- يدويًا: `npm install && npx cap sync android` ثم افتح مجلد `android` في Android Studio واضغط Run.

## الملفات
- `www/index.html` — واجهة التطبيق كاملة.
- `android/` — مشروع أندرويد (Capacitor 9).
