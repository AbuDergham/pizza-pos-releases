# سياسة الخصوصية — Pizza POS

**Pizza POS** برنامج كاشير لمحلات البيتزا، بيشتغل على كمبيوتر المحل. كل بيانات المحل (الطلبات، التقارير، الإعدادات) محفوظة على
هاد الكمبيوتر.

## النسخ الاحتياطي على Google Drive (اختياري)

- إذا صاحب المحل ربط حساب جوجل تبعه، البرنامج بيرفع نسخة احتياطية من بيانات المحل على **Google Drive تبع نفس الحساب**.
- البرنامج بيطلب إذن `drive.file` بس: بيوصل **للملفات اللي هو عملها**، وما بيشوف ولا بيعدّل أي ملف ثاني بالـ Drive.
- إذن الدخول بينحفظ مشفّر على كمبيوتر المحل بس.
- البرنامج **ما بيبعث أي بيانات لنا ولا لأي حدا ثاني**، وما في سيرفر خاص فينا بيستلم إشي.
- صاحب المحل بيقدر يفك الربط من إعدادات البرنامج، أو يلغي الإذن من https://myaccount.google.com/permissions، ويمسح النسخ من
  Drive متى بده.

## تواصل

للأسئلة: افتح Issue على https://github.com/AbuDergham/pizza-pos-releases/issues

---

# Privacy Policy — Pizza POS

**Pizza POS** is a point-of-sale app for pizza shops that runs on the shop's own computer. All shop data (orders, reports,
settings) is stored on that computer.

## Google Drive backup (optional)

- If the shop owner connects their Google account, the app uploads a backup of the shop's data to **that same account's
  Google Drive**.
- The app requests only the `drive.file` scope: it can access **only the files it created**, and cannot see or change any
  other file in the Drive.
- The sign-in token is stored encrypted on the shop's computer only.
- The app **does not send any data to us or to anyone else**; there is no server of ours that receives anything.
- The owner can disconnect from the app's settings, revoke access at https://myaccount.google.com/permissions, and delete
  the backups from Drive at any time.

## Contact

Questions: open an issue at https://github.com/AbuDergham/pizza-pos-releases/issues
