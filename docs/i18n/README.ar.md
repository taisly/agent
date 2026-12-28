متصل بالفعل؟ استخدم اتصال MCP الحالي. يمنح OAuth الوصول دون مفتاح API إضافي أو تثبيت CLI. [وثائق MCP](https://docs.taisly.com/docs/mcp)

للكود المخصص أو الفيديوهات المحلية، استخدم دليل SDK وCLI وMCP المحلي المنفصل. هذه أدوات تطوير اختيارية.

![Taisly Agent Kit](../../assets/taisly-agent-banner.jpg)

# Taisly Agent Kit

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-taisly-agent-bf8b58a1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-taisly-agent-bf8b58a1)

يساعد Taisly Agent Kit وكلاء الذكاء الاصطناعي على نشر الفيديوهات القصيرة في شبكات التواصل. وهو SDK وأداة سطر أوامر تعتمد على JSON لنشر الفيديو عبر Taisly إلى TikTok وInstagram Reels وYouTube Shorts وX وFacebook والمنصات المتصلة الأخرى.

استخدمه عندما يستطيع الوكيل تجهيز المحتوى وكتابة نص المنشور وتحضير الحملة، لكنه لا يزال يحتاج إلى API موثوق لنشر الفيديو فعليًا.

[Taisly](https://taisly.com/ar) | [Agent Kit](https://taisly.com/ar/ai-agent-kit) | [وثائق API](https://docs.taisly.com/ar/docs) | [npm](https://www.npmjs.com/package/@taisly/agent) | [GitHub](https://github.com/taisly/agent) | [الدليل](https://taisly.com/ar/blog/ai-agent-social-media-posting-api)

## لغات أخرى

[English](README.en.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Português](README.pt-PT.md) | [ไทย](README.th.md) | [中文](README.zh-CN.md) | [Bahasa Indonesia](README.id.md) | [Русский](README.ru.md) | [Nederlands](README.nl.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | **العربية** | [Türkçe](README.tr.md) | [Polski](README.pl.md)

## بدء سريع

ابدأ مجانًا:

- ثبّت الحزمة مجانًا.
- صِل Taisly من وكيل الذكاء الاصطناعي لديك.
- قم بالترقية لاحقًا عندما يحتاج مسار النشر لديك إلى نطاق أكبر.

ثبّت الحزمة:

```bash
npm install -g @taisly/agent
npx @taisly/agent help
```

## المصادقة

أنشئ مفتاح API في إعدادات Taisly، ثم عرّف المتغير:

```bash
export TAISLY_API_KEY="taisly_..."
```

اعرض الحسابات الاجتماعية المتصلة:

```bash
taisly auth:status
taisly platforms:list
```

تحقق من الفيديو قبل النشر:

```bash
taisly posts:validate --video ./launch.mp4 --platforms platform_id_1 --description "يوم الإطلاق. عرض قصير وتحديث كبير."
```

أنشئ المنشور وتحقق من حالته:

```bash
taisly posts:create --video ./launch.mp4 --platforms platform_id_1 --description "يوم الإطلاق. عرض قصير وتحديث كبير."
taisly posts:status --id <historyId>
```

## عملية باستخدام JSON

يمكن للوكيل تجهيز ملف يحتوي على بيانات النشر:

```json
{
  "video": "./launch.mp4",
  "platforms": ["platform_id_1"],
  "description": "يوم الإطلاق. عرض قصير وتحديث كبير.",
  "scheduled": "2026-06-14T09:00:00+07:00"
}
```

- أضف النشر في شبكات التواصل لوكلاء الذكاء الاصطناعي إلى Codex وClaude Code وCursor وOpenClaw وأدواتك الخاصة.
- انشر فيديو محليًا واحدًا إلى عدة حسابات متصلة.
- استخدم عملية آمنة: العثور على الحسابات، التحقق من البيانات، إنشاء المنشور، ثم جلب الحالة.

## الروابط

- Taisly: https://taisly.com/ar
- Agent Kit: https://taisly.com/ar/ai-agent-kit
- وثائق API: https://docs.taisly.com/ar/docs
- إعدادات Taisly: https://app.taisly.com/ar/settings
- npm: https://www.npmjs.com/package/@taisly/agent
- GitHub: https://github.com/taisly/agent
