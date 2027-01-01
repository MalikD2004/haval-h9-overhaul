# HAVAL H9 head unit: overhaul firmware updates

Release files for an unofficial firmware overhaul of the HAVAL H9 head unit (GCC market, Android 8.1).
This repository holds the update files that the car downloads. The only source code here is that of
the Android Auto app, a modified version of Open Headunit (AGPLv3): it is attached to the release as
`HAVAL_H9_OHn_AndroidAuto_source.zip`. You do not need it to install an update.

- Every release is checked on a computer before it is published. Not every release has been tested in
  a car first.
- The car checks this page for updates by itself, through the "Software update" screen.
- The update installs in the background while you drive. The car switches to it only after you
  press "Restart now" while parked. If the new version does not start correctly twice, the car
  goes back to the version that worked.
- "Previous version" on the update screen goes back to the version you had before.

## First install (USB)

Over-the-air updates work only after the overhaul firmware is on the car once. To put it on the
first time:

1. Download the newest release's `OHn-soc_update.zip` and `manifest.json` from the Releases page.
2. On a FAT32 USB stick, make a folder named `HAVAL_UPDATE` and put both files in it.
3. Park the car and keep the engine running.
4. Plug in the stick, open Settings, then "Software update", then "Install from USB".
5. When it says the update is ready, press "Restart now".

If your car still runs the stock firmware, use the full USB package from the author instead. Do not
turn the car off during a stock USB update.

## No warranty

This is a personal project, not a product of Great Wall Motor or of the head unit maker. You use it
at your own risk. The author is not responsible for any damage to your car or loss of data. It may
cancel your dealer warranty for the head unit.

---

# وحدة رأس هافال H9: تحديثات البرنامج المعدّل

ملفات الإصدارات لبرنامج معدّل وغير رسمي لوحدة الرأس في هافال H9 (السوق الخليجي، أندرويد 8.1).
يحتوي هذا المستودع على ملفات التحديث التي تنزّلها السيارة. الشيفرة المصدرية الوحيدة هنا هي لتطبيق
Android Auto، وهو نسخة معدّلة من Open Headunit (برخصة AGPLv3)، وتجدها مرفقة بالإصدار باسم
`HAVAL_H9_OHn_AndroidAuto_source.zip`. لا تحتاج إليها لتثبيت التحديث.

- يُفحص كل إصدار على الكمبيوتر قبل نشره، لكن ليس كل إصدار مجرَّباً في سيارة قبل النشر.
- تبحث السيارة عن التحديثات بنفسها من شاشة "تحديث البرنامج".
- يُثبَّت التحديث في الخلفية أثناء القيادة. لا تنتقل السيارة إليه إلا بعد الضغط على "إعادة التشغيل الآن"
  والسيارة متوقفة. إذا لم يبدأ الإصدار الجديد بشكل صحيح مرتين، تعود السيارة إلى الإصدار الذي كان يعمل.
- زر "الإصدار السابق" في شاشة التحديث يعيدك إلى الإصدار الذي كان لديك من قبل.

## التثبيت الأول (USB)

تعمل التحديثات عبر الإنترنت فقط بعد تثبيت البرنامج المعدّل على السيارة مرة واحدة. للتثبيت أول مرة:

1. نزّل الملفين `OHn-soc_update.zip` و`manifest.json` من أحدث إصدار في صفحة الإصدارات.
2. على ذاكرة USB بنظام FAT32، أنشئ مجلداً باسم `HAVAL_UPDATE` وضع فيه الملفين.
3. أوقف السيارة واترك المحرك يعمل.
4. صِل الذاكرة، وافتح الإعدادات، ثم "تحديث البرنامج"، ثم "التثبيت من USB".
5. عندما يظهر أن التحديث جاهز، اضغط "إعادة التشغيل الآن".

إذا كانت سيارتك ما زالت تعمل بالبرنامج الأصلي، فاستخدم حزمة USB الكاملة من المؤلف بدلاً من ذلك. لا تطفئ
السيارة أثناء تحديث USB الأصلي.

## بدون ضمان

هذا مشروع شخصي، وليس من منتجات جريت وول موتور ولا الشركة المصنّعة لوحدة الرأس. استخدامه على مسؤوليتك.
المؤلف غير مسؤول عن أي ضرر للسيارة أو فقدان للبيانات. قد يُلغي ذلك ضمان الوكيل لوحدة الرأس.
