# Ustoz AI — GitHub orqali APK yaratish qo'llanmasi

Ushbu arxiv ichida **Ustoz AI** ilovasini hech qanday og'ir dasturlarsiz (Android Studio o'rnatmasdan) to'g'ridan-to'g'ri **GitHub** orqali tayyor `.apk` faylga aylantirish uchun barcha kerakli fayllar jamlangan.

## Arxiv tarkibi
- `www/index.html` — TalkBack bilan to'liq mos, kamerani boshqaruvchi va AI serverga ulanuvchi asosiy ilova kodi.
- `package.json` va `capacitor.config.json` — Veb-ilovani Android APK ga o'giruvchi Capacitor sozlamalari.
- `.github/workflows/build-apk.yml` — GitHub Actions avtomatik APK yig'ish skripti (Kamera va Internet ruxsatlarini ham o'zi qo'shadi).

## GitHub orqali APK olish bosqichlari (3 daqiqa)

1. **GitHub'da yangi repozitoriy oching:**
   - [github.com](https://github.com) saytiga kiring va **New repository** tugmasini bosing.
   - Nomiga `ustoz-ai` deb yozing va **Create repository** tugmasini bosing.

2. **Fayllarni yuklang:**
   - Ushbu `.zip` arxivni kompyuteringizda oching (extract qiling).
   - GitHub sahifasida **uploading an existing file** havolasini bosing.
   - Ochilgan papka ichidagi **barcha fayl va papkalarni** (`.github`, `www`, `package.json`, `capacitor.config.json`, `README.md`) birgalikda sudrab tashlang va **Commit changes** tugmasini bosing.
   *(Eslatma: `.github` yashirin papka bo'lishi mumkin, uni ham qo'shib yuklashni unutmang).*

3. **Tayyor APK faylini yuklab oling:**
   - GitHub repozitoriy tepasidagi **Actions** bo'limiga o'ting.
   - **Build Android APK** jarayoni yashil belgi (✅) bilan tugashini kuting (taxminan 2-3 daqiqa).
   - Jarayon ustiga bosing va eng pastdagi **Artifacts** bo'limidan **`Ustoz-AI-Android-APK`** faylini yuklab oling.
   - Yuklangan arxiv ichidagi `app-debug.apk` faylini telefonga o'tkazib o'rnating.
