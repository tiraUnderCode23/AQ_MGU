# متابعة نقل تطبيقات NBT Evo خارج جهاز Windows

آخر تحديث: 29 نوفمبر 2026.

تنفيذ NBT Evo مستقل في [AQnbtStore](https://github.com/tiraUnderCode23/AQnbtStore)، على الفرع `work/nbtevo-cloud-continuation-20261129`. الهدف **HU_NBT2 / QNX ARM**.

## نقطة الحفظ الحالية

دُفعت الشيفرة والأدلة في الالتزام [`3564e642`](https://github.com/tiraUnderCode23/AQnbtStore/commit/3564e6428cba0c9cd27168fd3b33ecac2160d873)، ويشمل 104 ملفات جديدة أو محدثة في هذه الدفعة. يتطلب مستودع الهدف صلاحية وصول مستقلة.

| البند | النتيجة المتحققة |
|---|---|
| نوى التطبيقات المحمولة | 7/7 ناجحة على Linux، Release، مع assertions فعالة |
| Backgammon الجديد | قواعد قصير/طويل، خصم آلي وإدارة جلسة؛ 5,359 تحققًا، 6 مباريات، ومقارنة 720 حالة بالمصدر |
| أدوات التحقق والكتالوج | 34/34 اختبار Python ناجح؛ حفظ البصمات والسجلات |
| أدوات محاكاة Evo | بناء QEMU 11.1.2 ARM/OMAP5 وglhost؛ ظهور omap5-uevm وTCG |
| العرض في المضيف الحالي | لم يبدأ Xvfb؛ منع المضيف إنشاء Unix sockets |
| إقلاع QNX/HMI وتحميل التطبيقات | NOT_RUN؛ ملفات الضيف الخاصة غير متاحة |
| إعداد Codespaces | أضيف وصف مثبت؛ لم تُنشأ الحاوية ولم تُفحص حصة الحساب بعد |
| GitHub Actions والخدمات المدفوعة | لم تُستخدم |

النوى هي Tetris وFlap وLights وAmbient config وDPF وG21 Ambient وBackgammon. الجرد الأصلي يظل **214 بطاقة**؛ AQ Lights نواة محلية إضافية خارجه. حالة `HOST_CORE_TESTED` لا تعني اكتمال واجهة Evo أو حزمة QNX أو اتصال السيارة.

## ملفات المتابعة

- [الهدف الحالي GOAL.md](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/GOAL.md).
- [نتائج التحقق وحدودها](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/reports/cloud/VALIDATION_STATUS_AR.md).
- [إيصال النوى السبع](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/reports/cloud/host-seven/receipt.json)، SHA256: `eca485520f1207eb0909931136407907487d0755e2f866bdf30bc9265258732e`.
- [إيصال أدوات التحقق](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/reports/cloud/tooling/receipt.json).
- [دليل البناء السحابي](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/cloud/README.md) و[إعداد الحاوية](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/.devcontainer/devcontainer.json).
- [نقل Backgammon وإسناده](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/apps/dk_backgammon/README.md).
- [سجل الاستئناف ودمج عمل Windows](https://github.com/tiraUnderCode23/AQnbtStore/blob/3564e6428cba0c9cd27168fd3b33ecac2160d873/reports/cloud/RESUME_CHECKPOINT_AR.md).

## استقلال MGU واستعادة الجهاز

هذا الفرع يعدل ملف المتابعة هذا فقط. لم تتغير تطبيقات MGU أو كتالوجاتها أو أصولها أو حزم تثبيتها. مصدر النقل مثبت عند AQ_MGU `abb478abc1a187c2b26f7d8bd76ebb769b241b71`؛ الشيفرة المنقولة واختبارات Evo تحفظ في المستودع المستقل.

تعديلات Windows غير المرفوعة لم تستعد بعد. عند عودة الجهاز يُجلب فرع السحابة ويقارن مع العمل المحلي في نسخة مستقلة، دون reset أو clean للتغييرات القديمة. يحتاج الإقلاع الكامل إلى ملفات الضيف الأصلية المتوافقة في مساحة خاصة، ثم إثبات إطار جديد وإدخال وتحميل كل إضافة. لا يحتوي هذا السجل firmware أو قرص الوحدة أو بيانات اعتماد.

## تاريخ نقاط الحفظ

- [`9e5e8abf`](https://github.com/tiraUnderCode23/AQnbtStore/commit/9e5e8abfaf32186783b4fba695bdf8a36668b2cb): استعادة المصدر والهدف وخطة استئناف العمل.
- [`3564e642`](https://github.com/tiraUnderCode23/AQnbtStore/commit/3564e6428cba0c9cd27168fd3b33ecac2160d873): التنفيذ والاختبارات وأدلة بناء المضيف وتهيئة الحاوية.
