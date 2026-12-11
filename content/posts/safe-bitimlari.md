+++
title = "SAFE bitimlari illuziyasi: startaplar sokin halokat sari?"
slug = "safe-bitimlari"
date = 2026-12-11
description = "SAFE bitimlarining yashirin xavflari va startaplar uchun moliyaviy tuzoqlar haqida chuqur tahlil."
[taxonomies]
tags = ["startap", "sarmoya", "moliyaviy-strategiya", "venchur-kapital"]
[extra]
draft_model = "gemini-3.6-flash"
review_model = "gpt-4o"
ai_authors = "Google gemini-3.6-flash + OpenAI GPT-4o"
+++

## Zamonaviy startaplar va SAFE bitimlari

Zamonaviy startaplar ekotizimida bir qarashda jozibador bir hikoya mavjud: "G'oyangiz bormi? Yuristlarga minglab dollar sarflab o‘tirmang. Oddiy ikki sahifalik hujjatni imzolang, pulni oling va mahsulotingizni ishlab chiqing." 2013-yilda Y Combinator tomonidan joriy etilgan SAFE (*Simple Agreement for Future Equity*) bitimlari aynan shu va’daga asoslangan edi. Bu hujjat moliyalashtirish jarayonini tezlashtirar, yuridik xarajatlarni deyarli yo‘q qilib, muassislarga baholash bahslarisiz sarmoya jalb qilish imkonini bergan edi.

Ammo, oradan o‘n yil o‘tib, venchur bozori pasayishi bilan ushbu "sodda" instrumentning yashirin va xavfli tomoni o‘zini ko‘rsatmoqda. Bugun ko‘plab startaplar texnik jihatdan yetuklikka erishmay turib yoki mahsulot-mo‘ljal mosligini topmay turib, moliyaviy muammolarga duch kelmoqdalar. Buning sababi, mahsulotning emas, balki "SAFE stacking" (SAFE bitimlarining to‘planishi) va qayta kapitalizatsiya mexanizmlarida yashiringan.

## SAFE hujjatlarining yashirin tomonlari

SAFE paydo bo‘lishidan oldin, startaplar odatda konvertatsiya qilinadigan qarz orqali pul yig‘ishardi. Bunday qarzlar ham foiz, ham qaytarish muddatlariga ega bo‘lar edi. SAFE esa bu elementlarni olib tashlab, investorlar uchun faqat kelajakda, ya’ni startap rasmiy aksiyadorlik raundini o‘tkazganda, pulining aksiyalarga aylantirilishi bo‘yicha va'da beradi. 

Bu "va’da" komponenti esa muassislarda baholashning yengil o‘tishi illyuziyasini hosil qiladi. Muassislarga kompaniyalarining aktsiyadorlik jadvali toza ko‘rinadi, biroq aslida, SAFE – ulush berish majburiyatini kelajakka surishdir. Uni amalga oshirish esa ulushni oddiy sotishdan qimmatroqqa tushadi.

## SAFE bitimlarining matematikasi

Dastlabki SAFE bitimlari *pre-money* formatida edi va bu oldingi investorlar dilutsiyani to‘liq anglay olmaydigan holat edi. 2018-yil Y Combinator *post-money SAFE* formatini joriy qildi. Bu format yangi investorlar uchun ulushni kafolatlaydi, lekin muassislar uchun murakkab matematik tuzoqni yaratadi.

Misol uchun, ketma-ket *post-money SAFE* raundlari muassislarga 42.5% ulushni band qilib qo‘yadi, ularning kompaniya ulushlari esa sezilarli darajada suyultiriladi. Series A raundi boshlanganda, yangi sarmoyadorlar 20% ulushni talab qiladi, yana 20% esa xodimlar uchun rag‘batlantirish aksiyalari (option pool) uchun beriladi. Natijada, muassis jamoasiga bor-yo‘g‘i 17.5% qoladi.

## Down-round va qayta kapitalizatsiya

Agar startap o‘sish sekinlashsa, bozor yomonlashsa yoki past baholanish tashkil etilsa, *down-round* sifatida tanilgan jarayon boshlanadi. Bunda oldingi investorlar va fondlar o‘rtasida urishlar boshlanadi. Yangi kirishga tayyor investorlar kap-jadvalni tozalashni talab qilishadi.

Bunda quyidagi institutsional mexanizmlar qo‘llaniladi:

- **Cram-down (Majburiy siqib chiqarish)**: Mavjud aksiyadorlarning ulushlari keskin kamaytiriladi.
- **Pay-to-play shartlari**: Mavjud investorlar yangi sarmoya kiritmasa, ulushlari oddiy aksiyalarga aylantiriladi.
- **Likvidlik ustunligi kaskadi**: Yangi sarmoyadorlar birinchi bo‘lib tushgan mablag‘larni olishadi.

## Motivatsion bankrotlik

Kompaniya moliyaviy maqsadlari va real hisobi muassislarning motivatsiyasini so‘ndiradi. Ular endi startaplarini tez o‘suvchi korporatsiya sifatida his qilishni to‘xtatib, oddiy yollanma xodimlarga aylanib qoladilar. 

Muassislar uchun startapda hozirgi maosh bilan ishlash motivatsiyadan mahrum bo‘lishi bilan birga keladi, chunki ularning ulushi kamayadi va ular o‘z startaplarining kelajakdagi qiymatida deyarli ishtirok etolmaydilar.

## Cap table gigiyenasi

Muassislar moliyalashtirish arxitekturasiga jinoyatchidan ko‘ra ko‘proq e'tibor va matashni qaratishlari kerak. Bu startapning yashab qolish va moslashuvchanlik kodi hisoblanadi. Quyidagi qoidalarni qo‘llash muhimdir:

- **SAFE bitimlarini simulyatsiya qilish**: Har bir SAFE bitimi bo‘yicha dilutsiya stsenariylarini hisoblash.
- **SAFE stacking’ni cheklash**: Minimal SAFE raundi va keyin baholangan raundni tanlang.
- **Option pool hajmini diqqat bilan muzokara qilish**: Investorlar talab etayotgan hajmni real ehtiyojlarga ko‘ra baholash.
- **Liquidation preference shartlarini chegaralash**: 1x dan yuqori va *participating* talablarini inkor eting.

## Xulosa

Startaplar kod, marketing va savdo yig‘indisidan ko‘ra ko‘proqdir. Ular qiymat yaratish uchun ishlaydigan iqtisodiyotdir. SAFE bitimlarining yuzasidagi soddalik muassislarga tezkor sarmoya imkonini berayotgan bo‘lsa-da, uning ortidagi murakkabliklarni tushunish muhimdir. Tadbirkor o‘z startapini nazorat qilish hamda iqtisodiy ulushini saqlashi kerak.

Kapital to‘plashdagi xatolar startapning endi portlashi tayinlangan sokin taymerli bombadir.