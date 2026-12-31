<div dir="rtl">

# أكاديمية تصميم الأنظمة — System Design Academy

**وجّه البناء. لا تعتمد عليه.**
**Direct the build. Don't depend on it.**

دورة تفاعلية في ملف HTML واحد، تعلّمك كيف تصمّم نظامًا، وتقرأ معماريته، وتطعن في خطة وكيل ذكاء اصطناعي، وتتحقق أن النتيجة آمنة وموثوقة — قبل أن تشحنها.

> **النسخة العربية هي الافتراضية.** زر التبديل **العربية / English** موجود داخل الصفحة.
> **Arabic is the default.** Switch to English anytime with the **العربية / English** button inside the page.

[[اللغة: العربية + English](https://img.shields.io/badge/Language-العربية%20%2B%20English-blue)](#)
[[بدون تثبيت](https://img.shields.io/badge/Setup-No%20install-brightgreen)](#تشغيل-الدورة)
[[ملف واحد](https://img.shields.io/badge/File-Single%20HTML-orange)](#تشغيل-الدورة)
[[الترخيص: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](#الترخيص--license)

---
![Arabic](screenshots/screenshot-arabic.png#gh-dark-mode-only)


## 🎯 لمن هذه الدورة؟ | Who is this course for?

### هذه الدورة لك إذا كنت… | This course is for you if you…

- ✅ تبني مشاريعك باستخدام **مساعد ذكاء اصطناعي** مثل ChatGPT أو Claude أو Gemini أو Copilot.
- ✅ تستخدم **وكيل برمجة (Coding Agent)** مثل Cursor أو Muse أو Codex أو أي وكيل يكتب وينفّذ الشيفرة عنك.
- ✅ تمارس **Vibe Coding**: تصف ما تريده بالكلام، والذكاء الاصطناعي يبني التطبيق.
- ✅ أنت **مؤسس / صانع منتج / مطوّر مستقل / رائد أعمال** تبني SaaS أو تطبيقًا أو متجرًا أو بوتًا، دون فريق هندسي كامل خلفك.
- ✅ أنت **مطوّر مبتدئ أو متوسط** وتشعر أن الذكاء الاصطناعي يكتب شيفرة أسرع مما تستطيع مراجعتها.
- ✅ أنت **مطوّر محترف** تريد مراجعة ما يبنيه الوكيل بمعايير معمارية واضحة: أمان، عزل مستأجرين، أعطال، وقرارات موثّقة.

> **الفكرة الأساسية:** الذكاء الاصطناعي يمكنه كتابة الشيفرة، لكن **أنت** المسؤول عن القرارات: ماذا يُبنى؟ ولماذا بهذا الشكل؟ وكيف نعرف أنه صحيح وآمن؟ هذه الدورة تعلّمك هذا الدور تحديدًا: **دور الموجّه، لا دور المتفرّج.**

### هذه الدورة ليست لك إذا كنت… | This course is NOT for you if you…

- ❌ تريد تعلّم لغة برمجة من الصفر (هذه ليست دورة Python أو JavaScript).
- ❌ تريد حفظ تعريفات نظرية لتصميم الأنظمة دون تطبيقها على مشروع حقيقي.
- ❌ تريد أن يبني الذكاء الاصطناعي كل شيء وأنت لا تريد مراجعة أي شيء.

---

## 🧭 ماذا ستتعلم؟ | What will you learn?

بنهاية الدورة ستستطيع:

| # | المهارة | Skill |
|---|---------|-------|
| 1 | تحديد نطاق نظام قبل كتابة أي سطر شيفرة | Scope a system before writing any code |
| 2 | قراءة معمارية أي مشروع وفهم أجزائه ونقاط فشله | Read any architecture and spot its failure points |
| 3 | كتابة موجز واضح لوكيل الذكاء الاصطناعي (Agent Brief) | Write a clear brief for an AI agent |
| 4 | مراجعة خطة الوكيل والطعن فيها قبل التنفيذ | Challenge the agent's plan before it builds |
| 5 | التحقق من الأمان وعزل المستأجرين والصلاحيات | Verify security, tenant isolation, and authorization |
| 6 | التفكير في الأعطال: التكرار، المعاملات، الاستعادة | Think in failures: duplicates, transactions, recovery |
| 7 | اتخاذ قرار قبول / رفض مبني على أدلة، لا على انطباع | Make an evidence-based go / no-go decision |

---

## 📚 المنهج | Curriculum

### المستوى 1 — مبتدئ | Level 1 — Beginner

| الدرس | Lesson |
|-------|--------|
| تتبّع طلبًا واحدًا | Follow one request |
| ابدأ من المشكلة | Start from the problem |
| متطلبات قابلة للاختبار | Requirements you can test |
| الكيانات والقواعد والملكية | Entities, rules and ownership |

**المخرج:** مخطط تدفق طلب، ملخص متطلبات، مخطط ERD.
**Exit:** Request-flow diagram, requirements brief, ERD.

### المستوى 2 — متوسط | Level 2 — Intermediate

| الدرس | Lesson |
|-------|--------|
| اختر أسلوب المعمارية | Pick an architecture style |
| المتزامن وغير المتزامن والتكاملات | Sync, async and integrations |
| قرارات البيانات وقواعد البيانات | Data and database decisions |
| القرارات على السجل | Decisions on the record (ADRs) |

**المخرج:** سجلات قرار (ADRs)، مخطط C4، خريطة تكامل.
**Exit:** ADRs, C4 diagrams, integration map.

### المستوى 3 — محترف | Level 3 — Pro

| الدرس | Lesson |
|-------|--------|
| صمّم للفشل | Design for failure |
| الأمان وعزل المستأجرين | Security and tenant isolation |
| تصميم أنظمة مدعومة بالذكاء الاصطناعي | Design AI-enabled systems |
| تحقق مما بناه الوكيل | Verify what the agent built |

**المخرج:** نموذج تهديد، مراجعة أعطال، قرار قبول / رفض.
**Exit:** Threat model, failure review, go / no-go decision.

### التدريب العملي | Hands-on Practice

- **5 تحديات مراجعة (Challenges):** راجع خطط وكلاء ذكاء اصطناعي واكتشف الخلل — بوت واتساب، دفع، SaaS متعدد المستأجرين، تسرب بيانات RAG، ومراجعة طلب سحب.
- **9 مختبرات (Labs):** مدير مهام، مختصر روابط، حجز مواعيد، رفع ملفات، مهام خلفية، CRM مطعم، تجارة إلكترونية، مساعد واتساب بالذكاء الاصطناعي، SaaS متعدد المستأجرين.
- **المشروع الختامي (Capstone):** مساحة بناء من 7 خطوات — من حزمة المعمارية إلى قرار قبول / رفض، مع قالب موجز جاهز للنسخ إلى وكيلك.

---
![Arabic Light](screenshots/screenshot-arabic-light.png#gh-light-mode-only)
## 🚀 تشغيل الدورة | How to run

لا يوجد تثبيت. لا يوجد خادم. لا توجد تبعيات.

**No install. No server. No dependencies.**

```bash
# 1. انسخ المستودع / Clone the repo
git clone https://github.com/<your-username>/<your-repo>.git

# 2. افتح الملف في المتصفح / Open the file in your browser
# System_Design_Academy_v2_AR.html
```

أو اسحب الملف وأفلته في أي متصفح حديث (Chrome / Edge / Firefox / Safari).
Or just drag the HTML file into any modern browser.

> 💾 **تقدّمك يُحفظ في متصفحك** عبر `localStorage`. يمكنك نسخه واستعادته من صفحة «حفظ أو استعادة التقدّم».
> 💾 **Your progress is saved in your browser** via `localStorage`. Copy / restore it from the "Save or load progress" page.

---

## 🗺️ كيف تدرس؟ | How to study

1. **ابدأ بفحص المستوى** في الصفحة الرئيسية — 6 أسئلة تقترح مستواك. الاقتراح ليس قفلًا.
   **Start with the placement check** on the home page — 6 questions suggest your level. It's a suggestion, not a lock.
2. **أنهِ كل درس بأسئلته** — لا يُفتح زر «مكتمل» إلا بعد إجابتين صحيحتين.
   **Finish each lesson with its quiz** — "Mark complete" unlocks only after two correct answers.
3. **اكتب المُسلَّم (Deliverable)** في مربع الملاحظات لكل درس — لمشروعك الحقيقي، لا لمثال وهمي.
   **Write the deliverable** in each lesson's notes box — for your real project, not a fake example.
4. **تدرّب على التحديات والمختبرات** قبل المشروع الختامي.
   **Do the challenges and labs** before the capstone.
5. **في المشروع الختامي:** جهّز حزمة المعمارية، ثم انسخ قالب الموجز إلى وكيلك، ثم راجع كل فرق (Diff) وكل دليل.
   **In the capstone:** prepare the architecture package, paste the brief template into your agent, then review every diff and every piece of evidence.

### قاعدة ذهبية | The golden rule

> **النموذج يقترح؛ خادمك يتحقق.**
> **The model proposes; your backend validates.**
>
> الصلاحيات والأسعار والحالة لا يفرضها الموجّه (Prompt) أبدًا — يفرضها الخادم.

---

## 🛠️ طريقة التعلم | Learning method

كل درس يتبع نفس البنية — حتى تتدرّب على التفكير نفسه في كل مرة:

| العنصر | Element | لماذا؟ / Why? |
|--------|---------|---------------|
| الفكرة الأساسية | Core idea | مفهوم واحد واضح |
| مثال عملي | Worked example | ترى المفهوم في مشروع حقيقي |
| خطأ شائع | Common mistake | تتجنب الفخ الذي يقع فيه معظم الناس |
| تحقق من فهمك | Check your understanding | تثبّت المفهوم بسؤالين |
| المُسلَّم | Deliverable | تخرج بشيء ملموس لمشروعك |

---

## 🤝 المساهمة | Contributing

المساهمات مرحّب بها — خاصة تصحيح ترجمة عربية / إنجليزية، وتحديات مراجعة جديدة من أخطاء حقيقية وقع فيها وكلاء ذكاء اصطناعي، ومختبرات جديدة لمشاريع واقعية.

Contributions are welcome — especially Arabic / English translation fixes, new review challenges from real agent mistakes, and new labs for real projects.

```bash
git checkout -b fix/translation-typo
# عدّل الملف، ثم افتح Pull Request
# Edit the file, then open a Pull Request
```

---

## 📄 الترخيص | License

يُوزَّع هذا المشروع تحت رخصة **MIT** — استخدمه، عدّله، وشاركه بحرية.
This project is distributed under the **MIT License** — use it, adapt it, and share it freely.

---

<div align="center">

**صُمم لمن يبنون بالذكاء الاصطناعي — ويريدون أن يبقوا هم من يقود.**
**Built for people who build with AI — and want to stay the ones in charge.**

</div>

</div>
