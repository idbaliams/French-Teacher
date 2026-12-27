<div align="center">

<img src="assets/icon.png" alt="رفيق 4ème" width="140" style="border-radius: 32px;" />

# رفيق 4ème — Rafiq 4ème (v13.5 Guardian & PDF Library Edition 📄🛡️)

**رفيقك الذكي والأصلي 100% للدراسة اليومية على منهاج CNED صف 4ème — لهواتف Android (`.apk` بدون WebView) وأجهزة Windows 11 (مثبّت أصلي + تطبيق مستقل)**  
*Created by Ali Aidibi*

[![Release v13.5](https://img.shields.io/badge/Release-v13.5%20Latest-10B981?style=for-the-badge)](https://github.com/idbaliams/French-Teacher/releases/latest)
[![Android APK](https://img.shields.io/badge/Android%20APK-1.7%20MB%20(R8)-2563EB?style=for-the-badge)](#روابط-التحميل-المباشر)
[![Windows 11 Setup](https://img.shields.io/badge/Windows%2011%20Setup-9.9%20MB%20Native-0EA5E9?style=for-the-badge)](#روابط-التحميل-المباشر)

### ⬇️ روابط التحميل المباشر (v13.5)

| المنصة | الملف | الحجم | رابط التحميل |
| :--- | :--- | :--- | :--- |
| **📱 Android (Kotlin Native — Zero WebView)** | `rafiq-4eme-v13.5-native.apk` | **1.7 MB (R8)** | [**📥 تحميل نسخة الأندرويد v13.5 (.apk)**](https://github.com/idbaliams/French-Teacher/raw/main/releases/rafiq-4eme-v13.5-native.apk) |
| **🪟 Windows 11 (مثبّت Liquid Glass أصلي + تطبيق مستقل)** | `Rafiq4eme-Setup-v13.0-x64.exe` | **9.9 MB** | [**📥 تحميل مثبّت ويندوز 11 v13.0 (.exe)**](https://github.com/idbaliams/French-Teacher/raw/main/releases/Rafiq4eme-Setup-v13.0-x64.exe) |
| **🎨 ملف الأيقونة (Windows .ico)** | `rafiq-4eme.ico` (7 دقات حتى 256×256) | **144 KB** | [**📥 تحميل ملف الأيقونة (.ico)**](https://github.com/idbaliams/French-Teacher/raw/main/assets/rafiq-4eme.ico) |
| **⭐ Windows 11 (بديل آمن لـ Smart App Control)** | `rafiq-4eme-v12.1-win11-safe.zip` | **229 KB** | [**📥 تحميل الحزمة الآمنة (.zip)**](https://github.com/idbaliams/French-Teacher/raw/main/releases/rafiq-4eme-v12.1-win11-safe.zip) |

</div>

---

## ✨ أبرز ما هو جديد في v13.5

- **📄 تبويب «عرض الكتب كـ PDF» المنظّم (مادة ← وحدات ← فتح PDF مباشر):**
  - تبويب مستقل بالشريط السفلي (`📄 كتب PDF`) وبزر سريع بأعلى «كتبي» يرتّب تلقائياً كل كتب الـ PDF حسب **المادة** ثم **الوحدات والفصول** (`Unité / Séquence / Chapitre` أو المجلدات الفرعية) بترتيب رقمي صحيح.
  - ضغطة واحدة على أي كتاب تفتحه فوراً **كـ PDF كامل الشاشة** من آخر صفحة وصلت لها مع شريط «متابعة القراءة السريعة» والبحث الفوري!

- **🙋‍♂️ قسم «اسألني (سؤال مش فاهمو؟)» المنظّم + رؤية صورة الصفحة بـ Gemini:**
  - حدّد بدقة: **المادة + الكتاب من مكتبتك (اختياري) + الوحدة/الفصل + رقم الصفحة + اسم الدرس + السؤال والشي اللي مش فاهمو**.
  - عند اختيار كتاب PDF ورقم الصفحة، يلتقط التطبيق تلقائياً صورة تلك الصفحة (`PdfRenderer`) ليرى Gemini التمرين والمعادلات بعينه ويشرحه لك خطوة بخطوة بالعربية مع ترجمة المصطلحات الفرنسية ومثال مشابه وتنبيه عن الأخطاء الشائعة!
  - كل سؤال وشرح يُحفظ دائماً في SQLite للمراجعة **أوفلاين 100%** مع زر قفز مباشر **`📖 ص X`** للكتاب!

0. **🔔 تصميم إشعارات Liquid Glass جديد كلياً + تحفيز يومي باللهجة اللبنانية (21 رسالة متجدّدة):**
   - كل يوم بالأسبوع (**التنين ← الأحد**) إلو بطاقة إشعار زجاجية ملوّنة مرسومة أصلياً (`Canvas` + `BigPictureStyle`) مع نص تحفيزي لبناني دافئ يناسب جوّ اليوم، وإحصائيات سلسلتك وبطاقاتك المستحقة، وتوقيع **`Created by Ali Aidibi`**.
   - أزرار تحكّم سريعة مباشرة داخل الإشعار: **`🚀 يلّا نبلّش!`** • **`⏰ بعد 30 د`** (غفوة دقيقة) • **`✅ خلّصت اليوم`**.
   - استوديو معاينة وتجربة إشعارات الـ 7 أيام داخل **الإعدادات** + صلاحيات المنبّه الدقيق (`USE_EXACT_ALARM` / `SCHEDULE_EXACT_ALARM`) لوصول الإشعارات بالثانية على **Android 15 (Samsung S22 Ultra)**.
   - توجيه تلقائي للإيميلات عبر السيرفر: رمز التحقق (6 أرقام) يصل مباشرةً لبريد الشخص الذي يسجّل الدخول، وتقرير الدخول الكامل يصل تلقائياً إلى `idbalideveloper@gmail.com`.

1. **🔐 صفحة تسجيل دخول Liquid Glass + رمز تحقق 6 أرقام (Google Cloud Run + Firestore):**
   - واجهة تسجيل دخول فخمة بنفس ثيم التطبيق على Android وWindows 11 مع توقيع **`Created by Ali Aidibi`**.
   - توليد وتحقق آمن لرمز OTP من 6 أرقام على **Google Cloud Run** + حفظ سجلّات الدخول التفصيلية في **Firestore Enterprise** (بقواعد أمان 5/5) + إشعار تفصيلي لبريد الإدارة (`idbalideveloper@gmail.com`) ولوحة الإدارة الحيّة.
2. **🪟 مثبّت Windows 11 أصلي (`Rafiq4eme-Setup-v13.0-x64.exe`) + تطبيق مستقل (ليس WebApp!):**
   - نافذة تثبيت ويندوز 11 أصلية بثيم **Liquid Glass** تعرض **لوغو وأيقونة رفيق 4ème** وشريط تثبيت متحرّك وتوقيع **`Created by Ali Aidibi`**.
   - يثبّت تطبيق **`Rafiq4eme.exe`** الأصلي بنافذة Windows 11 مستقلة مع اختصارات سطح المكتب وقائمة ابدأ وتسجيله في برامج ويندوز تحت ناشر **`Ali Aidibi`**.
3. **⚡ تسريع الذكاء الاصطناعي 4×–6× + زر إيقاف فوري (`⏹️ إيقاف`):**
   - دعم **`⚡ Gemini 3.5 Flash-Lite`** و**`✨ Gemini Helium`** مع `thinkingLevel: minimal/low` لتسريع تحليل كتب CNED الضخمة + زر إيقاف فوري + عرض أي أخطاء (`429`) بوضوح.
4. **🛡️ إغلاق كل تفاصيل الأمان الدقيقة:**
   - شاشة إعداد أولى إجبارية لرمز وليّ الأمر من **6 أرقام** + **قفل متصاعد محفوظ** (`30ث ← دقيقتين ← 10د ← 30د`).
   - **Kill-Switch صلب** داخل طبقة الشبكة يحظر أي اتصال AI بوضع التلميذ الأوفلاين 100%.
   - **نقاط XP موضوعية 100% فقط** (إلغاء جميع بقايا `+20/+50 XP` من المؤقّت والبطاقات وربط المجلدات).
