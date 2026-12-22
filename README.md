<div align="center" dir="rtl">

# 🎬 نَبْضُ الإِنجاز — فيلم موشن جرافيك عربي بالكود من الصفر

**فيلم موشن جرافيك تحفيزي عن المذاكرة باللغة العربية الفصحى (`1920×1080 @ 30fps` — مدة `51.4` ثانية) مبني 100% بالكود (HTML + SVG + GSAP + HyperFrames + FFmpeg) بدون After Effects، مع تزامن صوتي حتمي بدقة الإطار (`0.000s A/V Delta`) وماسترنغ بث قياسي (`-16.0 LUFS`).**

[![Resolution](https://img.shields.io/badge/Video-1920x1080%20%40%2030fps%20CFR-E59A28)](final_output.mp4)
[![Audio](https://img.shields.io/badge/Audio--16.0%20LUFS%20%7C%20-3.0%20dBFS%20TP-34A874)](assets/audio/CREDITS.txt)
[![Engine](https://img.shields.io/badge/Built%20With-HTML%20%2B%20SVG%20%2B%20GSAP%20%2B%20HyperFrames-131A22)](index.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

<div dir="rtl">

## لقطات حقيقية من الفيديو النهائي

| المشهد 1: فخ التشتّت | المشهد 3: ساعة التركيز الصافية |
| :---: | :---: |
| ![المشهد 1 — فخ التشتت](docs/previews/scene1_distraction.png) | ![المشهد 3 — ساعة واحدة صافية](docs/previews/scene3_focus_hour.png) |
| **المشهد 4: مخطط النمو التراكمي (`+37x`)** | **المشهد 6: الخاتمة الحاسمة** |
| ![المشهد 4 — النمو التراكمي](docs/previews/scene4_compound_chart.png) | ![المشهد 6 — افتح كتابك الآن اصنع مجدك](docs/previews/scene6_finale.png) |

> 🎥 **مشاهدة الفيديو النهائي مباشرة:** [final_output.mp4](final_output.mp4) (`4.63 MB` • `H.264 High` • `AAC 48kHz Stereo`).

---

## كيف بنيت هذا المشروع من الصفر؟ (الخطوات الهندسية الكاملة)

بدلاً من استخدام برامج مونتاج وموشن ثقيلة مثل After Effects، بنيت الفيديو بالكامل **ككود برمجي حتمي (Deterministic Code-as-Video)** بحيث يمكن تعديل أي كلمة أو لون أو توقيت أو رسم بياني وإعادة تصدير الفيديو بجودة سينمائية ثابتة في ثوانٍ.

### الخطوة 1: تأسيس الهوية البصرية ودستور الحركة ([brand.md](brand.md) و[MOTION.md](MOTION.md))
قبل كتابة سطر كود واحد، حدّدت النظام البصري والقواعد الصارمة للنصوص العربية:
- **لوحة ألوان سينمائية دافئة (Warm Cinematic):** ليل المذاكرة العميق (`#0B0F14`) مع ضوء مصباح مكتب كهرماني (`#E59A28` / `#F7C35F`)، وقرمزي محصور في مشهد التشتت فقط (`#D9534F`)، ثم زمردي للنمو والإتقان (`#34A874`).
- **خطوط عربية محلية 100% (`assets/fonts/`):** بدون أي اعتماد على الإنترنت وقت الرندر (`Noto Kufi Arabic` للعناوين البطولية، `Cairo` للعناوين الفرعية، `IBM Plex Sans Arabic` للنصوص، و`JetBrains Mono` للعدادات الرقمية المتساوية العرض `tabular-nums`).
- **قواعد صارمة لسلامة اللغة العربية (`RTL`):**
  - فرض `dir="rtl" lang="ar"` و`letter-spacing: 0 !important` مع `font-feature-settings: "kern" 1, "liga" 1, "calt" 1` حتى لا تتقطع الحروف العربية أو يفسد التشكيل.
  - تحريك النصوص **كلمةً بكلمة** (`<span class="word">`) من اليمين إلى اليسار دون تفكيك أي كلمة إلى حروف.
  - عزل الأرقام والرموز الإنجليزية (`+37x`, `60:00`) داخل `direction: ltr; unicode-bidi: isolate`.

### الخطوة 2: كتابة السيناريو واللوحة القصصية ([STORYBOARD.md](STORYBOARD.md))
صمّمت الفيلم على **6 مشاهد مترابطة سببياً** تحول المشاهد من التشتت إلى الفعل في `51.4` ثانية:
1. **المشهد 1 (`0.0s → 8.2s`):** فخ التشتت وسرقة الدقائق — دفتر مفتوح منتظر مقابل إشعارات هاتف قرمزية وعداد مستنزف.
2. **المشهد 2 (`8.2s → 17.8s`):** لحظة القرار — إغلاق مفتاح الضجيج فيشتعل مصباح المكتب الدافئ فوق الكتاب + شريط سفلي (`Lower-Third #1`).
3. **المشهد 3 (`17.8s → 25.4s`):** ساعة واحدة صافية — انكماش "جبل المنهج" وظهور حلقة الكرونومتر الذهبية `60:00`.
4. **المشهد 4 (`25.4s → 36.1s`):** مخطط النمو التراكمي — رسم بياني SVG متحرك يكشف العُقد ← المنحنى ← التسميات مع عدّاد يصعد إلى `+37x`.
5. **المشهد 5 (`36.1s → 44.6s`):** حصاد الليالي — تحول أوراق السهر إلى شارة تفوق وإكليل زمردي + شريط سفلي (`Lower-Third #2`).
6. **المشهد 6 (`44.6s → 51.4s`):** الخاتمة الحاسمة — ضربة صوتية متزامنة مع هبوط 5 كلمات بالضبط: **«افتحْ كتابَكَ الآن، اصنعْ مَجدَك!»** ثم سكون تام `2.59s`.

### الخطوة 3: هندسة الصوت والتوقيت الحتمي (`timings.json` و`cues.json`)
بدلاً من تخمين التوقيت يدوياً، جعلت **الصوت هو المصدر الوحيد للحقيقة الزمنية**:
1. جهّزت التعليق الصوتي العربي الفصيح لكل مشهد (`assets/audio/scene1.wav` .. `scene6.wav`) بمعدل `48,000 Hz Stereo`.
2. كمّمت مدة كل مشهد لمضاعف دقيق لمعدل الإطارات `30fps` (**`1600` عينة صوتية بالضبط لكل إطار**) وحفظت الجدول الزمني في [assets/audio/timings.json](assets/audio/timings.json) بإجمالي **`1542` إطاراً (`51.400s`)**.
3. ربطت **12 مؤثراً صوتياً (`CC0`)** بأحداث بصرية دقيقة في [assets/audio/cues.json](assets/audio/cues.json) (مثل صوت `click.ogg` لحظة إطفاء الضجيج عند `9.050s`، و`riser.ogg` قبل الخاتمة، و`impact.ogg` عند `45.050s`).
4. دمجت التعليق الصوتي + المؤثرات + خلفية موسيقية مع خفض تلقائي للموسيقى أثناء الكلام (`Ducking`) وتطبيع نهائي وفق معيار **EBU R128** عبر `FFmpeg`:
   - الجهارة المتكاملة: **`-16.0 LUFS`** (ستيريو ومونو)
   - الذروة الحقيقية (`True Peak`): **`-3.0 dBFS`**

### الخطوة 4: بناء المشاهد الـ 6 بالـ HTML/SVG وGSAP (`compositions/`)
كل مشهد مبني كملف `<template>` مستقل داخل `compositions/scene1.html .. scene6.html` ومربوط بالتركيبة الرئيسية [index.html](index.html):
- كل الحركات مبنية بـ **GSAP محلي (`assets/vendor/gsap.min.js`)** داخل Timeline متوقف `{ paused: true }` باستخدام `gsap.fromTo(...)` حتى يقرأ محرك الرندر كل إطار بدقة رياضية عند أي زمن `seek(t)`.
- لتوليد ذرات الضوء في الخلفية بدون أي عشوائية تكسر تطابق الإطارات، استخدمت مولد PRNG حتمي (`mulberry32(seed)`) بدلاً من `Math.random()`.

### الخطوة 5: الرندر والتحقق الفني الشامل (`HyperFrames` + `FFmpeg`)
بعد فحص التباين والتخطيط والزمن عبر `hyperframes check --json`، رندرت الفيديو على `1920×1080 @ 30fps CFR` وراجعته بالأرقام الفعلية عبر `ffprobe` و`ffmpeg`:

| المعيار الفني | القيمة المقاسة على `final_output.mp4` |
| :--- | :--- |
| **الأبعاد ومعدل الإطارات** | `1920×1080` (`16:9`) • `30/1 fps` ثابت تماماً (`1542` إطاراً) |
| **الترميز والفضاء اللوني** | `H.264 High @ L4.1`, `yuv420p`, `bt709`, `+faststart` |
| **الصوت وفارق التزامن** | `AAC-LC 48kHz Stereo` • **`A/V Delta = 0.000000s`** |
| **الجهارة والذروة الحقيقية** | **`-16.0 LUFS`** • **`-3.0 dBFS True Peak`** (`LRA = 3.8 LU`) |
| **سلامة الفك والشاشات السوداء** | `0` أخطاء فك تشفير • `0` إطارات سوداء غير مقصودة |

---

## هيكل المشروع

```text
arabic-study-motivation/
├── README.md                    # هذا الدليل التفصيلي
├── brand.md                     # الهوية البصرية ونظام الألوان والخطوط
├── MOTION.md                    # دستور الحركة وقواعد الـ RTL
├── STORYBOARD.md                # اللوحة القصصية وتفصيل المشاهد الستة
├── hyperframes.json             # إعدادات التركيبة (1920x1080 @ 30fps)
├── package.json                 # أوامر المعاينة والفحص والرندر
├── index.html                   # التركيبة الرئيسية التي تجمع المشاهد والصوت
├── final_output.mp4             # الفيديو النهائي المصدّر (4.63 MB)
├── compositions/
│   ├── scene1.html              # المشهد 1: فخ التشتت
│   ├── scene2.html              # المشهد 2: لحظة القرار + Lower-Third #1
│   ├── scene3.html              # المشهد 3: ساعة التركيز 60:00
│   ├── scene4.html              # المشهد 4: مخطط النمو التراكمي +37x
│   ├── scene5.html              # المشهد 5: حصاد الليالي + Lower-Third #2
│   └── scene6.html              # المشهد 6: الخاتمة (5 كلمات)
├── docs/previews/               # لقطات معاينة PNG من الفيديو النهائي
└── assets/
    ├── vendor/gsap.min.js       # GSAP المحلي
    ├── fonts/                   # الخطوط العربية واللاتينية المحلية + fonts.css
    └── audio/                   # التعليق الصوتي، المؤثرات (CC0)، timings.json، cues.json، master_mix.wav
```

---

## طريقة المعاينة وإعادة الرندر محلياً

### المتطلبات
- **Node.js `18+`**
- أداة **[HyperFrames CLI](https://www.npmjs.com/package/hyperframes)** (`npm i -g hyperframes`)
- **FFmpeg** (اختياري لفحص القياسات أو إعادة المزج)

### الأوامر
```bash
# 1) استنساخ المشروع
git clone https://github.com/bdalnbyasma268-sketch/arabic-study-motivation.git
cd arabic-study-motivation

# 2) فتح المعاينة التفاعلية في المتصفح
hyperframes preview

# 3) فحص التخطيط والتباين وزمن المشاهد
hyperframes check --json

# 4) إعادة تصدير الفيديو بدقة 1080p @ 30fps
hyperframes render --fps 30 --quality delivery -o out.mp4
```

> **ملاحظة حول ترخيص الموسيقى:** احتراماً لرخصة Mixkit المجانية التي تمنع إعادة توزيع ملف الموسيقى الخام منفرداً، لم يتم رفع ملف `music_bed.wav` مستقلاً في المستودع (بينما المزيج المدمج مع الفيديو `master_mix.wav` و`final_output.mp4` موجودان، وكافة تفاصيل التراخيص والمصادر موثقة في [assets/audio/CREDITS.txt](assets/audio/CREDITS.txt)).

</div>

---

## English Overview

**Nabd Al-Injaz (`نَبْضُ الإِنجاز`)** is a `51.4s` Arabic RTL motivational motion-graphics film (`1920×1080 @ 30fps CFR`) built **100% in code** using **HTML, inline SVG, GSAP, HyperFrames, and FFmpeg**.

- **Zero After Effects:** 6 modular `<template>` scenes driven by deterministic GSAP timelines (`paused: true`, `fromTo`, seeded `mulberry32` particles).
- **True Arabic RTL Typography:** Local Arabic fonts (`Noto Kufi Arabic`, `Cairo`, `IBM Plex Sans Arabic`), word-by-word kinetic animation, zero broken ligatures, and isolated `tabular-nums` counters.
- **Frame-Exact Audio Architecture:** `timings.json` quantized to `30fps` (`1600 samples/frame @ 48kHz`), 12 synced CC0 sound-effect cues (`cues.json`), and EBU R128 mastering (`-16.0 LUFS`, `-3.0 dBFS True Peak`, `0.000s A/V delta`).

### Run Locally
```bash
git clone https://github.com/bdalnbyasma268-sketch/arabic-study-motivation.git
cd arabic-study-motivation
hyperframes preview
```

## License

Code and motion templates are released under the [MIT License](LICENSE). Audio credits and licenses are listed in [assets/audio/CREDITS.txt](assets/audio/CREDITS.txt).
