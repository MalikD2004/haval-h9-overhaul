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

## Which files to download

- **Your car already has the overhaul:** nothing. The car finds and downloads updates by itself.
- **Your car still has the factory software:** the USB file of release **OH64**, steps below.
- The release named `packages` holds the parts that cars download by themselves. Do not download
  anything from it by hand.

## First install (factory software, USB)

The first install erases all settings, data and installed apps.

1. Download `HAVAL_H9_OH64_USB.zip` from release OH64.
2. Unzip it and copy everything inside to an empty FAT32 USB stick, so that the `HUTUpdate` folder is
   at the top.
3. Read the warning file on the stick first.
4. With the car running, plug in the stick, open EngMode, then System update, and start the update.
5. Do not switch off the car or remove the stick until the screen restarts by itself.

After that, newer versions arrive over the internet.

## Update without internet (overhaul already installed)

1. Download `OH64-soc_update.zip` and `manifest.json` from release OH64.
2. On a FAT32 USB stick, make a folder named `HAVAL_UPDATE` and put both files in it.
3. Park the car and keep the engine running.
4. Plug in the stick, open Settings, then "Software update", then "Install from USB".
5. When it says the update is ready, press "Restart now".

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

## أي ملف تنزّل؟

- **سيارتك عليها البرنامج المعدّل:** لا شيء. تبحث السيارة عن التحديثات وتنزّلها بنفسها.
- **سيارتك ما زالت ببرنامج المصنع:** ملف USB من الإصدار **OH64**، والخطوات أدناه.
- الإصدار المسمّى `packages` يحتوي على الأجزاء التي تنزّلها السيارات بنفسها. لا تنزّل منه شيئاً يدوياً.

## التثبيت الأول (برنامج المصنع، عبر USB)

التثبيت الأول يمسح جميع الإعدادات والبيانات والتطبيقات المثبّتة.

1. نزّل الملف `HAVAL_H9_OH64_USB.zip` من الإصدار OH64.
2. فكّ ضغطه وانسخ كل ما فيه إلى ذاكرة USB فارغة بنظام FAT32، بحيث يكون مجلد `HUTUpdate` في أعلاها.
3. اقرأ أولاً ملف التحذير الموجود في الذاكرة.
4. والسيارة تعمل، صِل الذاكرة وافتح EngMode ثم «تحديث النظام» (System update) وابدأ التحديث.
5. لا تُطفئ السيارة ولا تنزع الذاكرة حتى تُعيد الشاشة تشغيل نفسها.

بعد ذلك تصل الإصدارات الأحدث عبر الإنترنت.

## التحديث بدون إنترنت (البرنامج المعدّل مثبّت من قبل)

1. نزّل الملفين `OH64-soc_update.zip` و`manifest.json` من الإصدار OH64.
2. على ذاكرة USB بنظام FAT32، أنشئ مجلداً باسم `HAVAL_UPDATE` وضع فيه الملفين.
3. أوقف السيارة واترك المحرك يعمل.
4. صِل الذاكرة، وافتح الإعدادات، ثم "تحديث البرنامج"، ثم "التثبيت من USB".
5. عندما يظهر أن التحديث جاهز، اضغط "إعادة التشغيل الآن".

## بدون ضمان

هذا مشروع شخصي، وليس من منتجات جريت وول موتور ولا الشركة المصنّعة لوحدة الرأس. استخدامه على مسؤوليتك.
المؤلف غير مسؤول عن أي ضرر للسيارة أو فقدان للبيانات. قد يُلغي ذلك ضمان الوكيل لوحدة الرأس.
