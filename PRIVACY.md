# سياسة الخصوصية — Pizza POS

آخر تحديث: 13 كانون الأول 2026

**Pizza POS** برنامج كاشير لمحلات البيتزا، بيشتغل على كمبيوتر المحل. كل بيانات المحل (المنيو، الطلبات، التقارير، الإعدادات،
وأسماء وأرقام الزباين إذا انسجّلت للتوصيل أو الولاء) محفوظة على هاد الكمبيوتر.

## النسخ الاحتياطي على Google Drive (اختياري)

- إذا صاحب المحل ربط حساب جوجل تبعه، البرنامج بيرفع نسخة احتياطية من بيانات المحل على **Google Drive تبع نفس الحساب**،
  بمجلد اسمه **"Pizza POS Backup"**.
- البرنامج بيطلب إذن واحد بس: `drive.file`. هاد الإذن بيوصل **للملفات اللي هو عملها**، وما بيشوف ولا بيعدّل أي ملف ثاني
  بالـ Drive.
- البرنامج بيقرأ إيميل الحساب من Drive عشان يعرض بالإعدادات أي حساب مربوط ("مربوط بـ …"). الإيميل ما بيستعمل لإشي ثاني.
- البرنامج بيرفع النسخ، وبيمسح النسخ القديمة اللي هو عملها (بيضل آخر 10، ونسخة من كل يوم لآخر 30 يوم)، وبينزّل نسخة لما صاحب
  المحل يطلب استرجاع.
- إذن الدخول بينحفظ مشفّر على كمبيوتر المحل بس.
- البرنامج **ما بيبعث أي بيانات لنا ولا لأي حدا ثاني**، وما في سيرفر خاص فينا بيستلم إشي. البيانات بتروح بس بين كمبيوتر المحل
  وGoogle Drive تبع صاحب المحل.
- استعمال البرنامج للمعلومات اللي بيستلمها من Google APIs ملتزم بـ
  [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)، ومن ضمنها شروط
  Limited Use.
- صاحب المحل بيقدر يفك الربط من إعدادات البرنامج، أو يلغي الإذن من https://myaccount.google.com/permissions، ويمسح النسخ من
  Drive متى بده.

## تواصل

للأسئلة: افتح Issue على https://github.com/AbuDergham/pizza-pos-releases/issues

---

# Privacy Policy — Pizza POS

Last updated: December 13, 2026

**Pizza POS** is a point-of-sale app for pizza shops that runs on the shop's own computer. All shop data (menu, orders,
reports, settings, and customer names and phone numbers when recorded for delivery or loyalty) is stored on that computer.

## Google Drive backup (optional)

- If the shop owner connects their Google account, the app uploads a backup of the shop's data to **that same account's
  Google Drive**, in a folder named **"Pizza POS Backup"**.
- The app requests a single scope, `drive.file`: it can access **only the files it created**, and cannot see or change
  any other file in the Drive.
- The app reads the account's email address from Drive to show in the settings which account is connected. The email
  address is not used for anything else.
- The app uploads backups, deletes older backups it created (keeping the newest 10 and one per day for the last 30 days),
  and downloads a backup when the owner asks to restore one.
- The sign-in token is stored encrypted on the shop's computer only.
- The app **does not send any data to us or to anyone else**; there is no server of ours that receives anything. Data only
  travels between the shop's computer and the owner's own Google Drive.
- The app's use of information received from Google APIs adheres to the
  [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the
  Limited Use requirements.
- The owner can disconnect from the app's settings, revoke access at https://myaccount.google.com/permissions, and delete
  the backups from Drive at any time.

## Contact

Questions: open an issue at https://github.com/AbuDergham/pizza-pos-releases/issues
