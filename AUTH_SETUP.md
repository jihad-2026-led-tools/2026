# إعداد نظام الحسابات — JD LED Tools

## ما تم تنفيذه

- بوابة دخول إجبارية تمنع استخدام الحاسبة والشات وأدوات الموقع قبل وجود جلسة مستخدم.
- تسجيل ودخول وخروج عبر البريد الإلكتروني وكلمة المرور.
- تسجيل الدخول عبر Google وApple بواسطة OAuth.
- تسجيل الدخول أو إنشاء مستخدم عبر رقم الهاتف ورمز SMS.
- استعادة كلمة المرور وتحديثها.
- حفظ الجلسة تلقائياً عبر Supabase مع تحديث التوكن.
- جدول `profiles` مع RLS في `supabase.sql`.
- Worker يتحقق من Bearer token عبر Supabase قبل السماح باستخدام `/api/chat`.
- لا يتم وضع `service_role` أو مفاتيح Gemini داخل الواجهة.

## إعداد Supabase المطلوب

1. أنشئ أو استخدم مشروع Supabase.
2. من **Project Settings → API** انسخ **Project URL** و**anon public key** فقط.
3. نفّذ محتوى `supabase.sql` من **SQL Editor**.
4. من **Authentication → URL Configuration** أضف:
   - Site URL: `https://jihad-2026-led-tools.github.io/2026/`
   - Redirect URL: `https://jihad-2026-led-tools.github.io/2026/**`
5. ضع Project URL وanon key مكان القيم placeholder داخل `window.JD_SUPABASE_CONFIG`.
6. من **Authentication → Providers**:
   - فعّل Email.
   - فعّل Google وأدخل Client ID وClient Secret وCallback URL الذي يعرضه Supabase.
   - فعّل Apple وأدخل بيانات Apple Developer وCallback URL الذي يعرضه Supabase.
   - فعّل Phone، واختر مزود SMS مثل Twilio أو MessageBird أو Vonage وأدخل بياناته داخل Supabase فقط.
7. فعّل Confirm email إذا أردت إجبار المستخدم على تأكيد بريده قبل الدخول.

## إعداد Cloudflare Worker

أضف متغيرات Runtime أو Secrets في Worker:

- `SUPABASE_URL` = رابط مشروع Supabase.
- `SUPABASE_ANON_KEY` = anon public key.
- اترك `GEMINI_API_KEY` كـ Secret موجود حالياً.
- أبقِ `ALLOWED_ORIGINS` على `https://jihad-2026-led-tools.github.io` بدون `/2026`.

بعد إضافة المتغيرات اعمل Deploy لفرع `auth`، ثم اختبر تسجيل الدخول والشات. الـ Worker سيرفض أي طلب `/api/chat` بدون جلسة صالحة برمز HTTP 401.

> ملاحظة: ملفات الموقع الثابتة يمكن تقنياً تنزيلها من GitHub Pages، لكن كل الوظائف محجوبة من الواجهة قبل تسجيل الدخول، وواجهة الشات محمية أيضاً من جهة Worker. لا تضع أي مفتاح سري في HTML أو JavaScript.
