# ZeroTV IPTV Video Player — Android loyiha

## Joriy versiya
- Jetpack Compose asosidagi Dark Premium interfeys.
- Sana va vaqt.
- M3U/M3U8 URL playlist yuklash, kanallarni o‘chirish.
- Qo‘shilgan kanallar telefon ichida saqlanadi (ilova qayta ochilganda qoladi).
- Android fayl tanlagichi orqali telefon videosini ochish.
- Media3/ExoPlayer orqali video ijro.
- Tashqi SRT subtitr faylini tanlab ijroga ulash.
- Toshkent uchun Open-Meteo orqali 7 kunlik ob-havo prognozi.
- YouTube tugmasi rasmiy YouTube ilovasi yoki brauzerini ochadi.
- O‘zbekcha, ruscha va inglizcha subtitr tili hamda onlayn/offline rejim sozlamalari interfeysi.

## Hali ulanmagan funksiyalar
1. Nutqni avtomatik matnga aylantirish (ASR) va subtitrlarni avtomatik tarjima qilish. Buning uchun alohida AI server/API yoki qurilmaga yuklanadigan katta offline model kerak. Hozirgi sozlama tanlovi tarjimani o‘zi bajarmaydi.
2. YouTube ichki playeri: hozircha tashqi rasmiy YouTube ilovasi/brauzeriga yo‘naltiradi.
3. EPG/TV dasturlari, playlist guruhlarini boshqarish va catch-up.
4. Release imzolash va haqiqiy Android qurilmalarda to‘liq test.

## Build talablari
- JDK 17
- Android SDK 35
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21

Android Studio orqali loyihani ochib Gradle Sync qiling, so‘ng `assembleDebug` vazifasini bajaring.

**Eslatma:** Bu Android manba loyihasi. Ushbu muhitda Android SDK/Gradle build muhiti topilmagani sababli APK kompilyatsiya qilinmadi; bu ZIP tayyor APK emas.

## APKni kompyutersiz bulutda yig‘ish
Loyihada `.github/workflows/build-apk.yml` mavjud. ZIP ichidagi `ZeroTV-Android` papkasini GitHub repository sifatida yuklagach, GitHub sahifasida **Actions → Build ZeroTV APK → Run workflow** ni tanlang. Build tugagach, `ZeroTV-debug-apk` artifactini yuklab olishingiz mumkin. Bu jarayon GitHub hisobini va internetni talab qiladi.
