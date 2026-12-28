# 🌌 Solar System Planet Smash

محاكي تدمير كواكب المجموعة الشمسية ثلاثي الأبعاد (3D) مبني بـ **Three.js** و **HTML5** و **CSS3** خالص، يتيح لك اختيار أي كوكب من كواكب المجموعة الشمسية الثمانية، وإرسال نيازك مشتعلة لقصف سطحه، مع رسم فوهات وشقوق لافا حقيقية على نسيج الكوكب (Canvas Texture) بشكل مباشر، ومؤثرات انفجارية وصوتية، ودعم كامل للعربية (RTL).

![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=flat&logo=three.js)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ المزايا

### 🪐 8 كواكب من المجموعة الشمسية
- ✅ **عطارد (Mercury)** — رمادي، مليء بالفوهات
- ✅ **الزهرة (Venus)** — ذهبي، غيوم سامة
- ✅ **الأرض (Earth)** — أزرق، محيطات وقارات (مع تحميل صورة الأرض الحقيقية + Fallback)
- ✅ **المريخ (Mars)** — أحمر، جبال وبراكين
- ✅ **المشتري (Jupiter)** — أكبر كوكب، مع **البقعة الحمراء العظيمة**
- ✅ **زحل (Saturn)** — **حلقات جميلة** + خطوط استواء
- ✅ **أورانوس (Uranus)** — أزرق فاتح جليدي
- ✅ **نبتون (Neptune)** — أزرق عميق

### 🎨 النسيج الإجرائي (Procedural Canvas Texture)
- ✅ **2048×1024 Canvas** — نسيج عالي الدقة لكل كوكب
- ✅ **بقع عشوائية** — لخلق ملمس طبيعي
- ✅ **خطوط استواء** — خاصة للمشتري وزحل
- ✅ **البقعة الحمراء العظيمة** — للمشتري (بـ `RadialGradient`)
- ✅ **صورة الأرض الحقيقية** — تُحمّل من `unpkg.com` (مع Fallback: قارات بسيطة)

### 🛸 الغلاف الجوي والحلقات
- ✅ **غلاف جوي (Atmosphere)** — `SphereGeometry` بـ `BackSide` وشفافية 0.16
- ✅ **حلقات زحل (Rings)** — `RingGeometry` شفافة (`opacity: 0.55`)
- ✅ **إضاءة متعددة** — Ambient + Directional + Rim (أزرق) + PointLight (للنيازك)

### ☄️ النيازك (Meteors)
- ✅ **نيزك متكامل**:
  - 🪨 **قلب صخري** — `DodecahedronGeometry` بـ `emissive: 0xff4400`
  - 🌟 **هالة نارية** — `SphereGeometry` شفافة
  - 🔥 **ذيل ناري** — `ConeGeometry` برتقالي
  - ⚪ **قلب أبيض** — `ConeGeometry` أصغر
  - 💡 **PointLight** — إضاءة ديناميكية متذبذبة
- ✅ **رحلة الانطلاق** — `start → end` عبر `lerp`
- ✅ **نبضات اللهب** — `flicker` و `scale` عشوائي
- ✅ **سرعة الوصول** — 1 ثانية (`duration: 1.0`)

### 💥 الانفجار والفوهات
- ✅ **كرة انفجار** — `SphereGeometry` تتوسع مع التلاشي
- ✅ **موجة صدمة** — `RingGeometry` تتوسع 9x
- ✅ **16 شظية صخرية** — `DodecahedronGeometry` تتطاير
- ✅ **رسم فوهة على النسيج** — مباشرة على `ctx2D`:
  - هالة متفحمة (RadialGradient)
  - 9-15 شق لافا متوهج (3 طبقات: برتقالي، أصفر، أبيض)
  - حفرة أساسية (RadialGradient: أبيض → أصفر → برتقالي → أحمر → داكن)
  - حلقة داخلية
- ✅ **نسبة الدمار** — تزيد 5.5% لكل نيزك (حتى 100%)

### 🎮 التحكم
- ✅ **النقر على الكوكب** — لإطلاق نيزك (باستخدام `Raycaster`)
- ✅ **السحب (Drag)** — لتدوير الكوكب
- ✅ **عجلة الماوس (Wheel)** — للتكبير/التصغير (`zoom: 1.7 → 7`)
- ✅ **زر "⚡ قصف عشوائي شامل"** — 8 نيازك عشوائية متتالية
- ✅ **زر "🔄 إعادة بناء الكوكب"** — إعادة تعيين الكوكب
- ✅ **اختيار الكوكب** — 8 أزرار في HUD

### ✨ المؤثرات البصرية
- ✅ **2500 نجمة** — `BufferGeometry` + `Points`
- ✅ **خلفية مجرة** — 3 `radial-gradient` (بنفسجي، أزرق، وردي)
- ✅ **اهتزاز الكاميرا (Camera Shake)** — عند كل انفجار
- ✅ **دوران تلقائي (Auto-Rotate)** — يمكن إيقافه بالسحب
- ✅ **دوران سلس (Smooth Lerp)** — `rotX/Y/zoom` بنعومة

### 🔊 الصوت (Web Audio API)
- ✅ **صوت الإطلاق (Launch)** — ضوضاء بيضاء مع `bandpass` (520Hz)
- ✅ **صوت الانفجار (Explosion)** — ضوضاء منخفضة التردد + صدى (Delay)
- ✅ **معالجة الأخطاء** — `try/catch` مع `console.warn`

### 🎛️ الواجهة (HUD)
- ✅ **8 أزرار اختيار الكوكب** — شبكة 4×2
- ✅ **معلومات الكوكب** — اسم + وصف
- ✅ **شريط الدمار (Damage Bar)** — متدرج (أصفر → برتقالي → أحمر)
- ✅ **نسبة الدمار** — نص مئوي
- ✅ **الحالة (Status)** — "اضغط على سطح الكوكب..." → "نيزك في الطريق!"
- ✅ **الإحصائيات** — عدد النيازك + عدد الفوهات
- ✅ **شريط إرشادي** — "اسحب للتدوير • عجلة للتكبير • اضغط على الكوكب للقصف"
- ✅ **تصميم متجاوب** — يعمل على الجوال

---## 👨‍💻 المطور

**humzahali182-spec**

- 📧 البريد الإلكتروني: [humzahali182@gmail.com](mailto:humzahali182@gmail.com)
- 🐙 GitHub: [@humzahali182-spec](https://github.com/humzahali182-spec)

## 🚀 التشغيل

### الطريقة 1: مباشرة في المتصفح
افتح ملف `index.html` في أي متصفح حديث — لا يحتاج تثبيت أو خادم.

### الطريقة 2: عبر خادم محلي
```bash
# باستخدام Python
python -m http.server 8000

# أو باستخدام Node.js
npx serve
