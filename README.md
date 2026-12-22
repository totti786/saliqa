# saliqa · سليقة

An [Agent Skill](https://agentskills.io) that helps AI agents write natural, modern Arabic.

Agents tend to go wrong in two ways. They copy English sentence structure into Arabic, or, when told to avoid that, they reach for words nobody uses today. This skill checks for both.

Arabic: [بالعربية](#بالعربية)

## Install

```bash
npx skills add totti786/saliqa
```

Add `-g` to install it for all your projects. To get later changes, run `npx skills update saliqa`.

## Before and after

The same English app messages, translated by Claude Sonnet during development:

| Without the skill | With saliqa |
| --- | --- |
| تم استلام طلب السحب وهو الآن قيد المراجعة | استلمنا طلب السحب، ونراجعه الآن |
| يمكنك السحب فقط إلى حسابات مسجلة باسمك | لا يمكنك السحب إلا إلى حسابات مسجلة باسمك |
| لم ينجح التحقق من هويتك لأن بعض المستندات لم تكن واضحة | تعذّر التحقق من هويتك لأن بعض المستندات غير واضحة |

And the two mistakes it steers between:

| Copied from English | Overdone | Natural |
| --- | --- | --- |
| هناك بعض المشاكل التي تواجه المستخدمين | ألمّت بالمستخدمين خطوب | يواجه المستخدمون مشكلات |

## Use

Your agent should pick it up whenever it writes, translates or reviews Arabic. If it doesn't, name it: "use saliqa", or `/saliqa` in Claude Code.

- "Translate these app strings into Arabic."
- "Make this email sound natural: ..."
- "راجع هذا المقال وأصلح ما يبدو مترجمًا"

## What it covers

- **Sentences:** empty helper verbs, filler, connectors and comparisons, each with a before and after.
- **What to leave alone:** modern words and phrases that are fine as they are.
- **Interface text:** buttons, errors, names of unknown gender, and Arabic plurals.
- **Phrases:** [a list](skills/saliqa/references/lexicon.md) for work, software, news, description and greetings, with a note on when each phrase is fine to keep.

## Limits

- It aims for Modern Standard Arabic that any reader can follow. It writes dialect only if you ask.
- It has been tried on a small set of texts with Claude Sonnet, so a translated phrase can still slip through.
- Have a person check legal, medical and religious text.

## بالعربية

سليقة مهارة تساعد وكلاء الذكاء الاصطناعي على الكتابة بعربية طبيعية معاصرة. تنبّه الوكيل إلى الجمل المنقولة عن الإنجليزية حرفيًا، وتمنعه من الهرب منها إلى ألفاظ لا يستعملها أحد اليوم.

ثبّتها بالأمر السابق، ثم اطلب من وكيلك أن يكتب بالعربية أو يترجم إليها أو يراجع نصًا. وإذا لم يستعملها من نفسه فاذكر اسمها في طلبك.

وجدت خطأ، أو عندك عبارة تستحق الإضافة؟ [افتح Issue](https://github.com/totti786/saliqa/issues)، واكتب العبارة وبديلها ومتى تبقى على حالها.

## Credits

The idea of looking for English structure under Arabic words owes much to Ahmad al-Ghamdi's book «العرنجية: بلسان عربي هجين», and to an earlier skill built on it, `arabiya-engine`, whose author I could not confirm. The rules and examples here were written for this project, and they accept common modern usage that a stricter approach would avoid. It is not affiliated with either.

## License

[MIT](LICENSE)
