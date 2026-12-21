# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>العربية</strong>
</p>

<div dir="rtl">

**اختبارات مفتوحة المصدر لقابلية نقل النماذج على سير عمل ذكاء اصطناعي حقيقي.**

> هذا المستند ملخص مترجم لملف [README](README.md) الإنجليزي، والنسخة الإنجليزية هي المرجع عند أي اختلاف. آخر مزامنة: 2026-12-21. نرحب بتحسينات المتحدثين الأصليين.

إصدار تجريبي (Beta) · Apache-2.0 · Python 3.11–3.13 · أحدث إصدار: [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## نظرة عامة

قبل الالتزام بمزوّد، شغّل سير العمل نفسه على نماذج محلية ومفتوحة الأوزان ومستضافة ذاتيًا ومستضافة، وقِس الجودة وزمن الاستجابة والالتزام بالسياسات و**تكلفة كل نتيجة ناجحة**. ModelSwapBench أداة لدعم قرار استبدال نموذج، وليس لوحة ترتيب ولا دليلًا على أن نموذجًا ما أفضل عمومًا. يستخدم مثال البدء السريع مزوّدًا حتميًا، فلا حاجة إلى تنزيل نماذج أو بيانات اعتماد مدفوعة.

هذا المشروع جزء من منظومة [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) ويمكن استخدامه وحده. Linux of AI مشروع مستقل مفتوح المصدر، وليس تابعًا لمؤسسة Linux Foundation ولا معتمدًا أو مدعومًا منها.

## الميزات

- تعريفات قياس بصيغة YAML/JSON محايدة تجاه المزوّدين، تملكها وتعدّلها بنفسك
- مقيِّمات حتمية قائمة على الأدلة؛ لا يُوصى بالاستبدال إلا إذا اجتازت كل البوابات الإلزامية، ولا يُخفى أي إخفاق خلف درجة إجمالية
- تكلفة كل نتيجة ناجحة (`cost_per_success`) محسوبة بسعر الرموز أو بالحوسبة المقدّرة، مع وسم التقديرات دائمًا
- تقرير الخروج من المزوّد (`exit-report`) وخطة توجيه النماذج لكل مهمة (`route-plan`)
- تقارير قابلة للنقل بصيغ JSON وCSV وMarkdown وHTML، وبيان لإعادة الإنتاج
- أدلة `model-swap-evidence.v1` لمجموعة AI Infrastructure Suite عبر `swap-evidence`
- محلي أولًا: لا تُستخدم المزوّدات المستضافة إلا مع `--allow-hosted` وبإذن في الإعدادات أيضًا

## التثبيت

</div>

```bash
python -m pip install modelswapbench
```

<div dir="rtl">

## بدء سريع

</div>

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

<div dir="rtl">

## القيود والحدود

- النتائج أدلة لقرار الاستبدال، وليست برهانًا على أن نموذجًا هو الأفضل.
- أرقام التكلفة تقديرات، وليست فواتير مقيسة.
- المزوّدات الحتمية تحاكي السلوك فقط، ولا تعكس النماذج الحقيقية إلا التشغيلات عبر Ollama أو نقاط نهاية متوافقة مع OpenAI. نقاط النهاية المستضافة مُتحقَّق منها في CI مقابل محاكيات غير متصلة تحاكي شكل كل مزوّد (provider-shaped offline fakes)، لا مقابل حسابات حقيقية.
- مع قلة الحالات يكون القرار منخفض الثقة أو لعدم كفاية الأدلة.
- محوّل Forge يغطي طبقة المزوّدين فقط، لا تنسيق الوكلاء بالكامل.

## الأمان

| التنبيه الأمني | الإصدارات المتأثرة | أُصلح في |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): كانت بيانات الاعتماد والرموز في `base_url` الخاص بالنموذج تُكتب في مخرجات التشغيل والسجلات | `<= 0.1.0b4` | `0.1.0b5` |

للإبلاغ عن ثغرة، استخدم **Report a vulnerability** في تبويب Security (الإبلاغ الخاص عن الثغرات في GitHub)، ولا تفتح issue علنيًا. راجع [SECURITY.md](SECURITY.md).

## التوثيق الكامل (بالإنجليزية)

تجد الأوامر والإعدادات وواجهة البرمجة والقائمة الكاملة للقيود في ملف [README](README.md) الإنجليزي.

## الترخيص

يُوزَّع المشروع بموجب [Apache License 2.0](LICENSE).

</div>
