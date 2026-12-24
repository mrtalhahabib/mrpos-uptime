# MrPOS Uptime Monitor

Har 15 minute ye GitHub Action check karta hai (3 tries per URL, false-alarm protection):

- https://mrpos.live/ (website)
- https://mrpos.live/blog/ (blog)
- https://app.mrpos.live/ (ERP app)

**Down ho to** is repo mein issue khulti hai (`🚨 Uptime ALERT — site down`) → GitHub aap ko email bhejta hai.
**Recover hone pe** issue pe "RECOVERED" comment + auto-close.

Badge: ![Uptime](https://github.com/mrtalhahabib/mrpos-uptime/actions/workflows/uptime.yml/badge.svg)

> Note: 60-din inactivity pe GitHub schedule disable kar deta hai — workflow khud har mahine 1 tareekh ko keepalive commit karta hai.

## GitHub storage usool (Sir, 2026-12-24)
- GitHub par sirf code rakho. Bari files (video, bari tasveerein, APK/installer, backup, export) GitHub par nahi, Bunny par rakho, repo mein sirf link ya note.
- Database, logs aur cache repo mein kabhi commit nahi karo. Ye `.gitignore` mein band hain, inhein hata kar commit mat karo.
- Test/build files (Actions artifacts, test build) ki muddat chhoti rakho, 7 din. Purani test build delete karne se pehle Sir ki ijazat lo.
- Koi bhi file, release ya purani history delete karna ho to pehle Sir ko list dikhao, ijazat ke baghair delete nahi. Backup repos kabhi delete nahi.
- Har chhoti tabdeeli par ye handover/worklog update karo: kya ho gaya, kya chal raha hai, agla qadam kya hai.
