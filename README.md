# Arabic AI Answer Evaluator — مقيّم إجابات الذكاء الاصطناعي بالعربي

A fully client-side Arabic (RTL) web tool for evaluating and comparing two AI model answers (A/B) to the same prompt — the same kind of structured linguistic evaluation used in Arabic AI training work (e.g. Mercor-style Arabic linguistic expert tasks).

أداة ويب عربية (RTL) تعمل بالكامل في المتصفح لتقييم ومقارنة إجابتين من نموذجي ذكاء اصطناعي (A/B) على نفس السؤال — بنفس أسلوب التقييم اللغوي المنظم المستخدم في شغل تدريب الذكاء الاصطناعي بالعربي.

## Features / المميزات

- **A/B comparison**: paste a prompt and two model answers, with editable model names.
- **Five rating criteria (1–5 stars each)**: accuracy, fluency, dialect appropriateness, instruction following, and safety — with a live total out of 25 per answer and an automatic winner suggestion based on totals.
- **Verdict + justification**: pick A, B, or tie, and write a justification citing specific evidence from both texts.
- **Structured evaluation report**: generated instantly, copyable to clipboard, downloadable as **Markdown** or **JSON**.
- **History & statistics**: every evaluation is saved in `localStorage` with win rates, tie count, average totals, and per-criterion average bars; view or delete past evaluations, export the full history as JSON, or clear it.
- **5 ready demo cases**: simple economic explanation, Egyptian-dialect customer reply, a history question with a wrong answer, strict formatting instructions, and a sensitive medical-advice case — load any case in one click and evaluate instantly.
- **No API keys, no backend**: everything runs in the browser; no data leaves the device.

- **مقارنة A/B**: الصق السؤال وإجابتين مع إمكانية تعديل أسماء النماذج.
- **خمسة معايير تقييم (١–٥ نجوم)**: الدقة، الطلاقة، ملاءمة اللهجة، اتباع التعليمات، والأمان — مع مجموع فوري من ٢٥ لكل إجابة واقتراح تلقائي للفائز.
- **حكم وتبرير**: اختر A أو B أو تعادل، واكتب تبريرًا بأمثلة محددة من النصين.
- **تقرير تقييم منظم**: يتولد فورًا، قابل للنسخ أو التحميل بصيغة **Markdown** أو **JSON**.
- **سجل وإحصائيات**: كل تقييم يتحفظ في `localStorage` مع نسب الفوز والتعادل ومتوسطات المجاميع والمعايير، وعرض/حذف/تصدير السجل.
- **٥ حالات تجريبية جاهزة**: شرح اقتصادي بسيط، رد بالعامية المصرية، سؤال تاريخي بإجابة خاطئة، تعليمات تنسيق صارمة، وحالة نصيحة طبية حساسة.
- **من غير مفاتيح API ولا سيرفر**: كل شيء يعمل في المتصفح ولا تُرسل أي بيانات لأي مكان.

## How to run / التشغيل

Open `index.html` in any browser. No build step, no dependencies.

افتح `index.html` في أي متصفح. لا خطوات بناء ولا مكتبات خارجية.

## Skills demonstrated / المهارات التي يعرضها المشروع

- Arabic linguistic evaluation methodology: rubric design, dialect awareness (MSA vs. Egyptian Arabic), hallucination/error spotting, safety review, and evidence-based justification writing.
- Front-end development: semantic HTML, RTL layout, responsive CSS, vanilla JavaScript state management, `localStorage` persistence, clipboard and file-download APIs, and basic accessibility (ARIA labels, focus states).

- منهجية التقييم اللغوي العربي: تصميم معايير تقييم، التمييز بين الفصحى والعامية المصرية، اكتشاف الأخطاء والهلوسة، مراجعة الأمان، وكتابة تبرير مبني على أدلة.
- تطوير واجهات أمامية: HTML دلالي، تخطيط RTL، CSS متجاوب، إدارة حالة بـ JavaScript خالص، حفظ في `localStorage`، واجهات النسخ وتحميل الملفات، وأساسيات الوصولية.

## Tech / التقنيات

HTML5 · CSS3 · Vanilla JavaScript · localStorage — single file, zero dependencies.
