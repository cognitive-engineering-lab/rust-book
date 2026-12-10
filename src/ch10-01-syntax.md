## Generik Ma'lumot Tiplari

Biz funksiya imzolari yoki structlar kabi elementlar uchun ta'riflarni yaratish uchun generiklardan foydalanamiz, keyin ularni ko'p turli konkret ma'lumot turlari bilan ishlatsak bo'ladi. Keling, avval generiklardan foydalangan holda funksiyalarni, structlarni, enumlarni va metodlarni qanday aniqlashni ko'rib chiqamiz. Keyin generiklar kod ishlash tezligini qanday ta'sir qilishini muhokama qilamiz.

### Funksiya Ta'riflarida

Generiklardan foydalanadigan funksiyani aniqlashda, biz generiklarni funksiya imzosida joylashtiramiz, bu yerda biz odatda parametlar va qaytish qiymati turlarini ko'rsatamiz. Bunisi bizning kodimizni yanada moslashuvchan qiladi va kod dublikatsiyasini oldini olgan holda funksiya chaqiruvchilariga ko'proq funksionallik beradi.

Bizning `largest` funksiyamiz bilan davom etib, 10-4-listing ikkita funksiyani ko'rsatadi, ular ikkalasi ham sliceda eng katta qiymatni topadi. Keyin biz ularni generiklardan foydalanuvchi bitta funksiyaga birlashtiramiz.

<Listing number="10-4" file-name="src/main.rs" caption="Faqat nomlari va imzolaridagi turlari bilan farq qiladigan ikkita funksiya">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

</Listing>

`largest_i32` funksiyasi 10-3-listingda ajratib olganimiz va sliceda eng katta `i32` ni topadigan funksiya. `largest_char` funksiyasi sliceda eng katta `char` ni topadi. Funksiya tanalari bir xil kodga ega, shuning uchun bitta funksiyada generik tur parameterni joriy qilish orqali dublikatsiyani olib tashlaymiz.

Yangi bitta funksiyada turlarni parametrizatsiya qilish uchun, tur parameterni nomlashimiz kerak, xuddi funksiyaga qiymat parametrlari qilayotganimizdek. Tur parametri nomi sifatida har qanday identifikatordan foydalanishingiz mumkin. Ammo biz `T` dan foydalanamiz, chunki konvensiyaga ko'ra, Rust da tur parametrlari nomlari qisqa, ko'pincha faqat bir harf, va Rust ning tur-nomlash konvensiyasi CamelCase. _type_ dan qisqartma, `T` ko'pchilik Rust dasturchilarining default tanlovi.

Biz parametrdan funksiya tanasida foydalanganda, kompilyatorga bu nomning ma'nosini bilish uchun parametr nomini imzosida e'lon qilishimiz kerak. Shuningdek, funksiya imzosida tur parametri nomini ishlatganimizda, uni ishlatishdan oldin tur parametri nomini e'lon qilishimiz kerak. Generik `largest` funksiyani aniqlash uchun, biz tur nomi e'lonlarini funksiya nomi va parametrlar ro'yxati o'rtasida burchakli qavslar, `<>`, ichiga joylashtiramiz, mana shunday:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

Bu ta'rifni shunday o'qiymiz: `largest` funksiyasi biror `T` turi bo'yicha generik. Bu funksiyada `list` deb nomlangan bir parametr bor, bu `T` turi qiymatlar slicesi. `largest` funksiyasi bir xil `T` turi qiymatga referenca qaytaradi.

10-5-listing generic tur parametrlaridan foydalanuvchi birlashtirilgan `largest` funksiya ta'rifini ko'rsatadi. Listing shuningdek, biz funksiyani `i32` qiymatlar slicesi yoki `char` qiymatlar bilan chaqira olamiz. Bu kod hali kompilatsiya qilinmaydi.

<Listing number="10-5" file-name="src/main.rs" caption="Generik tur parametrlaridan foydalanuvchi `largest` funksiyasi; bu hali kompilatsiya qilinmaydi">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

</Listing>

Agar biz bu kodni hozir kompilatsiya qilsak, bu xatoni olamiz:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

<!-- BEGIN INTERVENTION: 0aad53ff-89d7-4d14-8e3d-c17809220252 -->
Yuqoridagi muammo shundaki, `largest` sliceni `&[T]` sifatida olganda, funksiya `T` turi haqida _hech narsa_ deb faraz qila olmaydi. Bu `i32` bo'lishi mumkin, `String` bo'lishi mumkin, yoki [`File`](https://doc.rust-lang.org/std/fs/struct.File.html) bo'lishi mumkin. Biroq, `largest` `T` `>` bilan taqqoslash mumkin bo'lgan narsa ekanligini talab qiladi (ya'ni `T` `PartialOrd` ni implement qiladi, bu trait keyingi bo'limda muhokama qilinadi). `i32` va `String` kabi ba'zi turlar taqqoslanishi mumkin, lekin `File` kabi boshqa turlar taqqoslanmaydi.

[C++ da templates](https://en.cppreference.com/w/cpp/language/templates) kabi tilda, kompilyator `largest` implementatsiyasi haqida shikoyat qilmasdi, balki buning o'rniga, masalan, fayl slicesi `&[File]` da `largest` ni chaqirishga harakat qilganda shikoyat qilardi. Rust o'rniga, generik turlarning kutigan imkoniyatlarini oldindan aytishni talab qiladi. Agar `T` taqqoslanishi kerak bo'lsa, unda `largest` buni aytishi kerak. Shu sababli bu kompilyator xatosi `T` cheklanmaguncha `largest` kompilatsiya qilinmasligini aytadi.

Bundan tashqari, Java kabi tillardan farqli o'laroq, barcha ob'ektlar [`Object.toString()`](https://docs.oracle.com/javase/7/docs/api/java/lang/Object.html#toString()) kabi asosiy metodlar to'plamiga ega, Rust da asosiy metodlar yo'q. Cheklovlarsiz, generik tur `T` hech qanday imkoniyatga ega emas: uni chop etish, klonlash yoki o'zgartirish mumkin emas (garchi uni tashlash mumkin).
<!-- END INTERVENTION -->

### Struct Ta'riflarida

Biz bir yoki bir nechta fieldlarda generik tur parametrini `<>` sintaksisi yordamida saqlovchi structlarni ham aniqlashimiz mumkin. 10-6-listing har qanday tur `x` va `y` koordinata qiymatlarini saqlovchi `Point<T>` struct aniqlaydi.

<Listing number="10-6" file-name="src/main.rs" caption="`x` va `y` qiymatlarni `T` turi saqlovchi `Point<T>` struct">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

</Listing>

Struct ta'riflarida generiklardan foydalanish sintaksisi funksiya ta'riflarida ishlatilganiga o'xshash. Avval struct nomidan keyin burchakli qavslar ichida tur parametri nomini e'lon qilamiz. Keyin konkret ma'lumot turlarini ko'rsatadigan joyda struct ta'rifida generik turdan foydalanamiz.

E'tibor bering, chunki biz `Point<T>` ni aniqlash uchun faqat bitta generik turdan foydalanganmiz, bu ta'rif `Point<T>` struct biror `T` turi bo'yicha generik ekanligini aytadi va `x` va `y` fieldlari _ikkalasi ham_ o'sha bir xil tur, qaysi tur bo'lmasin. Agar biz 10-7-listingda ko'rsatilganidek, har xil turlarga ega qiymatlarga ega `Point<T>` instance yaratsak, kodimiz kompilatsiya qilinmaydi.

<Listing number="10-7" file-name="src/main.rs" caption="`x` va `y` fieldlar bir xil generik ma'lumot turi `T` tufayli bir xil tur bo'lishi kerak">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

</Listing>

Bu misolda, biz `x` ga butun son qiymatini `5` tayinlaganimizda, kompilyatorga `T` generik turi bu `Point<T>` instance uchun butun son ekanligini aytamiz. Keyin `y` uchun `4.0` ko'rsatganimizda, bu `x` bilan bir xil turga ega bo'lgani uchun ta'riflangan, biz bunaqa tur mos kelmasligi xatosi olamiz:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

`x` va `y` ikkalasi ham generik ammo har xil turlarga ega bo'lgan `Point` struct aniqlash uchun, bir nechta generik tur parametrlaridan foydalanishimiz mumkin. Masalan, 10-8-listingda, `Point` ta'rifini `T` va `U` turlari bo'yicha generik qilamiz, bu yerda `x` `T` turi va `y` `U` turi.

<Listing number="10-8" file-name="src/main.rs" caption="`x` va `y` turli turlarning qiymatlari bo'lishi uchun ikkita tur bo'ylab generik `Point<T, U>`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

</Listing>

Endi ko'rsatilgan barcha `Point` instancelarga ruxsat beriladi! Siz ta'rifda istagancha ko'p generik tur parametrlaridan foydalanishingiz mumkin, ammo bir nechtadan ko'proq foydalanish kodni o'qishni qiyinlashtiradi. Agar kodingizda ko'p generik turlar kerakligini sezsangiz, bu kodni kichikroq qismlarga qayta tuzish kerakligini ko'rsatishi mumkin.

### Enum Ta'riflarida

Structlar bilan qilganimizdek, enumlarni ularning variantlarida generik ma'lumot turlarini saqlash uchun aniqlashimiz mumkin. Keling, standard kutubxona taqdim etadigan va 6-bobda ishlatgan `Option<T>` enum yana bir ko'rib chiqamiz:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Bu ta'риф endi sizga ko'proq ma'no berishi kerak. Ko'rib turibdiz, `Option<T>` enum `T` turi bo'yicha generik va ikkita variantga ega: bir `T` turi qiymatni saqlovchi `None` va hech qanday qiymat saqlamaydigan `None`. `Option<T>` enum dan foydalanish orqali ixtiyoriy qiymat abstrakt konsepsiyasini ifodalashimiz mumkin, va chunki `Option<T>` generik, ixtiyoriy qiymat turi qanday bo'lmasin, bu abstraksiydan foydalanishimiz mumkin.

Enumlar bir nechta generik turlardan ham foydalanishi mumkin. 9-bobda ishlatgan `Result` enum ta'riri bir misol:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`Result` enum ikkita tur, `T` va `E` bo'yicha generik va ikkita variantaga ega: `T` turi qiymat saqlovchi `Ok` va `E` turi qiymat saqlovchi `Err`. Bu ta'rif `Result` enum ni muvaffaqiyatli bo'lishi mumkin (qaysiidir `T` turi qiymat qaytaradigan) yoki muvaffaqiyatsiz bo'lishi (qaysiidir `E` turi xato qaytaradigan) operatsiyaga ega bo'lgan har qanday joyda ishlatish qulay qiladi. Aslida, bu 9-3-listingda fayl ochish uchun ishlatgan narsamiz, bu yerda fayl muvaffaqiyatli ochilganda `T` `std::fs::File` turi bilan to'ldirildi va faylni ochishda muammolar bo'lsa `E` `std::io::Error` turi bilan to'ldirildi.

Kodingizda faqat saqlayotgan qiymat turlarida farq qiluvchi bir nechta struct yoki enum ta'riflarini ko'rganingizda, generik turlar o'rniga foydalanish orqali dublikatsiyadan qochishingiz mumkin.

### Metod Ta'riflarida

Biz structlar va enumlar metodlarini implement qilishimiz mumkin (5-bobda qilganimizdek) va ta'riflarimizda generik turlardan ham foydalanishimiz mumkin. 10-9-listing 10-6-listingda aniqlagan `Point<T>` struct ni va unda implement qilingan `x` nomli metodni ko'rsatadi.

<Listing number="10-9" file-name="src/main.rs" caption="`Point<T>` struct da implement qilingan `x` nomli metod, u `T` turi `x` fieldiga referenca qaytaradi">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

</Listing>

Bu yerda, `Point<T>` da `x` nomli metodni aniqladik, u `x` fieldidagi ma'lumotga referenca qaytaradi.

E'tibor bering, biz `impl` dan keyin `T` ni e'lon qilishimiz kerak, shunda `T` dan `Point<T>` turida metodlarni implement qilyapman deb ko'rsatish uchun foydalanishimiz mumkin. `impl` dan keyin `T` ni generik tur sifatida e'lon qilish orqali, Rust `Point` dagi burchakli qavslardagi tur generik tur ekanligini, konkret tur emas, aniqlashi mumkin. Biz struct ta'rifida e'lon qilingan generik parametrdan farqli nom tanlashimiz mumkin, ammo bir xil nomdan foydalanish konventsiya. Agar siz generik tur e'lon qiladigan `impl` ichida metod yozsangiz, bu metod konkret tur generic tur o'rniga qo'yiladigan narsa bo'lmasin, tur har qanday instance da implement qilinadi.

Biz turda metodlarni aniqlashda generik turlarga cheklovlarni ham ko'rsatishimiz mumkin. Masalan, biz faqat `Point<f32>` instance da emas, balki har qanday generik tur `Point<T>` instance da metodlarni implement qilishimiz mumkin. 10-10-listingda biz konkret tur `f32` dan foydalanamiz, bu `impl` dan keyin hech qanday turlarni e'lon qilmasligimizni anglatadi.

<Listing number="10-10" file-name="src/main.rs" caption="Generik tur parametri `T` uchun maxsus konkret turga ega struct ga tegishli bo'lgan `impl` bloki">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

</Listing>

Bu kod `Point<f32>` turi `distance_from_origin` metodiga ega bo'ladi; `T` `f32` turi bo'lmagan boshqa `Point<T>` instancelar bu metod implement qilinmaydi. Metod nuqtamiz (0.0, 0.0) koordinatalaridagi nuqtadan qancha uzoqda ekanligini o'lchaydi va faqat suzuvchi nuqtali turlar uchun mavjud bo'lgan matematik operatsiyalardan foydalanadi.

<!-- BEGIN INTERVENTION: 694bb2d0-f2e6-4b0b-a3e7-2d9f9e8b3d09 -->
Siz bir xil nomli maxsus _va_ generik metodlarni bir vaqtda implement qila olmaysiz. Masalan, agar siz barcha turlar `T` uchun umumiy `distance_from_origin` va `f32` uchun maxsus `distance_from_origin` implement qilsangiz, kompilyator dasturingiz rad etadi: siz `Point<f32>::distance_from_origin` chaqirganda kompilyator qaysi implementatsiyadan foydalanishni bilmaydi. Umuman olganda, Rust ob'ektga yo'naltirilgan tilda topishingiz mumkin bo'lgan metodlarni ixtisoslashtirish uchun merosga o'xshash mexanizmlarga ega emas, bir istisno (default trait metodlari) keyingi bo'limda muhokama qilinadi.
<!-- END INTERVENTION -->

Struct ta'rifidagi generik tur parametrlari har doim shu struct metod imzolarida ishlatilgan parametrlar bilan bir xil bo'lmaydi. 10-11-listing `Point` struct uchun `X1` va `Y1` generik turlarini va `mixup` metod imzosi uchun `X2` `Y2` ni misolni aniqroq qilish uchun ishlatadi. Metod yangi `Point` instance yaratadi `self` `Point` dan `x` qiymati ( `X1` turi) va uzatilgan `Point` dan `y` qiymati ( `Y2` turi) bilan.

<Listing number="10-11" file-name="src/main.rs" caption="Struct ta'rifidan farqli generik turlardan foydalanuvchi metod">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

</Listing>

`main` da, biz `x` uchun `i32` (qiymati `5`) va `y` uchun `f64` (qiymati `10.4`) ega bo'lgan `Point` ni aniqladik. `p2` o'zgaruvchisi `x` uchun satr keshi (qiymati `"Hello"`) va `y` uchun `char` (qiymati `c`) ega `Point` struct. `p1` da `p2` argumenti bilan `mixup` ni chaqirish bizga `p3` ni beradi, u `x` uchun `i32` ga ega bo'ladi, chunki `x` `p1` dan kelgan. `p3` o'zgaruvchisi `y` uchun `char` ga ega bo'ladi, chunki `y` `p2` dan kelgan. `println!` makro chaqiruvi `p3.x = 5, p3.y = c` ni chop etadi.

Bu misolning maqsadi ba'zi generik parametrlar `impl` bilan e'lon qilingan va ba'zilari metod ta'rifi bilan e'lon qilingan holatni ko'rsatish. Bu yerda, `X1` va `Y1` generik parametrlari struct ta'rifi bilan bog'liq bo'lgani uchun `impl` dan keyin e'lon qilingan. `X2` va `Y2` generik parametrlari faqat metodga tegishli bo'lgani uchun `fn mixup` dan keyin e'lon qilingan.

### Generiklardan Foydalanadigan Kod Ishlash Tezligi

Siz generik tur parametrlarini ishlatganda runtime xarajat bormi, deb hayron bo'lishingiz mumkin. Yaxshi xabar generik turlarni ishlatish dasturingizni konkret turlar bilan ishlaganda sekinroq ishlamaydi.

Rust buni generiklarni ishlatadigan kodni kompilatsiya vaqtida monomorfizatsiya qilish orqali bajaradi. _Monomorfizatsiya_ konkret turlarni to'ldirish orqali generik kodni maxsus kodga aylantirish jarayoni. Bu jarayonda, kompilyator 10-5-listingda generik funksiya yaratish uchun ishlatgan qadamlarning teskarisini qiladi: kompilyator generik kod chaqiriladigan barcha joylarga qaraydi va generik kod chaqirilgan konkret turlar uchun kod generatsiya qiladi.

Keling, standard kutubxona generik `Option<T>` enum dan foydalanib, bu qanday ishlashini ko'rib chiqamiz:

```rust
let integer = Some(5);
let float = Some(5.0);
```

Rust bu kodni kompilatsiya qilganda, u monomorfizatsiya bajaradi. Bu jarayonda, kompilyator `Option<T>` instancelarda ishlatilgan qiymatlarni o'qiydi va ikkita xil `Option<T>` ni aniqlaydi: biri `i32` va boshqasi `f64`. Shuning uchun, u `Option<T>` generik ta'rifini `i32` va `f64` uchun maxsus ikkita ta'rifga kengaytiradi, shuning generik ta'rifni maxsus turlar bilan almashtiradi.

Kodning monomorfizatsiya qilingan versiyasi quyidagilarga o'xshaydi (kompilyator biz ishlatayotgan nomlardan farqli nomlardan foydalanadi):

<Listing file-name="src/main.rs">

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

</Listing>

Generik `Option<T>` kompilyator yaratgan maxsus ta'riflar bilan almashtiriladi. Chunki Rust generik kodni har bir instancedagi turni ko'rsatadigan kodga kompilatsiya qiladi, generiklardan foydalanish uchun biz hech qanday runtime xarajat to'lamaymiz. Kod ishga tushganda, u har bir ta'rifni qo'lda dublikatsiya qilganimizdek ishlardi. Monomorfizatsiya jarayoni Rust generiklarini runtime da juda samarali qiladi.

{{#quiz ../quizzes/ch10-01-generics.toml}}