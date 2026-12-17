# Gaza Link | رابط غزة

موقع دليل روابط وخدمات قطاع غزة، عربي/إنجليزي، مبني باستخدام React + Vite + Supabase.

## تشغيل الموقع على جهازك
1. ثبّت Node.js.
2. فك ضغط المشروع وافتح مجلده في محرر مثل VS Code.
3. نفّذ:
   ```bash
   npm install
   ```
4. انسخ `.env.example` وسمّ النسخة `.env`، ثم ضع بيانات مشروع Supabase:
   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
   ```
5. شغّل:
   ```bash
   npm run dev
   ```
6. للنشر:
   ```bash
   npm run build
   ```
   وسيتم إنشاء مجلد `dist`.

## إعداد قاعدة البيانات Supabase
1. أنشئ مشروعاً جديداً في https://supabase.com
2. افتح SQL Editor.
3. افتح الملف `supabase/schema.sql` وانسخ محتواه كاملاً إلى SQL Editor ثم اضغط Run.
4. من Authentication > Users أنشئ مستخدم المدير بالبريد وكلمة مرور قوية.
5. انسخ UUID الخاص بالمستخدم.
6. في SQL Editor نفّذ الأمر التالي بعد استبدال UUID:
   ```sql
   insert into public.admins(user_id) values ('UUID-هنا');
   ```
7. من Project Settings > API انسخ Project URL و anon/public key وضعهما في `.env`.

## رفع المشروع على GitHub من الهاتف
1. فك ضغط `gaza-link.zip`.
2. افتح GitHub وأنشئ Repository باسم `gaza-link`.
3. ارفع ملفات ومجلدات المشروع إلى المستودع. ارفع محتويات المجلد وليس ملف ZIP فقط.
4. لا ترفع ملف `.env` أبداً. ملف `.env` موجود محلياً فقط. استخدم `.env.example` كقالب.

## النشر على Vercel
1. افتح https://vercel.com وسجّل الدخول بحساب GitHub.
2. اختر Add New > Project ثم مستودع `gaza-link`.
3. Framework: Vite، Build Command: `npm run build`، Output Directory: `dist`.
4. أضف Environment Variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. اضغط Deploy.

## ما يتضمنه المشروع
- تصميم متجاوب للهاتف والكمبيوتر.
- العربية والإنجليزية.
- بحث وتصنيفات.
- روابط تجريبية أولية.
- تسجيل دخول المدير وإضافة/حذف الروابط بعد إعداد Supabase.
- تسجيل الزيارات اليومية وإحصائية الزيارات والزوار المميزين.

## ملاحظات مهمة
- لا تضع Supabase `service_role` key في الموقع أو GitHub أو Vercel frontend. استخدم anon/public key فقط.
- الروابط الأولية في `src/App.jsx` أمثلة قابلة للتعديل وليست توثيقاً بأن كل الخدمات متاحة حالياً.
- إحصائية الزوار تعتمد على معرّف متصفح محفوظ محلياً، لذلك قد يتغير عند مسح بيانات المتصفح أو استخدام جهاز/متصفح آخر.
- هذه نسخة تأسيسية قابلة للتطوير؛ راجع الروابط وأضف مصادر موثوقة قبل إطلاقها للجمهور.
