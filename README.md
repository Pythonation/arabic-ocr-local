<div dir="rtl">

![تفريغ الكتب العربية على جهازك](images/banner.jpg)

# 📖 تفريغ الكتب العربية على جهازك: نقطة، ورقة، وFalcon

<!-- VIDEO_LINK: ضع رابط الحلقة هنا بعد النشر -->
**📺 الحلقة على يوتيوب: قريبًا جدًا على [قناة Python Arabic](https://www.youtube.com/@PythonArab)**

عندك كتاب عربي مصوّر لا تستطيع البحث فيه ولا نسخ سطر منه؟ هذا المستودع يحوّل صفحاته إلى نص عربي، **على جهازك أنت**: دون رفع ملفاتك إلى السحابة، ودون مفتاح API، ودون بطاقة رسومية.

هنا كل ما وعدنا به في الحلقة:

- 📓 **ثلاثة دفاتر Jupyter جاهزة:** نقطة (الفائز)، وورقة (إلى Word)، وFalcon.
- 📄 **صفحة التجربة نفسها** من كتاب «النظرات» للمنفلوطي.
- 🛠️ **دليل التجهيز خطوة بخطوة** مع أمر التشغيل الكامل.
- 📊 **نتائج الاختبار** والمخرجات الخام الأربعون لكل الأدوات، بأخطائها.

## 📑 المحتويات

1. [أي دفتر تختار؟](#pick)
2. [ابدأ مع نقطة](#start)
3. [ورقة: من PDF إلى Word](#waraqa)
4. [تشغيل Falcon على المعالج](#falcon)
5. [نتائج الاختبار](#results)
6. [قبل أن تفرّغ كتابًا كاملًا](#before)
7. [محتوى المستودع](#files)
8. [المصادر والحقوق](#credits)
9. [ادعم المحتوى](#support)

<a id="pick"></a>
## 🧭 1. أي دفتر تختار؟

| هدفك | الدفتر | الناتج |
| --- | --- | --- |
| نص من وثائق متنوعة، مع التشكيل والجداول | 🥇 [**نقطة**](notebooks/Nuqta_PDF_CPU_AR.ipynb) | نص أو Markdown |
| كتاب مطبوع طويل تريد تحريره في Word | [**ورقة**](notebooks/Waraqa_PDF_to_Word_AR.ipynb) | ملف `book.docx` |
| تجربة Falcon على المعالج | [**Falcon**](notebooks/Falcon_CPU_AR.ipynb) | نص من صورة |

لا تعرف من أين تبدأ؟ ابدأ مع **نقطة**.

<a id="start"></a>
## 🚀 2. ابدأ مع نقطة

**الخطوة 1:** نزّل المستودع: من الزر الأخضر **Code** ثم **Download ZIP**، أو:

</div>

```bash
git clone https://github.com/Pythonation/arabic-ocr-local.git
cd arabic-ocr-local
pip install -r requirements.txt
```

<div dir="rtl">

**الخطوة 2:** جهّز المشغّل وملفَّي النموذج (نحو 765 ميغابايت، مرة واحدة): 👉 [**دليل التجهيز**](notebooks/Nuqta_Setup_AR.md)

**الخطوة 3:** افتح الدفتر من مجلد `notebooks`:

</div>

```bash
cd notebooks
jupyter lab Nuqta_PDF_CPU_AR.ipynb
```

<div dir="rtl">

**الخطوة 4:** شغّل خلية واحدة فقط:

</div>

```python
from nuqta import OCR

ocr = OCR("nuqta-0.8b", base_url="http://127.0.0.1:18879/v1")
result = ocr.read("Al_Nazarat_Hindawi_p367_Image_Only.pdf")
print(result.text)
```

<div dir="rtl">

![الدفتر والناتج الحقيقي](images/notebook.jpg)

العنوان `127.0.0.1` هو جهازك أنت، وليس خدمة سحابية. ولتجرّب كتابك، ضع ملفه بجانب الدفتر وغيّر اسم الملف في الخلية.

وهذه الصفحة الأصلية بجانب ما خرج فعلًا:

![الأصل بجانب الناتج](images/original_vs_output.jpg)

تريد أن ترى الناتج قبل أن تثبّت أي شيء؟ افتح [النسخة المنفّذة من الدفتر](notebooks/Nuqta_PDF_CPU_AR_Executed.ipynb).

### خيارات مفيدة

| تريد | اكتب |
| --- | --- |
| النص كما طُبع | `ocr.read("page.pdf").text` |
| العناوين والقوائم والجداول | `ocr.read("page.pdf", mode="markdown").text` |
| عدة ملفات دفعة واحدة | `ocr.read_many(["a.jpg", "b.png", "c.pdf"])` |

ومن الطرفية مباشرة، دون فتح بايثون. هذا الأمر يقرأ مجلدًا كاملًا ويتخطى الملفات المكتملة إذا توقف وأعدت تشغيله:

</div>

```bash
nuqta read my_scans/ --server http://127.0.0.1:18879/v1 --out-dir texts/
```

<div dir="rtl">

📘 [شرح كل الأوضاع](notebooks/Nuqta_Official_API_AR.md)

<a id="waraqa"></a>
## 📝 3. ورقة: من PDF إلى Word

إذا كان هدفك كتابًا مطبوعًا تحرّره في Word، فهذا هو المسار الأنسب. لا يحتاج إلى خادم: افتح [دفتر ورقة](notebooks/Waraqa_PDF_to_Word_AR.ipynb) وشغّل الخلايا بالترتيب، وستجد ملف `book.docx` في مجلد جديد اسمه مثل `waraqa_word_ab12`.

في تجربتنا على صفحة «النظرات» خرج متن الصفحة في Word، لكن عنوان «الشعر» لم يظهر كعنوان مستقل. راجع الناتج دائمًا أمام الأصل.

<a id="falcon"></a>
## 🦅 4. تشغيل Falcon على المعالج

[دفتر Falcon](notebooks/Falcon_CPU_AR.ipynb) يقرأ **صورة** لا PDF، ويحتاج شيئين تجهّزهما بنفسك: [المشغّل المجتمعي](https://github.com/amazingvince/falcon-ocr-cpu) و[أوزان INT16](https://huggingface.co/BEE-spoke-data/falcon-ocr-v1.5-cpu). ضع مساريهما في الخلية الأولى.

في صفحتنا ظهر العنوان ورقم الصفحة، لكن المتن خرج بأخطاء في عدة كلمات.

<a id="results"></a>
## 📊 5. نتائج الاختبار

اختبرنا 8 صفحات في ثلاثة مسارات: مطبوع نظيف، وتراث مطبوع (شرح ابن عقيل، بيروت 1885)، وخط يد.

![صفحات الاختبار](images/test_pages.jpg)

![الترتيب النهائي](images/leaderboard.jpg)

الأرقام هنا أخطاء من عدد الحروف، والأقل أفضل، ما عدا عمود «ألفاظ التراث» فالأكثر أفضل:

| الأداة | مطبوع مع التشكيل | خط يد حديث | خط مغاربي | ألفاظ التراث | الجدول |
| --- | :---: | :---: | :---: | :---: | --- |
| 🥇 **نقطة 0.8B** | **0** من 632 | **7** من 150 | 97 من 157 | 1 من 5 | ✅ مطابق |
| 🥈 **Mistral OCR** (سحابي) | **0** من 632 | 13 من 150 | 98 من 157 | **3 من 5** | القيم صحيحة، الأعمدة معكوسة |
| 🥉 **ورقة 0.1.2** | 1 من 632 | 48 من 150 | 135 من 157 | 2 من 5 | ✅ مطابق |
| **Falcon INT16** | 27 من 632 | 40 من 150 | 98 من 157 | 2 من 5 | ٧٢ صارت ٧٣ |
| **Falcon W4** | 44 من 632 | 54 من 150 | 367 من 157 | 1 من 5 | تغيّر رسم الأرقام |

ورقم Falcon W4 في الخط المغاربي أكبر من عدد الحروف لأن النموذج دخل في حلقة تكرار، والحروف الزائدة تُحسب أخطاء.

**كيف حسبنا الترتيب؟** ستة محاور بالوزن نفسه: المطبوع مع التشكيل، وخط اليد الحديث، والخط المغاربي، وألفاظ التراث، وترتيب بيت الشعر، والجدول. نرتّب الأدوات في كل محور ثم نجمع الرتب.

### شاهد المخرجات بنفسك

<details>
<summary><b>الخطأ الصامت: رقم تغيّر والجدول يبدو سليمًا</b></summary>
<br>

![الخطأ الصامت](images/silent_error.jpg)

</details>

<details>
<summary><b>ترتيب أعمدة الجدول</b></summary>
<br>

![ترتيب الأعمدة](images/table.jpg)

</details>

<details>
<summary><b>المطبوع مع التشكيل</b></summary>
<br>

![التشكيل](images/diacritics.jpg)

</details>

<details>
<summary><b>كتاب من سنة 1885</b></summary>
<br>

![تراث مطبوع](images/heritage_1885.jpg)

</details>

<details>
<summary><b>خط اليد الحديث</b></summary>
<br>

![خط اليد الحديث](images/modern_handwriting.jpg)

</details>

<details>
<summary><b>الخط المغاربي</b></summary>
<br>

![الخط المغاربي](images/maghrebi_handwriting.jpg)

</details>

📄 [المخرجات الخام الأربعون](results/raw_outputs.md) · [جدول الرتب](results/leaderboard.csv) · [جدول الأخطاء](results/scoreboard.csv)

**حدود هذا الاختبار:** عينة صغيرة من 8 صفحات، وليست حكمًا نهائيًا على أي أداة. ورقة تتقدم على Falcon بنصف نقطة فقط، وهذا ليس تفوقًا حاسمًا. ونتائج Mistral أُخذت من Mistral Studio.

<a id="before"></a>
## ⚠️ 6. قبل أن تفرّغ كتابًا كاملًا

- **جرّب صفحات قليلة أولًا:** صفحة سهلة، وصفحة فيها حواشٍ أو جدول أو شعر.
- **راجع الأسماء والأرقام والاقتباسات أمام الأصل.** في اختبارنا صار اسم «محجوب» «محبوب» عند نقطة وMistral معًا، والجملة تبدو سليمة.
- **المخطوطات تحتاج مراجعة بشرية.** كل الأدوات أخطأت في أكثر من 60% من حروف الخط المغاربي، وبعضها ألّف جملًا لا وجود لها في الصفحة.
- **احتفظ بصورة الأصل دائمًا.**

<a id="files"></a>
## 📁 7. محتوى المستودع

</div>

```text
arabic-ocr-local/
├── notebooks/
│   ├── Nuqta_PDF_CPU_AR.ipynb              دفتر الحلقة
│   ├── Nuqta_PDF_CPU_AR_Executed.ipynb     الدفتر مع ناتجه الحقيقي
│   ├── Nuqta_Setup_AR.md                   دليل التجهيز
│   ├── Nuqta_Official_API_AR.md            شرح الأوضاع
│   ├── Waraqa_PDF_to_Word_AR.ipynb         ورقة إلى Word
│   ├── Falcon_CPU_AR.ipynb                 Falcon على المعالج
│   ├── Al_Nazarat_Hindawi_p367_Image_Only.pdf
│   └── Al_Nazarat_Hindawi_p367.png
├── results/                                النتائج والمخرجات الخام
├── images/
├── requirements.txt
└── LICENSE
```

<div dir="rtl">

<a id="credits"></a>
## 🙏 8. المصادر والحقوق

**شكر خاص لمطوري نقطة:** Salah AlHaismawi وMohamed Saleh Tulib وAhmed ElSayed Mohamed Ibrahim.

- **نقطة:** [الكود](https://github.com/SalahAlHaismawi/nuqta-ocr) · [المكتبة](https://pypi.org/project/nuqta-ocr/0.4.0/) · [الأوزان](https://huggingface.co/SalahALHaismawi/Nuqta-Arabic-OCR-0.8B-GGUF) · [الورقة العلمية](https://arxiv.org/abs/2612.03484)
- **ورقة:** [المشروع](https://github.com/ieasybooks/waraqa)
- **Falcon-OCR:** [نموذج TII](https://huggingface.co/tiiuae/Falcon-OCR) · [مشغّل المعالج](https://github.com/amazingvince/falcon-ocr-cpu) · [الأوزان](https://huggingface.co/BEE-spoke-data/falcon-ocr-v1.5-cpu)
- **حلقتنا السابقة عن Mistral OCR:** [الفيديو](https://youtu.be/njjOAYthjxQ) · [المستودع](https://github.com/Pythonation/Mistral-Arabic-OCR-test)

**الصفحات والصور:**

- صفحة «النظرات»، ص 367، [طبعة مؤسسة هنداوي](https://downloads.hindawi.org/books/94061468.pdf#page=367): النص ملكية عامة، وتصميم الطبعة برخصة [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). حوّلنا الصفحة إلى صورة دون تغيير نصها.
- شرح ابن عقيل، بيروت 1885: [صور جامعة كولومبيا](https://hdl.handle.net/2333.1/zcrjdhz4).
- خط اليد الحديث: مجموعة [SAQR](https://huggingface.co/datasets/mahmoudsalah01/SAQR)، برخصة CC BY 4.0. جمعنا ثلاث قصاصات في صفحة واحدة.
- الخط المغاربي: مجموعة [RASAM-1](https://huggingface.co/datasets/calfa-ai/RASAM-1)، برخصة Apache 2.0. جمعنا ثلاث قصاصات في صفحة واحدة.

الدفاتر والأدلة في هذا المستودع برخصة [MIT](LICENSE). النماذج والمكتبات والصفحات تبقى برخص أصحابها.

<a id="support"></a>
## 🤝 9. ادعم المحتوى

- ⭐ أعجبك المستودع؟ ضع له نجمة ليصل إلى غيرك.
- 🐛 وجدت خطأ أو عندك تحسين؟ افتح Issue أو Pull Request.
- 💛 ادعم القناة: [Patreon](https://www.patreon.com/pythonation) · [PayPal](https://www.paypal.me/pythonation)
- 📺 تابعنا: [YouTube](https://www.youtube.com/@PythonArab) · [X](https://x.com/python_ar) · [Instagram](https://www.instagram.com/python.ar/) · [TikTok](https://www.tiktok.com/@pythonation)

**سؤال الحلقة:** ما أول كتاب ستفرّغه؟ شاركنا في التعليقات أو في Issues.

صُنع بحب لنشر المعرفة النافعة مجانًا 🌱

</div>
