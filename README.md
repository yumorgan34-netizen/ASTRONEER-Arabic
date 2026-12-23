<div dir="rtl" align="center">

# تعريب ASTRONEER — أسترونير

تعريب عربي كامل لِـ ASTRONEER (نسخة Steam): واجهة اللعبة ورسائلها وأسماء الأبحاث والمهام بالعربية، مع ثلاثة خطوط واجهة فيها الحروف العربية.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/ASTRONEER-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.1**](https://github.com/yumorgan34-netizen/ASTRONEER-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/ASTRONEER-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/ASTRONEER-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

استكشاف الفضاء وبناء القواعد على كواكب مختلفة. التعريب يعرّب نصوص واجهة اللعبة ورسائلها وأسماء الأبحاث والمهام، ومعه ثلاثة خطوط واجهة فيها الحروف العربية. لا يُعدَّل أي ملف من ملفات اللعبة الأصلية.

| | |
|---|---|
| **اللعبة** | ASTRONEER — أسترونير |
| **المعرّف على Steam** | [361420](https://store.steampowered.com/app/361420) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.1 — 2026-12-23 |
| **حجم الحزمة** | 3.6 م.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

- نصوص واجهة اللعبة ورسائلها.
- أسماء الأبحاث والمهام.
- ثلاثة خطوط واجهة فيها الحروف العربية.

## قبل التثبيت

- نسخة أصلية من **ASTRONEER** على Steam (رقم اللعبة 361420) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- لا تحتاج تغيير لغة اللعبة.
- **Python 3.10 أو أحدث** لتشغيل أداة التثبيت (من python.org). لا تحتاج اتصالًا بالإنترنت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ، وانقر نقرًا مزدوجًا على `TML_Launcher.pyw`.
3. اختر مجلد اللعبة (المجلد الذي فيه `Astro-Win64-Shipping.exe`، غالبًا `...\steamapps\common\ASTRONEER`).
4. اضغط **تثبيت التعريب**.
5. شغّل اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
python apply_patch.py "مسار مجلد اللعبة"
```

## التثبيت اليدوي

1. انسخ `Astro-WindowsNoEditor_Arabic_P.pak` من مجلد `payload\Astro\Content\Paks` داخل الحزمة.
2. الصقه في مجلد اللعبة داخل `Astro\Content\Paks`.
3. شغّل اللعبة.

## الإزالة والاستعادة

- افتح الأداة واضغط **إزالة التعريب**، أو نفّذ `python remove_patch.py "مسار مجلد اللعبة"`؛ يُحذف ملف التعريب فقط وتعود اللعبة الإنجليزية كما كانت.
- يدويًا: احذف `Astro-WindowsNoEditor_Arabic_P.pak` من `Astro\Content\Paks`.
- بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> ملفات الحفظ خارج نطاق التعريب تمامًا.

## بعد تحديث اللعبة من Steam

حدّث اللعبة، ثم شغّل الأداة واضغط **تثبيت التعريب** مرة أخرى. إن رفضت الأداة التثبيت فنسخة اللعبة تغيّرت عن النسخة التي بُني عليها التعريب؛ عندها قد يظهر بعض النص الجديد بالإنجليزية حتى يُحدَّث التعريب.

## التحقق من الحزمة

```bat
certutil -hashfile ASTRONEER_Arabic_v1.1.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`. وللتحقق من ملفات الحزمة بعد فك الضغط:

```bat
python verify_patch.py
```

## تحذير برامج الحماية

الأداة لا تتصل بالإنترنت، ولا تحتاج صلاحيات مدير، ولا تكتب في سجل النظام. بعض برامج الحماية تنبّه على سكربتات Python غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- النص المُعرَّب هو نصوص واجهة اللعبة ورسائلها وأسماء الأبحاث والمهام.
- الصور والملصقات والأفلام تبقى كما هي (النص المطبوع في صورة لا يمكن ترجمته).
- لوحة المتجر داخل اللعبة تبقى إنجليزية لأن نصوصها ليست في ملفات الترجمة.
- بعض العناوين القصيرة قد تُقص من اليسار لأن الصندوق أضيق من النص.
- بعض العناصر التي فيها أيقونة في وسط السطر قد تظهر بإزاحة بسيطة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.1 — 2026-12-23

- حزمة جديدة بنفس التعريب ونفس الخطوط (6,424 نصًا)، مع أداة تثبيت تعمل بـ Python 3.10+ بدل المثبّت التنفيذي، وحجم أصغر (3.6 م.ب).

### v1.0 — 2026-12-21

- الإصدار الأول: واجهة اللعبة ورسائلها وأسماء الأبحاث والمهام بالعربية، مع ثلاثة خطوط عربية، بتثبيت تلقائي ويدوي.

## الاعتمادات والحقوق

- **اللعبة:** ASTRONEER — تطوير ونشر System Era Softworks.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for ASTRONEER (Steam): in-game UI text, messages, research names and missions, with three UI fonts that include Arabic letters.

Install: close the game, unzip the pack, double-click `TML_Launcher.pyw`, pick the game folder and press **تثبيت التعريب** (install). Or copy `payload\Astro\Content\Paks\Astro-WindowsNoEditor_Arabic_P.pak` into `Astro\Content\Paks` manually. Requires Python 3.10 or newer. It adds one localization file only and does not change any original game file or touch save files. Remove with the same tool.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/ASTRONEER-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
