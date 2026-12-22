# saliqa · سليقة

An [Agent Skill](https://agentskills.io) that helps AI agents write natural, modern Arabic.

Agents tend to fail at Arabic in two ways. They translate English sentences word for word, or, when told not to, they swing to wording nobody uses today. This skill checks for both.

| Translated | Overdone | Natural |
| --- | --- | --- |
| قمنا بإجراء تحديث للتطبيق بشكل كامل | أعدنا التطبيق خلقًا جديدًا | حدّثنا التطبيق كله |
| هناك بعض المشاكل التي تواجه المستخدمين | ألمّت بالمستخدمين خطوب | يواجه المستخدمون مشكلات |

## Install

```bash
npx skills add totti786/saliqa
```

Your agent then uses it whenever it writes, translates or reviews Arabic. In Claude Code you can also call it with `/saliqa`.

## What it covers

- Sentences, filler, connectors and comparisons, each with a before and after.
- When a common phrase is fine as it is, so good text is left alone.
- Interface text: buttons, errors, names of unknown gender, and Arabic plurals.
- A phrase list for work, software, news, description and greetings: [`lexicon.md`](skills/saliqa/references/lexicon.md).

It aims for Modern Standard Arabic that any reader can follow. It does not write dialect unless you ask, and it does not replace a human editor for legal, medical or religious text.

## بالعربية

مهارة تساعد وكلاء الذكاء الاصطناعي على الكتابة بعربية طبيعية معاصرة، بعيدة عن الترجمة الحرفية وعن التكلف معًا. ثبّتها بالأمر السابق، ثم اطلب من وكيلك أن يكتب بالعربية أو يترجم إليها أو يراجع نصًا.

وجدت خطأ أو عندك عبارة تستحق الإضافة؟ افتح Issue، واكتب العبارة وبديلها والموضع الذي تبقى فيه صحيحة.

## Credits

The idea of hunting for English structure under Arabic words owes much to Ahmad al-Ghamdi's book «العرنجية: بلسان عربي هجين», and to an earlier skill built on it, `arabiya-engine`, whose author I could not confirm. The rules and examples here were written for this project, and it often accepts modern usage that they reject. It is not affiliated with either.

## License

[MIT](LICENSE)
