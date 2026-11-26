<div align="center">
  <img src="https://img.shields.io/badge/PHYSICS%20LAB-Interactive%20Learning-243b64?style=for-the-badge&logo=atom&logoColor=white" alt="Physics Lab" />
  <h1>⚡ Physics Lab</h1>
  <p><b>An interactive web laboratory for exploring physics through simulations, experiments, and quizzes.</b></p>
  <img src="https://img.shields.io/badge/HTML5-e9d5c9?style=flat-square&logo=html5&logoColor=9b4d3b" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-cfe6f5?style=flat-square&logo=css3&logoColor=2f6f96" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-f9edb7?style=flat-square&logo=javascript&logoColor=756512" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-d9d3f5?style=flat-square&logo=python&logoColor=4b438f" alt="Python" />
</div>

> **Learn by seeing it, changing it, and trying it.**

## ✦ What this project offers

<table>
  <tr>
    <td width="50%" valign="top"><b>🔬 Virtual Lab</b><br />Guided experiments and educational activities.</td>
    <td width="50%" valign="top"><b>⚡ Circuit Simulations</b><br />Conceptual circuit-building and electricity tools.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>📐 Laws & Calculators</b><br />Interactive formulas, values, and physics helpers.</td>
    <td width="50%" valign="top"><b>🧠 Quizzes</b><br />Random challenges that make revision more engaging.</td>
  </tr>
</table>

<div align="center">
  <a href="#التشغيل-السريع"><img src="https://img.shields.io/badge/QUICK%20START-Open%20the%20lab-7c6cf2?style=for-the-badge&logo=rocket&logoColor=white" alt="Quick start" /></a>
</div>

<details>
  <summary><b>Project highlights</b></summary>
  <br />
  <ul>
    <li>Responsive interface for desktop and mobile screens.</li>
    <li>Arabic and English interface support.</li>
    <li>Local progress saving with browser <code>localStorage</code>.</li>
    <li>Focused on learning concepts safely through simplified models.</li>
  </ul>
</details>

---

# ElectroLab – مختبر الفيزياء والكهرباء التفاعلي

**ElectroLab** هو مختبر تعليمي تفاعلي باللغة العربية والإنجليزية يساعد الطلاب على مراجعة أساسيات الكهرباء والإلكترونيات من خلال القوانين، التجارب المبسطة، الاختبارات، والمختبر الافتراضي.

> هذا المشروع نسخة تعليمية تعمل بالكامل داخل المتصفح، ولا تحتاج إلى خادم خلفي أو قاعدة بيانات.

## المميزات

- واجهة ثنائية اللغة: العربية والإنجليزية.
- صفحة رئيسية للوصول السريع إلى أدوات المختبر.
- مختبر افتراضي مبسط للتجربة والتعلم.
- مكتبة قوانين تحتوي على 29 قانونًا ومعادلة في الكهرباء والإلكترونيات.
- حاسبة تفاعلية للقيمة المفقودة في القانون عند إدخال القيم المعروفة.
- صفحة للتجارب الإلكترونية والأنشطة التعليمية.
- اختبارات وتحديات: يتم اختيار 5 أسئلة عشوائية في كل جولة من بنك يضم 39 سؤالًا.
- صفحة ملف شخصي لحفظ التقدم محليًا.
- محلل صور تجريبي للتوضيح التعليمي.
- تصميم متجاوب مناسب للحاسوب والهاتف.

## التشغيل السريع

### الطريقة الأولى: فتح الملف مباشرة

1. نزّل المستودع أو اضغط **Code → Download ZIP**.
2. فك الضغط عن الملفات.
3. افتح `login.html` في Chrome أو Edge أو Firefox.
4. سجّل الدخول بحساب تجريبي أو أنشئ حسابًا من صفحة التسجيل.

### الطريقة الثانية: باستخدام خادم محلي

تشغيل خادم محلي أفضل لتجنب بعض قيود المتصفح على الملفات المحلية:

```bash
python3 -m http.server 8000
```

بعد ذلك افتح `http://localhost:8000` في المتصفح. يمكن أيضًا استخدام إضافة **Live Server** في Visual Studio Code.

## الصفحات الرئيسية

| الصفحة | الوصف |
| --- | --- |
| `index.html` | نقطة البداية والتحويل إلى واجهة التطبيق |
| `login.html` | تسجيل الدخول |
| `register.html` | إنشاء حساب تجريبي |
| `home.html` | الصفحة الرئيسية ولوحة الوصول للأدوات |
| `lab.html` | المختبر الافتراضي |
| `analyzer.html` | محلل الصور التجريبي |
| `experiments.html` | التجارب والأنشطة الإلكترونية |
| `laws.html` | القوانين والمعادلات والحاسبة التفاعلية |
| `quiz.html` | الاختبارات والتحديات العشوائية |
| `profile.html` | الملف الشخصي والتقدم التعليمي |

## هيكل الملفات

```text
.
├── index.html
├── login.html
├── register.html
├── home.html
├── lab.html
├── analyzer.html
├── experiments.html
├── laws.html
├── quiz.html
├── profile.html
├── app.js       # منطق التطبيق، الترجمة، الحسابات، وحفظ التقدم
├── style.css    # التنسيق العام والتصميم المتجاوب
├── README.md
└── .gitignore
```

## التقنيات المستخدمة

- HTML5 لبناء الصفحات.
- CSS3 للتصميم والتجاوب.
- JavaScript بنمط Vanilla JavaScript دون إطار عمل خارجي.
- `localStorage` لحفظ الحسابات التجريبية والتقدم داخل المتصفح.

## ملاحظات وحدود النسخة الحالية

- الحسابات والتقدم محفوظة محليًا في المتصفح، وليست نظام مصادقة آمنًا.
- لا توجد قاعدة بيانات أو خادم خلفي في هذه النسخة.
- محلل الصور تجريبي ويعتمد على منطق توضيحي، ولا ينفذ تعرفًا بصريًا حقيقيًا بالذكاء الاصطناعي.
- المختبر الافتراضي نموذج تعليمي مبسط وليس محرك محاكاة كهربائية احترافيًا.
- حذف بيانات المتصفح أو استخدام متصفح آخر قد يؤدي إلى فقدان الحساب التجريبي والتقدم المحفوظ.

## أفكار للتطوير مستقبلًا

- إضافة خادم خلفي وقاعدة بيانات للحسابات والتقدم.
- تطوير محاكاة كهربائية أكثر دقة للمقاومات والدوائر.
- ربط محلل الصور بنموذج رؤية حاسوبي حقيقي.
- إضافة رسوم بيانية وقياسات تفاعلية للتجارب.
- إضافة لوحة للمعلم لمتابعة نتائج الطلاب.
- توفير اختبارات قابلة للطباعة وتقارير للنتائج.

## المساهمة

للمساهمة، أنشئ فرعًا جديدًا، أجرِ التعديل، ثم افتح Pull Request مع وصف واضح للتغيير. يرجى الحفاظ على دعم اللغتين العربية والإنجليزية واختبار الصفحات الأساسية قبل إرسال التعديل.

© eng.ayloool

## New interactive simulation pages
This update adds four standalone pages linked from the sidebar and dashboard:
- `circuit-builder.html`: add circuit components and run a basic learning check.
- `conductors.html`: test conductor/insulator material examples.
- `current-flow.html`: change voltage and resistance sliders and see Ohm's law results update live.
- `meters.html`: simulate voltmeter, ammeter, and ohmmeter readings.

The simulations are educational front-end models, not a certified electrical circuit solver. Use low-voltage conceptual examples only; do not connect real hardware based on this demo.
