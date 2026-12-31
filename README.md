# DeutschStart Pro — A2–B1 Mastery (حزمة PWA جاهزة لـ PWABuilder)

تحتوي هذه الحزمة على جميع الملفات الأساسية المطلوبة لنشر تطبيق **DeutschStart Pro** كتطبيق ويب تقدمي (PWA) كامل، ثم استخراج ملف **APK / AAB** للأندرويد (أو حزم Windows / iOS) عبر موقع **PWABuilder**.

## محتويات الحزمة
- `index.html` — التطبيق الكامل (لوحة التحكم، استوديو النطق والصوتيات، أكاديمية القواعد 14 درساً، مختبر بناء الجملة 16 تحدياً، 60 مفردة وبطاقات 3D SRS، المحادثات وبنك Redemittel، وساحة الاختبارات).
- `manifest.json` — ملف تعريف التطبيق الكامل بمسارات نسبية، اختصارات سريعة، أيقونات `any` و`maskable` منفصلة، ولقطات شاشة للهاتف والحاسوب.
- `sw.js` — Service Worker للعمل دون اتصال (Offline-First) واجتياز فحص PWABuilder.
- `offline.html` — صفحة احتياطية عند انقطاع الإنترنت.
- `icons/` — أيقونات PNG عالية الدقة (`192x192`, `512x512`، العادية والقابلة للقناع `maskable`، بالإضافة إلى `apple-touch-icon.png` و`favicon.png`).
- `screenshots/` — لقطات شاشة بأبعاد قياسية (`mobile.png` و`desktop.png`).
- `_headers` — إعدادات الترويسات لمنصات Netlify وCloudflare Pages.
- `.nojekyll` — لضمان توافق النشر على GitHub Pages.

## خطوات استخراج التطبيق عبر PWABuilder

### 1. فك الضغط ورفع المجلد على استضافة HTTPS مجانية
موقع PWABuilder يطلب **رابط HTTPS مباشر** وليس ملف ZIP.
- فك الضغط عن الملف أولاً بحيث يكون ملف `index.html` في جذر المجلد.
- ارفع المجلد إلى إحدى المنصات المجانية مثل:
  - **Netlify Drop**: اسحب المجلد وأفلته للحصول على رابط `https://...netlify.app` فوراً.
  - **GitHub Pages** أو **Cloudflare Pages** أو **Vercel**.

### 2. فحص الرابط في PWABuilder
- افتح `https://www.pwabuilder.com`.
- الصق رابط موقعك (`https://...`) واضغط **Start**.
- تأكد من ظهور علامات النجاح لكل من **Manifest** و**Service Worker** والأيقونات.

### 3. توليد التطبيق (Package for Stores)
- اضغط **Package for Stores** ثم اختر **Android** (أو Windows / iOS).
- خصص اسم الحزمة (Package ID مثل `com.deutschstart.pro`) واسم التطبيق.
- حمل الحزمة المضغوطة التي تحتوي على ملف `APK` للتجربة المباشرة على الهاتف و`AAB` للنشر على Google Play.

## ملاحظات مهمة
- **النطق والميكروفون:** محرك الصوت (`SpeechSynthesis`) والتعرف على الصوت (`SpeechRecognition`) يعتمدان على دعم المتصفح الداخلي (WebView/Chrome) ولغة الجهاز (`de-DE`). عند تجربة التطبيق عبر المتصفح المباشر (Chrome) ثم «إضافة إلى الشاشة الرئيسية»، يعمل الميكروفون غالباً بأعلى كفاءة.
- **النشر على Google Play:** ستحتاج لإضافة ملف `.well-known/assetlinks.json` ببصمة SHA-256 الناتجة من PWABuilder لإخفاء شريط العنوان في التطبيق (Trusted Web Activity).
