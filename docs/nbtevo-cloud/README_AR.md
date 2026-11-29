# متابعة نقل تطبيقات NBT Evo على Windows

آخر تحديث: 29 نوفمبر 2026.

تنفيذ Evo مستقل في [AQnbtStore](https://github.com/tiraUnderCode23/AQnbtStore)، والهدف **NBT Evo / HU_NBT2 / ARMv7 / QNX 6.5**. يحفظ هذا الملف روابط التقدم؛ تطبيقات MGU وفهارسها وأصولها وحزمها لم تتغير.

## أولوية التنفيذ الحالية: اختبار الأدوات، مع استبعاد الألعاب

طلب المالك متابعة تثبيت التطبيقات الخدمية وتجربة إقلاعها ووظائفها على محاكي NBT Evo العادي. حُفظت نقطة التقدم [f7d6bcb4](https://github.com/tiraUnderCode23/AQnbtStore/commit/f7d6bcb4d195d1449314ff7b84d2aff8501eddcb) على فرعي AQnbtStore. تحدد [خطة الاختبار](https://github.com/tiraUnderCode23/AQnbtStore/blob/f7d6bcb4d195d1449314ff7b84d2aff8501eddcb/reports/UTILITY_EMULATOR_TEST_PLAN_AR.md) ثمانية تطبيقات: Storage وSystem Monitor وBimmer Pass وLights وFlap وAmbient وDPF وG21 Ambient. تحافظ [الأولوية الحالية في GOAL](https://github.com/tiraUnderCode23/AQnbtStore/blob/f7d6bcb4d195d1449314ff7b84d2aff8501eddcb/GOAL.md) على هذا النطاق، وتؤجل قائمة النقل الجديدة إلى ما بعد دورة الاختبارات.

تثبت [نتيجة أول محاولتين](https://github.com/tiraUnderCode23/AQnbtStore/blob/f7d6bcb4d195d1449314ff7b84d2aff8501eddcb/reports/validation/utility-emulator-campaign-20261129-first-two.json) تثبيت AQ Lights وAQ Storage في نسختي RAM مستقلتين على Windows، وقراءة أحجام الملفات الأربعة عبر مساري HMI. اكتشف HMI manifest في المحاولتين ثم رفض الإضافة برسالة `Plugin is not allowed`. نجحت دورة دوران iDrive والدخول إلى ConnectedDrive والعودة في محاولة Lights؛ لم يظهر التطبيق. وقع SIGSEGV في HmiMain3D أثناء محاولة Storage بعد رفضه، دون دليل على تحميل مكتبة التطبيق. تبقى وظائف التطبيق وإعادة فتحه غير مختبرة عند هذه المرحلة.

أُضيف [محوّل الحزم المستقلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/f7d6bcb4d195d1449314ff7b84d2aff8501eddcb/tools/stage_standalone_emulator_plugin.py) لتجهيز حزم Storage وMonitor وPass المجمدة مع تثبيت الهوية والموصل وبصمات المصادر والملفات. اجتاز [19/19 اختباراً اصطناعياً](https://github.com/tiraUnderCode23/AQnbtStore/blob/f7d6bcb4d195d1449314ff7b84d2aff8501eddcb/reports/validation/standalone-emulator-stage-tests-20261129.json). تحققت نقطة الحفظ من ثبات 161 مدخل مصدر native؛ لا تعني هذه الاختبارات قبول تحميل التطبيقات.

المحاولات الست الباقية قيد الاستكمال، ويُحضّر اختبار QNX مستقل عادي لكود القراءة والحفظ. لهذا البرنامج نتيجة منفصلة عن قبول واجهات HMI؛ لا يُعد مُنفذاً على الضيف في نقطة الحفظ الحالية. يغيّر تحديث AQ_MGU وثيقة المتابعة هذه وحدها.

## دفعة Bimmer Pass وSystem Monitor السابقة — 29 نوفمبر 2026

دُفعت نقطة التنفيذ [577cf326](https://github.com/tiraUnderCode23/AQnbtStore/commit/577cf3264b755a861b3e542c6ed0187ef34d93da) إلى فرعي العمل في AQnbtStore. تشمل 107 ملفات متغيرة، منها **83 ملفاً عاماً للتطبيقين الجديدين**. أصبح بالمشروع 11 نواة مختبرة و11 مكتبة ARM في ست حزم؛ عشرة تطبيقات من جرد المصدر وAQ Lights إضافي. يبقى كامل جرد الـ214 وقيود كل تطبيق محفوظاً.

| التطبيق | الوظائف الحالية | اختبار Windows | مكتبة ARM / ZIP |
|---|---|---|---|
| AQVehiclePass | سجل الصيانة والملف والإطارات والعداد اليدوي، تحرير وحفظ وترحيل ونسخ احتياطية | 2/2 CTest؛ 11 مجموعة و16,748 تحققاً و611 حالة مقارنة، و12 اختباراً أصلياً | 637,124 / 468,249 بايت |
| AQSystemMonitor | موائم QNX للذاكرة والعمليات وCPU والتاريخ، مع نقص القراءة والتقادم | 4/4 CTest؛ 359 تحققاً للنواة و16 للعامل و7 اختبارات UI ومطابقة المصدر | 592,536 / 449,173 بايت |

بُنيت المكتبتان فعلياً على Windows باستخدام الأداة المشتركة المجمدة وSDK والمكتبات المطابقة، وحالتهما BUILT_AND_STATICALLY_VALIDATED. تحفظ كل حزمة المصدر والرخص وأدلة المترجم. أُصلحت دقة أرقام JSON في Pass وأزيل مسار التحويل الذي يغير locale داخل مكتبة GNU القديمة. وفي System Monitor فُصلت القراءة الجزئية عن انتهاء العملية، مع موائم QNX محدود وحقول غير متاحة معلنة لقياسات RSS/كل plugin/كل نواة.

تسند [حالة المضيف](https://github.com/tiraUnderCode23/AQnbtStore/blob/577cf3264b755a861b3e542c6ed0187ef34d93da/apps/host-status.json) النتائج إلى خمسة تشغيلات مستقلة، مع بقاء التطبيقات التسعة السابقة وأدلتها دون تغيير. اجتازت [اختبارات الكتالوج الحالية](https://github.com/tiraUnderCode23/AQnbtStore/blob/577cf3264b755a861b3e542c6ed0187ef34d93da/reports/validation/standalone-apps/20261129-pass-monitor/catalog-tests/receipt.json) **32/32**، وتحقق [إيصال التكامل](https://github.com/tiraUnderCode23/AQnbtStore/blob/577cf3264b755a861b3e542c6ed0187ef34d93da/reports/validation/standalone-apps/20261129-pass-monitor/integration.json) من بصمات ملفات التطبيقين ومدخلاتهما ومخرجاتهما.

أكد [فحص الجلسة عند 17:27 بتوقيت القدس](https://github.com/tiraUnderCode23/AQnbtStore/blob/577cf3264b755a861b3e542c6ed0187ef34d93da/reports/validation/windows-native-retained-status-pass-monitor-20261129.json) بقاء المحاكي العادي وHMI حيّاً بعد 6694.8 ثانية من الإقلاع. هذا فحص حالة؛ لا يثبت اختبار صورة أو تطبيق جديد. بقي قبول الإضافات على HMI متطلباً مفتوحاً بعد رفض Tetris الموثق. تشغيل التطبيقين وقراءة QNX والتخزين فيه ما زالت NOT_TESTED، ولا يوجد FULL_BOOT لجميع خدمات الوحدة أو اتصال بسيارة.

المتابعة المحددة في [GOAL.md](https://github.com/tiraUnderCode23/AQnbtStore/blob/577cf3264b755a861b3e542c6ed0187ef34d93da/GOAL.md) تبدأ بوظيفة ethanol_mix اليدوية، ثم معاينة woodr_screenlab المحلية؛ أي هدف Evo جديد للشاشة يُسجل كإضافة. يليهما aref_carcare بعد موائم عدّاد للقراءة فقط مع شروط الحداثة. هذه مراجعة مصادر وليست نتائج بناء لهذه التطبيقات التالية.

[تقرير الدفعة الكامل](https://github.com/tiraUnderCode23/AQnbtStore/blob/577cf3264b755a861b3e542c6ed0187ef34d93da/reports/VEHICLE_PASS_SYSTEM_MONITOR_AR.md) و[Draft PR #1](https://github.com/tiraUnderCode23/AQnbtStore/pull/1) يتيحان مراجعة العمل. يحدّث هذا الالتزام في AQ_MGU **هذه الوثيقة وحدها**؛ تبقى تطبيقات MGU وتوزيعاتها دون تعديل.

## متابعة المحاكي السابقة

حُفظت متابعة التشغيل في [4a51ef56](https://github.com/tiraUnderCode23/AQnbtStore/commit/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5) على فرعي العمل في AQnbtStore. أضيفت أدوات تحضير صور المالك وتشغيل Windows ومراقب HMI وإدخال iDrive وتغليف حزمة اختبار مستقلة. نجحت **23/23** اختبارات التحضير و**6/6** اختبارات المراقب؛ تحفظ البصمات حدود ما اختبرته الأدوات وما شُغّل داخل الضيف.

النسخة العادية دون shader index أعادت إقلاع NBT Evo وعرض ID6 ودورة دوران/فتح/رجوع. بقي HMI حيًا عند آخر رصد بعد **418.1 ثانية من بدء الضيف**، و329.0 ثانية بعد علامة إطلاقه. حُفظت الجلسة على `http://127.0.0.1:18767/` على جهاز Windows، وأُوقفت واجهتا التحكم القديمتان بعد إثبات أنهما خاملتان ومملوكتان للمهمة. هذا عنوان جلسة محلية مؤرخة، وليس خدمة إنترنت.

| مرحلة محاولة التطبيق | النتيجة |
|---|---|
| نقل AQTetris إلى الصورة المشتقة | SHA متحقق على المضيف بعد القراءة من الصورة |
| قراءة الملفات داخل الضيف | أربعة ملفات عبر مساري Plugins، بالأحجام المتوقعة؛ دون checksum تشفيري داخل الضيف |
| اكتشاف manifest | مثبت بسجل HMI |
| قبول الإضافة | رفض صريح: `Plugin is not allowed` |
| تحميل المكتبة وفتح التطبيق | لم يثبتا |
| تعطل المحاولات ذات shader index | SIGSEGV مع التطبيق وبدونه؛ وجود Tetris ليس شرطًا لحدوثه |
| المقارنة بالمضيف العادي | الشاشة ودورة iDrive تعملان باستخدام أداة التحكم والصور نفسها |
| جودة الرسم | المستطيل الأبيض على العنصر المحدد باقٍ؛ تصحيح index لم يقبل بصريًا |

راجعت دراسة القبول المراجع المجتمعية المثبتة. لم تجد إجراء تطوير موثقًا لقبول إضافة RA مستقلة على HMI 18-03 الحالي، ولا تحدد رسالة الرفض وحدها شهادة مفقودة أو خطأ ABI. بقيت هذه النتيجة منفصلة عن تعطل التشغيل. جميع الصور والملفات الأصلية محفوظة، ولم يتغير قرار قبول الإضافة.

**توجيه المتابعة من المالك:** إبقاء المحاكي العادي العامل وتركيز الجهد على بناء تطبيقات NBT Evo بدل محاولات جديدة لتغيير بيئة المحاكي. يستمر نقل المصادر والواجهات والبناء واختبارات المنطق، مع تسجيل قبول HMI لكل تطبيق بصورة مستقلة.

الأدلة:

- [المحاكي: النتائج الحالية والجلسة المحتفظ بها](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/WINDOWS_NATIVE_HOST_RESUME_AR.md).
- [إيصال محاولة Tetris](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/validation/windows-native-tetris-attempt-20261129.json)، [العزل الخالي من التطبيقات](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/validation/windows-native-indexed-baseline-isolation-20261129.json)، و[المقارنة الناجحة](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/validation/windows-native-unindexed-comparison-20261129.json).
- [مراجعة الصور المستقلة](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/validation/windows-native-restored-visual-review-20261129.json) و[بحث متطلب قبول الإضافات](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/PLUGIN_ADMISSION_AR.md).
- [أدوات التشغيل](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/tools/emulator/runtime.md)، [تحضير الصور](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/OWNER_IMAGES_AR.md)، [أرشيف اختبارات التحضير](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/validation/owner-preparation-20261129/manifest.json)، و[اختبارات المراقب](https://github.com/tiraUnderCode23/AQnbtStore/blob/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5/reports/validation/windows-native-observer-app-readback-tests-20261129.json).

## نقطة بناء التطبيقات cb48ebf6

نقطة بناء التطبيقات [cb48ebf6](https://github.com/tiraUnderCode23/AQnbtStore/commit/cb48ebf6ce48d9f1c226dbf4a4aa4f69667b300e) محفوظة على فرعي `work/nbtevo-cloud-continuation-20261129` و`work/nbtevo-app-platform-20261129`. تضم 118 ملفًا فوق الدمج السابق `1ff94ece`، مع حفظ تاريخ Windows والسحابة. يبقى الفرع الرئيسي دون دمج لهذه الأعمال.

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

- [4a51ef56](https://github.com/tiraUnderCode23/AQnbtStore/commit/4a51ef56e3cd4bb17ae3dadccbb53387d83c2cf5): أدوات Windows القابلة لإعادة الاستخدام، وأدلة رفض الإضافة وعزل التعطل والعودة إلى جلسة HMI العاملة.

مصدر النقل AQ_MGU مثبت عند `abb478abc1a187c2b26f7d8bd76ebb769b241b71`. لا يتضمن هذا التحديث أي تعديل لوظائف MGU.


## تثبيت أداة البناء وأولوية التطبيقات — 29 نوفمبر 2026

حُفظت نقطة NBT Evo الجديدة [`af15e7b62f67f3fbe0c2e13e5e9a678005ce12d1`](https://github.com/tiraUnderCode23/AQnbtStore/commit/af15e7b62f67f3fbe0c2e13e5e9a678005ce12d1) على فرعي العمل. تضم 28 ملفاً لأداة بناء تطبيقات مستقلة على Windows، وعقود ABI وفحص manifest/connector/XML/ZIP، ومصادر الدعم وإشعاراتها، و17 اختباراً ناجحاً مرتبطاً ببصمات النسخة المجمدة. [وصفة الاستخدام](https://github.com/tiraUnderCode23/AQnbtStore/blob/af15e7b62f67f3fbe0c2e13e5e9a678005ce12d1/tools/STANDALONE_NATIVE_BUILD.md) و[إيصال الاختبارات](https://github.com/tiraUnderCode23/AQnbtStore/blob/af15e7b62f67f3fbe0c2e13e5e9a678005ce12d1/reports/validation/standalone-builder-tests-20261129-v2/receipt.json) محفوظان مع المصدر.

أضيف كذلك [برنامج تحقق مستقل لنواة Backgammon](https://github.com/tiraUnderCode23/AQnbtStore/blob/af15e7b62f67f3fbe0c2e13e5e9a678005ce12d1/reports/validation/backgammon-qnx-core-probe-20261129/README_AR.md): 100,438 تحققاً على Windows، وELF ARM/QNX عادي مع CRT الأصلي دون تبعيات HMI. بُني وفُحص ساكناً، وحالته `NOT_RUN_ON_GUEST`؛ لا يمثل تحميل التطبيق داخل الوحدة.

طبق توجيه المالك الأحدث بإبقاء المحاكي العادي العامل، وإيقاف تجارب الإقلاع والرسم الإضافية خلال هذه المرحلة، وتخصيص العمل لنقل التطبيقات ومراجعتها وبنائها. بدأ منفذا `ab_storage` و`bimmer_blocks` داخل AQnbtStore؛ ستضاف نتائج حزمتيهما عند حفظهما في نقطة مستقلة. يبقى هذا التحديث في AQ_MGU توثيق متابعة فقط، دون تعديل تطبيقاته أو توزيعها.


## دفعة Storage Monitor وBimmer Blocks — 29 نوفمبر 2026

حُفظت الدفعة في AQnbtStore عند [`9a82d6bc06af3bbcfe9d4b933d2d0550b875a496`](https://github.com/tiraUnderCode23/AQnbtStore/commit/9a82d6bc06af3bbcfe9d4b933d2d0550b875a496)، ودُفعت إلى فرعي العمل. تشمل 100 ملف متغير، منها 71 ملفاً عاماً للتطبيقين. [تقرير الدفعة](https://github.com/tiraUnderCode23/AQnbtStore/blob/9a82d6bc06af3bbcfe9d4b933d2d0550b875a496/reports/INDEPENDENT_APPS_BATCH_AR.md) يحفظ الوظائف والمصدر والرخص والقيود.

| التطبيق | نتيجة Windows | مكتبة ARM | حزمة ZIP |
|---|---|---:|---:|
| AQStorage (`ab_storage`) | 4/4 CTest؛ حسابات المساحة والعامل وUI ومطابقة المصدر | 2,620,316 بايت | 982,907 بايت |
| AQBimmerBlocks (`bimmer_blocks`) | 2/2 CTest؛ 7,155 تحققاً و3,080 حالة مقارنة بالمحرك الأصلي | 538,336 بايت | 385,276 بايت |

بُني التطبيقان فعلياً على Windows لـARM/QNX باستخدام الأداة المجمدة والمكتبات الأصلية المطابقة. أصلحت المراجعة فشل تهيئة أدوات التزامن في Storage وإعادة محاولة حفظ أعلى نتيجة في Blocks. تحفظ [نتيجة التكامل](https://github.com/tiraUnderCode23/AQnbtStore/blob/9a82d6bc06af3bbcfe9d4b933d2d0550b875a496/reports/validation/standalone-apps/20261129/integration.json) بصمات الملفات والحزم، ونجحت [اختبارات الكتالوج الـ32](https://github.com/tiraUnderCode23/AQnbtStore/blob/9a82d6bc06af3bbcfe9d4b933d2d0550b875a496/reports/validation/standalone-apps/20261129/catalog-tests/receipt.json).

أصبح العدد تسع نوى مختبرة وتسع مكتبات ARM: ثمانية تطبيقات من جرد المصدر وAQ Lights إضافي. تضم حالة المضيف ثلاثة إيصالات مستقلة؛ لم تُعد اختبارات التطبيقات السبعة غير المتغيرة ولم يُدّع تشغيل تجميعي جديد. يبقى قبول HMI وتشغيل التطبيقين `NOT_TESTED`. كذلك يبدأ Blocks فقط ببيانات سرعة حديثة موثوقة؛ موصلها لـNBT Evo غير مثبت، فلا يختلق التطبيق سرعة صفر.

بقي المحاكي العادي العامل، وبدأت مراجعة Bimmer Pass للبيانات اليدوية والصيانة والإطارات، وSystem Monitor بقارئ QNX فعلي. جميع التغييرات التنفيذية في AQnbtStore؛ هذا الالتزام في AQ_MGU يحدث هذه الوثيقة وحدها.
