# Generik Tiplar, Traits va Lifetimelar

Har bir dasturlash tili kontseptsiyalar dublikatsiyasini samarali boshqarish uchun vositalarga ega. Rust da shunday vositalardan biri _generiklar_: konkret turlar yoki boshqa xususiyatlar uchun abstrakt o'rinbosarlar. Biz generiklarning xulq-atvorini yoki ular boshqa generiklar bilan qanday bog'lanishini, kodni kompilatsiya va ishga tushirishda ular o'rnida nima borligini bilmasdan, ifodalashimiz mumkin.

Funksiyalar konkret `i32` yoki `String` turlari o'rniga generik tur parametrlerini olishi mumkin, xuddi ko'p konkret qiymatlarida bir xil kodni ishlatish uchun noma'lum qiymatli parametrlarni olgandek. Aslida, biz 6-bobda `Option<T>`, 8-bobda `Vec<T>` va `HashMap<K, V>`, va 9-bobda `Result<T, E>` bilan generiklardan allaqachon foydalanganmiz. Bu bobda siz generiklar bilan o'z turlaringiz, funksiyalaringiz va metodlaringizni qanday aniqlashni o'rganasiz!

Avval biz kod dublikatsiyasini kamaytirish uchun funksiyani qanday ajratib olishni ko'rib chiqamiz. Keyin biz parametrlar turlarida farq qiladigan ikkita funksiyadan generik funksiya yaratish uchun xuddi shu texnikadan foydalanamiz. Shuningdek, struct va enum ta'riflarida generik turlardan qanday foydalanishni tushuntiramiz.

Keyin siz generik usulda xulq-atvorini aniqlash uchun _traits_ dan qanday foydalanishni o'rganasiz. Siz generik turlarni traits bilan birlashtirishingiz mumkin, bu generik turni faqat ma'lum xulq-atvorga ega bo'lgan turlarni qabul qilish uchun cheklash imkonini beradi, istalgan tur o'rniga.

Oxir-oqibat, biz _lifetimelar_ haqida gaplashamiz: generiklarning bir turi, u referencelarning bir-biri bilan qanday bog'lanishi haqida kompilyatorga ma'lumot beradi. Lifetimelar bizga kompilyatorga yetarli ma'lumot berish imkonini beradi, shunda referencelar yordamisiz bo'lganidan ko'ra ko'proq holatlarda haqiqiy bo'lishini ta'minlay oladi.

## Funksiyani Ajratib Olish orqali Dublikatsiyani Olib Tashlash

Generiklar bizga kod dublikatsiyasini olib tashlash uchun ko'p turlarni ifodalovchi placeholder bilan konkret turlarni almashtirish imkonini beradi. Generik sintaksisga sho'ng'ishdan oldin, keling, avval dublikatsiyani qanday olib tashlashni ko'rib chiqamiz, bu generik turlarni o'z ichiga olmaydi, ya'ni ko'p qiymatlarni ifodalovchi placeholder bilan konkret qiymatlarni almashtiradigan funksiyani ajratib olish orqali. Keyin generik funksiyani ajratib olish uchun xuddi shu texnikani qo'llaymiz! Dublikatsiya kodini ko'rib, funksiyaga ajratib bo'ladigan kodni qanday tanish orqali, siz generiklardan foydalanishi mumkin bo'lgan dublikatsiya kodini taniya olasiz.

10-1-listingda ro'yxatdagi eng katta raqamni topuvchi qisqa dastur bilan boshlaymiz.

<Listing number="10-1" file-name="src/main.rs" caption="Raqamlar ro'yxatida eng katta raqamni topish">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

</Listing>

Biz butun sonlar ro'yxatini `number_list` o'zgaruvchisida saqlaymiz va ro'yxatdagi birinchi raqamga referenceni `largest` nomli o'zgaruvchida joylashtiramiz. Keyin ro'yxatdagi barcha raqamlar orqali iteratsiya qilamiz, va agar joriy raqam `largest` da saqlangan raqamdan katta bo'lsa, biz o'sha o'zgaruvchidagi referenceni almashtiramiz. Biroq, agar joriy raqam shu vaqtgacha ko'rgan eng katta raqamdan kichik yoki teng bo'lsa, o'zgaruvchi o'zgarmaydi va kod ro'yxatdagi keyingi raqamga o'tadi. Ro'yxatdagi barcha raqamlarni ko'rib chiqgandan so'ng, `largest` eng katta raqamga referenca qilishi kerak, bu holda bu 100.

Endi bizga ikkita turli raqamlar ro'yxatida eng katta raqamni topish vazifasi topshirildi. Buni qilish uchun, 10-1-listingdagi kodni dublikatsiya qilish va dasturda ikkita turli joyda bir xil mantiqdan foydalanishni tanlashimiz mumkin, 10-2-listingda ko'rsatilganidek.

<Listing number="10-2" file-name="src/main.rs" caption="Ikki *ta* raqamlar ro'yxatida eng katta raqamni topish uchun kod">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

</Listing>

Garchi bu kod ishlasa ham, kodni dublikatsiya qilish zerikarli va xatoga moyil. Shuningdek, uni o'zgartirmoqchi bo'lsak, kodni bir nechta joyda yangilashni eslashimiz kerak.

Bu dublikatsiyani olib tashlash uchun, biz paramet sifatida uzatilgan har qanday butun sonlar ro'yxatida ishlaydigan funksiyani aniqlash orqab abstraksiya yaratamiz. Bu yechim kodimizni aniqroq qiladi va ro'yxatda eng katta raqamni topish konsepsiyasini abstrakt tarzda ifodalash imkonini beradi.

10-3-listingda biz eng katta raqamni topuvchi kodni `largest` nomli funksiyaga ajratib olamiz. Keyin 10-2-listingdan ikkita ro'yxatda eng katta raqamni topish uchun funksiyani chaqiramiz. Biz kelajakda ega bo'lgan boshqa har qanday `i32` qiymatlar ro'yxatida ham funksiyadan foydalanishimiz mumkin.

<Listing number="10-3" file-name="src/main.rs" caption="Ikki ro'yxatda eng katta raqamni topish uchun abstraktsiyalashgan kod">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

</Listing>

`largest` funksiyasi `list` deb nomlangan parametrga ega, bu funksiyaga uzatishimiz mumkin bo'lgan har qanday konkret `i32` qiymatlar sliceni ifodalaydi. Natijada, funksiyani chaqirganda, kod uzatgan konkret qiymatlarda ishlaydi.

Xulosa qilib, bu yerda 10-2-listingdan 10-3-listingga kodni o'zgartirish uchun qadamlar:

1. Dublikatsiya kodini aniqlang.
2. Dublikatsiya kodini funksiya tanasiga ajratib oling va funksiya imzosida ushbu kodning kiritish va qaytish qiymatlarini ko'rsating.
3. Dublikatsiya kodining ikkita holatini funksiyani chaqirish o'rniga yangilang.

Keyin, kod dublikatsiyasini kamaytirish uchun generiklar bilan xuddi shu qadamlarni qo'llaymiz. Funksiya tanasi konkret qiymatlar o'rniga abstrakt `list` da ishlashi mumkin bo'lgan usulda, generiklar kodga abstrakt turlarda ishlash imkonini beradi.

Misol uchun, aytaylik ikkita funksiyamiz bor: biri `i32` qiymatlar sliceda eng katta elementni topadi va boshqasi `char` qiyalar sliceda eng katta elementni topadi. Biz bu dublikatsiyani qanday olib tashlaymiz? Keling, bilib olaylik!