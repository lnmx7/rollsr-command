# Remove All Roles Command — Strip a Member's Roles

> A ready /rollsr slash command: removes all of a member's roles in one go after a confirmation button, skips @everyone, bot roles and roles above yours or the bot's, with role-hierarchy checks, and shows the removed role names so you can restore them if needed.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/rollsr-command)

**Language:** JavaScript  
`Discord` `discord.js` `Slash Commands` `Roles` `Moderation` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `rollsr.js` file inside the `commands` folder of your bot project (works with the command handler on this site)
2. Give the bot the Manage Roles permission, and make sure its role is above the roles being removed
3. Start it with the {{Run command}} then use `/rollsr user:@member` and press «Confirm»

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `rollsr.js` داخل مجلد `commands` في مشروع البوت (يعمل مع هاندلر الأوامر الموجود في الموقع)
2. أعطِ البوت صلاحية Manage Roles، وتأكد إن رتبته أعلى من الرتب اللي بتنمسح
3. شغّل المشروع عن طريق {{أمر التشغيل}} ثم استخدم `/rollsr user:@عضو` واضغط «تأكيد المسح»

## 💻 Code

See [`rollsr.js`](rollsr.js).

## 📝 بالعربي

**كود أمر مسح رتب العضو**

أمر سلاش /rollsr جاهز: يمسح كل رتب عضو بضغطة بعد زر تأكيد، ويتجاهل @everyone ورتب البوتات والرتب اللي أعلى من رتبتك أو رتبة البوت، مع فحص الرتب، ويعرض أسماء الرتب الممسوحة عشان تقدر ترجعها لو غلطت.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/rollsr-command/releases)
