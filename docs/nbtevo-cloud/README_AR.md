# متابعة نقل تطبيقات NBT Evo على Windows

آخر تحديث: 29 نوفمبر 2026.

تنفيذ Evo مستقل في [AQnbtStore](https://github.com/tiraUnderCode23/AQnbtStore)، والهدف **NBT Evo / HU_NBT2 / ARMv7 / QNX 6.5**. يحفظ هذا الملف روابط التقدم؛ تطبيقات MGU وفهارسها وأصولها وحزمها لم تتغير.

## نقطة الحفظ الحالية

نقطة التنفيذ [cb48ebf6](https://github.com/tiraUnderCode23/AQnbtStore/commit/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e) محفوظة على فرعي `work/nbtevo-cloud-continuation-20261129` و`work/nbtevo-app-platform-20261129`. تضم 118 ملفًا فوق الدمج السابق `1ff94ece`، مع حفظ تاريخ Windows والسحابة. يبقى الفرع الرئيسي دون دمج لهذه الأعمال.

| البند | النتيجة المثبتة في نقطة الحفظ |
|---|---|
| النوى السبع وSession | **8/8 PASS** على Windows، MSVC 19.51.36244.0، Release x64، خلال 48.36 ثانية؛ 32 مدخلًا مثبتًا بالبصمات |
| Backgammon ARM/QNX | بُنيت إضافة مستقلة فعلًا خلال 11.89 ثانية؛ المكتبة 563,532 بايت، والحزمة 410,464 بايت، 50 مدخلًا |
| اعتماديات Backgammon | 104 واردات قوية، صفر مفقود في ملفات الهدف؛ ARM EABI5 وsoftfp وربط صارم؛ لم يثبت تشغيلها داخل HMI بعد |
| اختبارات Backgammon الموسعة | 4/4 CTest في الوضعين العادي والمتوافق مع مكتبة QNX القديمة؛ 720 حالة مقارنة كاملة في كل وضع؛ 17/17 اختبارًا لبناء الإضافة ومواردها |
| عقد مدخلات أدوات المضيف | 22 اختبارًا منفذًا ناجحًا وskip واحد خاص بروابط POSIX على Windows؛ أصبح compat.hpp من مدخلات البناء المثبتة |
| الكتالوج وربط الأدلة | 214 بطاقة مصدر وLights مستقل، سبع نوى ذات أدلة مضيف؛ 27/27 اختبارًا ناجحًا |
| الحزمة الأصلية | ست مكتبات ARM وحزمة 12,309,061 بايت؛ بقيت مدخلات البناء الأصلية الـ37 وبصمات الهدف ثابتة |
| منصة Windows الأصلية | QEMU OMAP5 وOpenGL، ثم ARM/QNX وأنظمة الملفات والخدمات وHmiMain3D، دون محاكي WSL |
| اختبار HMI الأساسي | ظهور شاشة ID6 عند 1440×540، وتدوير iDrive إلى ConnectedDrive وفتحه والرجوع إلى إطار مطابق بايتًا ببايت |
| الرسم | عيب مؤكد في الخلفية البيضاء للعنصر المحدد؛ أُعدت خريطة shader ضيقة مع 9/9 اختبارات، ولا يُسجّل إصلاح بصري قبل اختباره |
| تحضير Tetris | 12/12 اختبارًا لأداة staging، وأربعة ملفات بإجمالي 6,338,385 بايت، متحققة من الحزمة وELF والهدف؛ هذا لا يثبت قبول HMI |
| خدمات مدفوعة أو GitHub Actions | لم تُستخدم |

النوى السبع هي Tetris وLights وFlap وAmbient config وDPF وG21 Ambient وBackgammon. Lights خارج بطاقات المصدر الـ214، وSession ليست تطبيقًا ثامنًا. لا تعني نتيجة المضيف أو الربط الأصلي تكافؤ تطبيق MGU أو نجاح تشغيله في HMI أو نجاح اتصال السيارة.

## أدلة نقطة الحفظ

- [الهدف وخطوات القبول GOAL.md](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/GOAL.md) و[التقرير التنفيذي على Windows](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/WINDOWS_EVO_EXECUTION_AR.md).
- [إيصال النوى وSession](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/windows-host/20261129T123548Z-ec1b30f4/receipt.json)، SHA-256: `33b196dd8d21049f7af5950fca5a7cb14b0a3785f8a8e405f88ea5835d05e0f7`.
- [اختبارات الكتالوج والأدلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/apps-checkpoint-20261129/receipt.json) و[عقد مدخلات المضيف](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/host-input-contract-20261129/receipt.json).
- [Backgammon: البناء الأصلي والحدود](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/apps/dk_backgammon/native/README.md) و[إيصال البناء](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/apps/dk_backgammon/validation/native-build-validation.json) و[اختبارات المنطق والعرض](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/apps/dk_backgammon/validation/native-host-validation.json).
- [إيصال HMI والإدخال](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/windows-native-hmi-input-20261129.json) و[مراجعة الصور المستقلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/windows-native-visual-review-20261129.json).
- [تقرير المضيف الأصلي](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/WINDOWS_NATIVE_HOST_RESUME_AR.md) و[البناء القابل للتكرار لمكتبات الرسم](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/tools/emulator/README.md).
- [تحضير خريطة shader المحدودة](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/tools/emulator/shader_index.md) و[إيصال تحضيرها](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/windows-native-shader-index-20261129/public-receipt.json).
- [تحضير Tetris وحدود الإثبات](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/EMULATOR_PLUGIN_STAGING_AR.md) و[إيصال الملفات الأربعة](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/reports/validation/emulator-plugin-staging/stage-receipt.json).
- [بطاقات المصدر](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/apps/INDEX.md) و[الكتالوج وعقد الأدلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e/catalog/README.md).

## حدود النتيجة والعمل الجاري

أثبتت التجربة الأساسية شاشة HMI واستجابة iDrive، مع بقاء عيب التحديد المرئي. منصة الاختبار مصغرة؛ بيانات الكلام وبعض خدمات الوحدة غير موجودة، والبيانات المعروضة اصطناعية. لا توجد سيارة موصولة. لا يُسجّل اكتمال إقلاع جميع وظائف الوحدة ولا اجتياز التطبيقات الأصلية لاختبارات فتح/إغلاق/إعادة فتح.

بقيت تعليمات الإقلاع والطرفية والمصادقة الأصلية محفوظة. ملفات HMI وAppFramework وCoreFramework من نسخة المالك المطابقة أصلًا للهدف 18-03؛ لم تُرخَّص نسخة مختلفة بتغيير قائمة البصمات. تُحفظ ملفات القرص والصور والمكتبات الخاصة محليًا، وتُنشر المصادر والرخص والنتائج والبصمات المناسبة للمراجعة.

العمل التالي هو إثبات تحميل تطبيق داخل HMI، ثم الإدخال والإغلاق وإعادة الفتح والاختبار الوظيفي. تُسجّل أي مشكلة قبول أو تعطل مستقلة عن نجاح البناء. يظل نقل التطبيقات الـ214 هدفًا مفتوحًا؛ هذه نقطة تقدم قابلة للمراجعة وليست إعلان اكتمال النقل.

## تاريخ نقاط الحفظ

- [`9e5e8abf`](https://github.com/tiraUnderCode23/AQnbtStore/commit/9e5e8abfaf32186783b4fba695bdf8a36668b2cb): استعادة المصدر والهدف وخطة الاستمرار.
- [`3564e642`](https://github.com/tiraUnderCode23/AQnbtStore/commit/3564e6428cba0c9cd27168fd3b33ecac2160d873): Backgammon واختبارات Linux وبناء أدوات المحاكي.
- [`a4c0af49`](https://github.com/tiraUnderCode23/AQnbtStore/commit/a4c0af496b6559684ff66b068c9b0ac677dac079): حفظ 63 ملفاً من تنفيذ Windows وSession وRA وإصلاح التغليف.
- [`1ff94ece`](https://github.com/tiraUnderCode23/AQnbtStore/commit/1ff94ece90a042e62cde5fdcbf81c4377c430c8d): دمج المسارين والتحقق على Windows وإقلاع QNX الأصلي وإثبات مصدر 18-03 المطابق.

- [cb48ebf6](https://github.com/tiraUnderCode23/AQnbtStore/commit/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e): بناء Backgammon ARM/QNX، والتحقق الحالي من النوى والأدلة، وتشغيل HMI وإثبات التنقل على Windows.

مصدر النقل AQ_MGU مثبت عند `abb478abc1a187c2b26f7d8bd76ebb769b241b71`. لا يتضمن هذا التحديث أي تعديل لوظائف MGU.
