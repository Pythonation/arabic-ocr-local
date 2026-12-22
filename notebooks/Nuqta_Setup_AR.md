<div dir="rtl">

# تجهيز «نقطة» على جهازك (مرة واحدة فقط)

تحتاج اتصالًا بالإنترنت في هذا التجهيز فقط. بعده يعمل كل شيء على جهازك: لا ترفع ملفًا إلى السحابة ولا تحتاج مفتاح API.

**المطلوب:** بايثون 3.10 أو أحدث، ونحو 765 ميغابايت على القرص لملفَّي النموذج.

> جرّبنا هذا المسار على **Linux**. خطوات Mac وWindows مبنية على توثيق llama.cpp ولم نختبرها بأنفسنا. إذا واجهتك مشكلة فافتح Issue.

## 1. المشغّل: llama.cpp

**على Linux وWindows:** نزّل نسخة CPU المناسبة لجهازك من [llama.cpp b13373](https://github.com/ggml-org/llama.cpp/releases/tag/b13373) وفك ضغطها. هذه هي النسخة التي اختبرناها.

**على Mac:** أسهل طريق هو Homebrew (يثبّت أحدث نسخة، لا b13373):

</div>

```bash
brew install llama.cpp
```

<div dir="rtl">

## 2. ملفا النموذج

من [صفحة الأوزان على Hugging Face](https://huggingface.co/SalahALHaismawi/Nuqta-Arabic-OCR-0.8B-GGUF/tree/65f1372ac46f891145b453606af0659fd87e5913) نزّل الملفين وضعهما في مجلد واحد:

| الملف | الدور | الحجم التقريبي |
| --- | --- | --- |
| `nuqta-ocr-0.8b-Q4_K_M.gguf` | النموذج | 560 MB |
| `nuqta-ocr-0.8b-mmproj-f16.gguf` | ملف الرؤية (لازم) | 205 MB |

## 3. شغّل الخادم

افتح الطرفية من مجلد ملفي النموذج ونفّذ الأمر، ثم **اترك النافذة مفتوحة**:

</div>

```bash
./llama-server -m nuqta-ocr-0.8b-Q4_K_M.gguf --mmproj nuqta-ocr-0.8b-mmproj-f16.gguf --offline -ngl 0 --no-mmproj-offload -t 4 --threads-batch 4 -c 16384 -np 1 --image-max-tokens 4096 --jinja --temp 0 --reasoning off --host 127.0.0.1 --port 18879 --alias SalahALHaismawi/Nuqta-Arabic-OCR-0.8B
```

<div dir="rtl">

- **على Mac مع Homebrew:** اكتب `llama-server` بدل <code dir="ltr">./llama-server</code>.
- **على Linux:** إذا كان المشغّل في مجلد آخر فاكتب مساره الكامل بدل <code dir="ltr">./llama-server</code>.
- **على Windows (PowerShell):** اكتب <code dir="ltr">.\llama-server.exe</code> بدل <code dir="ltr">./llama-server</code>، أو مساره الكامل.
- الخياران <code dir="ltr">-ngl 0</code> و<code dir="ltr">--no-mmproj-offload</code> يعنيان: اعمل على المعالج وحده.
- الخيار <code dir="ltr">-t 4</code> هو عدد الخيوط. زده إذا كان معالجك أقوى.

**تأكد أنه يعمل:** افتح <http://127.0.0.1:18879/health> في المتصفح. يجب أن ترى <code dir="ltr">{"status":"ok"}</code>.

## 4. افتح الدفتر

من نافذة طرفية **ثانية**، داخل مجلد `notebooks`:

</div>

```bash
pip install nuqta-ocr==0.4.0 jupyterlab
jupyter lab Nuqta_PDF_CPU_AR.ipynb
```

<div dir="rtl">

شغّل الخلية وانتظر. الصفحة الواحدة أخذت نحو دقيقة على جهاز الاختبار (4 خيوط، دون بطاقة رسومية)، وقد تختلف على جهازك.

## حفظ النص في ملف (اختياري)

أضف خلية جديدة بعد خلية القراءة:

</div>

```python
from pathlib import Path
Path("output.txt").write_text(result.text, encoding="utf-8")
```

<div dir="rtl">

## مشاكل شائعة

| المشكلة | الحل |
| --- | --- |
| `Connection refused` أو `Connection error` | الخادم لا يعمل. ارجع إلى الخطوة 3 واترك نافذته مفتوحة |
| `address already in use` | المنفذ 18879 مشغول. غيّر الرقم في الأمر، وغيّره في الدفتر أيضًا |
| `No module named nuqta` | ثبّت المكتبة في بيئة Jupyter نفسها: نفّذ <code dir="ltr">%pip install nuqta-ocr==0.4.0</code> داخل خلية |
| الملف غير موجود | افتح Jupyter من مجلد `notebooks`، فالدفتر والعينة يجب أن يكونا معًا |
| `unknown model architecture` | نسخة llama.cpp قديمة. نزّل b13373 أو أحدث |

</div>
