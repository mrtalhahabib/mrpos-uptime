# MrPOS Uptime Monitor

Har 15 minute ye GitHub Action check karta hai (3 tries per URL, false-alarm protection):

- https://mrpos.live/ (website)
- https://mrpos.live/blog/ (blog)
- https://app.mrpos.live/ (ERP app)

**Down ho to** is repo mein issue khulti hai (`🚨 Uptime ALERT — site down`) → GitHub aap ko email bhejta hai.
**Recover hone pe** issue pe "RECOVERED" comment + auto-close.

Badge: ![Uptime](https://github.com/mrtalhahabib/mrpos-uptime/actions/workflows/uptime.yml/badge.svg)

> Note: 60-din inactivity pe GitHub schedule disable kar deta hai — workflow khud har mahine 1 tareekh ko keepalive commit karta hai.
