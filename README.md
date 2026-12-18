# EDU SMART — V5

## Nimalar tuzatildi (V4 dagi xatolar)
- **Til almashtirish (RU/EN) butunlay ishlamasdi.** Ikkita `tr()` funksiyasi to‘qnashgan edi; endi taqdimot menyusi `pt()` ga o‘tkazildi va hamma joyda bitta til (`lang`) ishlaydi.
- **Test rejimida «Yakunlash», «Orqaga», «Chiqish» tugmalari ko‘rinmasdi** (CSS hammasini yashirgan edi). Endi faqat taqdimot rejimida yashirin.
- **Test kutish xonasida PIN va QR ko‘rinmasdi.** Endi katta PIN + QR darhol ko‘rinadi.
- Test rejimida ishlamaydigan «☰» tugmasi olib tashlandi; xona kodi sarlavhaga ko‘chirildi.
- Taqdimotda **so‘rovnoma va savol-javob (upvote bilan) yo‘qolib qolgan edi** — qayta tiklandi (pastda).
- Qalam chizig‘i kengligi bo‘yicha bir xil emasdi (vertikal chiziqlar qalinroq edi) — tuzatildi; marker endi haqiqiy marker qalinligida; nuqtalar siyraklashtirilib Firebase yuklamasi kamaytirildi.
- Host ekranida har bir javobda karta «miltillab» qayta chizilardi — animatsiya faqat bosqich almashganda ishlaydi.
- Talaba variantlaridagi matn (masalan «Test») tarjima qilinib ketardi — endi foydalanuvchi matni tarjimadan himoyalangan.
- Dars tugaganda slayd rasmlari bazadan o‘chiriladi (joy tejash). PDF slayd sifati oshirildi.
- Xabarlar (toast) modal oynalar ustida ko‘rinadi, muvaffaqiyat xabarlari yashil.

## Yangi imkoniyatlar
- Kirish animatsiyasi, jonli fon, gradient kartalar, tugmalarda to‘lqin (ripple) effekti.
- Test: variantlar ketma-ket paydo bo‘ladi, taymer rangi (yashil→sariq→qizil) va oxirgi 5 soniyada tik-tak tovushi, to‘g‘ri/noto‘g‘ri uchun animatsiyali belgi, ball sanalishi, reyting o‘zgarishi (▲/▼), seriya olovi 🔥, konfetti, tebranish (vibratsiya).
- G‘oliblar podiumi: toj, nurlar, konfetti, ball sanalishi.
- Taqdimot: slayd almashish animatsiyasi, yuqorida progress chizig‘i, to‘liq ekranda ustoz uchun to‘liq sahna.
- **Reaksiyalar** (👍❤️🔥👏😮❓): talaba yuboradi, ustoz ekranida suzib chiqadi. «❓» ko‘paysa ustozda «tushunmadi» belgisi chiqadi.
- **So‘rovnoma** (tayyor shablonlar bilan) va **Savol va fikrlar** paneli — upvote, ustoz o‘chira oladi, o‘qilmagan savollar soni.
- Menyuda tovush va mavzu (avto/qorong‘i/yorug‘) almashtirish.

## Joylashtirish
1. `index.html`, `config.js`, `database.rules.json` fayllarini GitHub repodagilar bilan almashtiring (nomlar o‘zgarmasin).
2. **Muhim:** Firebase Console → Realtime Database → Rules bo‘limiga yangi `database.rules.json` ni qo‘ying va Publish qiling (reaksiyalar uchun `reacts` yo‘li qo‘shilgan).
3. Vercel/Netlify avtomatik yangi versiya chiqaradi.

## Foydalanish eslatmalari (UI da izoh yo‘q, shu yerda)
- O‘qituvchi xona yaratganda Google akkaunti orqali tasdiqlanadi; talabalar PIN yoki QR orqali anonim kiradi.
- PPTX import animatsiya va maketni to‘liq saqlamaydi — aniq ko‘rinish uchun PDF yuklang.
- Ustoz 30 daqiqa harakatsiz bo‘lsa xona avtomatik yopiladi.
- Qalam: menyudan tanlang, slayd ustida chizing; chizmalar har bir slaydda alohida saqlanadi.

## Bilinadigan cheklovlar
- Test javoblari va javob vaqti (`ms`) talaba brauzeridan yuboriladi; texnik foydalanuvchi uni o‘zgartirishi mumkin. Jiddiy imtihon uchun server tomonida tekshiruv kerak bo‘ladi.
- Sahifa CDN (qrcode, pdf.js, Firebase) ga bog‘liq — internet bo‘lmasa ishlamaydi.
- Ikki qurilmada jonli sinov (ustoz + talaba) sinfda ishlatishdan oldin baribir tavsiya etiladi.

## V6 yangiliklari

- **Til** menyuda: O'zbekcha / Русский / English (menyu ichida, ochiladigan blok).
- **Mavzu**: Avto / Yorug' / Qorong'i — yangi palitra, silliq almashish.
- **So'rovnoma va Savol-javob olib tashlandi.**
- **Zoom**: ustoz ham, talaba ham slaydni ikki barmoq bilan kattalashtirib/kichiklashtiradi. Ikki marta bosish — 2.6×. Kompyuterda Ctrl+g'ildirak yoki + / − / 0.
- **To'liq ekran**: pastdagi "To'liq ekran" tugmasi bosilganda faqat taqdimot ko'rinadi. Ekranga bitta bosish — tepada "Xonadan chiqish", pastda "To'liq ekrandan chiqish" chiqadi; yana bosish — hammasi yashirinadi. Boshqa joyda o'z-o'zidan to'liq ekranga o'tmaydi.
- **Fayl qo'shish**: slaydlar ro'yxati oxiridagi "＋ Fayl qo'shish" (PDF, PPTX, DOCX, rasm, matn) — dars paytida slaydlar oxiriga qo'shiladi.
- **Test**: ustoz "👁 To'g'ri javobni ko'rish" bilan javobni faqat o'zi ko'radi (savol tugamaydi); "Savolni yakunlash" bilan hammaga ko'rsatadi.
- **Ball**: noto'g'ri yoki javobsiz uchun minus yo'q, ball nolga tushmaydi. Javob bermagan talabaga neytral "⏱ Javob bermadingiz" ko'rsatiladi.
- **Ism eslab qolinadi**: qurilma ismni saqlaydi va keyingi safar avtomatik qo'shiladi. Test kutish xonasida "✎ Ismni o'zgartirish" orqali ustoz boshlamaguncha o'zgartirish mumkin.
- Slayd rasmlari 1600 px (WebP) sifatida saqlanadi va faqat kerak bo'lganda yuklanadi. Rasm hajmi kattaroq bo'lgani uchun Firebase kvotasini kuzatib boring.

## V7 yangiliklari

- Chizish (qalam/marker/laser) olib tashlandi.
- Faqat yorug' mavzu (qorong'i rejim olib tashlandi).
- Ustoz uchun **Pauza**: talabalar ekranida "Ustoz tanaffus qildi" chiqadi, ustoz fayl qo'shishi yoki slaydni o'zgartirishi mumkin.
- Xona kodi menyuga ko'chirildi (ustoz menyusining yuqorisida + QR).
- Talaba ekranida faqat "Xonadan chiqish" va "To'liq ekran" qoldi (reaksiya va til olib tashlandi).
- **Kuzatuvchilar ro'yxati**: yashil nuqta = onlayn (sahifa ochiq va ko'rinib turibdi), kulrang = sahifadan chiqqan yoki boshqa ilovada. Ustoz bu yerdan chiqarib yuboradi.
- Xonani yakunlash/chiqarish natijasi aniq ko'rsatiladi; xato bo'lsa sababi yoziladi.
- 30 daqiqalik avtomatik yopish ogohlantirishi olib tashlandi.
- Ismni kiritishda ranglar bir qatorda.
- **Muhim:** `database.rules.json` ni Firebase Realtime Database > Rules ga qayta joylang. Ustoz Google hisobi bilan kirishi shart. Yozishlar endi butun xonani qayta yozmaydi (permission_denied xatosini oldini oladi).

## V8 yangiliklari

- **Asosiy tuzatish:** sahifa yangilanganda Google hisobi anonimga almashib qolayotgan edi (xona yo'qolishi va "Google hisobi bilan kirmagansiz" xatosi shundan). Endi hisob saqlanadi, sahifa yangilansa yoki internet uzilsa ustoz xonaga avtomatik qaytadi.
- Faol xona bor bo'lsa yangisini ochishda so'raladi: "Ha, kirish" yoki "Yo'q, yangi ochaman" (eskisi yopiladi).
- 30 daqiqa faollik bo'lmasa "Xona hali kerakmi?" va 30 soniyalik sanoq chiqadi. Ekranga tegish yoki ✕ davom ettiradi, aks holda xona yopiladi. Har 30 daqiqada takrorlanadi.
- Ustoz uzoq vaqt (35 daqiqa) aloqada bo'lmasa xona yopiladi; qaytganda "Siz xonadan chiqdingiz" (OK) chiqadi.
- Barcha eski xonalar yopilgan hisoblanadi (V8 dan oldin ochilganlar). Xohlasangiz Firebase Console da `c/sessions` ni o'chirib tozalang.
- Slayd tanlaganda qator joyida qoladi. Faol slaydda ‹ › (joyini almashtirish) va 🗑 (o'chirish) tugmalari bor; "＋ Fayl qo'shish" yangi slaydlarni qo'shadi. Pauzada ham slaydlarni tartiblash mumkin.
- Yuqori chapda xona kodi (#123456); bosilsa katta ko'rinadi. Yonida internet sifati: 1-2 chiziq qizil, 3-4 sariq, 5 yashil, ms bilan.
- "● Jonli" yashil. Ustoz menyusida "Yuklab olish: ruxsat" — yoqilsa talabada ⬇ tugmasi chiqadi.
- Yuklanish foizi ko'rsatiladi. Slayd rasmlari 1920 px; talabalarga barcha slaydlar oldindan yuklanadi (tezroq almashadi).
- Tarix (menyu): qachon qaysi xonaga kirilgani, testdagi o'rin va ball (shu qurilmada saqlanadi).
- Telefon, kompyuter va katta ekranlarga moslashuv yaxshilandi; zoom paytida 1× tugmasi bor.
- Firebase qoidalarini o'zgartirish shart emas.

## V9
- Quiz: "Chiqish" tugmasi menyuga ko‘chirildi, tasdiq so‘raydi.
- O‘qituvchi: pastki Pauza/To‘liq ekran olib tashlandi (menyuda), kod chip yo‘q, signal menyu yonida.
- Menyu tugmasi markazlandi, yangi ko‘k-binafsha ranglar.

## V10 (final)
- Menyu: "Darsni yakunlash" qoldi, "Xonadan chiqish" va til olib tashlandi; Mustaqil varaqlash To‘liq ekran tagida; Kuzatuvchilar pastda.
- Tugmalar bosilganda oqarib ketmaydi; Oldingi/Keyingi bir xil.
- To‘liq ekranda ustoz: tepada signal + batareya, pastda ‹ ⬜chiqish ›.
- Menyu rangi ko‘k-firuza.

## V11
- Qora (dark) skrinshotlar avtomatik oqartiriladi (menyudan o‘chirish mumkin).
- Ustoz zoomi hamma talabalarda sinxron.
- Menyudan oldingi/keyingi va fayl qo‘shish olib tashlandi; Pauza ikonkasi yangi; faol tugmalar belgilanadi.

## V12
- Barcha chiqish/yakunlash tugmalari tasdiq so‘raydi.
- Tarix 7 kundan keyin avtomatik tozalanadi.

## V13
- **Zoom "Hamma uchun" tugmasi:** ustoz zoom qilganda 1.2×, 2.2× kabi belgi ustida "👥 Hamma uchun" tugmasi chiqadi. Yoqilmagan bo‘lsa zoom faqat ustozda qoladi. Yoqilsa, ustozning joyi va kattaligi hamma talabalarda ko‘rinadi. Zoom qaytarilsa, slayd almashsa yoki tugma o‘chirilsa, talabalarda ham qaytadi. Talaba o‘zi ham zoom qila oladi; ustoz keyingi safar zoom qilganda talabaning zoomi ustoznikiga almashadi.
- **Pauza ikonkasi:** toza ⏸ (davom ettirishda ▶).
- **Yoqilgan tugmalar:** menyuda sariq ramka + yashil fon (Pauza, Yuklab olish, Mustaqil varaqlash, Qora rasmni oqartirish).
- Qora rasmni avtomatik oqartirish va menyudan oldingi/keyingi, "Fayl qo‘shish" olib tashlanishi V11 dan saqlangan; slayd oxiridagi ＋ qoldi.

## V13 (final)
- Zoom "Hamma uchun" tugmasi, ⏸/▶ pauza belgisi, yoqilgan tugmalar (sariq ramka + yashil fon).
- Ustozda zoom yozuvi bazaga o‘tganda "✓ Zoom bazaga yozildi (v13)" chiqadi; talabada "🔍 Ustoz zoom qildi (v13)".
