# chinese-veri

"[Lian · 字迹](https://play.google.com/store/apps/details?id=com.balicik.lian)" uygulamasının (eski adı Hanzi Defteri) **bulaşıcı lisanslı veri
dosyaları**. Bu depo bir kütüphane değil; tek işi Arphic Public License,
CC BY-SA 4.0 ve CC BY-NC-SA 3.0'ın *"türetilmiş hâli erişilebilir olsun"* şartını
karşılamak.

Kaynak, lisans ve sınırların tamamı: [NOTICE](NOTICE) ·
lisans metinleri: [licenses/](licenses/)

| dosya | ne | lisans |
|---|---|---|
| `veri/strokes.js` | 4.454 karakterin vuruş verisi (SVG yolları + medians) | Arphic Public License |
| `veri/en.js` | 32.975 kelimenin İngilizce anlamı | CC BY-SA 4.0 (bir kısmı LGPL 3.0) |
| `veri/ru/anlam.js` | 38.535 kelimenin Rusça anlamı | CC BY-SA 4.0 |
| `veri/ru/cumle.js` | 45.589 örnek cümlenin Rusçası | CC BY-SA 4.0 |
| `veri/ru/kalip.js` | 25.395 konuşma kalıbının Rusçası | CC BY-SA 4.0 |
| `veri/ru/parca.js` | 1.093 karakter parçasının Rusça adı | CC BY-SA 4.0 |
| `veri/ru/not.js` | 1.029 satır Çince dil bilgisi notunun Rusçası | CC BY-SA 4.0 |
| `veri/ru/kok.js` | arama için Rusça çekim biçimleri | CC BY-SA 4.0 |
| `paket/ru/*.txt` | aynı Rusça sözlüğün uygulamanın indirdiği parçaları; ad, içeriğin SHA-256 özeti. ⚠ Eskisi silinmez: güncellenmemiş uygulama onu ister | CC BY-SA 4.0 |
| `ac/sozluk-tr-1.json` · `-tr-2` · `-en-1` · `-en-2` | paylaşım sayfasının sözlüğü, dil başına iki kat (1: HSK 1–6 · 2: geri kalan): 38.535 kayıt (pinyin · anlam · HSK seviyesi) | CC BY-SA 4.0 (İngilizce anlamlar `veri/en.js` ile aynı kaynaklardan) |
| `veri/grammar.js` | 311 gramer kalıbı (HSK 1-4), 3.662 örnek cümle; uygulamada artık yok | CC BY-NC-SA 3.0 — **ticari kullanım yok** |

---

## Arphic PL §2(a) — nasıl ve ne zaman değiştirildi

> *"You must insert a prominent notice in each modified file stating how
> and when you changed that file."*

### `veri/strokes.js` — 2026-09-04, son güncelleme 2026-12-26

Üstkaynak: Arphic PL KaitiM GB / AR PL UKai TrueType fontları
(Copyright © 1999 Arphic Technology Co., Ltd.), `skishore/makemeahanzi`
projesinin `graphics.txt` dosyası üzerinden.

Yapılan değişiklikler:

1. **Biçim dönüşümü.** Satır başına bir JSON nesnesi olan `graphics.txt`
   biçimi, tek bir JavaScript nesne sabitine (`export const HWDATA`)
   dönüştürüldü. Veri içeriği (yol dizgeleri ve median dizileri)
   değiştirilmedi.
2. **Alt kümeleme.** Yalnız uygulamanın sözlüğünde geçen karakterler
   tutuldu: ilk yayında 1.187, 2026-12-26'da 4.454.
3. **Alan seçimi ve ekleme.** `graphics.txt`ten `strokes` ve `medians`
   alındı; `radStrokes` (radikalin vuruşları) `chanind/hanzi-writer-data`dan
   eklendi, o da makemeahanzi türevidir.

Glif çizimlerine, koordinatlara veya vuruş sırasına **hiçbir müdahale
yapılmadı** — dönüşüm biçimsel ve seçicidir.

Karşılaştırıldı (2026-12-26): 4.454 karakterin `strokes` ve `medians`
alanları `graphics.txt` ile birebir aynı.

### `veri/en.js` — 2026-09-04, son güncelleme 2026-12-30

Üstkaynak: CC-CEDICT (MDBG), `drkameleon/complete-hsk-vocabulary`
derlemesi üzerinden; ve tek karakterlerin bir kısmında
`skishore/makemeahanzi` `dictionary.txt` (Unihan + CJKlib türevi).
Bu iki kaynaktan bugün 3.531 kayıt var; kalan 29.444 kayıt elle yazıldı.

Yapılan değişiklikler:

1. **Okunuşa göre anlam seçimi.** Çok okunuşlu kayıtlarda, sözlüğümüzün
   pinyin alanına karşılık gelen okunuşun anlamı seçildi.
2. **Sözlükbilim notlarının elenmesi.** `variant of…`, `see…`,
   `used in…`, `abbr. for…`, `bound form…`, `surname…` ile başlayan
   karşılıklar atıldı.
3. **Kısaltma ve biçimlendirme.** Karşılıklar kısaltıldı, ayraç `;`
   olarak birleştirildi, İngilizce metnin içindeki Çince karakterler
   temizlendi.
4. **Alt kümeleme.** Yalnız uygulamanın sözlüğündeki kelimeler.
5. **Elle yazım** (2026-09-24 → 2026-12-30). 27.234 kayıt (çoğu sözlüğe
   sonradan giren kelimeler) kaynaktan alınmadı, elle yazıldı; 2.210 kayıt da
   incelemede elle düzeltildi.

Kaynaktan gelen anlamlar İngilizce'den İngilizce'ye alındı; çeviri yapılmadı.

### `veri/ru/` — 2026-12-26, son güncelleme 2026-12-30

Rusça karşılıklar ve cümle çevirileri uygulama için yazıldı. Vurgu
işaretleri OpenRussian'dan (`Badestrand/russian-dictionary`, CC BY-SA 4.0)
makineyle kondu, küçük bir kısmı elle. `kok.js`in çekim biçimleri de oradan
derlendi. `cumle.js`in anahtarı olan Çince
cümlelerin bir kısmı Tatoeba'dan (CC BY 2.0) seçildi. Ayrıntı [NOTICE](NOTICE).

### `ac/sozluk-<dil>-<kat>.json` — 2026-11-11, son güncelleme 2026-12-30

Paylaşılan deste ve kelime bağlantılarının web sayfası (`ac/index.html`,
kaynağı ana depoda `site/ac/`) okuyanın dilindeki dosyayı okur. Ana depodaki
`scripts/site-sozluk.mjs` üretir: uygulamanın sözlüğünden üç sütun
(pinyin, o dildeki anlam, HSK seviyesi) seçilir, tek satırlık JSON'a
yazılır, anahtarlar kod noktası sırasına dizilir ve kayıtlar seviyeye göre
iki dosyaya bölünür (1: HSK 1–6 · 2: geri kalan). Anlam metinleri
değiştirilmedi. İngilizce anlamlar CC-CEDICT türevidir (CC BY-SA 4.0).
`ac/kapak.png` bağlantı önizleme görselidir (uygulamanın mağaza görseli).

### `veri/grammar.js` — 2026-07-18 / 2026-07-20, atıf 2026-09-16

Bu veri 2026-11-29'da uygulamadan çıktı; dosya, daha önce dağıtılan
sürümler için burada duruyor.

Üstkaynak: **AllSet Learning Chinese Grammar Wiki**
(https://resources.allsetlearning.com/chinese/grammar/), © 2011-2026
AllSet Learning, CC BY-NC-SA 3.0; `krmanik/Chinese-Grammar` derlemesi
üzerinden.

Yapılan değişiklikler:

1. **Alan seçimi.** Her kalıptan başlık, yapı, kullanım etiketleri ve
   örnek cümleler (Çince, pinyin, İngilizce) alındı.
2. **Eklenen alanlar.** Elle yazılmış kısa Türkçe başlık (`tr`), kimlik
   (`id`) ve HSK 3.0 seviyesi (`lv`).

⚠ Pinyin alanı kaynaktan olduğu gibi geldi ve bilinen okunuş hataları
taşıyor (ör. 都 → dū); düzeltilmedi.

---

## Bu dosyaları kullanmak isteyenler

Serbestsiniz — lisansların koşullarına uyduğunuz sürece. `strokes.js`
için Arphic PL, `en.js` ve `ru/` için CC BY-SA 4.0, `grammar.js` için
CC BY-NC-SA 3.0 geçerli; hepsi türetilmiş hâlin aynı lisansla erişilebilir kalmasını
istiyor. `grammar.js` **ticari amaçla kullanılamaz** — AllSet Learning'e
göre reklamdan gelir getiren site ve uygulamalar da buna dahil.

`veri/en.js` iki lisansı karıştırdığı için (bkz. NOTICE) ayrıştırılmış
hâline ihtiyacınız varsa, kayıt başına kaynak bilgisi uygulamanın
üretecinden yeniden türetilebilir.
