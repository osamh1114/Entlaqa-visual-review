# صور الواجهات الفعلية / Live UI screenshots

تُحدَّث تلقائيًا بـ Playwright بعد كل تعديل يمسّ الواجهات في المستودع الأساسي `osamh1114/entlaqa-system`، من نسخة إنتاجية على قاعدة بيانات محلية ببيانات **وهمية فقط**. هذا المستودع يحتفظ بآخر نسخة فقط من كل شاشة (commit واحد، دون تاريخ قديم)، والمسارات ثابتة: `<الواجهة>/<الجهاز>/NN-اسم.jpg`.

Regenerated automatically with Playwright after every UI-affecting change, from a production build against a local database seeded with **synthetic data only**. Paths are stable.

- Commit: `042abba` · Branch: `claude/epic-gates-5dojgz` · Generated: 2026-12-15T19:22:14Z
- Sounds and device notifications are not visible in images; they are covered by `e2e/alerts.spec.ts`.
- Only the latest version of every screen is kept (one commit, no old history). Change reports live in the main repository: `docs/reports/latest.md`.
- Sizes of both repositories: [`SIZES.md`](SIZES.md)

## واجهة العميل / Customer app

### Android (Pixel 7) — `customer/android/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | الرئيسية لزائر جديد (مع اقتراح التثبيت كتطبيق) | `/ar/my` | [01-home-new-visitor.jpg](customer/android/01-home-new-visitor.jpg) |
| 2 | الفروع | `/ar/my/branches` | [02-branches.jpg](customer/android/02-branches.jpg) |
| 3 | الشاشة 1 «وش ودك تركب؟» — قبل الاختيار | `/ar/my/b/WHYNOT` | [03-step1-choose-empty.jpg](customer/android/03-step1-choose-empty.jpg) |
| 4 | الشاشة 1 — عدة أنواع مختارة | `/ar/my/b/WHYNOT` | [04-step1-choose-selected.jpg](customer/android/04-step1-choose-selected.jpg) |
| 5 | الشاشة 2 «كم مدة رحلتك؟» — المدة والسعر | `/ar/my/b/WHYNOT` | [05-step2-duration-price.jpg](customer/android/05-step2-duration-price.jpg) |
| 6 | الشاشة 2 — كود خصم غير صالح | `/ar/my/b/WHYNOT` | [06-step2-code-invalid.jpg](customer/android/06-step2-code-invalid.jpg) |
| 7 | الشاشة 2 — كود WELCOME15 مطبّق | `/ar/my/b/WHYNOT` | [07-step2-code-applied.jpg](customer/android/07-step2-code-applied.jpg) |
| 8 | الشاشة 3 «جاهز تنطلق!» — بيانات عميل جديد | `/ar/my/b/WHYNOT` | [08-step3-details-empty.jpg](customer/android/08-step3-details-empty.jpg) |
| 9 | الشاشة 3 — البيانات مكتملة | `/ar/my/b/WHYNOT` | [09-step3-details-filled.jpg](customer/android/09-step3-details-filled.jpg) |
| 10 | الشاشة 3 — وضع العميل العائد | `/ar/my/b/WHYNOT` | [10-step3-returning-customer-mode.jpg](customer/android/10-step3-returning-customer-mode.jpg) |
| 11 | مراجعة الطلب وتوقيع العقد | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [11-review-and-sign.jpg](customer/android/11-review-and-sign.jpg) |
| 12 | رقم الطلب + «نجهّز مركباتك الآن» + الدفع عند الكاشير ومهلة الدفع | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [12-order-number-preparing.jpg](customer/android/12-order-number-preparing.jpg) |
| 13 | قائمة الثلاث نقاط قبل الدفع: إلغاء الطلب، طلب مساعدة، تقديم شكوى | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [13-order-menu-unpaid.jpg](customer/android/13-order-menu-unpaid.jpg) |
| 14 | تأكيد إلغاء الطلب قبل الدفع (السبب + تأكيد) | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [14-cancel-confirm-dialog.jpg](customer/android/14-cancel-confirm-dialog.jpg) |
| 15 | تنبيه «مركباتك جاهزة للاستلام» | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [15-vehicles-ready-alert.jpg](customer/android/15-vehicles-ready-alert.jpg) |
| 16 | قائمة الثلاث نقاط بعد الدفع: طلب مساعدة، تقديم شكوى | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [16-order-menu-paid.jpg](customer/android/16-order-menu-paid.jpg) |
| 17 | طلب مساعدة — يصل لموظف الفرع ويُسجّل وقت الطلب والاستجابة | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [17-help-dialog.jpg](customer/android/17-help-dialog.jpg) |
| 18 | تقديم شكوى — ملاحظات وصورة، مرتبطة بالطلب والفرع تلقائيًا | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [18-complaint-dialog.jpg](customer/android/18-complaint-dialog.jpg) |
| 19 | المؤقت بعد التسليم (مؤقت واحد عند تطابق أوقات الانتهاء) + زر الإرجاع الثابت | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [19-rental-active-timer.jpg](customer/android/19-rental-active-timer.jpg) |
| 20 | تفاصيل الطلب بعد فتحها | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [20-rental-order-details-open.jpg](customer/android/20-rental-order-details-open.jpg) |
| 21 | إرجاع المركبات — الخطوات والاتجاهات وزر «أنا في الطريق» | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [21-return-sheet.jpg](customer/android/21-return-sheet.jpg) |
| 22 | تنبيه «انتهت مدة التأجير، يرجى إعادة المركبات» | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [22-rental-ended-alert.jpg](customer/android/22-rental-ended-alert.jpg) |
| 23 | الطلب مغلق بعد الإعادة | `/ar/my/o/6bc7a687-0d27-4ed2-8fbd-98c5cdac659f` | [23-order-closed.jpg](customer/android/23-order-closed.jpg) |
| 24 | بطاقة الطلب في «طلباتي الحالية» مع قائمة الثلاث نقاط | `/ar/my` | [24-home-order-card-menu.jpg](customer/android/24-home-order-card-menu.jpg) |
| 25 | طلب ألغاه العميل (السبب والوقت) | `/ar/my/o/879a075d-ef63-4f69-961b-518b5238f663` | [25-order-cancelled.jpg](customer/android/25-order-cancelled.jpg) |
| 26 | الرئيسية لعميل عائد | `/ar/my` | [26-home-returning-customer.jpg](customer/android/26-home-returning-customer.jpg) |
| 27 | حسابي | `/ar/my/account` | [27-account.jpg](customer/android/27-account.jpg) |
| 28 | الفواتير والعقود | `/ar/my/documents` | [28-documents.jpg](customer/android/28-documents.jpg) |
| 29 | تفاصيل مستند | `/ar/my/documents/2de22cd2-edf9-4fc6-8a6e-01b46123c961` | [29-document-detail.jpg](customer/android/29-document-detail.jpg) |
| 30 | English (LTR) — Screen 1 | `/en/my/b/WHYNOT` | [30-en-step1-choose.jpg](customer/android/30-en-step1-choose.jpg) |
| 31 | English (LTR) — Account | `/en/my/account` | [31-en-account.jpg](customer/android/31-en-account.jpg) |

### Desktop 1440×900 — `customer/desktop/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | الرئيسية لزائر جديد (مع اقتراح التثبيت كتطبيق) | `/ar/my` | [01-home-new-visitor.jpg](customer/desktop/01-home-new-visitor.jpg) |
| 2 | الفروع | `/ar/my/branches` | [02-branches.jpg](customer/desktop/02-branches.jpg) |
| 3 | الشاشة 1 «وش ودك تركب؟» — قبل الاختيار | `/ar/my/b/WHYNOT` | [03-step1-choose-empty.jpg](customer/desktop/03-step1-choose-empty.jpg) |
| 4 | الشاشة 1 — عدة أنواع مختارة | `/ar/my/b/WHYNOT` | [04-step1-choose-selected.jpg](customer/desktop/04-step1-choose-selected.jpg) |
| 5 | الشاشة 2 «كم مدة رحلتك؟» — المدة والسعر | `/ar/my/b/WHYNOT` | [05-step2-duration-price.jpg](customer/desktop/05-step2-duration-price.jpg) |
| 6 | الشاشة 2 — كود خصم غير صالح | `/ar/my/b/WHYNOT` | [06-step2-code-invalid.jpg](customer/desktop/06-step2-code-invalid.jpg) |
| 7 | الشاشة 2 — كود WELCOME15 مطبّق | `/ar/my/b/WHYNOT` | [07-step2-code-applied.jpg](customer/desktop/07-step2-code-applied.jpg) |
| 8 | الشاشة 3 «جاهز تنطلق!» — بيانات عميل جديد | `/ar/my/b/WHYNOT` | [08-step3-details-empty.jpg](customer/desktop/08-step3-details-empty.jpg) |
| 9 | الشاشة 3 — البيانات مكتملة | `/ar/my/b/WHYNOT` | [09-step3-details-filled.jpg](customer/desktop/09-step3-details-filled.jpg) |
| 10 | الشاشة 3 — وضع العميل العائد | `/ar/my/b/WHYNOT` | [10-step3-returning-customer-mode.jpg](customer/desktop/10-step3-returning-customer-mode.jpg) |
| 11 | مراجعة الطلب وتوقيع العقد | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [11-review-and-sign.jpg](customer/desktop/11-review-and-sign.jpg) |
| 12 | رقم الطلب + «نجهّز مركباتك الآن» + الدفع عند الكاشير ومهلة الدفع | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [12-order-number-preparing.jpg](customer/desktop/12-order-number-preparing.jpg) |
| 13 | قائمة الثلاث نقاط قبل الدفع: إلغاء الطلب، طلب مساعدة، تقديم شكوى | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [13-order-menu-unpaid.jpg](customer/desktop/13-order-menu-unpaid.jpg) |
| 14 | تأكيد إلغاء الطلب قبل الدفع (السبب + تأكيد) | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [14-cancel-confirm-dialog.jpg](customer/desktop/14-cancel-confirm-dialog.jpg) |
| 15 | تنبيه «مركباتك جاهزة للاستلام» | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [15-vehicles-ready-alert.jpg](customer/desktop/15-vehicles-ready-alert.jpg) |
| 16 | قائمة الثلاث نقاط بعد الدفع: طلب مساعدة، تقديم شكوى | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [16-order-menu-paid.jpg](customer/desktop/16-order-menu-paid.jpg) |
| 17 | طلب مساعدة — يصل لموظف الفرع ويُسجّل وقت الطلب والاستجابة | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [17-help-dialog.jpg](customer/desktop/17-help-dialog.jpg) |
| 18 | تقديم شكوى — ملاحظات وصورة، مرتبطة بالطلب والفرع تلقائيًا | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [18-complaint-dialog.jpg](customer/desktop/18-complaint-dialog.jpg) |
| 19 | المؤقت بعد التسليم (مؤقت واحد عند تطابق أوقات الانتهاء) + زر الإرجاع الثابت | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [19-rental-active-timer.jpg](customer/desktop/19-rental-active-timer.jpg) |
| 20 | تفاصيل الطلب بعد فتحها | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [20-rental-order-details-open.jpg](customer/desktop/20-rental-order-details-open.jpg) |
| 21 | إرجاع المركبات — الخطوات والاتجاهات وزر «أنا في الطريق» | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [21-return-sheet.jpg](customer/desktop/21-return-sheet.jpg) |
| 22 | تنبيه «انتهت مدة التأجير، يرجى إعادة المركبات» | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [22-rental-ended-alert.jpg](customer/desktop/22-rental-ended-alert.jpg) |
| 23 | الطلب مغلق بعد الإعادة | `/ar/my/o/db322efe-cf97-4446-8805-d66943db225f` | [23-order-closed.jpg](customer/desktop/23-order-closed.jpg) |
| 24 | بطاقة الطلب في «طلباتي الحالية» مع قائمة الثلاث نقاط | `/ar/my` | [24-home-order-card-menu.jpg](customer/desktop/24-home-order-card-menu.jpg) |
| 25 | طلب ألغاه العميل (السبب والوقت) | `/ar/my/o/2a626b89-4946-4c0e-a39e-340b0afd00b9` | [25-order-cancelled.jpg](customer/desktop/25-order-cancelled.jpg) |
| 26 | الرئيسية لعميل عائد | `/ar/my` | [26-home-returning-customer.jpg](customer/desktop/26-home-returning-customer.jpg) |
| 27 | حسابي | `/ar/my/account` | [27-account.jpg](customer/desktop/27-account.jpg) |
| 28 | الفواتير والعقود | `/ar/my/documents` | [28-documents.jpg](customer/desktop/28-documents.jpg) |
| 29 | تفاصيل مستند | `/ar/my/documents/f0138644-44d6-4976-9151-3b708d97e11c` | [29-document-detail.jpg](customer/desktop/29-document-detail.jpg) |
| 30 | English (LTR) — Screen 1 | `/en/my/b/WHYNOT` | [30-en-step1-choose.jpg](customer/desktop/30-en-step1-choose.jpg) |
| 31 | English (LTR) — Account | `/en/my/account` | [31-en-account.jpg](customer/desktop/31-en-account.jpg) |

### iPhone 13 — `customer/iphone/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | الرئيسية لزائر جديد (مع اقتراح التثبيت كتطبيق) | `/ar/my` | [01-home-new-visitor.jpg](customer/iphone/01-home-new-visitor.jpg) |
| 2 | الفروع | `/ar/my/branches` | [02-branches.jpg](customer/iphone/02-branches.jpg) |
| 3 | الشاشة 1 «وش ودك تركب؟» — قبل الاختيار | `/ar/my/b/WHYNOT` | [03-step1-choose-empty.jpg](customer/iphone/03-step1-choose-empty.jpg) |
| 4 | الشاشة 1 — عدة أنواع مختارة | `/ar/my/b/WHYNOT` | [04-step1-choose-selected.jpg](customer/iphone/04-step1-choose-selected.jpg) |
| 5 | الشاشة 2 «كم مدة رحلتك؟» — المدة والسعر | `/ar/my/b/WHYNOT` | [05-step2-duration-price.jpg](customer/iphone/05-step2-duration-price.jpg) |
| 6 | الشاشة 2 — كود خصم غير صالح | `/ar/my/b/WHYNOT` | [06-step2-code-invalid.jpg](customer/iphone/06-step2-code-invalid.jpg) |
| 7 | الشاشة 2 — كود WELCOME15 مطبّق | `/ar/my/b/WHYNOT` | [07-step2-code-applied.jpg](customer/iphone/07-step2-code-applied.jpg) |
| 8 | الشاشة 3 «جاهز تنطلق!» — بيانات عميل جديد | `/ar/my/b/WHYNOT` | [08-step3-details-empty.jpg](customer/iphone/08-step3-details-empty.jpg) |
| 9 | الشاشة 3 — البيانات مكتملة | `/ar/my/b/WHYNOT` | [09-step3-details-filled.jpg](customer/iphone/09-step3-details-filled.jpg) |
| 10 | الشاشة 3 — وضع العميل العائد | `/ar/my/b/WHYNOT` | [10-step3-returning-customer-mode.jpg](customer/iphone/10-step3-returning-customer-mode.jpg) |
| 11 | مراجعة الطلب وتوقيع العقد | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [11-review-and-sign.jpg](customer/iphone/11-review-and-sign.jpg) |
| 12 | رقم الطلب + «نجهّز مركباتك الآن» + الدفع عند الكاشير ومهلة الدفع | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [12-order-number-preparing.jpg](customer/iphone/12-order-number-preparing.jpg) |
| 13 | قائمة الثلاث نقاط قبل الدفع: إلغاء الطلب، طلب مساعدة، تقديم شكوى | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [13-order-menu-unpaid.jpg](customer/iphone/13-order-menu-unpaid.jpg) |
| 14 | تأكيد إلغاء الطلب قبل الدفع (السبب + تأكيد) | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [14-cancel-confirm-dialog.jpg](customer/iphone/14-cancel-confirm-dialog.jpg) |
| 15 | تنبيه «مركباتك جاهزة للاستلام» | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [15-vehicles-ready-alert.jpg](customer/iphone/15-vehicles-ready-alert.jpg) |
| 16 | قائمة الثلاث نقاط بعد الدفع: طلب مساعدة، تقديم شكوى | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [16-order-menu-paid.jpg](customer/iphone/16-order-menu-paid.jpg) |
| 17 | طلب مساعدة — يصل لموظف الفرع ويُسجّل وقت الطلب والاستجابة | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [17-help-dialog.jpg](customer/iphone/17-help-dialog.jpg) |
| 18 | تقديم شكوى — ملاحظات وصورة، مرتبطة بالطلب والفرع تلقائيًا | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [18-complaint-dialog.jpg](customer/iphone/18-complaint-dialog.jpg) |
| 19 | المؤقت بعد التسليم (مؤقت واحد عند تطابق أوقات الانتهاء) + زر الإرجاع الثابت | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [19-rental-active-timer.jpg](customer/iphone/19-rental-active-timer.jpg) |
| 20 | تفاصيل الطلب بعد فتحها | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [20-rental-order-details-open.jpg](customer/iphone/20-rental-order-details-open.jpg) |
| 21 | إرجاع المركبات — الخطوات والاتجاهات وزر «أنا في الطريق» | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [21-return-sheet.jpg](customer/iphone/21-return-sheet.jpg) |
| 22 | تنبيه «انتهت مدة التأجير، يرجى إعادة المركبات» | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [22-rental-ended-alert.jpg](customer/iphone/22-rental-ended-alert.jpg) |
| 23 | الطلب مغلق بعد الإعادة | `/ar/my/o/c1ba4fdc-238f-4a26-adc6-44739d275e01` | [23-order-closed.jpg](customer/iphone/23-order-closed.jpg) |
| 24 | بطاقة الطلب في «طلباتي الحالية» مع قائمة الثلاث نقاط | `/ar/my` | [24-home-order-card-menu.jpg](customer/iphone/24-home-order-card-menu.jpg) |
| 25 | طلب ألغاه العميل (السبب والوقت) | `/ar/my/o/2d9c71ba-824c-4f03-bd15-3a30d366bf01` | [25-order-cancelled.jpg](customer/iphone/25-order-cancelled.jpg) |
| 26 | الرئيسية لعميل عائد | `/ar/my` | [26-home-returning-customer.jpg](customer/iphone/26-home-returning-customer.jpg) |
| 27 | حسابي | `/ar/my/account` | [27-account.jpg](customer/iphone/27-account.jpg) |
| 28 | الفواتير والعقود | `/ar/my/documents` | [28-documents.jpg](customer/iphone/28-documents.jpg) |
| 29 | تفاصيل مستند | `/ar/my/documents/c2e4c0c3-2c00-4723-bbcf-ef6f2bb62bee` | [29-document-detail.jpg](customer/iphone/29-document-detail.jpg) |
| 30 | English (LTR) — Screen 1 | `/en/my/b/WHYNOT` | [30-en-step1-choose.jpg](customer/iphone/30-en-step1-choose.jpg) |
| 31 | English (LTR) — Account | `/en/my/account` | [31-en-account.jpg](customer/iphone/31-en-account.jpg) |

## واجهة الموظف / Staff (POS, board, manager, employee)

### Desktop 1440×900 — `staff/desktop/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | تسجيل دخول الموظفين | `/ar/login` | [01-login.jpg](staff/desktop/01-login.jpg) |
| 2 | نقطة البيع — الرئيسية (الكاشير) | `/ar/pos` | [02-pos-home.jpg](staff/desktop/02-pos-home.jpg) |
| 3 | الوردية | `/ar/pos/shift` | [03-pos-shift.jpg](staff/desktop/03-pos-shift.jpg) |
| 4 | طلب جديد من الكاونتر | `/ar/pos/new` | [04-pos-new-order.jpg](staff/desktop/04-pos-new-order.jpg) |
| 5 | قائمة الطلبات والتأجيرات | `/ar/pos/rentals` | [05-pos-rentals.jpg](staff/desktop/05-pos-rentals.jpg) |
| 6 | لوحة الطلبات (شاشة المطبخ) | `/ar/board` | [06-board.jpg](staff/desktop/06-board.jpg) |
| 7 | الطلب بانتظار توقيع العميل | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [07-order-awaiting-signature.jpg](staff/desktop/07-order-awaiting-signature.jpg) |
| 8 | الطلب موقّع — التحقق من الهوية | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [08-order-signed-verify-id.jpg](staff/desktop/08-order-signed-verify-id.jpg) |
| 9 | تأكيد «المركبات جاهزة» (يصل تنبيه للعميل) | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [09-order-vehicles-ready.jpg](staff/desktop/09-order-vehicles-ready.jpg) |
| 10 | لوحة الطلبات مع طلب جديد | `/ar/board` | [10-board-with-order.jpg](staff/desktop/10-board-with-order.jpg) |
| 11 | تسجيل الدفع | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [11-order-payment.jpg](staff/desktop/11-order-payment.jpg) |
| 12 | مسح/إدخال رمز المركبة | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [12-order-assign-vehicle.jpg](staff/desktop/12-order-assign-vehicle.jpg) |
| 13 | جاهز للتسليم | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [13-order-ready-to-hand-over.jpg](staff/desktop/13-order-ready-to-hand-over.jpg) |
| 14 | التأجير جارٍ (مع المؤقت) | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [14-order-active.jpg](staff/desktop/14-order-active.jpg) |
| 15 | استبدال مركبة أثناء التأجير | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [15-order-swap-vehicle.jpg](staff/desktop/15-order-swap-vehicle.jpg) |
| 16 | لوحة الطلبات — مركبات مع العملاء | `/ar/board` | [16-board-active.jpg](staff/desktop/16-board-active.jpg) |
| 17 | الطلب مغلق بعد الإعادة | `/ar/pos/rentals/590e3511-f086-4386-b63d-93b6ea4e9981` | [17-order-closed.jpg](staff/desktop/17-order-closed.jpg) |
| 18 | مهلة الدفع قبل الإلغاء التلقائي | `/ar/pos/rentals/b69ccd12-0899-4376-aec4-67a861cf4fdb` | [18-order-pay-deadline.jpg](staff/desktop/18-order-pay-deadline.jpg) |
| 19 | طلب مساعدة من العميل — وقت الطلب وزر الاستجابة | `/ar/pos/rentals/b69ccd12-0899-4376-aec4-67a861cf4fdb` | [19-order-help-request.jpg](staff/desktop/19-order-help-request.jpg) |
| 20 | الفاتورة | `/ar/pos/invoices/ca74292f-db66-4c18-932b-a609d7d30239` | [20-invoice.jpg](staff/desktop/20-invoice.jpg) |
| 21 | حساب الموظف | `/ar/account` | [21-staff-account.jpg](staff/desktop/21-staff-account.jpg) |
| 22 | الإشعارات | `/ar/notifications` | [22-notifications.jpg](staff/desktop/22-notifications.jpg) |
| 23 | مدير الفرع — الرئيسية | `/ar/staff` | [23-manager-home.jpg](staff/desktop/23-manager-home.jpg) |
| 24 | الفريق | `/ar/staff/team` | [24-manager-team.jpg](staff/desktop/24-manager-team.jpg) |
| 25 | مركبات الفرع | `/ar/staff/bikes` | [25-manager-bikes.jpg](staff/desktop/25-manager-bikes.jpg) |
| 26 | المتابعات | `/ar/staff/followups` | [26-manager-followups.jpg](staff/desktop/26-manager-followups.jpg) |
| 27 | الموارد البشرية للفرع | `/ar/staff/hr` | [27-manager-hr.jpg](staff/desktop/27-manager-hr.jpg) |
| 28 | الحضور | `/ar/staff/hr/attendance` | [28-manager-attendance.jpg](staff/desktop/28-manager-attendance.jpg) |
| 29 | جدول المناوبات | `/ar/staff/hr/roster` | [29-manager-roster.jpg](staff/desktop/29-manager-roster.jpg) |
| 30 | الإجازات | `/ar/staff/hr/leave` | [30-manager-leave.jpg](staff/desktop/30-manager-leave.jpg) |
| 31 | المهام | `/ar/staff/hr/tasks` | [31-manager-tasks.jpg](staff/desktop/31-manager-tasks.jpg) |
| 32 | الأهداف | `/ar/forbidden` | [32-manager-targets.jpg](staff/desktop/32-manager-targets.jpg) |
| 33 | مؤشرات الأداء | `/ar/staff/hr/kpi` | [33-manager-kpi.jpg](staff/desktop/33-manager-kpi.jpg) |
| 34 | شكوى العميل مع الصورة + سجل طلبات المساعدة (وقت الطلب والاستجابة) | `/ar/staff/followups` | [34-manager-complaint-photo.jpg](staff/desktop/34-manager-complaint-photo.jpg) |
| 35 | بوابة الموظف — اليوم والحضور | `/ar/employee` | [35-employee-home.jpg](staff/desktop/35-employee-home.jpg) |
| 36 | جدولي | `/ar/employee/schedule` | [36-employee-schedule.jpg](staff/desktop/36-employee-schedule.jpg) |
| 37 | مهامي | `/ar/employee/tasks` | [37-employee-tasks.jpg](staff/desktop/37-employee-tasks.jpg) |
| 38 | طلباتي | `/ar/employee/requests` | [38-employee-requests.jpg](staff/desktop/38-employee-requests.jpg) |
| 39 | راتبي | `/ar/employee/pay` | [39-employee-pay.jpg](staff/desktop/39-employee-pay.jpg) |
| 40 | أدائي | `/ar/employee/performance` | [40-employee-performance.jpg](staff/desktop/40-employee-performance.jpg) |
| 41 | التعاميم | `/ar/employee/notices` | [41-employee-notices.jpg](staff/desktop/41-employee-notices.jpg) |
| 42 | الفني — الصيانة والإبلاغ عن عطل | `/ar/staff/maintenance` | [42-tech-maintenance.jpg](staff/desktop/42-tech-maintenance.jpg) |
| 43 | أمر صيانة: بدء العمل وصرف قطعة بالباركود | `/ar/staff/maintenance/a14e965c-2296-492c-890c-c3d5c547bd4b` | [43-tech-work-order.jpg](staff/desktop/43-tech-work-order.jpg) |
| 44 | الجرد — اختيار النطاق | `/ar/staff/count` | [44-tech-count.jpg](staff/desktop/44-tech-count.jpg) |
| 45 | الجرد بالباركود — ما تم وما لم يُجرد بعد | `/ar/staff/count/337bc323-901d-4520-98ca-c68194542ced` | [45-tech-count-scan.jpg](staff/desktop/45-tech-count-scan.jpg) |

### iPad — `staff/ipad/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | تسجيل دخول الموظفين | `/ar/login` | [01-login.jpg](staff/ipad/01-login.jpg) |
| 2 | نقطة البيع — الرئيسية (الكاشير) | `/ar/pos` | [02-pos-home.jpg](staff/ipad/02-pos-home.jpg) |
| 3 | الوردية | `/ar/pos/shift` | [03-pos-shift.jpg](staff/ipad/03-pos-shift.jpg) |
| 4 | طلب جديد من الكاونتر | `/ar/pos/new` | [04-pos-new-order.jpg](staff/ipad/04-pos-new-order.jpg) |
| 5 | قائمة الطلبات والتأجيرات | `/ar/pos/rentals` | [05-pos-rentals.jpg](staff/ipad/05-pos-rentals.jpg) |
| 6 | لوحة الطلبات (شاشة المطبخ) | `/ar/board` | [06-board.jpg](staff/ipad/06-board.jpg) |
| 7 | الطلب بانتظار توقيع العميل | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [07-order-awaiting-signature.jpg](staff/ipad/07-order-awaiting-signature.jpg) |
| 8 | الطلب موقّع — التحقق من الهوية | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [08-order-signed-verify-id.jpg](staff/ipad/08-order-signed-verify-id.jpg) |
| 9 | تأكيد «المركبات جاهزة» (يصل تنبيه للعميل) | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [09-order-vehicles-ready.jpg](staff/ipad/09-order-vehicles-ready.jpg) |
| 10 | لوحة الطلبات مع طلب جديد | `/ar/board` | [10-board-with-order.jpg](staff/ipad/10-board-with-order.jpg) |
| 11 | تسجيل الدفع | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [11-order-payment.jpg](staff/ipad/11-order-payment.jpg) |
| 12 | مسح/إدخال رمز المركبة | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [12-order-assign-vehicle.jpg](staff/ipad/12-order-assign-vehicle.jpg) |
| 13 | جاهز للتسليم | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [13-order-ready-to-hand-over.jpg](staff/ipad/13-order-ready-to-hand-over.jpg) |
| 14 | التأجير جارٍ (مع المؤقت) | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [14-order-active.jpg](staff/ipad/14-order-active.jpg) |
| 15 | استبدال مركبة أثناء التأجير | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [15-order-swap-vehicle.jpg](staff/ipad/15-order-swap-vehicle.jpg) |
| 16 | لوحة الطلبات — مركبات مع العملاء | `/ar/board` | [16-board-active.jpg](staff/ipad/16-board-active.jpg) |
| 17 | الطلب مغلق بعد الإعادة | `/ar/pos/rentals/a29b3305-da78-4f67-8932-0d807bf4d282` | [17-order-closed.jpg](staff/ipad/17-order-closed.jpg) |
| 18 | مهلة الدفع قبل الإلغاء التلقائي | `/ar/pos/rentals/18523c1f-ce4e-4cd1-ad06-a9641bee5ce1` | [18-order-pay-deadline.jpg](staff/ipad/18-order-pay-deadline.jpg) |
| 19 | طلب مساعدة من العميل — وقت الطلب وزر الاستجابة | `/ar/pos/rentals/18523c1f-ce4e-4cd1-ad06-a9641bee5ce1` | [19-order-help-request.jpg](staff/ipad/19-order-help-request.jpg) |
| 20 | الفاتورة | `/ar/pos/invoices/26a1ec92-b8bc-42df-af31-e01e0581cd14` | [20-invoice.jpg](staff/ipad/20-invoice.jpg) |
| 21 | حساب الموظف | `/ar/account` | [21-staff-account.jpg](staff/ipad/21-staff-account.jpg) |
| 22 | الإشعارات | `/ar/notifications` | [22-notifications.jpg](staff/ipad/22-notifications.jpg) |
| 23 | مدير الفرع — الرئيسية | `/ar/staff` | [23-manager-home.jpg](staff/ipad/23-manager-home.jpg) |
| 24 | الفريق | `/ar/staff/team` | [24-manager-team.jpg](staff/ipad/24-manager-team.jpg) |
| 25 | مركبات الفرع | `/ar/staff/bikes` | [25-manager-bikes.jpg](staff/ipad/25-manager-bikes.jpg) |
| 26 | المتابعات | `/ar/staff/followups` | [26-manager-followups.jpg](staff/ipad/26-manager-followups.jpg) |
| 27 | الموارد البشرية للفرع | `/ar/staff/hr` | [27-manager-hr.jpg](staff/ipad/27-manager-hr.jpg) |
| 28 | الحضور | `/ar/staff/hr/attendance` | [28-manager-attendance.jpg](staff/ipad/28-manager-attendance.jpg) |
| 29 | جدول المناوبات | `/ar/staff/hr/roster` | [29-manager-roster.jpg](staff/ipad/29-manager-roster.jpg) |
| 30 | الإجازات | `/ar/staff/hr/leave` | [30-manager-leave.jpg](staff/ipad/30-manager-leave.jpg) |
| 31 | المهام | `/ar/staff/hr/tasks` | [31-manager-tasks.jpg](staff/ipad/31-manager-tasks.jpg) |
| 32 | الأهداف | `/ar/forbidden` | [32-manager-targets.jpg](staff/ipad/32-manager-targets.jpg) |
| 33 | مؤشرات الأداء | `/ar/staff/hr/kpi` | [33-manager-kpi.jpg](staff/ipad/33-manager-kpi.jpg) |
| 34 | شكوى العميل مع الصورة + سجل طلبات المساعدة (وقت الطلب والاستجابة) | `/ar/staff/followups` | [34-manager-complaint-photo.jpg](staff/ipad/34-manager-complaint-photo.jpg) |
| 35 | بوابة الموظف — اليوم والحضور | `/ar/employee` | [35-employee-home.jpg](staff/ipad/35-employee-home.jpg) |
| 36 | جدولي | `/ar/employee/schedule` | [36-employee-schedule.jpg](staff/ipad/36-employee-schedule.jpg) |
| 37 | مهامي | `/ar/employee/tasks` | [37-employee-tasks.jpg](staff/ipad/37-employee-tasks.jpg) |
| 38 | طلباتي | `/ar/employee/requests` | [38-employee-requests.jpg](staff/ipad/38-employee-requests.jpg) |
| 39 | راتبي | `/ar/employee/pay` | [39-employee-pay.jpg](staff/ipad/39-employee-pay.jpg) |
| 40 | أدائي | `/ar/employee/performance` | [40-employee-performance.jpg](staff/ipad/40-employee-performance.jpg) |
| 41 | التعاميم | `/ar/employee/notices` | [41-employee-notices.jpg](staff/ipad/41-employee-notices.jpg) |
| 42 | الفني — الصيانة والإبلاغ عن عطل | `/ar/staff/maintenance` | [42-tech-maintenance.jpg](staff/ipad/42-tech-maintenance.jpg) |
| 43 | أمر صيانة: بدء العمل وصرف قطعة بالباركود | `/ar/staff/maintenance/a14e965c-2296-492c-890c-c3d5c547bd4b` | [43-tech-work-order.jpg](staff/ipad/43-tech-work-order.jpg) |
| 44 | الجرد — اختيار النطاق | `/ar/staff/count` | [44-tech-count.jpg](staff/ipad/44-tech-count.jpg) |
| 45 | الجرد بالباركود — ما تم وما لم يُجرد بعد | `/ar/staff/count/337bc323-901d-4520-98ca-c68194542ced` | [45-tech-count-scan.jpg](staff/ipad/45-tech-count-scan.jpg) |

### iPhone 13 — `staff/iphone/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | تسجيل دخول الموظفين | `/ar/login` | [01-login.jpg](staff/iphone/01-login.jpg) |
| 2 | نقطة البيع — الرئيسية (الكاشير) | `/ar/pos` | [02-pos-home.jpg](staff/iphone/02-pos-home.jpg) |
| 3 | الوردية | `/ar/pos/shift` | [03-pos-shift.jpg](staff/iphone/03-pos-shift.jpg) |
| 4 | طلب جديد من الكاونتر | `/ar/pos/new` | [04-pos-new-order.jpg](staff/iphone/04-pos-new-order.jpg) |
| 5 | قائمة الطلبات والتأجيرات | `/ar/pos/rentals` | [05-pos-rentals.jpg](staff/iphone/05-pos-rentals.jpg) |
| 6 | لوحة الطلبات (شاشة المطبخ) | `/ar/board` | [06-board.jpg](staff/iphone/06-board.jpg) |
| 7 | الطلب بانتظار توقيع العميل | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [07-order-awaiting-signature.jpg](staff/iphone/07-order-awaiting-signature.jpg) |
| 8 | الطلب موقّع — التحقق من الهوية | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [08-order-signed-verify-id.jpg](staff/iphone/08-order-signed-verify-id.jpg) |
| 9 | تأكيد «المركبات جاهزة» (يصل تنبيه للعميل) | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [09-order-vehicles-ready.jpg](staff/iphone/09-order-vehicles-ready.jpg) |
| 10 | لوحة الطلبات مع طلب جديد | `/ar/board` | [10-board-with-order.jpg](staff/iphone/10-board-with-order.jpg) |
| 11 | تسجيل الدفع | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [11-order-payment.jpg](staff/iphone/11-order-payment.jpg) |
| 12 | مسح/إدخال رمز المركبة | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [12-order-assign-vehicle.jpg](staff/iphone/12-order-assign-vehicle.jpg) |
| 13 | جاهز للتسليم | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [13-order-ready-to-hand-over.jpg](staff/iphone/13-order-ready-to-hand-over.jpg) |
| 14 | التأجير جارٍ (مع المؤقت) | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [14-order-active.jpg](staff/iphone/14-order-active.jpg) |
| 15 | استبدال مركبة أثناء التأجير | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [15-order-swap-vehicle.jpg](staff/iphone/15-order-swap-vehicle.jpg) |
| 16 | لوحة الطلبات — مركبات مع العملاء | `/ar/board` | [16-board-active.jpg](staff/iphone/16-board-active.jpg) |
| 17 | الطلب مغلق بعد الإعادة | `/ar/pos/rentals/a0a12b9f-7596-45a0-8597-7910292714b7` | [17-order-closed.jpg](staff/iphone/17-order-closed.jpg) |
| 18 | مهلة الدفع قبل الإلغاء التلقائي | `/ar/pos/rentals/8e3f5a8e-72b2-4c18-a362-7c211efaa23f` | [18-order-pay-deadline.jpg](staff/iphone/18-order-pay-deadline.jpg) |
| 19 | طلب مساعدة من العميل — وقت الطلب وزر الاستجابة | `/ar/pos/rentals/8e3f5a8e-72b2-4c18-a362-7c211efaa23f` | [19-order-help-request.jpg](staff/iphone/19-order-help-request.jpg) |
| 20 | الفاتورة | `/ar/pos/invoices/1050917c-7056-4e8a-a4f4-6500dc437294` | [20-invoice.jpg](staff/iphone/20-invoice.jpg) |
| 21 | حساب الموظف | `/ar/account` | [21-staff-account.jpg](staff/iphone/21-staff-account.jpg) |
| 22 | الإشعارات | `/ar/notifications` | [22-notifications.jpg](staff/iphone/22-notifications.jpg) |
| 23 | مدير الفرع — الرئيسية | `/ar/staff` | [23-manager-home.jpg](staff/iphone/23-manager-home.jpg) |
| 24 | الفريق | `/ar/staff/team` | [24-manager-team.jpg](staff/iphone/24-manager-team.jpg) |
| 25 | مركبات الفرع | `/ar/staff/bikes` | [25-manager-bikes.jpg](staff/iphone/25-manager-bikes.jpg) |
| 26 | المتابعات | `/ar/staff/followups` | [26-manager-followups.jpg](staff/iphone/26-manager-followups.jpg) |
| 27 | الموارد البشرية للفرع | `/ar/staff/hr` | [27-manager-hr.jpg](staff/iphone/27-manager-hr.jpg) |
| 28 | الحضور | `/ar/staff/hr/attendance` | [28-manager-attendance.jpg](staff/iphone/28-manager-attendance.jpg) |
| 29 | جدول المناوبات | `/ar/staff/hr/roster` | [29-manager-roster.jpg](staff/iphone/29-manager-roster.jpg) |
| 30 | الإجازات | `/ar/staff/hr/leave` | [30-manager-leave.jpg](staff/iphone/30-manager-leave.jpg) |
| 31 | المهام | `/ar/staff/hr/tasks` | [31-manager-tasks.jpg](staff/iphone/31-manager-tasks.jpg) |
| 32 | الأهداف | `/ar/forbidden` | [32-manager-targets.jpg](staff/iphone/32-manager-targets.jpg) |
| 33 | مؤشرات الأداء | `/ar/staff/hr/kpi` | [33-manager-kpi.jpg](staff/iphone/33-manager-kpi.jpg) |
| 34 | شكوى العميل مع الصورة + سجل طلبات المساعدة (وقت الطلب والاستجابة) | `/ar/staff/followups` | [34-manager-complaint-photo.jpg](staff/iphone/34-manager-complaint-photo.jpg) |
| 35 | بوابة الموظف — اليوم والحضور | `/ar/employee` | [35-employee-home.jpg](staff/iphone/35-employee-home.jpg) |
| 36 | جدولي | `/ar/employee/schedule` | [36-employee-schedule.jpg](staff/iphone/36-employee-schedule.jpg) |
| 37 | مهامي | `/ar/employee/tasks` | [37-employee-tasks.jpg](staff/iphone/37-employee-tasks.jpg) |
| 38 | طلباتي | `/ar/employee/requests` | [38-employee-requests.jpg](staff/iphone/38-employee-requests.jpg) |
| 39 | راتبي | `/ar/employee/pay` | [39-employee-pay.jpg](staff/iphone/39-employee-pay.jpg) |
| 40 | أدائي | `/ar/employee/performance` | [40-employee-performance.jpg](staff/iphone/40-employee-performance.jpg) |
| 41 | التعاميم | `/ar/employee/notices` | [41-employee-notices.jpg](staff/iphone/41-employee-notices.jpg) |
| 42 | الفني — الصيانة والإبلاغ عن عطل | `/ar/staff/maintenance` | [42-tech-maintenance.jpg](staff/iphone/42-tech-maintenance.jpg) |
| 43 | أمر صيانة: بدء العمل وصرف قطعة بالباركود | `/ar/staff/maintenance/a14e965c-2296-492c-890c-c3d5c547bd4b` | [43-tech-work-order.jpg](staff/iphone/43-tech-work-order.jpg) |
| 44 | الجرد — اختيار النطاق | `/ar/staff/count` | [44-tech-count.jpg](staff/iphone/44-tech-count.jpg) |
| 45 | الجرد بالباركود — ما تم وما لم يُجرد بعد | `/ar/staff/count/337bc323-901d-4520-98ca-c68194542ced` | [45-tech-count-scan.jpg](staff/iphone/45-tech-count-scan.jpg) |

## واجهة الإدارة / Administration

### Desktop 1440×900 — `admin/desktop/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | الإدارة — الرئيسية (شبكة الأقسام) | `/ar/admin` | [01-home.jpg](admin/desktop/01-home.jpg) |
| 2 | قسم: الموارد البشرية | `/ar/admin/section/hr` | [02-section-hr.jpg](admin/desktop/02-section-hr.jpg) |
| 3 | قسم: المبيعات | `/ar/admin/section/sales` | [03-section-sales.jpg](admin/desktop/03-section-sales.jpg) |
| 4 | قسم: المالية والمحاسبة | `/ar/admin/section/finance` | [04-section-finance.jpg](admin/desktop/04-section-finance.jpg) |
| 5 | قسم: إدارة الفروع | `/ar/admin/section/branches` | [05-section-branches.jpg](admin/desktop/05-section-branches.jpg) |
| 6 | قسم: التأجير | `/ar/admin/section/rentals` | [06-section-rentals.jpg](admin/desktop/06-section-rentals.jpg) |
| 7 | قسم: الأصول والمخزون | `/ar/admin/section/assets` | [07-section-assets.jpg](admin/desktop/07-section-assets.jpg) |
| 8 | قسم: الصيانة | `/ar/admin/section/maintenance` | [08-section-maintenance.jpg](admin/desktop/08-section-maintenance.jpg) |
| 9 | قسم: إدارة العملاء | `/ar/admin/section/customers` | [09-section-customers.jpg](admin/desktop/09-section-customers.jpg) |
| 10 | قسم: التسويق والعروض | `/ar/admin/section/marketing` | [10-section-marketing.jpg](admin/desktop/10-section-marketing.jpg) |
| 11 | قسم: المراقبة الذكية | `/ar/admin/section/monitoring` | [11-section-monitoring.jpg](admin/desktop/11-section-monitoring.jpg) |
| 12 | قسم: التقارير | `/ar/admin/section/reports` | [12-section-reports.jpg](admin/desktop/12-section-reports.jpg) |
| 13 | قسم: المهام والمتابعة | `/ar/admin/section/tasks` | [13-section-tasks.jpg](admin/desktop/13-section-tasks.jpg) |
| 14 | قسم: المشتريات | `/ar/admin/section/purchasing` | [14-section-purchasing.jpg](admin/desktop/14-section-purchasing.jpg) |
| 15 | قسم: المستخدمون والصلاحيات | `/ar/admin/section/users` | [15-section-users.jpg](admin/desktop/15-section-users.jpg) |
| 16 | قسم: الإعدادات | `/ar/admin/section/settings` | [16-section-settings.jpg](admin/desktop/16-section-settings.jpg) |
| 17 | نظرة عامة | `/ar/admin/overview` | [17-overview.jpg](admin/desktop/17-overview.jpg) |
| 18 | صندوق المهام | `/ar/admin/inbox` | [18-inbox.jpg](admin/desktop/18-inbox.jpg) |
| 19 | التأجيرات | `/ar/admin/rentals` | [19-rentals.jpg](admin/desktop/19-rentals.jpg) |
| 20 | العقود | `/ar/admin/contracts` | [20-contracts.jpg](admin/desktop/20-contracts.jpg) |
| 21 | العملاء | `/ar/admin/customers` | [21-customers.jpg](admin/desktop/21-customers.jpg) |
| 22 | ملف عميل | `/ar/admin/customers/0be1edce-a8f2-49b8-987f-11127a41bcfb` | [22-customers-detail.jpg](admin/desktop/22-customers-detail.jpg) |
| 23 | المركبات | `/ar/admin/bikes` | [23-bikes.jpg](admin/desktop/23-bikes.jpg) |
| 24 | تفاصيل مركبة | `/ar/admin/bikes/3888a2dd-ce95-4163-b0fe-942b4e43781d` | [24-bikes-detail.jpg](admin/desktop/24-bikes-detail.jpg) |
| 25 | إضافة مركبة | `/ar/admin/bikes/new` | [25-bikes-new.jpg](admin/desktop/25-bikes-new.jpg) |
| 26 | ملصقات المركبات | `/ar/admin/bikes/labels` | [26-bikes-labels.jpg](admin/desktop/26-bikes-labels.jpg) |
| 27 | أنواع المركبات | `/ar/admin/bike-types` | [27-bike-types.jpg](admin/desktop/27-bike-types.jpg) |
| 28 | الفروع | `/ar/admin/branches` | [28-branches.jpg](admin/desktop/28-branches.jpg) |
| 29 | تفاصيل فرع | `/ar/admin/branches/22222222-2222-4222-8222-222222222222` | [29-branches-detail.jpg](admin/desktop/29-branches-detail.jpg) |
| 30 | التسعير | `/ar/admin/pricing` | [30-pricing.jpg](admin/desktop/30-pricing.jpg) |
| 31 | الخصومات والأكواد | `/ar/admin/discounts` | [31-discounts.jpg](admin/desktop/31-discounts.jpg) |
| 32 | المتابعات | `/ar/admin/followups` | [32-followups.jpg](admin/desktop/32-followups.jpg) |
| 33 | المرتجعات | `/ar/admin/refunds` | [33-refunds.jpg](admin/desktop/33-refunds.jpg) |
| 34 | الورديات | `/ar/admin/shifts` | [34-shifts.jpg](admin/desktop/34-shifts.jpg) |
| 35 | النقل بين الفروع | `/ar/admin/transfers` | [35-transfers.jpg](admin/desktop/35-transfers.jpg) |
| 36 | التقارير | `/ar/admin/reports` | [36-reports.jpg](admin/desktop/36-reports.jpg) |
| 37 | المخزون وقطع الغيار | `/ar/admin/stock` | [37-stock.jpg](admin/desktop/37-stock.jpg) |
| 38 | تحويلات المخزون | `/ar/admin/stock/transfers` | [38-stock-transfers.jpg](admin/desktop/38-stock-transfers.jpg) |
| 39 | الجرد | `/ar/admin/counts` | [39-counts.jpg](admin/desktop/39-counts.jpg) |
| 40 | جلسة جرد | `/ar/admin/counts/5cf03ab6-a855-441c-bba4-3b1ae4c84cff` | [40-counts-detail.jpg](admin/desktop/40-counts-detail.jpg) |
| 41 | الصيانة | `/ar/admin/maintenance` | [41-maintenance.jpg](admin/desktop/41-maintenance.jpg) |
| 42 | أمر صيانة | `/ar/admin/maintenance/3ff88833-af6e-4a55-94d1-c3c005491a35` | [42-maintenance-detail.jpg](admin/desktop/42-maintenance-detail.jpg) |
| 43 | المشتريات | `/ar/admin/purchasing` | [43-purchasing.jpg](admin/desktop/43-purchasing.jpg) |
| 44 | أمر شراء | `/ar/admin/purchasing/2c5b46f6-3b87-4e91-ade9-be052d1f32dc` | [44-purchasing-detail.jpg](admin/desktop/44-purchasing-detail.jpg) |
| 45 | الموردون ومقارنة الأسعار | `/ar/admin/purchasing/suppliers` | [45-suppliers.jpg](admin/desktop/45-suppliers.jpg) |
| 46 | بيع المركبات المستعملة | `/ar/admin/sales` | [46-used-sales.jpg](admin/desktop/46-used-sales.jpg) |
| 47 | تقرير المخزون والصيانة | `/ar/admin/reports/inventory` | [47-report-inventory.jpg](admin/desktop/47-report-inventory.jpg) |
| 48 | الموارد البشرية | `/ar/admin/hr` | [48-hr.jpg](admin/desktop/48-hr.jpg) |
| 49 | الموظفون | `/ar/admin/hr/employees` | [49-hr-employees.jpg](admin/desktop/49-hr-employees.jpg) |
| 50 | ملف موظف | `/ar/admin/hr/employees/f24881ac-6a17-4864-9ac5-3360f09ade74` | [50-hr-employees-detail.jpg](admin/desktop/50-hr-employees-detail.jpg) |
| 51 | إضافة موظف | `/ar/admin/hr/employees/new` | [51-hr-employees-new.jpg](admin/desktop/51-hr-employees-new.jpg) |
| 52 | الحضور | `/ar/admin/hr/attendance` | [52-hr-attendance.jpg](admin/desktop/52-hr-attendance.jpg) |
| 53 | جدول المناوبات | `/ar/admin/hr/roster` | [53-hr-roster.jpg](admin/desktop/53-hr-roster.jpg) |
| 54 | الإجازات | `/ar/admin/hr/leave` | [54-hr-leave.jpg](admin/desktop/54-hr-leave.jpg) |
| 55 | الانضباط | `/ar/admin/hr/discipline` | [55-hr-discipline.jpg](admin/desktop/55-hr-discipline.jpg) |
| 56 | المهام | `/ar/admin/hr/tasks` | [56-hr-tasks.jpg](admin/desktop/56-hr-tasks.jpg) |
| 57 | الأهداف | `/ar/admin/hr/targets` | [57-hr-targets.jpg](admin/desktop/57-hr-targets.jpg) |
| 58 | مؤشرات الأداء | `/ar/admin/hr/kpi` | [58-hr-kpi.jpg](admin/desktop/58-hr-kpi.jpg) |
| 59 | الرواتب | `/ar/admin/hr/payroll` | [59-hr-payroll.jpg](admin/desktop/59-hr-payroll.jpg) |
| 60 | التعاميم | `/ar/admin/hr/circulars` | [60-hr-circulars.jpg](admin/desktop/60-hr-circulars.jpg) |
| 61 | إعدادات الموارد البشرية | `/ar/admin/hr/settings` | [61-hr-settings.jpg](admin/desktop/61-hr-settings.jpg) |
| 62 | المستخدمون | `/ar/admin/users` | [62-users.jpg](admin/desktop/62-users.jpg) |
| 63 | تفاصيل مستخدم | `/ar/admin/users/a0000000-0000-4000-8000-000000000003` | [63-users-detail.jpg](admin/desktop/63-users-detail.jpg) |
| 64 | الأدوار والصلاحيات | `/ar/admin/roles` | [64-roles.jpg](admin/desktop/64-roles.jpg) |
| 65 | تفاصيل دور | `/ar/admin/roles/f413ee62-e649-44fc-97b7-0fd54bdec494` | [65-roles-detail.jpg](admin/desktop/65-roles-detail.jpg) |
| 66 | سجل التدقيق | `/ar/admin/audit` | [66-audit.jpg](admin/desktop/66-audit.jpg) |
| 67 | الإعدادات | `/ar/admin/settings` | [67-settings.jpg](admin/desktop/67-settings.jpg) |
| 68 | الإعداد الأولي | `/ar/admin/setup` | [68-setup.jpg](admin/desktop/68-setup.jpg) |
| 69 | البحث | `/ar/admin/search` | [69-search.jpg](admin/desktop/69-search.jpg) |
| 70 | English (LTR) — Admin home | `/en/admin` | [70-en-home.jpg](admin/desktop/70-en-home.jpg) |

### iPad — `admin/ipad/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | الإدارة — الرئيسية (شبكة الأقسام) | `/ar/admin` | [01-home.jpg](admin/ipad/01-home.jpg) |
| 2 | قسم: الموارد البشرية | `/ar/admin/section/hr` | [02-section-hr.jpg](admin/ipad/02-section-hr.jpg) |
| 3 | قسم: الأصول والمخزون | `/ar/admin/section/assets` | [03-section-assets.jpg](admin/ipad/03-section-assets.jpg) |
| 4 | قسم: المشتريات | `/ar/admin/section/purchasing` | [04-section-purchasing.jpg](admin/ipad/04-section-purchasing.jpg) |
| 5 | الموظفون | `/ar/admin/hr/employees` | [05-hr-employees.jpg](admin/ipad/05-hr-employees.jpg) |
| 6 | English (LTR) — Admin home | `/en/admin` | [06-en-home.jpg](admin/ipad/06-en-home.jpg) |

### iPhone 13 — `admin/iphone/`

| # | الشاشة / Screen | Route | Image |
|---|---|---|---|
| 1 | الإدارة — الرئيسية (شبكة الأقسام) | `/ar/admin` | [01-home.jpg](admin/iphone/01-home.jpg) |
| 2 | قسم: الموارد البشرية | `/ar/admin/section/hr` | [02-section-hr.jpg](admin/iphone/02-section-hr.jpg) |
| 3 | قسم: المبيعات | `/ar/admin/section/sales` | [03-section-sales.jpg](admin/iphone/03-section-sales.jpg) |
| 4 | قسم: المالية والمحاسبة | `/ar/admin/section/finance` | [04-section-finance.jpg](admin/iphone/04-section-finance.jpg) |
| 5 | قسم: إدارة الفروع | `/ar/admin/section/branches` | [05-section-branches.jpg](admin/iphone/05-section-branches.jpg) |
| 6 | قسم: التأجير | `/ar/admin/section/rentals` | [06-section-rentals.jpg](admin/iphone/06-section-rentals.jpg) |
| 7 | قسم: الأصول والمخزون | `/ar/admin/section/assets` | [07-section-assets.jpg](admin/iphone/07-section-assets.jpg) |
| 8 | قسم: الصيانة | `/ar/admin/section/maintenance` | [08-section-maintenance.jpg](admin/iphone/08-section-maintenance.jpg) |
| 9 | قسم: إدارة العملاء | `/ar/admin/section/customers` | [09-section-customers.jpg](admin/iphone/09-section-customers.jpg) |
| 10 | قسم: التسويق والعروض | `/ar/admin/section/marketing` | [10-section-marketing.jpg](admin/iphone/10-section-marketing.jpg) |
| 11 | قسم: المراقبة الذكية | `/ar/admin/section/monitoring` | [11-section-monitoring.jpg](admin/iphone/11-section-monitoring.jpg) |
| 12 | قسم: التقارير | `/ar/admin/section/reports` | [12-section-reports.jpg](admin/iphone/12-section-reports.jpg) |
| 13 | قسم: المهام والمتابعة | `/ar/admin/section/tasks` | [13-section-tasks.jpg](admin/iphone/13-section-tasks.jpg) |
| 14 | قسم: المشتريات | `/ar/admin/section/purchasing` | [14-section-purchasing.jpg](admin/iphone/14-section-purchasing.jpg) |
| 15 | قسم: المستخدمون والصلاحيات | `/ar/admin/section/users` | [15-section-users.jpg](admin/iphone/15-section-users.jpg) |
| 16 | قسم: الإعدادات | `/ar/admin/section/settings` | [16-section-settings.jpg](admin/iphone/16-section-settings.jpg) |
| 17 | نظرة عامة | `/ar/admin/overview` | [17-overview.jpg](admin/iphone/17-overview.jpg) |
| 18 | صندوق المهام | `/ar/admin/inbox` | [18-inbox.jpg](admin/iphone/18-inbox.jpg) |
| 19 | التأجيرات | `/ar/admin/rentals` | [19-rentals.jpg](admin/iphone/19-rentals.jpg) |
| 20 | العقود | `/ar/admin/contracts` | [20-contracts.jpg](admin/iphone/20-contracts.jpg) |
| 21 | العملاء | `/ar/admin/customers` | [21-customers.jpg](admin/iphone/21-customers.jpg) |
| 22 | ملف عميل | `/ar/admin/customers/0be1edce-a8f2-49b8-987f-11127a41bcfb` | [22-customers-detail.jpg](admin/iphone/22-customers-detail.jpg) |
| 23 | المركبات | `/ar/admin/bikes` | [23-bikes.jpg](admin/iphone/23-bikes.jpg) |
| 24 | تفاصيل مركبة | `/ar/admin/bikes/3888a2dd-ce95-4163-b0fe-942b4e43781d` | [24-bikes-detail.jpg](admin/iphone/24-bikes-detail.jpg) |
| 25 | إضافة مركبة | `/ar/admin/bikes/new` | [25-bikes-new.jpg](admin/iphone/25-bikes-new.jpg) |
| 26 | ملصقات المركبات | `/ar/admin/bikes/labels` | [26-bikes-labels.jpg](admin/iphone/26-bikes-labels.jpg) |
| 27 | أنواع المركبات | `/ar/admin/bike-types` | [27-bike-types.jpg](admin/iphone/27-bike-types.jpg) |
| 28 | الفروع | `/ar/admin/branches` | [28-branches.jpg](admin/iphone/28-branches.jpg) |
| 29 | تفاصيل فرع | `/ar/admin/branches/22222222-2222-4222-8222-222222222222` | [29-branches-detail.jpg](admin/iphone/29-branches-detail.jpg) |
| 30 | التسعير | `/ar/admin/pricing` | [30-pricing.jpg](admin/iphone/30-pricing.jpg) |
| 31 | الخصومات والأكواد | `/ar/admin/discounts` | [31-discounts.jpg](admin/iphone/31-discounts.jpg) |
| 32 | المتابعات | `/ar/admin/followups` | [32-followups.jpg](admin/iphone/32-followups.jpg) |
| 33 | المرتجعات | `/ar/admin/refunds` | [33-refunds.jpg](admin/iphone/33-refunds.jpg) |
| 34 | الورديات | `/ar/admin/shifts` | [34-shifts.jpg](admin/iphone/34-shifts.jpg) |
| 35 | النقل بين الفروع | `/ar/admin/transfers` | [35-transfers.jpg](admin/iphone/35-transfers.jpg) |
| 36 | التقارير | `/ar/admin/reports` | [36-reports.jpg](admin/iphone/36-reports.jpg) |
| 37 | المخزون وقطع الغيار | `/ar/admin/stock` | [37-stock.jpg](admin/iphone/37-stock.jpg) |
| 38 | تحويلات المخزون | `/ar/admin/stock/transfers` | [38-stock-transfers.jpg](admin/iphone/38-stock-transfers.jpg) |
| 39 | الجرد | `/ar/admin/counts` | [39-counts.jpg](admin/iphone/39-counts.jpg) |
| 40 | جلسة جرد | `/ar/admin/counts/5cf03ab6-a855-441c-bba4-3b1ae4c84cff` | [40-counts-detail.jpg](admin/iphone/40-counts-detail.jpg) |
| 41 | الصيانة | `/ar/admin/maintenance` | [41-maintenance.jpg](admin/iphone/41-maintenance.jpg) |
| 42 | أمر صيانة | `/ar/admin/maintenance/3ff88833-af6e-4a55-94d1-c3c005491a35` | [42-maintenance-detail.jpg](admin/iphone/42-maintenance-detail.jpg) |
| 43 | المشتريات | `/ar/admin/purchasing` | [43-purchasing.jpg](admin/iphone/43-purchasing.jpg) |
| 44 | أمر شراء | `/ar/admin/purchasing/2c5b46f6-3b87-4e91-ade9-be052d1f32dc` | [44-purchasing-detail.jpg](admin/iphone/44-purchasing-detail.jpg) |
| 45 | الموردون ومقارنة الأسعار | `/ar/admin/purchasing/suppliers` | [45-suppliers.jpg](admin/iphone/45-suppliers.jpg) |
| 46 | بيع المركبات المستعملة | `/ar/admin/sales` | [46-used-sales.jpg](admin/iphone/46-used-sales.jpg) |
| 47 | تقرير المخزون والصيانة | `/ar/admin/reports/inventory` | [47-report-inventory.jpg](admin/iphone/47-report-inventory.jpg) |
| 48 | الموارد البشرية | `/ar/admin/hr` | [48-hr.jpg](admin/iphone/48-hr.jpg) |
| 49 | الموظفون | `/ar/admin/hr/employees` | [49-hr-employees.jpg](admin/iphone/49-hr-employees.jpg) |
| 50 | ملف موظف | `/ar/admin/hr/employees/f24881ac-6a17-4864-9ac5-3360f09ade74` | [50-hr-employees-detail.jpg](admin/iphone/50-hr-employees-detail.jpg) |
| 51 | إضافة موظف | `/ar/admin/hr/employees/new` | [51-hr-employees-new.jpg](admin/iphone/51-hr-employees-new.jpg) |
| 52 | الحضور | `/ar/admin/hr/attendance` | [52-hr-attendance.jpg](admin/iphone/52-hr-attendance.jpg) |
| 53 | جدول المناوبات | `/ar/admin/hr/roster` | [53-hr-roster.jpg](admin/iphone/53-hr-roster.jpg) |
| 54 | الإجازات | `/ar/admin/hr/leave` | [54-hr-leave.jpg](admin/iphone/54-hr-leave.jpg) |
| 55 | الانضباط | `/ar/admin/hr/discipline` | [55-hr-discipline.jpg](admin/iphone/55-hr-discipline.jpg) |
| 56 | المهام | `/ar/admin/hr/tasks` | [56-hr-tasks.jpg](admin/iphone/56-hr-tasks.jpg) |
| 57 | الأهداف | `/ar/admin/hr/targets` | [57-hr-targets.jpg](admin/iphone/57-hr-targets.jpg) |
| 58 | مؤشرات الأداء | `/ar/admin/hr/kpi` | [58-hr-kpi.jpg](admin/iphone/58-hr-kpi.jpg) |
| 59 | الرواتب | `/ar/admin/hr/payroll` | [59-hr-payroll.jpg](admin/iphone/59-hr-payroll.jpg) |
| 60 | التعاميم | `/ar/admin/hr/circulars` | [60-hr-circulars.jpg](admin/iphone/60-hr-circulars.jpg) |
| 61 | إعدادات الموارد البشرية | `/ar/admin/hr/settings` | [61-hr-settings.jpg](admin/iphone/61-hr-settings.jpg) |
| 62 | المستخدمون | `/ar/admin/users` | [62-users.jpg](admin/iphone/62-users.jpg) |
| 63 | تفاصيل مستخدم | `/ar/admin/users/a0000000-0000-4000-8000-000000000003` | [63-users-detail.jpg](admin/iphone/63-users-detail.jpg) |
| 64 | الأدوار والصلاحيات | `/ar/admin/roles` | [64-roles.jpg](admin/iphone/64-roles.jpg) |
| 65 | تفاصيل دور | `/ar/admin/roles/f413ee62-e649-44fc-97b7-0fd54bdec494` | [65-roles-detail.jpg](admin/iphone/65-roles-detail.jpg) |
| 66 | سجل التدقيق | `/ar/admin/audit` | [66-audit.jpg](admin/iphone/66-audit.jpg) |
| 67 | الإعدادات | `/ar/admin/settings` | [67-settings.jpg](admin/iphone/67-settings.jpg) |
| 68 | الإعداد الأولي | `/ar/admin/setup` | [68-setup.jpg](admin/iphone/68-setup.jpg) |
| 69 | البحث | `/ar/admin/search` | [69-search.jpg](admin/iphone/69-search.jpg) |
| 70 | English (LTR) — Admin home | `/en/admin` | [70-en-home.jpg](admin/iphone/70-en-home.jpg) |
