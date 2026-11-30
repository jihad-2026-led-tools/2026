# شات «مساعدك الذكي» — باك إند آمن + واجهة محدّثة

## السبب الأصلي للمشكلة
الشات كان يعتمد على `window.claude.use('sample')`، وهذا الكائن موجود **فقط داخل بيئة Claude Artifacts**.
على موقعك العادي يكون غير معرّف ← الكود يعتبر الذكاء الاصطناعي «غير متصل» ← يعرض التنبيه ويرد من قاعدة المعرفة المحلية.
(مش عطل بالتصميم ولا بالإرسال؛ ببساطة ما كان في اتصال حقيقي بأي نموذج.)

## البنية
```
public/index.html   الموقع (نفس التصميم والوظائف؛ تغيّر كود الشات فقط)
chat-core.mjs       الباك إند: تحقق + بث SSE + إعادة محاولة + حماية
prompt.mjs          تعليمات المساعد وقاعدة المعرفة (من موقعك حرفياً) + NovaStar/Resolume
api/chat.js         غلاف Vercel (Edge)
worker.js + wrangler.toml   غلاف Cloudflare Workers
server.mjs          خادم Node (VPS / Replit / محلي)
smoke-test.mjs      اختبار بعد النشر بالنموذج الحقيقي
test/               اختبارات الباك إند والواجهة (مزوّد وهمي، محلية فقط)
```
المفتاح `GEMINI_API_KEY` يبقى بمتغيرات البيئة فقط، ولا يصل للمتصفح ولا يُكتب بأي ملف.

## النشر (اختر واحد)
**Vercel:** ارفع المجلد كمشروع ← Settings → Environment Variables ← `GEMINI_API_KEY` ← Deploy.
**Cloudflare:** `npx wrangler secret put GEMINI_API_KEY` ثم `npx wrangler deploy`.
**Node/VPS/Replit:** `GEMINI_API_KEY=AQ.... node server.mjs` (خلف nginx/Cloudflare فعّل `TRUST_PROXY=1`).

إذا الموقع على نطاق/استضافة ثابتة (مثل GitHub Pages) والباك إند على نطاق ثاني:
1. على الباك إند: `ALLOWED_ORIGINS=https://your-domain.com`
2. بالصفحة قبل سكربت الشات: `<script>window.JD_CHAT_ENDPOINT='https://api.your-domain.com/api/chat'</script>`

## متغيرات البيئة
| المتغير | الافتراضي | |
|---|---|---|
| `GEMINI_API_KEY` | — | مطلوب |
| `GEMINI_MODEL` | `gemini-3.6-flash` | غيّره (مثلاً `gemini-3.5-flash-lite` أسرع وأرخص) |
| `GEMINI_THINKING` | `low` | `low` / `medium` / `high` |
| `ALLOWED_ORIGINS` | نفس النطاق فقط | قائمة مفصولة بفواصل |
| `RATE_MAX` / `RATE_WINDOW_SEC` | 20 / 600 | حد الرسائل لكل IP |
| `MAX_TOKENS` | 3000 | أقصى طول للرد (يشمل توكنز التفكير) |

## الاختبار
- محلياً (مزوّد وهمي، بدون نت): `npm test` ثم `node test/ui-tests.mjs`
- **بعد النشر (النموذج الحقيقي):** `node smoke-test.mjs https://your-domain.com` واقرأ الإجابات المطبوعة.

## ملاحظات
- تحديد المعدل بالذاكرة (يعمل كحماية أساسية؛ على Vercel/Cloudflare كل instance له عدّاده). لحماية أقوى استخدم Cloudflare Rate Limiting أو WAF.
- ضع حد إنفاق شهري على المفتاح من Google Cloud / AI Studio.
- عدّاد الزيارات (`window.claude.use('db')`) وحفظ PDF/الفيديو يعتمدان على بيئة Claude ولم ألمسهما؛ العدّاد لن يظهر خارجها.
