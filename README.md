# NodeTool

[English](README.en.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · العربية

**استوديو مفتوح المصدر لصناعة الأفلام بالذكاء الاصطناعي**

ابدأ بجملة تصف فكرتك. يساعدك الـ Agent في كتابة القصة ورسم صورة ثابتة لكل لقطة وترتيب المقاطع على الخط الزمني. راجع الصور أولًا، ثم اختر اللقطات التي تريد تحويلها إلى فيديو قبل دفع تكلفة توليدها. يمكنك إعادة تصوير أي لقطة على حدة وحفظ الخطوات في Workflow لتستخدمها مجددًا.

**[تنزيل NodeTool Studio](https://github.com/nodetool-ai/nodetool/releases/latest)** ·
**[التجربة في المتصفح](https://app.nodetool.ai)** (نسخة أولية) ·
**[الوثائق بالإنجليزية](https://docs.nodetool.ai/)**

![من فكرة مكتوبة إلى مخطط للقصة وصور ومقاطع وفيلم مكتمل في NodeTool](marketing/public/hero-flow-readme.gif)

يتوفر Studio مجانًا على macOS وWindows وLinux. يمكنك تسجيل الدخول باشتراك ChatGPT أو Claude لتشغيل الـ Agent، أو استخدام مفاتيح API الخاصة بك والدفع لمزوّد الخدمة مباشرة.

## صناعة الأفلام

اكتب السيناريو، وارسم القصة المصورة، وحرّر المقاطع على الخط الزمني في مشروع واحد. تعرض القصة المصورة صورة ثابتة لكل لقطة، وتتحول اللقطات التي تعتمدها فقط إلى فيديو.

اربط المقطع بالـ Workflow الذي أنشأه. عند تغيير أحد المدخلات، يحدد Studio المقطع الذي يحتاج إلى تحديث. يمكنك إعادة توليده مع الاحتفاظ ببقية المونتاج.

احفظ الشخصيات والأماكن والأساليب البصرية وعناصر المشهد ضمن مراجع المشروع. عندما تذكر اسم أحدها في الـ Prompt، يستخدم Studio وصفه المحفوظ ليساعدك على توحيد مظهره عبر اللقطات.

## العمل مع الـ Agent

صِف التعديل الذي تريده بلغتك. يستطيع الـ Agent ربط الـ Nodes ورسم الطبقات وقص المقاطع وتعديل اللقطات وإضافة أصوات للحوار. يعمل داخل المستند الذي تفتحه، ويمكنك متابعة التحرير بنفسك في أي وقت.

## إنشاء Workflows باستخدام Nodes

احفظ خطوات العمل وأعد استخدامها لإنتاج حلقة جديدة، أو تجربة عدة نسخ من إعلان، أو وضع الشخصية نفسها في مشهد آخر. يمكنك استيراد Workflow من ComfyUI، أو ربط الـ Nodes بنفسك، أو طلب بناء المخطط وفحصه من الـ Agent قبل تشغيله بتكلفة.

## الاشتراكات ومفاتيح API والنماذج

عند تسجيل الدخول في Studio، تُحتسب العمليات التي يدعمها اشتراكك ضمن حدود استخدامه.

| الاشتراك | المحادثة والـ Agent | الصور | الفيديو |
| --- | --- | --- | --- |
| ChatGPT | نعم | نعم | لا |
| Claude | نعم | لا | لا |
| Gemini | نعم | نعم | نعم |

تعمل هذه الاشتراكات في تطبيق Studio لسطح المكتب ولا تتوفر في Cloud. يتطلب Gemini تثبيت [إضافة NodeTool لمتصفح Chrome](https://docs.nodetool.ai/chrome-extension) في المتصفح الذي سجّلت الدخول إليه.

لاستخدام نماذج أخرى، افتح **الإعدادات** ثم **النماذج ومقدمي الخدمات** وأضف مفتاح API. يتصل NodeTool بالمزوّد مباشرة من دون رسوم إضافية.

يمكنك أيضًا تشغيل النماذج المدعومة ذات الأوزان المفتوحة محليًا باستخدام MLX أو Ollama أو llama.cpp أو vLLM أو LM Studio. تختلف متطلبات الجهاز حسب النموذج. راجع [دليل النماذج والمزوّدين بالإنجليزية](docs/models-and-providers.md).

## واجهة المستخدم العربية

افتح **الإعدادات**، واختر **عام**، ثم انتقل إلى **المظهر** واختر **العربية** من قائمة **اللغة**. إذا كانت الواجهة بالإنجليزية، اتبع المسار `Settings → General → Appearance → Language`.

![اختيار العربية في إعدادات المظهر في NodeTool](.github/assets/arabic-settings.png)

يحفظ التطبيق اختيارك ويعرض النص من اليمين إلى اليسار. الترجمة آلية، وتبقى بعض المصطلحات الفنية والنصوص غير المترجمة بالإنجليزية. إذا وجدت ترجمة غير دقيقة، يمكنك [الإبلاغ عنها](https://github.com/nodetool-ai/nodetool/issues) مع ذكر الشاشة والنص المقترح.

## البدء

1. نزّل [أحدث إصدار](https://github.com/nodetool-ai/nodetool/releases/latest) وثبّته على جهازك. يوضح [دليل التثبيت بالإنجليزية](docs/installation.md) متطلبات كل نظام.
2. افتح **الإعدادات** ثم **النماذج ومقدمي الخدمات**. اربط حسابك بمزوّد الخدمة أو سجّل الدخول باستخدام ChatGPT أو Claude.
3. أنشئ مشروعًا جديدًا وابدأ بوصف فكرتك.

## استخدام NodeTool مع أدوات البرمجة

يمكنك تشغيل NodeTool بصفته خادم MCP لاستخدامه مع Claude Code أو Codex أو OpenCode. يسجّل الأمر التالي الخادم لدى التطبيقات المتوافقة التي يكتشفها على جهازك، ولا يتطلب تثبيت تطبيق سطح المكتب.

```bash
npx -y --package=@nodetool-ai/cli-mcp nodetool-mcp install
```

للتفاصيل، راجع [دليل خادم MCP بالإنجليزية](https://docs.nodetool.ai/mcp-server).

## المحررات

تشارك المحررات المشروع نفسه، ويمكن للـ Agent تعديل المستندات التي تعمل عليها.

| المحرر | الاستخدام |
| --- | --- |
| Storyboard | تخطيط اللقطات والكاميرا والحركة والمدة مع مراجع للشخصيات والأماكن |
| Script | كتابة الحوار واختيار صوت لكل شخصية وحفظ توقيت الكلمات |
| Timeline | ترتيب الفيديو والصوت وقصهما وتوزيعهما على المسارات والتصدير إلى MP4 |
| Sketch | الرسم بالطبقات والأقنعة وBlend modes وربط الطبقة بنموذج أو Workflow |
| 3D | وضع المجسمات والإضاءة والكاميرات واستخدام المشهد مرجعًا للتوليد |
| Game | إنشاء ألعاب 2D و3D وتجربتها وتصديرها إلى مشغّل ويب مستقل |
| Node editor | توصيل Nodes عبر منافذ محددة الأنواع وفحص المخرجات عند كل خطوة |

![محرر Storyboard](marketing/public/surface-storyboard-poster.webp)
![محرر Timeline](marketing/public/surface-timeline-poster.webp)

## تشغيل نسخة المصدر

استخدم إصدار Node.js المحدد في [`.nvmrc`](.nvmrc). المثال التالي لا يستدعي نموذجًا ولا يحتاج مفتاح API.

```bash
git clone https://github.com/raidanstudio/nodetool.git
cd nodetool
nvm use
npm install
npm run build:packages
npm run workflow -- ./examples/workflows/hello_input_output_cli.json \
  --input text='hello from NodeTool'
```

يربط المثال مدخلًا باسم `text` بمخرج Reroute. راجع [أمثلة CLI](examples/workflows/README.md) و[قوالب Studio](packages/base-nodes/nodetool/examples/).

## التطوير وCLI

يشغّل الأمر التالي الباك إند وواجهة الويب بعد تثبيت الاعتماديات وبناء الحزم.

```bash
npm run dev
```

يشغّل `npm start` الباك إند فقط، ويفحص `npm run doctor` البيئة. راجع [بيئة التطوير](docs/dev-environment.md) لتشغيل Electron وبناء مضيف VST3. Python اختياري لعقد Python.

يمكن تثبيت CLI بشكل مستقل. راجع [دليل الحزمة](packages/cli/README.md) لمتطلبات التشغيل وتوصيل المزوّدين.

```bash
npm install -g @nodetool-ai/cli
nodetool serve
```

تقبل الأوامر التي تدعم التنفيذ البعيد `--api-url` أو `NODETOOL_API_URL`. بعد توصيل مزوّد، يمكن تشغيل المحادثة باستخدام `nodetool-chat`.

لبناء حزمة MCP الخاصة بـ Claude Desktop بعد بناء الحزم، شغّل `npm run build:mcpb`. ينتج الأمر `dist/nodetool.mcpb`.

## الاختبارات

بعد تغيير الكود، شغّل الفحوص المحددة في [تعليمات المشروع](AGENTS.md) من جذر المستودع.

```bash
npm run test:affected
npm run typecheck
npm run lint
npm run dev:nodetool -- harness gate --base origin/main
```

راجع [اختبارات الويب](web/TESTING.md). يتوفر الفحص التجميعي عبر `npm run check`.

## بنية المشروع

| المسار | المحتوى |
| --- | --- |
| [packages/](packages/) | حزم TypeScript للتشغيل والـ Agents والمزوّدين وNodes |
| [web/](web/) | واجهة React للويب |
| [electron/](electron/) | تطبيق Studio لسطح المكتب |
| [mobile/](mobile/) | تطبيق React Native |
| [docs/](docs/) | الوثائق وأدلة التطوير |
| [examples/workflows/](examples/workflows/) | أمثلة Workflows لاختبارات CLI |

## المساهمة

نرحب بإصلاح الأخطاء وإضافة Nodes ومزوّدين وWorkflows وتحسين الوثائق. راجع [تعليمات المشروع](AGENTS.md) و[معايير التطوير](docs/DEVELOPMENT_STANDARDS.md) قبل إرسال طلب دمج. يمكنك طرح أسئلتك واقتراحاتك بالعربية في [GitHub Issues](https://github.com/nodetool-ai/nodetool/issues).

## الترخيص

يتوفر NodeTool بموجب ترخيص [AGPL-3.0](LICENSE.txt).

[GitHub](https://github.com/nodetool-ai/nodetool) · [الموقع الرسمي](https://nodetool.ai/)
