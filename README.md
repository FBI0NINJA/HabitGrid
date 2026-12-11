# HabitGrid

**A monthly habit grid you tap to fill. Web app (PWA) that works offline and keeps everything on your device.**
إنشاء أحمد سيد

<p align="center">
  <img src="docs/screenshot-phone.png" width="260" alt="Phone">
  <img src="docs/screenshot-desktop.png" width="560" alt="Desktop">
</p>

## What it does
- One grid for the whole month: your habits down the side, the days across the top, one square per day.
- Tap a square to mark the day, tap it again to clear it. With a mouse you can drag across several days to mark a run at once.
- Each habit keeps its own color, and the number next to the name is your current streak in days.
- **Add, rename, recolor and delete** habits. Tap a habit name to open the editor. No limits on how many you add.
- Move between months with the arrows, and tap the month name to jump back to today.
- The top bar shows how much of today is done, and for past months how much of the month you completed.
- English and Arabic (right to left), dark and light.
- **Backup** saves your whole grid to a JSON file, and **Restore** loads it back on any device.
- No account, no ads, no tracking. Nothing leaves the device.

## Open it
- **Online:** https://fbi0ninja.github.io/HabitGrid/
- On an iPhone, open it in Safari, tap Share, then **Add to Home Screen**. On Android, use the browser menu, **Install app**.
- After the first visit it works with no internet.
- Or download `HabitGrid.zip` from the [Releases](../../releases) page and host the files anywhere.

This is a web app. It is not a native iPhone app and it is not in the App Store.

## What was tested
- A scripted check in desktop Chrome, on the real page served over http: starting from the ready-made habit list, tapping a square on and off, dragging with the mouse across three days, adding a habit with a chosen color, renaming it, deleting it, moving to the next and previous month, the streak number after three marked days, switching to English and back, switching theme, and the data surviving in local storage.
- The backup button was clicked and its JSON was parsed and checked (app name, five habits). A JSON file was loaded through the restore input and replaced the grid.
- The service worker registers and the page was loaded from the local server.
- Screenshots above come from Chrome at phone and desktop size.

**Not tested:** on a real iPhone, in Safari, or as an installed app on any phone. Taps and drags were simulated events in Chrome, not real fingers on a touchscreen, so the feel of marking on a phone was not checked. The backup download was checked in Chrome only, not on iOS where the file goes to Files.

---

## بالعربي
**شبكة عاداتك الشهرية: مربع لكل يوم، تلمسه فيتعلّم. تطبيق ويب يعمل بدون إنترنت ويحفظ كل شيء على جهازك.**
إنشاء أحمد سيد

<p align="center">
  <img src="docs/screenshot-sheet.png" width="250" alt="تعديل عادة">
</p>

- شبكة واحدة للشهر كله: عاداتك في العمود، والأيام في الأعلى، ومربع واحد لكل يوم.
- اضغط المربع لتحديد اليوم، واضغطه مرة أخرى لإلغائه. وبالماوس يمكنك السحب لتحديد عدة أيام متتالية معًا.
- كل عادة بلونها، والرقم بجانب الاسم هو عدد الأيام المتتالية التي أنجزتها.
- إضافة عادة وتعديل اسمها ولونها وحذفها: اضغط على اسم العادة.
- تنقّل بين الشهور بالأسهم، واضغط اسم الشهر للعودة إلى اليوم.
- الشريط العلوي يعرض ما أنجزته اليوم، وللشهور السابقة نسبة إنجاز الشهر.
- عربي وإنجليزي، ونهاري وليلي.
- زر "نسخ احتياطي" يحفظ الشبكة في ملف JSON، و"استعادة" يرجعها على أي جهاز.
- بدون حساب وبدون إعلانات ولا يخرج شيء من جهازك.

**الفتح:** https://fbi0ninja.github.io/HabitGrid/ وعلى الآيفون من سفاري اختر مشاركة ثم إضافة إلى الشاشة الرئيسية. هذا تطبيق ويب وليس تطبيق آيفون أصلي.

**الاختبار:** فحص آلي في متصفح كروم على الكمبيوتر: التحديد والإلغاء، السحب بالماوس، إضافة عادة وتعديلها وحذفها، التنقل بين الشهور، عدد الأيام المتتالية، تبديل اللغة والوضع الليلي، وبقاء البيانات بعد إعادة التحميل، وتصدير النسخة الاحتياطية واستعادتها. لم يُجرَّب على آيفون حقيقي أو سفاري، ولا باللمس على هاتف فعلي.

## License
MIT
