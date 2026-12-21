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
