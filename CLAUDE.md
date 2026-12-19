# Toshkent tramvayi — Claude uchun qoidalar

## Token tejash

Har qadamda (har tool chaqiruvida) butun thread qayta o'qiladi.
Sarf ≈ kontekst hajmi × qadamlar soni. Ikkalasi ham kichik bo'lsin.

### Kontekstga kiritilmasin
- Render, rasm, PDF sahifasi to'liq o'lchamda ochilmasin. Umumiy ko'rinish
  uchun: eng uzun tomoni 800 px gacha kichraytirilgan nusxa yoki bir nechta
  rasm bitta kontakt-varaqda. To'liq o'lcham faqat aniq detalni tekshirish
  uchun, kesilgan (crop) holda.
- Bir rasm thread davomida ikki marta ochilmasin. Ko'rilgan narsa 1-2 qatorda
  yozib qo'yiladi va keyin shu yozuvga tayaniladi.
- Katta fayl butunlay o'qilmasin: grep, head/tail yoki aniq qator oralig'i.
- O'zgarmagan fayl qayta o'qilmasin.
- Skript, test, build chiqishi konsolga 20 qatordan oshmasin. To'liq log
  faylga (`> logs/run.txt 2>&1`), konsolga xulosa: nechta o'tdi / o'tmadi,
  birinchi xato.

### Qadamlar soni
- Bir-biriga bog'liq bo'lmagan buyruqlar bitta chaqiruvda.
- Har kichik tahrirdan keyin to'liq tekshiruv qilinmaydi: tahrirlar
  yig'iladi va bir marta tekshiriladi.
- Bir yondashuv 3 marta ishlamasa: to'xta, holatni qisqa yoz, mendan so'ra.

### Thread chegarasi
- Bir thread = bir vazifa.
- Vazifa tugaganda, kontekst avtomatik siqila boshlaganda yoki men
  "handoff" desam: HANDOFF.md ni shablon bo'yicha yangila (60 qatordan
  oshmasin) va yangi thread ochishni tavsiya qil.
- Yangi thread boshida avval HANDOFF.md o'qiladi. Repo qayta to'liq
  skanerlanmaydi: faqat "Muhim fayllar"dagi va vazifaga kerakli fayllar.
