# APL — لغة البرمجة العربية

APL لغة برمجة كلماتها المفتاحية عربية، ويُقبل في كل كلمة مرادف إنجليزي. تهدف إلى أن يكتب المبرمج العربي برنامجه بلغته من أول سطر، ويجد في اللغة نفسها ما يحتاجه من نصوص ورسوم وفيزياء وصوت وذكاء اصطناعي.

هذا المستودع **وصف اللغة فقط**: مواصفتها وقواعدها الشكلية. لا يحتوي على المترجم أو المفسّر.

## الوثائق

| الوثيقة | العربية | English |
|---|---|---|
| المواصفة الكاملة | [docs/ar/spec.md](docs/ar/spec.md) | [docs/en/spec.md](docs/en/spec.md) |
| القواعد الشكلية (EBNF) | [docs/grammar.ebnf](docs/grammar.ebnf) | الملف نفسه، ومعلقاته بالعربية |
| فهرس الوثائق | [docs/ar/README.md](docs/ar/README.md) | [docs/en/README.md](docs/en/README.md) |

**الحالة:** المواصفة بالإصدار 1.0 وهي **مسودة**. أمثلتها البرمجية تُترجم وتعمل بالإخراج نفسه في المترجم والمفسّر، وقد تحققنا من ذلك للنسختين العربية والإنجليزية. أي خلاف بين النسختين يُعد خطأً، والنسخة العربية هي المرجع عند الاختلاف.

## مثال

```apl
// أول برنامج: صنف ودالة وحلقة
صنف حساب {
  دالة بناء(اسم، رصيد) { هذا.اسم = اسم; هذا.رصيد = رصيد }
  دالة أودع(مبلغ) { هذا.رصيد += مبلغ; أرجع هذا.رصيد }
}

متغير ح = جديد حساب("سارة"، 100)
لكل ي من 1 إلى 3 {
  اطبع_سطر(`إيداع ${ي}: الرصيد ${ح.أودع(50)}`)
}
```

الإخراج:

```text
إيداع 1: الرصيد 150
إيداع 2: الرصيد 200
إيداع 3: الرصيد 250
```

## English summary

APL is a programming language whose keywords are Arabic words, each with an English synonym accepted as well. This repository contains **only the description of the language**: its specification and its formal grammar. It does not contain a compiler or an interpreter.

- Full specification (English): [docs/en/spec.md](docs/en/spec.md)
- Full specification (Arabic, the authoritative text): [docs/ar/spec.md](docs/ar/spec.md)
- Formal grammar: [docs/grammar.ebnf](docs/grammar.ebnf)

Version 1.0 of the specification is a draft. Its code examples were checked against the reference implementation in both languages.

## الترخيص والشعار

- **الوثائق وهذا الملف وشعار APL** (`logo.png` و`logo.ico`): [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). يحق لك النسخ والتعديل والاستعمال التجاري، بشرط ذكر المؤلف (محمد حيدر) واسم المشروع ورابط الرخصة، وبيان التعديلات إن وُجدت.

## علامات تجارية

APL مشروع مستقل. أسماء الجهات والمنتجات الأخرى التي قد تُذكر في الوثائق علامات تجارية لأصحابها، ولا يعني ذكرها أي ارتباط بها أو اعتماد منها.

## المؤلف

محمد حيدر، مؤلف اللغة.
