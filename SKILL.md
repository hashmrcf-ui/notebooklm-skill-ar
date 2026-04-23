---
name: notebooklm
description: استعلم وأدر وقم بأتمتة Google NotebookLM من وكيل الذكاء الاصطناعي الخاص بك. أضف المصادر، وقم بإنشاء عروض تقديمية بألوان علامتك التجارية، وقم بإجراء البحوث، وحافظ على المصادقة نشطة تلقائيًا.
---

# مهارة NotebookLM بواسطة هاشم جميل

قم بتوصيل وكيل الذكاء الاصطناعي الخاص بك بـ Google NotebookLM. أضف المصادر تلقائيًا، واستعلم عن دفاتر الملاحظات الخاصة بك، وقم بإنشاء عروض تقديمية بألوان علامتك التجارية، وحافظ على جلستك نشطة دون الحاجة لتسجيل الدخول اليدوي.

مبنية على أساس [notebooklm-py](https://github.com/teng-lin/notebooklm-py) بواسطة Teng Lin.

---

## المتطلبات الأساسية

### 1. تثبيت notebooklm-py

```bash
pip install "notebooklm-py[browser]"
```

الإضافة `[browser]` تقوم بتثبيت Playwright، وهو مطلوب لتسجيل الدخول لمرة واحدة. جميع الاستعلامات بعد ذلك تعمل بدون متصفح.

**إذا كان pip غير متوفر أو الحزمة قديمة**، قم بتثبيتها من إصدار محدد على GitHub:

```bash
# الحصول على أحدث إصدار
LATEST_TAG=$(curl -s https://api.github.com/repos/teng-lin/notebooklm-py/releases/latest | grep '"tag_name"' | cut -d'"' -f4)
pip install "git+https://github.com/teng-lin/notebooklm-py@${LATEST_TAG}"
```

> لا تقم بالتثبيت من الرابط المباشر للمستودع بدون تحديد الإصدار — قد يحتوي الفرع الرئيسي على أكواد غير مستقرة.

### 2. تثبيت متصفح Chromium الخاص بـ Playwright (لمرة واحدة)

```bash
playwright install chromium
```

---

## إعداد المصادقة (لمرة واحدة)

```bash
python scripts/nlm.py login
```

سيؤدي هذا إلى فتح نافذة متصفح. قم بتسجيل الدخول إلى حساب Google الخاص بك، وانتظر حتى ترى الصفحة الرئيسية لـ NotebookLM، ثم اضغط على مفتاح ENTER في الواجهة الطرفية (Terminal). يتم حفظ جلستك في `~/.notebooklm/storage_state.json`.

**بعد ذلك، يمكن للوكيل الوصول إلى NotebookLM دون أي تسجيل دخول يدوي.**

### التحقق من نجاح العملية

```bash
python scripts/nlm.py list
```

يجب أن ترى دفاتر الملاحظات الخاصة بك مدرجة.

---

## الأوامر الأساسية

تعمل جميع الأوامر من خلال `python scripts/nlm.py`.

### دفاتر الملاحظات

```bash
# سرد كافة دفاتر الملاحظات
python scripts/nlm.py list

# إنشاء دفتر ملاحظات جديد
python scripts/nlm.py create "أبحاثي"

# وصف دفتر ملاحظات (ملخص الذكاء الاصطناعي للمحتويات)
python scripts/nlm.py describe NOTEBOOK_ID
```

### المصادر

```bash
# إضافة رابط URL (مقالات، مقاطع فيديو يوتيوب، إلخ)
python scripts/nlm.py add-source --notebook-id NOTEBOOK_ID --url "https://example.com/article"

# إضافة ملف محلي (PDF, markdown, txt, docx)
python scripts/nlm.py add-source --notebook-id NOTEBOOK_ID --file "/path/to/doc.pdf"

# إضافة نص خام
python scripts/nlm.py add-source --notebook-id NOTEBOOK_ID --title "ملاحظاتي" --text "المحتوى هنا..."

# سرد المصادر في دفتر الملاحظات
python scripts/nlm.py sources --notebook-id NOTEBOOK_ID
```

### الاستعلام

```bash
# طرح سؤال (قم بتعيين دفتر الملاحظات النشط أولاً، أو مرر --notebook-id)
python scripts/nlm.py ask "ما هي المفاهيم الرئيسية؟" --notebook-id NOTEBOOK_ID
```

### المكتبة المحلية (حفظ بيانات دفاتر الملاحظات)

```bash
# إضافته إلى المكتبة المحلية مع اسم ووصف
python scripts/nlm.py library-add --notebook-id NOTEBOOK_ID --name "Claude Docs" --description "جميع توثيقات Claude"

# تعيينه كدفتر الملاحظات النشط (الافتراضي)
python scripts/nlm.py library-activate claude-docs

# سرد المكتبة
python scripts/nlm.py library-list
```

### الصوتيات والتقارير

```bash
# إنشاء مقطع صوتي بتعمق (بأسلوب البودكاست)
python scripts/nlm.py generate-audio --notebook-id NOTEBOOK_ID

# إنشاء تقرير موجز
python scripts/nlm.py generate-report --notebook-id NOTEBOOK_ID

# إنشاء دليل دراسي
python scripts/nlm.py generate-report --notebook-id NOTEBOOK_ID --format study_guide

# إنشاء منشور مدونة
python scripts/nlm.py generate-report --notebook-id NOTEBOOK_ID --format blog_post
```

### المخرجات (Artifacts)

```bash
# سرد كافة المخرجات المنشأة (ملفات صوتية، تقارير، إلخ)
python scripts/nlm.py artifacts --notebook-id NOTEBOOK_ID
```

---

## إنشاء العروض التقديمية (Slides)

### قبل إنشاء العروض - اسأل المستخدم عن ألوان علامته التجارية

**تعليمات الوكيل:** قبل تشغيل أي عملية إنشاء لعروض تقديمية، اسأل المستخدم دائمًا:

> "ما هي ألوان علامتك التجارية؟ أحتاج إلى:
> - اللون الأساسي (e.g. `#FF6B2C`)
> - اللون الثانوي (e.g. `#FFBE2E`)
> - لون الخلفية (e.g. `#000000` للأسود)
> - لون النص (e.g. `#F5F5F5` للأبيض المائل للرمادي)
>
> إذا لم تكن تمتلك أكواد الألوان السداسية (hex)، قم بوصفها وسأختار أقرب تطابق لها."

بمجرد الحصول على الألوان، استبدلها في نموذج موجه العروض التقديمية أدناه.

---

### نموذج موجه العروض التقديمية (بأسلوب السبورة)

استخدم هذا كـ **موجه تركيز (Focus Prompt)** داخل NotebookLM. يقوم الوكيل بملء الفراغات قبل الإرسال.

```
قم بإنشاء عرض تقديمي للمتحدثين مكون من [NUMBER] شرائح لـ "[VIDEO TITLE]".

التصميم: سبورة داكنة على خلفية [BACKGROUND_COLOR]. العناوين: خطوط بارزة (Rockwell أو Roboto Slab)، باللون [PRIMARY_COLOR]. نص المحتوى: نمط طباشير مكتوب بخط اليد، باللون [TEXT_COLOR]. تحتوي كل شريحة على كائن ثلاثي الأبعاد لامع رئيسي يطفو فوق خلفية الطباشير. خطوط متقطعة طباشيرية تربط العناصر ثلاثية الأبعاد بالتسميات المرسومة المحيطة بها. كل شريحة: حدود متقطعة باللون [PRIMARY_COLOR] بالإضافة إلى رمز [CORNER_ICON] أعلى الزاوية اليمنى. [PRIMARY_COLOR] أساسي، [SECONDARY_COLOR] ثانوي، [TEXT_COLOR] نص، [BACKGROUND_COLOR] خلفية.

الشريحة 1: [SLIDE_1_DESCRIPTION]
الشريحة 2: [SLIDE_2_DESCRIPTION]
...

هام جداً: كل شريحة — عنوان بارز باللون [PRIMARY_COLOR] في الأعلى، إطار متقطع باللون [PRIMARY_COLOR]، رمز [CORNER_ICON] في أعلى الزاوية اليمنى. نص محتوى طباشيري. خلفية [BACKGROUND_COLOR]. كائن ثلاثي الأبعاد واحد لكل شريحة. اللون الأساسي هو [PRIMARY_COLOR].
```

**العناصر النائبة المراد تعبئتها:**
| العنصر النائب | ماذا يمثل |
|-------------|-------------|
| `[NUMBER]` | عدد الشرائح |
| `[VIDEO TITLE]` | موضوع أو عنوان المحتوى |
| `[PRIMARY_COLOR]` | اللون الأساسي للمستخدم (Hex) |
| `[SECONDARY_COLOR]` | اللون الثانوي للمستخدم (Hex) |
| `[BACKGROUND_COLOR]` | لون الخلفية (Hex) |
| `[TEXT_COLOR]` | لون النص (Hex) |
| `[CORNER_ICON]` | أيقونة تظهر في كل شريحة (مثل صاعقة، نجمة، وصف الشعار) |
| `[SLIDE_N_DESCRIPTION]` | وصف الشريحة: ماذا تغطي، ما هو الكائن الثلاثي الأبعاد، وما هي التسميات حوله |

### تنسيق وصف الشريحة

يجب أن يكون وصف كل شريحة في حدود 150 حرفًا. كن دقيقًا:

```
الشريحة 2: [TOPIC]. كائن ثلاثي الأبعاد [OBJECT] يطفو [POSITION]. التسميات الطباشيرية: "[LABEL 1]", "[LABEL 2]", "[LABEL 3]". سهم متقطع [PRIMARY_COLOR] يشير إلى [KEY ELEMENT].
```

**اقتراحات للكائنات ثلاثية الأبعاد بناءً على الموضوع:**
- بيانات / معرفة ← كتب مضيئة أو خزانة ملفات
- إكراءات / أتمتة ← شاشة / جهاز طرفي (Terminal)
- وقت / جدولة ← ساعة أو تقويم
- هواتف محمولة / إشعارات ← هاتف ذكي
- ذكاء اصطناعي / تفكير ← مجسم دماغ
- سحابية / تحكم عن بعد ← سحابة مضيئة
- خطوات / عمليات ← منصة مرقمة

### كيفية تقديم موجه التركيز (Focus Prompt)

بمجرد تعبئته، قم بتشغيل:

```bash
python scripts/nlm.py generate-report --notebook-id NOTEBOOK_ID --format custom --prompt "الموجه المكتمل الخاص بك هنا"
```

أو الصقه مباشرة في NotebookLM ضمن Studio ← Focus prompt.

> **ملاحظة:** يمتلك NotebookLM حدًا يقارب 5,000 حرف لموجهات التركيز. إذا كان الموجه الخاص بك طويلاً جدًا، فقم باختصار أوصاف الشرائح.

---

## الإبقاء على جلسة المصادقة نشطة (اختياري)

تنتهي صلاحية ملفات تعريف ارتباط جلسة Google بعد 7 إلى 30 يومًا. هناك طريقتان للتعامل مع هذا:

### الخيار أ — بسيط (إعادة تسجيل الدخول عند انقطاع الاتصال)

عندما تتلقى خطأ مصادقة، ما عليك سوى تشغيل:

```bash
python scripts/nlm.py login
```

يستغرق الأمر 30 ثانية. وهو مناسب للاستخدام المتقطع.

### الخيار ب — التحديث التلقائي في الخلفية (يُنصح به لوكلاء الذكاء الاصطناعي)

يقوم سكربت `scripts/refresh_auth.py` بتحديث ملفات تعريف الارتباط بصمت باستخدام ملف المتصفح المحفوظ — لا تفتح نافذة متصفح ولا تتطلب خطوات يدوية. قم بتشغيله كل بضعة أيام قبل انتهاء صلاحية الكوكيز.

```bash
python scripts/refresh_auth.py          # تحديث الكوكيز
python scripts/refresh_auth.py --check  # مجرد التحقق من صحتها
```

**لأتمتة ذلك**، قم بإضافة مهمة مجدولة (Cron Job):

```
# مثال — التحديث كل 3 أيام الساعة 5:30 صباحًا
30 5 */3 * * python /path/to/scripts/refresh_auth.py
```

**بالنسبة لإعدادات الوكيل Claude Code**، قم بإضافة التالي لملف `cron-registry.json` الخاص به:

```json
{
  "id": "notebooklm-auth-refresh",
  "name": "تحديث كوكيز NotebookLM (كل 3 أيام)",
  "cron": "30 5 */3 * *",
  "prompt": "قم بتشغيل: python /path/to/scripts/refresh_auth.py — إذا فشل، نبه المستخدم لتشغيل notebooklm login يدوياً.",
  "enabled": true
}
```

> **كيف تعمل:** عند تسجيل دخولك للمرة الأولى، يتم حفظ نسخة كاملة من المتصفح في `~/.notebooklm/browser_profile/`. تبقي Google هذه الجلسة حية لفترة أطول من الكوكيز المجردة لأن المتصفح يدير تجديد الرموز تلقائيًا. يستخدم سكربت التحديث هذا الملف بصمت لتصدير ملفات تعريف ارتباط جديدة دون الحاجة لأي تدخل بشري.

---

## استكشاف الأخطاء وإصلاحها

**خطأ مصادقة / "Authentication expired"**
قم بتشغيل `python scripts/refresh_auth.py` أولاً. إذا فشل ذلك، فقم بتشغيل `python scripts/nlm.py login` لإجراء عملية تسجيل دخول كاملة.

**لم يتم العثور على أمر `nlm` في واجهة الأوامر**
استخدم `python scripts/nlm.py` بدلاً من ذلك. هذه مشكلة مسارات (PATH) في Windows مع بعض إصدارات Python. تعمل السكربتات بشكل طبيعي عند استدعائها باستخدام `python` مباشرةً.

**"No notebook specified"**
يجب إما تمرير `--notebook-id YOUR_ID` أو تعيين دفتر ملاحظات نشط أولاً:
```bash
python scripts/nlm.py library-activate your-notebook-name
```

**انقضاء مهلة عملية إنشاء العروض التقديمية**
قد يستغرق NotebookLM من 3 إلى 6 دقائق لإنشاء التقارير المخصصة. إذا انقضت مهلة الأمر، فتحقق من قائمة المخرجات — فمن المحتمل أن تكون عملية الإنشاء قد اكتملت من جانب NotebookLM:
```bash
python scripts/nlm.py artifacts --notebook-id NOTEBOOK_ID
```

**Playwright / Chromium غير متوفر**
قم بتشغيل `playwright install chromium` لتثبيت المتصفح.

**Windows: رسالة خطأ "UnicodeEncodeError"**
قم بتعيين `PYTHONUTF8=1` في بيئة العمل الخاصة بك، أو قم بتشغيل `$env:PYTHONUTF8="1"` في PowerShell قبل تشغيل السكربت.

---

## الاعتمادات

- **notebooklm-py** بواسطة [Teng Lin](https://github.com/teng-lin/notebooklm-py) — المكتبة التي جعلت هذا ممكنًا
- **هذه المهارة** بواسطة هاشم جميل — واجهة سطر الأوامر، التحديث في الخلفية، سير عمل العروض التقديمية
