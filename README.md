# عمر ستور — النشر

الملفات: `index.html` (المتجر العام فقط)، `admin/index.html` (لوحة الإدارة على `/admin`)، `assets/app.css` و`assets/config.js` (مشتركة)، `api/track.js` (تتبع الزيارات)، `supabase.sql`.

## 1) Supabase
1. أنشئي مشروعاً على supabase.com، ثم SQL Editor ← الصقي `supabase.sql` ← Run.
2. Authentication ← Users ← Add user: بريدك وكلمة مرور قوية (هذا حساب المدير).
3. Authentication ← Sign In / Providers: **عطّلي Allow new users to sign up** (وإلا يصبح أي مسجّل مديراً).
4. Project Settings ← API: انسخي Project URL و anon key و service_role key.
5. في `assets/config.js` (مرة واحدة تخدم المتجر والإدارة) استبدلي `YOUR_SUPABASE_URL` و `YOUR_SUPABASE_ANON_KEY` (مفتاح anon فقط، آمن للعرض).

## 2) Vercel
1. ارفعي مجلد المشروع إلى GitHub (أو شغّلي `npx vercel` داخله).
2. vercel.com ← Add New Project ← اختاري المستودع ← Framework: Other ← Deploy.
3. Settings ← Environment Variables: أضيفي `SUPABASE_URL` و `SUPABASE_SERVICE_KEY` (service_role، سري، لا تضعيه في index.html) ← Redeploy.
4. لوحة الإدارة: `https://موقعك/admin/` (غير مرتبطة من المتجر؛ الحماية الفعلية بتسجيل الدخول وقواعد RLS). الرابط القديم `/#admin` يحوّل تلقائياً إلى `/admin/`.

## ملاحظات
- التحليلات تعمل بعد النشر على Vercel فقط (الدولة والمدينة من ترويسات Vercel).
- الاستيراد: أعمدة `pacifier for babies (أو title), price, market(ali/alb/opn), category(0-7 أو الاسم), url, description, main_image, images`. زر «تنزيل قالب» داخل اللوحة.
- المفضلة تُحفظ في متصفح الزائر (لا حاجة لحساب).
