تتيح QuickJS Runtime لـ AutoJs6 تشغيل JavaScript بمحرك QuickJS: تعمل السكربتات التي تبدأ بـ `"quickjs";` في عملية مستقلة لهذه الإضافة, ويُستخدم مثيل جديد للمحرك في كل تشغيل. وهي توفر JavaScript القياسية والإخراج فقط, لذا تناسب سكربتات الحساب التي لا تتعامل مع الشاشة أو الجهاز.

### البدء

1. تأكد من أن هذه الإضافة مفعّلة في مركز الإضافات في AutoJs6.
2. اكتب `"quickjs";` في السطر الأول من ملف `.js` أو `.mjs`, أو سمِّ الملف `*.quickjs.js` (سكربت) أو `*.quickjs.mjs` (وحدة ES).
3. شغّل الملف في AutoJs6 كالمعتاد; ويظهر الإخراج في وحدة تحكم AutoJs6.

### الاستخدام في السكربتات

يمكن للسكربت العادي استخدام BigInt وغيرها من ميزات JavaScript القياسية:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

تدعم وحدة ES (اسم الملف `*.quickjs.mjs`) استخدام `await` في المستوى الأعلى:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- الكائنات العامة الوحيدة هي كائنات JavaScript القياسية المدمجة و `console` (log و info و debug و warn و error) و `print` و `scriptArgs`.
- لا تتوفر واجهات أتمتة AutoJs6 ولا كائنات Java ولا الملفات ولا الشبكة ولا المؤقتات, ولا يمكن استيراد ملفات أخرى. لهذه الميزات استخدم محرك Rhino المدمج في AutoJs6 أو إضافة Node.js Runtime.

### المتطلبات

- Android 7.0 أو أحدث و AutoJs6 6.8.0 أو أحدث.
- تدعم أجهزة arm64-v8a و armeabi-v7a و x86_64 و x86. ولا تحتاج هذه الإضافة إلى أذونات إضافية.

### الأسئلة الشائعة

**سبب إيقاف السكربت أثناء التشغيل**

افتراضيا يستمر كل تشغيل 60 ثانية كحد أقصى, ويستخدم 64 MiB من الذاكرة كحد أقصى, ويكتب 4 MiB من الإخراج كحد أقصى (الإخراج القياسي وإخراج الأخطاء معا), ويُوقف السكربت عند تجاوز أي منها. استخدم Rhino أو Node.js Runtime للمهام الطويلة أو كثيرة الإخراج.

**الاستخدام في التطبيقات المحزّمة**

غير ممكن. لا تدعم التطبيقات المحزّمة QuickJS.

جميع المداخل المتاحة في QuickJS في [وثائق AutoJs6 > Runtime APIs](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis), ودعم المحرك للغة في [وثائق QuickJS](https://bellard.org/quickjs/quickjs.html), ومعلومات أخرى في [صفحة المشروع](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime).
