# متابعة نقل تطبيقات NBT Evo خارج جهاز Windows

آخر تحديث: 29 نوفمبر 2026.

تنفيذ NBT Evo مستقل في [AQnbtStore](https://github.com/tiraUnderCode23/AQnbtStore). فرع المتابعة السحابية: `work/nbtevo-cloud-continuation-20261129`.

نقطة الحفظ الأولى: [`9e5e8abfaf32186783b4fba695bdf8a36668b2cb`](https://github.com/tiraUnderCode23/AQnbtStore/commit/9e5e8abfaf32186783b4fba695bdf8a36668b2cb)، وتشمل GOAL.md وخط الأساس المثبت وخطة استعادة العمل غير المرفوع من الجهاز. يتطلب مستودع الهدف صلاحية وصول مستقلة.

مصدر التطبيقات لهذا المسار مثبت عند AQ_MGU `abb478abc1a187c2b26f7d8bd76ebb769b241b71`. الجرد يضم 214 بطاقة تقييم؛ ليست حزم NBT Evo مكتملة. مسار الاختبار المستهدف QNX ARM / HU_NBT2.

هذا الفرع يضيف وثائق المتابعة فقط. لا يغير تطبيقات MGU أو كتالوجاتها أو أصولها أو حزم تثبيتها. تدفع الشيفرة واختبارات Evo إلى مستودع الهدف، وتحدث هنا روابط الالتزامات ونتائج الاختبارات المتحققة.

## الحالة عند هذه النقطة

- استعادة نسخة AQnbtStore البعيدة مع تحقق 269 بصمة Git blob: تمت.
- بناء واختبارات المضيف Linux: قيد التنفيذ؛ لا نتيجة نجاح مسجلة هنا بعد.
- إقلاع ضيف NBT Evo في السحابة: لم ينفذ؛ ملفات الضيف المتوافقة غير متاحة في البيئة الحالية.
- تطبيقات Windows غير المرفوعة: تنتظر الاستعادة والدمج بعد عودة الجهاز.
- GitHub Actions وخدمات مدفوعة: لم تستخدم.

تراجع [خطة الهدف الحالية](https://github.com/tiraUnderCode23/AQnbtStore/blob/work/nbtevo-cloud-continuation-20261129/GOAL.md) و[تقارير السحابة](https://github.com/tiraUnderCode23/AQnbtStore/tree/work/nbtevo-cloud-continuation-20261129/reports/cloud) قبل نقل تغييرات الفرع. نجاح بناء مضيف أو ملفات واجهة لا يثبت تحميل التطبيقات داخل HMI ولا تشغيلها على مركبة.
