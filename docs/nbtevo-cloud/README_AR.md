# متابعة نقل تطبيقات NBT Evo على Windows

آخر تحديث: 29 نوفمبر 2026.

تنفيذ Evo مستقل في [AQnbtStore](https://github.com/tiraUnderCode23/AQnbtStore)، والهدف **NBT Evo / HU_NBT2 / QNX ARM**. يحفظ هذا الملف روابط التقدم فقط؛ تطبيقات MGU وفهارسها وأصولها وحزمها لم تتغير.

## نقطة الحفظ الحالية

دُمج عمل Windows المحلي مع التقدم السحابي في [`1ff94ece`](https://github.com/tiraUnderCode23/AQnbtStore/commit/1ff94ece90a042e62cde5fdcbf81c4377c430c8d)، على فرعي `work/nbtevo-cloud-continuation-20261129` و`work/nbtevo-app-platform-20261129`. يحفظ الدمج كلا التاريخين: تعديل Windows `a4c0af4` والدفعة السحابية `3564e64`. لم يستخدم reset أو clean للتخلص من عمل سابق.

| البند | النتيجة المتحققة |
|---|---|
| نوى التطبيقات وSession | **8/8 PASS** على Windows، MSVC 19.51.36244.0، Release x64، خلال 48.579 ثانية |
| Backgammon | 14 مجموعة قواعد/جلسة، 5,359 تحققاً، ست مباريات و1,251 حركة؛ واجهة Evo ما زالت مطلوبة في هذه النقطة |
| أداة تشغيل Windows | 15/15 اختباراً، مع ضبط الوقت والسجلات وتنظيف العمليات المملوكة للأمر |
| تدقيق اعتماديات ELF | 18/18 اختباراً؛ توفر أسماء كل الواردات القوية الـ140 لكل مكتبة من المكتبات الستة |
| دمج الجرد وربط الأدلة | 27/27 اختباراً، دون إخفاق أو skip |
| الحزمة الأصلية | ست مكتبات ARM؛ ZIP متحقق 12,309,061 بايت، 95 مدخلاً، مع المصادر والرخص وCOPYING |
| المضيف الأصلي للمحاكي | QEMU OMAP5 وOpenGL يعملان على Windows دون محاكي WSL |
| إقلاع QNX الفعلي | cold boot إلى الطرفية الأصلية خلال 71.05 ثانية؛ تعريف QNX650SP1 على BMW NBTevo واستجابة إدخال جديدة |
| ملفات HMI المطابقة | النسخة الأصلية تحت repository/istep تطابق ملف 18-03 المدعوم ومكتبتيه؛ AppFramework/CoreFramework مطابقان لمدخلات plugins |
| HMI وتثبيت التطبيقات وتشغيلها | **NOT_STARTED / NOT_TESTED** في اختبار النواة؛ تركيب أنظمة الملفات والخدمات هو العمل التالي |
| GitHub Actions والخدمات المدفوعة | لم تُستخدم |

النوى السبع هي Tetris وLights وFlap وAmbient config وDPF وG21 Ambient وBackgammon. تبقى **214 بطاقة مصدر**؛ Lights إضافة مستقلة خارجها، وSession ليست تطبيقاً ثامناً. لا تثبت نتيجة HOST_ONLY تكافؤ تطبيق MGU أو تشغيل الإضافة داخل HMI أو اتصال السيارة.

## أدلة نقطة الحفظ

- [الهدف التنفيذي GOAL.md](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/GOAL.md).
- [دمج Windows والتحقق الحالي](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/WINDOWS_INTEGRATION_AR.md).
- [إيصال النوى السبع وSession](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/validation/windows-host/20261129T114457Z-82ecd68f/receipt.json)، SHA-256: `aea70953b746885c1a12fcb9cf84531257d135324b4ba460d47c01f9ef2c04e4`.
- [إيصال اختبارات الجرد والأدلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/validation/windows-integration/receipt.json).
- [تقرير استعادة المحاكي الأصلي](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/WINDOWS_NATIVE_HOST_RESUME_AR.md) و[إيصال QNX cold boot](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/validation/windows-native-kernel-cold-20261129.json).
- [بصمات النسخة الأصلية المطابقة لـ18-03](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/validation/windows-native-canonical-1803-inputs-20261129.json).
- [اعتماديات plugins](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/DONOR_NATIVE_DEPENDENCIES_AR.md) و[البناء والتغليف](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/reports/NATIVE_BUILD_AR.md).
- [الكتالوج وعقد الأدلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/catalog/README.md)، [بطاقات التطبيقات](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/apps/INDEX.md)، و[Backgammon وإسناده](https://github.com/tiraUnderCode23/AQnbtStore/blob/1ff94ece90a042e62cde5fdcbf81c4377c430c8d/apps/dk_backgammon/README.md).

## حدود النتيجة ومتابعة التنفيذ

استُخدمت نسخة IFS مستقلة أضيفت إليها أدوات من ملفات الوحدة مع حفظ الملفات الأصلية وأوضاعها وروابطها وتعليمات startup وسكربت الطرفية. لم تتغير المصادقة أو ملفات المالك. لم يحمل اختبار النواة صور rootfs؛ أبلغ startup عن غياب /dev/sda0 وعن timeout لاستجابة DSP. لذلك لا تُسجّل نتيجة إقلاع كامل أو تثبيت تطبيق.

تختلف نسخة HMI النشطة تحت sda0/opt/hmi عن ملف upstream، لكن النسخة الأصلية الموجودة تحت sda0/repository/istep/opt/hmi تطابقه بالفعل. لا يتطلب اختيارها تغيير قائمة البصمات المقبولة. تعتمد المتابعة على تجهيز أنظمة الملفات والرسم والخدمات ثم تحميل plugins وإثبات إطار جديد ومدخلات ووظائف وإعادة فتح لكل تطبيق.

تحفظ الصور الخاصة والنسخ التنفيذية وملفات الوحدة خارج Git؛ تحفظ في المستودع المصادر والرخص والسجلات المناسبة للمراجعة والبصمات. تستمر النتيجة السحابية السابقة بوصفها تاريخاً مستقلاً؛ إعداد Codespaces لم يُشغّل ولم تُنشأ خدمة مدفوعة.

## تاريخ نقاط الحفظ

- [`9e5e8abf`](https://github.com/tiraUnderCode23/AQnbtStore/commit/9e5e8abfaf32186783b4fba695bdf8a36668b2cb): استعادة المصدر والهدف وخطة الاستمرار.
- [`3564e642`](https://github.com/tiraUnderCode23/AQnbtStore/commit/3564e6428cba0c9cd27168fd3b33ecac2160d873): Backgammon واختبارات Linux وبناء أدوات المحاكي.
- [`a4c0af49`](https://github.com/tiraUnderCode23/AQnbtStore/commit/a4c0af496b6559684ff66b068c9b0ac677dac079): حفظ 63 ملفاً من تنفيذ Windows وSession وRA وإصلاح التغليف.
- [`1ff94ece`](https://github.com/tiraUnderCode23/AQnbtStore/commit/1ff94ece90a042e62cde5fdcbf81c4377c430c8d): دمج المسارين والتحقق على Windows وإقلاع QNX الأصلي وإثبات مصدر 18-03 المطابق.

مصدر النقل AQ_MGU مثبت عند `abb478abc1a187c2b26f7d8bd76ebb769b241b71`. لا يتضمن هذا التحديث أي تعديل لوظائف MGU.
