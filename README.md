# Islamic Daily Drive — Website

Qur'an, duas, Selar shop, Android app and customer-service bot with WhatsApp escalation.

**Live website:** https://islamic-daily-drive.islamicdailydrive.workers.dev/

## Features

- Full Qur'an (all 114 surahs) with transliteration, English, Yoruba & Hausa
- Daily duas, adhkar / dhikr, authentic Hadith and daily reminders
- Prayer times with live countdown, Hijri calendar, Qibla direction
- 99 Names of Allah, Zakat calculator, Ramadan, Ruqyah session
- Marriage & Family, Islamic teachings, Children's Corner
- Selar ebook shop with free samples
- Free Android app
- Customer-service bot (Help & Order) with WhatsApp escalation: https://wa.me/2348107342174

## Shop & App

- Selar shop — free samples and ebooks are linked from the Shop section of the live website:
  - Free 3-Day Dua Sample: https://selar.com/7q0t6s
  - Free Ramadan Sample: https://selar.com/dsi007ue46
  - Full shop (15 ebooks): via the live website Shop section
- Android app: https://islamic-daily-drive.islamicdailydrive.workers.dev/ (Download App / App section)
  - Direct APK: https://islamic-daily-drive.islamicdailydrive.workers.dev/islamic-daily-drive.apk

## Tech

- Single-file website: `index.html` in the repository root
- Hosted on Cloudflare Workers: https://islamic-daily-drive.islamicdailydrive.workers.dev/
- Qur'an text & translations are built into the page

## Admin / Cloudflare note

- The live site is deployed on Cloudflare Workers (workers.dev URL above).
- Admin access is handled inside the live website (Admin section) — no admin credentials are stored in this repository.
- To update the site, replace `index.html` in this repo and redeploy it to Cloudflare Workers, or edit the Worker directly in the Cloudflare dashboard.

## Credit

Built by Abubakar Muhammad Basheer, Founder & Developer, POYMTECHSolution.
