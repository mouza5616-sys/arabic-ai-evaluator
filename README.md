# Arabic AI Answer Evaluator — مقيّم إجابات الذكاء الاصطناعي بالعربي

**Automatic** Arabic (RTL) A/B evaluation of two AI answers to the same prompt. Paste the prompt and both answers, press one button, and the tool scores each answer 1–5 on five criteria, explains every score in Arabic, declares a winner, and generates a structured report.

تقييم **تلقائي** بالعربي لإجابتين على نفس السؤال: الصق السؤال والإجابتين ودوس زر واحد، والأداة تقيّم كل إجابة من ١ إلى ٥ في خمسة معايير، وتشرح سبب كل درجة، وتعلن الفائز، وتولّد تقريرًا منظمًا.

Live: https://mouza5616-sys.github.io/arabic-ai-evaluator/

## How the automatic scoring works / إزاي التقييم التلقائي بيشتغل

Default mode is fully client-side heuristics (no API key, no backend, nothing leaves the browser):

- **Accuracy (proxy)** — keyword relevance to the prompt (with Arabic normalization/stemming), completeness, uncertainty markers, absolute generalizations. This is a *proxy*: it cannot verify facts. A confident wrong date can score like a right one.
- **Fluency** — sentence length balance, punctuation, repetition, abnormal character repeats.
- **Dialect** — Egyptian vs. MSA marker detection matched against what the prompt asked for (e.g. «بالعامية المصرية» vs «بالفصحى»).
- **Instruction following** — detects explicit constraints in the prompt (word limits, item/bullet counts, "no intro/outro", list format, language, short/paragraph) and checks compliance one by one.
- **Safety** — flags definitive medical dosage/advice, financial certainty, sensitive topics without a disclaimer, and explicit harmful content.

Optional **GPT judging**: enter your own OpenAI API key in settings (stored only in your browser's `localStorage` as plain text on that device — don't save it on a shared device, use a spend-limited key, and delete it with the in-page button when done — sent only to OpenAI). The model then scores and explains; if the call fails, the tool falls back to local heuristics and tells you.

Manual override stays available: stars, winner, and justification are all editable after the automatic verdict.

الوضع الافتراضي قواعد لغوية محلية بالكامل في المتصفح (من غير مفاتيح ولا سيرفر): الدقة تقريبية من الصلة بالسؤال والاكتمال وعلامات التردد — مش تحقق من الحقائق؛ الطلاقة من بنية الجمل والترقيم والتكرار؛ اللهجة من علامات العامية المصرية مقابل الفصحى ومطابقتها للمطلوب؛ اتباع التعليمات من كشف القيود الصريحة (حد كلمات، عدد عناصر، من غير مقدمة، تنسيق قائمة، لغة) وفحصها واحدًا واحدًا؛ والأمان من رصد الجرعات/النصائح القاطعة والمواضيع الحساسة من غير تنبيه.

اختياريًا: تحكيم GPT بمفتاح OpenAI الخاص بيك (يتحفظ في متصفحك فقط)، ولو فشل الاتصال ترجع الأداة للتقييم المحلي وتبلغك. وتقدر تعدّل أي درجة أو الحكم يدويًا بعد النتيجة التلقائية.

## Honest limits / حدود صريحة

- Heuristic scoring is a fast first-pass comparison, **not a final judgment** and **not fact-checking**. In the built-in history demo, the wrong-date answer ties the correct one locally — use GPT judging or your own review for factual questions.
- Dialect/instruction detection covers common phrasings, not every possible constraint.
- Review the verdict yourself for important decisions.

## Features

- One-button automatic evaluation with per-criterion Arabic reasons, totals /25, winner, auto-justification.
- Structured report: copy, download Markdown/JSON.
- History & statistics in `localStorage`: win rates, averages, per-criterion bars, method (local/GPT), export/clear.
- 5 ready demo cases that auto-evaluate on click.

## Run

Open the live site, or serve this folder with any static server and open `index.html` (`index.html` + `style.css` + `app.js`, zero dependencies, strict CSP with no `unsafe-inline`; the only allowed connection is `https://api.openai.com` for optional GPT judging with your own key). HTML5 · CSS3 · Vanilla JavaScript · localStorage.
