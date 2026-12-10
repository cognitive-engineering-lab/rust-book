## Traits: Umumiy Xulq-atvorni Aniqlash

_Trait_ ma'lum turga xos bo'lgan va boshqa turlar bilan ulashish mumkin bo'lgan funksionallikni aniqlaydi. Biz umumiy xulq-atvorni abstrakt tarzda aniqlash uchun traitlardan foydalanishimiz mumkin. Biz generik tur ma'lum xulq-atvorga ega bo'lgan har qanday tur bo'lishi mumkinligini ko'rsatish uchun _trait boundlardan_ foydalanishimiz mumkin.

> E'tibor: Traitlar boshqa tillarda ko'pincha _interfeyslar_ deb ataladigan xususiyatga o'xshash, garchi ba'zi farqlar mavjud.

### Trait Aniqlash

Tur xulq-atvori shu turda chaqirishimiz mumkin bo'lgan metodlardan iborat. Turli turlarga bir xil metodlarni chaqira olsak, ular bir xil xulq-atvorni ulashadi. Trait ta'riflari ma'lum maqsadga erishish uchun zarur bo'lgan xulq-atvolar to'plamini aniqlash uchun metod imzolarini birga guruhlash usulidir.

Misol uchun, aytaykin, turli xil va miqdordagi matnlarni saqlovchi bir nechta structlarimiz bor: ma'lum bir joyda saqlangan yangiliklar hikoyasini saqlovchi `NewsArticle` struct va 280 ta belgidan ko'p bo'lmaydigan, yangi post, repost yoki boshqa postga javob ekanligini ko'rsatadigan metadataga ega bo'lgan `SocialPost`.

Biz `NewsArticle` yoki `SocialPost` instancelarda saqlanishi mumkin bo'lgan ma'lumotlarning xulosalarini ko'rsata oladigan `aggregator` nomli media agregator kutubxona crate yaratmoqchimiz. Buni qilish uchun, har bir turdan xulosa kerak, va biz instance da `summarize` metodini chaqirib xulosa so'raymiz. 10-12-listing ushbu xulq-atvorni ifodalovchi public `Summary` trait ta'rifini ko'rsatadi.

<Listing number="10-12" file-name="src/lib.rs" caption="`summarize` metod tomonidan taqdim etilgan xulq-atvordan iborat `Summary` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

Bu yerda, biz `trait` kalit so'zidan foydalanib trait e'lon qilamiz va keyin trait nomi, bu holda `Summary`. Biz traitni `pub` ham e'lon qilamiz, shunda bu cratega bog'liq cratelar ham bu traittan foydalana oladi, bir nechta misollarda ko'rib chiqamiz. Figurali qavslar ichida, ushbu traitni implement qiluvchi turlar xulq-atvorlarini tavsiflovchi metod imzolarini e'lon qilamiz, bu holda bu `fn summarize(&self) -> String`.

Metod imzosidan so'ng, figurali qavslar ichida implementatsiya taqdim etish o'rniga, nuqta-vergul ishlatamiz. Ushbu traitni implement qiluvchi har bir tur metod tanasi uchun o'z maxsus xulq-atvorini ta'minlashi kerak. Kompilyator `Summary` traitga ega bo'lgan har qanday tur ushbu imzoga aniq mos keladigan `summarize` metodga ega bo'lishini ta'minlaydi.

Trait tanasida bir nechta metodlar bo'lishi mumkin: metod imzolari har biri alohida qatorda, va har bir qator nuqta-vergul bilan tugaydi.

### Traitni Turda Implement Qilish

Endi `Summary` trait metodlarining kerakli imzolarini aniqlaganimizdan so'ng, uni media agregatorimizdagi turlarda implement qilishimiz mumkin. 10-13-listing `NewsArticle` struct da `Summary` trait implementatsiyasini ko'rsatadi, u sarlavha, muallif va joylashuvdan foydalangan holda `summarize` qaytish qiymatini yaratadi. `SocialPost` struct uchun, biz `summarize` ni foydalanuvchi nomi va postning to'liq matnini deb aniqlaymiz, post mazmuni allaqachon 280 belgiga cheklangan deb faraz qilib.

<Listing number="10-13" file-name="src/lib.rs" caption="`NewsArticle` va `SocialPost` turlarida `Summary` traitni implement qilish">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

Traitni turda implement qilish oddiy metodlarni implement qilishga o'xshash. Farq shundaki, `impl` dan so'ng, implement qilmoqchi bo'lgan trait nomini qo'yamiz, keyin `for` kalit so'zini ishlatamiz, va keyin traitni implement qilmoqchi bo'lgan tur nomini ko'rsatamiz. `impl` bloki ichida trait ta'rifida aniqlangan metod imzolarini qo'yamiz. Har bir imzodan keyin nuqta-vergul qo'shish o'rniga, figurali qavslar va maxsus tur uchun traitness metodlarining xulq-atvorini to'ldiruvchi metod tanasini qo'yamiz.

Endi kutubxona `NewsArticle` va `SocialPost` da `Summary` traitni implement qilgan bo'lsa, crating foydalanuvchilari `NewsArticle` va `SocialPost` instancelarda trait metodlarni oddiy metodlarni chaqirganimiz kabi chaqirishlari mumkin. Yagona farq shundaki, foydalanuvchi turlarni ham, traitni ham scopedaga olib kelishi kerak. Bu yerda binary crate `aggregator` kutubxona cratemizdan qanday foydalanishi mumkinligi misoli:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

Bu kod `1 new post: horse_ebooks: of course, as you probably already know, people` ni chop etadi.

`aggregator` cratega bog'liq bo'lgan boshqa cratelar ham o'z turlarida `Summary` ni implement qilish uchun `Summary` traitni scopedaga olib kelishi mumkin. E'tiborlanishi kerak bo'lgan bir cheklov shundaki, biz traitni turda faqat trait yoki tur yoki ikkalasi ham bizning cratemizga mahalliy bo'lsa implement qilishimiz mumkin. Masalan, biz `SocialPost` kabi maxsus turda standard kutubxona traitlari seperti `Display` ni `aggregator` crate funksionalligi qismi sifatida implement qilishimiz mumkin, chunki `SocialPost` turi bizning `aggregator` cratemizga mahalliy. Biz shuningdek `aggregator` cratemizda `Vec<T>` da `Summary` ni implement qilishimiz mumkin, chunki `Summary` trait bizning `aggregator` cratemizga mahalliy.

Ammo biz tashqi traitlarni tashqi turlarda implement qila olmaymiz. Masalan, `aggregator` cratemizda `Vec<T>` da `Display` traitni implement qila olmaymiz, chunki `Display` va `Vec<T>` ikkalasi ham standard kutubxonada aniqlangan va bizning `aggregator` cratemizga mahalliy emas. Bu cheklov _coherence_ deb ataladigan xususiyatning qismi, va aniqrog'i _orphan rule_, shuning uchun shunday nomlangan, chunki ota-tur mavjud emas. Bu qoida boshqa odamlarning kodi sizning kodingizni va aksincha buzishini ta'minlaydi. Qoida bo'lmasa, ikkita crate bir xil tur uchun bir xil traitni implement qilishi mumkin edi, va Rust qaysi implementatsiyadan foydalanishni bilmas edi.

### Default Implementatsiyalar

Ba'zan traitdagi ba'zi yoki barcha metodlar uchun default xulq-atvorni bo'lish foydali, har bir turda barcha metodlar uchun implementatsiyalarni talab qilish o'rniga. Keyin, traitni maxsus turda implement qilganimizda, har bir metodning default xulq-atvorini saqlab qolish yoki bekor qilishimiz mumkin.

10-14-listingda, faqat metod imzosini aniqlaganimizda qilganimizdek, `Summary` traitning `summarize` metodiga default satr ko'rsatamiz, 10-12-listingda qilganimizdek.

<Listing number="10-14" file-name="src/lib.rs" caption="`summarize` metodning default implementatsiyasi bilan `Summary` trait aniqlash">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

`NewsArticle` instancelarni xulosa qilish uchun default implementatsiyadan foydalanish uchun, biz `impl Summary for NewsArticle {}` bilan bo'sh `impl` bloki ko'rsatamiz.

Biz endi `NewsArticle` da to'g'ridan-to'g'ri `summarize` metodni aniqlab turmasak ham, biz default implementatsiya ta'minladik va `NewsArticle` `Summary` traitni implement qiladi deb ko'rsatdik. Natijada, biz hali ham `NewsArticle` instance da `summarize` metodni chaqira olamiz, mana shunday:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

Bu kod `New article available! (Read more...)` ni chop etadi.

Default implementatsiya yaratish 10-13-listingda `SocialPost` da `Summary` implementatsiyasini o'zgartirishni talab qilmaydi. Sababi default implementatsiyani bekor qilish sintaksisi default implementatsiyaga ega bo'lmagan trait metodini implement qilish sintaksisi bilan bir xil.

Default implementatsiyalar boshqa metodlarni, hatto ular default implementatsiyaga ega bo'lmasa ham, shu traitda chaqira oladi. Shu tarzda, trait ko'p foydali funksionallik ta'minlashi va implementatorlardan faqat kichik qismini ko'rsatishni talab qilishi mumkin. Masalan, biz `Summary` trait `summarize_author` metodga ega bo'lishini aniqlashimiz mumkin, uning implementatsiyasi talab qilinadi, va keyin `summarize_author` metodni chaqiradigan default implementatsiyaga ega `summarize` metodni aniqlashimiz mumkin:

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

Bu versiyadagi `Summary` dan foydalanish uchun, biz traitni turda implement qilganda faqat `summarize_author` ni aniqlashimiz kerak:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

`summarize_author` ni aniqlaganimizdan so'ng, biz `SocialPost` struct instancelarda `summarize` ni chaqira olamiz, va `summarize` default implementatsiyasi biz ta'minlagan `summarize_author` ta'rifini chaqiradi. Chunki biz `summarize_author` ni implement qildik, `Summary` trait `summarize` metod xulq-atvorini bizga qo'shimcha kod yozishni talab qilmasdan berdi. Bu qanday ko'rinadi:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

Bu kod `1 new post: (Read more from @horse_ebooks...)` ni chop etadi.

E'tibor bering, shu metodning bekor qiluvchi implementatsiyasidan default implementatsiyani chaqirish imkonsiz.

{{#quiz ../quizzes/ch10-02-traits-sec1.toml}}

### Traitlar Parametr sifatida

Traitlarni qanday aniqlash va implement qilishni bilganingizdan so'ng, biz ko'p turdagi turlarni qabul qiladigan funksiyalarni aniqlash uchun traitlardan qanday foydalanishni o'rganishimiz mumkin. Biz 10-13-listingda `NewsArticle` va `SocialPost` turlarida implement qilgan `Summary` traitdan foydalanib, `item` parametridagi `summarize` metodni chaqiruvchi `notify` funksiyasini aniqlaymiz, bu `Summary` traitni implement qiladigan biror tur. Buni qilish uchun, biz `impl Trait` sintaksisidan foydalanamiz, mana shunday:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

`item` parametri uchun konkret tur o'rniga, biz `impl` kalit so'zi va trait nomini ko'rsatamiz. Bu parametr ko'rsatilgan traitni implement qiladigan har qanday tur qabul qiladi. `notify` tanasida, `Summary` traitdan keladigan har qanday metodni, masalan `summarize` ni `item` da chaqira olamiz. Biz `notify` ni chaqira olamiz va istalgan `NewsArticle` yoki `SocialPost` instance uzatamiz. Kod funksiyani `String` yoki `i32` kabi boshqa turlar bilan chaqirsa kompilatsiya qilinmaydi, chunki bu turlar `Summary` ni implement qilmaydi.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### Trait Bound Sintaksis

`impl Trait` sintaksisi oddiy holatlar uchun ishlaydi ammo aslida _trait bound_ deb nomlanuvchi uzunroq shakl uchun shakar; u mana shunday ko'rinadi:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

Bu uzunroq shakl oldingi bo'limdagi misolga ekvivalent ammo ko'proq so'zli. Biz generic tur parametri e'lonidan so'ng ichki qism va burchakli qavslar ichida trait boundlarni qo'yamiz.

`impl Trait` sintaksisi qulay va oddiy holatlarda ko'proq ixcham kod qiladi, to'liq trait bound sintaksisi boshqa holatlarda ko'proq murakkablikni ifodalashi mumkin. Masalan, biz ikkita parameter `Summary` ni implement qilishi mumkin. Buni `impl Trait` sintaksisi bilan qilish mana shunday:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

`impl Trait` dan foydalanish ushbu funksiyaga `item1` va `item2` ga turli turlarga ruxsat berishini xohlasak mos keladi (ikkalasi ham `Summary` ni implement qilgan turlar bo'lsa). Biroq, ikkita parameterga bir xil tur majburlashni xohlasak, biz trait bounddan foydalanishimiz kerak, mana shunday:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

`item1` va `item2` parametrlar turi sifatida ko'rsatilgan generik tur `T` funksiyani shunday cheklaydi, `item1` va `item2` uchun argument sifatida uzatilgan qiymatning konkret turi bir xil bo'lishi kerak.

#### Bir Nechta Trait Boundlarni `+` Sintaksisi bilan Ko'rsatish

Biz bir nechta trait bound ham ko'rsatishimiz mumkin. Aytaykin, biz `notify` ga `item` da `summarize` dan tashqari display formatlashdan ham foydalanishni xohlaymiz: biz `notify` ta'rifida `item` ham `Display` ham `Summary` ni implement qilishi kerakligini ko'rsatamiz. Buni `+` sintaksisidan foydalanib qilishimiz mumkin:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

`+` sintaksisi generic turlardagi trait boundlar uchun ham yaroqli:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

Ikkitita trait bound ko'rsatilganda, `notify` tanasi `summarize` ni chaqira va `{}` dan foydalanib `item` ni formatlashi mumkin.

#### `where` Clauslar bilan Aniqroq Trait Boundlar

Ko'p trait boundlar ishlatish o'z kamchiliklariga ega. Har bir generik o'z trait boundlariga ega, shuning uchun ko'p generik tur parametrlari bo'lgan funksiyalar funksiya nomi va parametrlar ro'yxati o'rtasida ko'p trait bound ma'lumotlarini o'z ichiga olishi mumkin, bu funksiya imzosini o'qishni qiyinlashtiradi. Bu sababli, Rust da trait boundlarni funksiya imzosidan keyin `where` claus ichida ko'rsatish uchun alternativ sintaksis mavjud. Shuning uchun, buniy yozish o'rniga:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

biz `where` clausdan foydalanishimiz mumkin, mana shunday:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

Bu funksiya imzosi kamroq to'liq: funksiya nomi, parametrlar ro'yxati va qaytish turi birga, ko'p trait boundlari bo'lgan funksiyaga o'xshash.

### Traitlarni Implement Qiluvchi Tiplarni Qaytarish

Biz shuningdek traitni implement qiladigan tur qiymatini qaytarish uchun return pozitsiyasida `impl Trait` sintaksisidan foydalanishimiz mumkin, mana shunday ko'rsatilgan:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

Qaytish turi uchun `impl Summary` dan foydalanish orqali, biz `returns_summarizable` funksiyasi konkret turini nomlamasdan `Summary` traitni implement qiladigan biror tur qaytaradi deb ko'rsatamiz. Bu holda, `returns_summarizable` `SocialPost` qaytaradi, lekin bu funksiyani chaqiruvchi kod buni bilishi shart emas.

Faqat implement qilgan traiti bilan qaytish turini ko'rsatish imkoniyati 13-bobda ko'rib chiqamiz closures va iterators kontekstida ayniqsa foydali. Closures va iterators faqat kompilyator biladigan yoki ko'p yozish uchun juda uzun turlar yaratadi. `impl Trait` sintaksisi sizga `Iterator` traitni implement qiladigan tur qaytaruvchi funksiyani ixcham ko'rsatish imkonini beradi, juda uzun tur yozish kerak bo'lmasdan.

Biroq, siz faqat bitta tur qaytarayotgan bo'lsangiz `impl Trait` dan foydalana olasiz. Masalan, bu kod `NewsArticle` yoki `SocialPost` ni `impl Summary` sifatida ko'rsatilgan qaytish turi bilan qaytarish ishlamaydi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

`NewsArticle` yoki `SocialPost` ni qaytarish ruxsat berilmaydi, chunki kompilyatorda `impl Trait` sintaksisi qanday implement qilinishi haqida cheklovlar bor. 18-bobda [“Turli Xil Tiplarning Qiymatlari Uchun Ruxsat Beruvchi Trait Ob'ektlardan Foydalanish”][using-trait-objects-that-allow-for-values-of-different-types]<!-- ignore --> bo'limida bu xulq-atvor bilan funksiyani yozishni ko'rib chiqamiz.

### Trait Boundlar Yordamida Shartli Metodlar Implement Qilish

Generic tur parametrlari bilan `impl` blokida trait bounddan foydalanib, biz ko'rsatilgan traitlarni implement qiluvchi turlar uchun shartli metodlarni implement qilishimiz mumkin. Masalan, 10-15-listing `Pair<T>` turi doim `Pair<T>` yangi instance qaytaradigan `new` funksiyani implement qiladi (5-bobda [“Metodlarni Aniqlash”][methods] bo'limidan eslang `Self` bu `impl` block turining type alias, bu holda bu `Pair<T>`). Ammo keyingi `impl` blokida, `Pair<T>` faqat ichki tur `T` taqqoslash _va_ chop etishga ruxsat beruvchi `Display` traitni implement qilganda `cmp_display` metodni implement qiladi.

<Listing number="10-15" file-name="src/lib.rs" caption="Trait boundlarga qarab generik turda shartli metodlar implement qilish">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

Biz shuningdek boshqa traitni implement qiluvchi har qanday tur uchun traitni shartli implement qilishimiz mumkin. Trait boundsni qondiradigan har qanday turda trait implementatsiyasi _blanket implementations_ deb ataladi va Rust standard kutubxonasida keng qo'llaniladi. Masalan, standard kutubxona `Display` traitni implement qiladigan har qanday turda `ToString` traitni implement qiladi. Standard kutubxonadagi `impl` block ushbu kodga o'xshaydi:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

Standard kutubxona bu blanket implementatsiyaga ega bo'lgani uchun, biz `Display` traitni implement qiladigan har qanday turda `ToString` traitda aniqlangan `to_string` metodni chaqira olamiz. Masalan, biz butun sonlarni ularga mos `String` qiymatlariga aylantira olamiz chunki butun sonlar `Display` ni implement qiladi:

```rust
let s = 3.to_string();
```

Blanket implementatsiyalar trait hujjatlarida “Implementors” bo'limida paydo bo'ladi.

Traitlar va trait boundlar bizga dublikatsiyani kamaytirish uchun generik tur parametrlaridan foydalanadigan kod yozish, lekin shuningdek kompilyatorga generik tur ma'lum xulq-atvorga ega bo'lishini xohlayotganimizni ko'rsatish imkonini beradi. Kompilyator keyin trait bound ma'lumotlaridan foydalanib, kodimiz bilan ishlatilgan barcha konkret turlar to'g'ri xulq-atvorni ta'minlayotganini tekshira oladi. Dinamik yozilgan tillarda, biz metodni uni aniqlagan turda chaqirmasak runtime da xato olamiz. Ammo Rust bu xatolarni kompilatsiya vaqtiga ko'chiradi, shunda kodimiz ishga tushishdan oldin muammolarni tuzatishga majburmiz. Bundan tashqari, biz runtime da xulq-atvorni tekshiradigan kod yozishimiz shart emas, chunki biz allaqachon kompilatsiya vaqtida tekshirganmiz. Bunisi generiklar moslashuvchanligini tashlamasdan ishlash tezligini yaxshilaydi.

{{#quiz ../quizzes/ch10-02-traits-sec2.toml}}

[using-trait-objects-that-allow-for-values-of-different-types]: ch18-02-trait-objects.html#using-trait-objects-that-allow-for-values-of-different-types
[methods]: ch05-03-method-syntax.html#defining-methods