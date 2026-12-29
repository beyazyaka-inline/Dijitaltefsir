# Dijitaltefsir — Diğer diller (ayna kopya)

Bu dosyalar, Kur'an-ı Kerim uygulamasının Türkçe dışındaki **metin tefsirlerinin** yedek kopyasıdır.
Uygulama tefsiri önce buradan indirir; burası açılamazsa otomatik olarak asıl kaynağa döner.

- İçerik asıl kaynaklarla **birebir aynıdır** (değiştirilmedi). Dosyalar yalnızca `gzip` ile sıkıştırıldı.
- `spa5k/tafsir_api` setleri (sure başına 114 dosya) tek dosyaya, `{"quran":[{"chapter","verse","text"}]}` biçimine
  ayet ayet aynı kalacak şekilde birleştirildi.
- Hausa, Somalice ve Svahili dosyaları uygulamanın içindeki dosyaların kopyasıdır.

## Kaynaklar

| Dosya (deponun kök dizini, `<ad>.json.gz`) | Eser | Asıl kaynak |
|---|---|---|
| ibn_kathir_en | Tafsir Ibn Kathir (Darussalam, kısaltılmış) | github.com/spa5k/tafsir_api — en-tafisr-ibn-kathir |
| jalalayn_en | Ma'arif al-Qur'an (Mufti Muhammad Shafi) | github.com/sad-adnan/quran-tafsir-json — tafsir_168 |
| wahiduddin_en | Tazkirul Quran (Maulana Wahiduddin Khan) | sad-adnan — tafsir_817 |
| muyassar_ar | et-Tefsîrü'l-Müyesser | sad-adnan — tafsir_16 |
| saadi_ar | Teysîrü'l-Kerîmi'r-Rahmân (es-Sa'dî) | sad-adnan — tafsir_91 |
| tabari_ar | Câmiu'l-Beyân (et-Taberî) | sad-adnan — tafsir_15 |
| qurtubi_ar | el-Câmi' li-Ahkâmi'l-Kur'ân (el-Kurtubî) | sad-adnan — tafsir_90 |
| baghawi_ar | Me'âlimü't-Tenzîl (el-Begavî) | sad-adnan — tafsir_94 |
| tantawi_ar | et-Tefsîrü'l-Vasît (Tantâvî) | sad-adnan — tafsir_93 |
| ibn_kathir_ar | Tefsîru'l-Kur'âni'l-Azîm (İbn Kesîr) | sad-adnan — tafsir_14 |
| tafheem_ur | Tafsir Ibn Kathir (Urduca) | sad-adnan — tafsir_160 |
| bayan_ur | Bayan-ul-Quran (Dr. Israr Ahmed) | sad-adnan — tafsir_159 |
| qutb_ur | Fi Zilal al-Quran (Urduca) | sad-adnan — tafsir_157 |
| saadi_ur | Tafsir as-Sa'di (Urduca) | spa5k — ur-tafsir-as-saadi-urdu |
| ibn_kathir_bn | Tafsir Ibn Kathir (Bengalce) | sad-adnan — tafsir_164 |
| ahsanul_bn | Tafsir Ahsanul Bayaan (Bengalce) | sad-adnan — tafsir_165 |
| zakaria_bn | Tafsir Abu Bakr Zakaria (Bengalce) | sad-adnan — tafsir_166 |
| mukhtasar_bn | el-Muhtasar (Bengalce) | spa5k — bengali-mokhtasar |
| saadi_fa | Tafsir as-Sa'di (Farsça) | spa5k — fr-tafsir-as-saadi (içerik Farsça) |
| mukhtasar_fa | el-Muhtasar (Farsça) | spa5k — persian-mokhtasar |
| saadi_ru | Tafsir as-Sa'di (Rusça, Elmir Kuliev) | spa5k — tafsir-as-saadi-russian |
| saadi_de | Tafsir al-Qur'an al-Karim (M. Rassoul, IB Verlag) | github.com/Mylinde/Tafsir — de_tafsir_complete.json |
| kemenag_id | Tafsir Kemenag RI | github.com/gadingnst/quran-api — data/quran.json |
| mukhtasar_fr | el-Muhtasar (Fransızca) | spa5k — french-mokhtasar |
| mukhtasar_az | el-Muhtasar (Azerice) | spa5k — azeri-mokhtasar |
| mukhtasar_uz | el-Muhtasar (Özbekçe) | spa5k — uzbek-mokhtasar |
| barwani_sw | Sheikh Ali Muhsin Al-Barwani — açıklama notları | quranenc.com — swahili_barawani |
| hausa_gumi | Abubakar Mahmoud Gumi (Hausa) | uygulama içi dosya |
| somali_yacoub | Abdullah Hasan Jacob (Somalice) | uygulama içi dosya |

Eserlerin hakları sahiplerine aittir.

# Mushaf sayfaları (`mushaf/<klasör>/<sayfa>`)

Uygulamadaki indirilebilir mushafların sayfa resimleri. `diyanet_hd` dışındaki resimler asıl kaynakla
**bayt bayt aynıdır**; yalnızca dosya adları sayfa numarasına çevrildi. 23 Aralık 2026'da alındı.

| Klasör | Baskı | Sayfa | Alındığı kaynak (sürüm) |
|---|---|---|---|
| medina_2k | Medine tecvidli, 2560p | 604 | github.com/jahedev/tajweed-quran-pages `1f8a59b8b1` (asıl kaynak: easyquran.com) |
| kfgqpc | Kral Fehd Mushaf Basım Kompleksi, Hafs | 604 | github.com/QuranHub/quran-pages-images `9661ebcedf` (`kfgqpc/hafs-wasat`) |
| warsh | Kral Fehd Mushaf Basım Kompleksi, Verş | 604 | github.com/QuranHub/quran-pages-images `9661ebcedf` (`kfgqpc/warsh`) |
| indopak | Kral Fehd Mushaf Basım Kompleksi, Hint-Pak 15 satır | 610 | github.com/1uc1d23/IndoPak-15-Line-Naskh-Mushaf-Page-Images `a93e894722` |
| indonesia | Endonezya Din İşleri Bakanlığı (Kemenag) | 604 | github.com/aghidayat/quran-halaman-kemenag `c16e667250` |
| diyanet_hd | Diyanet İşleri Başkanlığı, Rahle Boy, bilgisayar hatlı, 5. baskı (2018) | 605 | kuran.diyanet.gov.tr/kuran.pdf (aşağıdaki nota bakın) |

`indopak` klasöründe kapaklar ve sondaki ek sayfalar yoktur: `1.jpg` Fâtiha, `610.jpg` Felak ve Nâs'tır
(kaynaktaki dosya numarası = buradaki numara + 5, baskının üzerinde yazan numara = buradaki numara + 1).

`diyanet_hd` klasörü Diyanet'in PDF'inden üretildi (26 Aralık 2026): PDF'in 2–606. sayfaları `1.webp`–`605.webp` oldu, boş kenarlar
kırpıldı, yazıya ve kenardaki cüz, hizb, secde işaretlerine dokunulmadı. `1.webp` Fâtiha, `605.webp` İhlâs, Felak ve Nâs'tır;
baskının üzerinde yazan numara = buradaki numara - 1. PDF'in SHA-256 özeti: `fa88e87198fa9cadee797cd3ac1d3d41e4c4c7776d97b4fee02c32e0a14cb0f7`.

# Kelime kelime meal (`kelime_meali/<dil>.json.gz`)

Her dosyada 114 surenin ayet ayet, kelime kelime anlamı vardır. Anlamlar kaynaktan alındı; çevrilmedi, eklenmedi.
Boş hücre, kaynağın o kelimeye ayrı bir anlam vermediğini gösterir (çoğu yanındaki kelimeyle birlikte çevrilmiştir).

| Dosya | Eser | Kelime | Alındığı kaynak ve şart |
|---|---|---|---|
| tr | Muhammed Hüseyin, kelime anlamlı Kur'an (Türkçe) | 77.430 | [kuranvemeal.com](https://kuranvemeal.com), "Geliştiriciler için Dosyalar" bölümü. 29 Aralık 2026'da alındı |
| ar | الميسر في غريب القرآن الكريم, Kral Fehd Mushaf Basım Kompleksi (Arapça, yalnız açıklama isteyen kelimeler) | 77.430 (18.109'u açıklamalı) | [Kurumun geliştirici sayfası](https://qurancomplex.gov.sa/quran-developer-platform); kurum dosyayı uygulamaların içeriğinde kullanılması için verir. Word dosyasının SHA-256 özeti `8a7af5decb94ee465b77c0eded05e018c6bf813fc544455bd0faebfcc84a8cb2`. 29 Aralık 2026'da alındı |
| fr | Dr. Usama Nonnenmacher (Fransızca) | 77.430 | github.com/DrUsamaN/CoranMot; kaynak göstererek kullanılabilir, sahibinin onayı olmadan değiştirilmez. 28 Aralık 2026'da alındı |
| ur | Urdu wbw translation, QUL (Tarteel, Inc. ve QUL'a katkıda bulunanlar; düzelti: Naveed Ahmad, Anza) | 77.430 | [Lisans](https://qul.tarteel.ai/resources/translation/urdu-wbw-translation?tab=licence): Kur'an okuma ücretsiz kalır, dosya satılmaz, hatalar QUL'a bildirilir. 28 Aralık 2026'da alındı |
| en | English word by word translation, Dr. Shehnaz Shaikh & Kausar Khatri (İngilizce) | 77.430 | [QUL](https://qul.tarteel.ai/resources/translation/english-word-by-word-translation); sahibinin izniyle. 28 Aralık 2026'da alındı |
| id | Indonesian wbw translation, QuranWBW.com (Endonezce) | 77.430 | [QUL](https://qul.tarteel.ai/resources/translation/indonesian-wbw-translation); QuranWBW.com'un izniyle. 28 Aralık 2026'da alındı |
| bn | Bengali wbw translation, QuranWBW.com (Bengalce) | 77.430 | [QUL](https://qul.tarteel.ai/resources/translation/bengali-wbw-translation); QuranWBW.com'un izniyle. 28 Aralık 2026'da alındı |

Urducada her ayetin sonundaki ayet numarası çıkarıldı. 9 ayette (2:181, 2:275, 5:116, 8:55, 27:12, 29:56, 37:48, 38:3, 38:70) yanlış kelimenin altındaki
anlamlar yerine kondu. 5:116, 4:46 ve 4:63'te eksik veya bir önceki hücrede kalmış harf yerine yazıldı. 10 ayette (3:103, 4:40, 10:61, 20:72, 25:48, 28:69,
31:22, 44:19, 51:32, 57:20) yer değiştirmiş iki anlam düzeltildi. 85 kelimenin altında başka bir kelimenin anlamı veya bozuk yazım vardı; oraya anlam yazılmadı, boş bırakıldı.

İngilizce, Endonezce ve Bengalcede de ayet numaraları çıkarıldı, 3 ayette (2:181, 8:6, 13:37) kelime sırası uygulamadaki metne göre yazıldı.
İngilizcede yer değiştirmiş 2 kelime (13:33) yerine kondu, anlamı yanlış olan 4 kelime (4:48'de "مَا", 5:48'de "عَمَّا", 38:45'te "وَيَعْقُوبَ", 70:28'de "رَبِّهِمْ") boş bırakıldı.
Endonezcede yer değiştirmiş 8 kelime yerine kondu, anlamı yanlış olan 152 kelime boş bırakıldı; Bengalcede yer değiştirmiş 8 kelime yerine kondu, 68 kelime boş bırakıldı.
29 Aralık 2026'da yalnız harf, boşluk, parantez ve iki kez yazılmış kelime hataları da düzeltildi: Urducada 660, İngilizcede 10, Endonezcede 345, Bengalcede 1.105 kelimede.
Kelimelerin anlamı ve çevirenin söz seçimi değiştirilmedi.
Türkçede kaynağın satır sonunda böldüğü kelimeler ("şüp-hesiz") birleştirildi, 101 kelimede harf veya boşluk hatası düzeltildi, anlamı yanlış görünen 23 kelime
(2:143, 6:141 (iki kelime), 6:165, 7:167, 9:86, 10:26, 14:46, 15:79, 19:89, 20:97, 25:30, 34:10, 34:12, 39:9, 40:3, 53:1, 53:6, 53:22, 59:5, 80:41, 89:16, 96:17) boş bırakıldı. Kaynağın iki kelimeye birlikte
verdiği anlam asıl kelimenin altındadır (ör. "مِن قَبْلِكَ": "senden önce" ikinci kelimede); bu yüzden 9.032 hücre boştur.
Fransızcada 17 yanlış anlam ve 21 harf hatası, metnin sahibi Dr. Usama Nonnenmacher'in onayıyla düzeltildi (29 Aralık 2026).
Öteki dillerde yeni anlam yazılmadı.

Kaynakta 37:130 ayetindeki "إِلْ يَاسِينَ" tek kelimedir, burada iki hücredir (ikincisi boş); bu yüzden sayı kaynaktakinden bir fazladır.

Arapça dosya kelime meali değil, küçük bir sözlüktür: 5.091 ayette 11.384 sözün açıklaması vardır. Birkaç kelimelik sözün
açıklaması kelimelerinin hepsine aynen yazılır. Kitaptaki dokuz yazım hatası (bitişik yazılmış "لا", iki kez yazılmış hareke, bir fazla çizgi)
düzeltildi; bir ayet önceye yazılmış 30:50 açıklaması kendi ayetine kondu. Başka değişiklik yoktur.
