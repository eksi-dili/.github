# Eksi kütüphaneleri

**Eksi (-i)**, Türkçe yazılan, derlenen bir programlama dilidir:

```eksi
"github.com/eksi-dili/iban" kullan

no = girdi("IBAN: ")
iban.geçerli_mi(no) ise:
    $"{iban.biçimle(no)} geçerli" yazdır
```

Bu sayfadaki kütüphaneler Türkiye'nin gündelik işleri için yazıldı. Hepsi açık kaynak (MIT), testli ve Türkçe.

## Kütüphaneler

| Kütüphane | Ne yapar | Kurulum |
|---|---|---|
| [tckn](https://github.com/eksi-dili/tckn) | T.C. kimlik numarası denetimi (11 hane, denetim haneleri) | `eksi al github.com/eksi-dili/tckn` |
| [iban](https://github.com/eksi-dili/iban) | IBAN doğrulama (75 ülke, mod-97), dörderli biçimleme, Türkiye banka kodu | `eksi al github.com/eksi-dili/iban` |
| [sayi_yazi](https://github.com/eksi-dili/sayi_yazi) | Sayıyı yazıya çevirme: tutar (lira/kuruş), çek için bitişik yazım, sıra sayıları | `eksi al github.com/eksi-dili/sayi_yazi` |
| [tatiller](https://github.com/eksi-dili/tatiller) | Resmî tatiller, dinî bayramlar, kamu idari izinleri, iş günü hesabı | `eksi al github.com/eksi-dili/tatiller` |

### tckn
```eksi
tckn.geçerli_mi("10000000146") yazdır      # doğru (biçimce geçerli bir deneme numarası)
tckn.sorunu("12345678901") yazdır          # neden geçersiz olduğunu söyler
```
Yalnızca biçimi denetler; numaranın gerçek bir kişiye ait olduğunu göstermez.

### iban
```eksi
iban.sorunu("TR33 0006 1005 1978 6457 8413 27") yazdır   # denetim haneleri tutmuyor (yazım hatası olabilir)
iban.biçimle("tr330006100519786457841326") yazdır        # TR33 0006 1005 1978 6457 8413 26
iban.banka_kodu("TR330006100519786457841326") yazdır     # 00061
```

### sayi_yazi
```eksi
sayi_yazi.tutar(18450.30) yazdır   # on sekiz bin dört yüz elli lira otuz kuruş
sayi_yazi.bitişik(18450) yazdır    # onsekizbindörtyüzelli
sayi_yazi.sıra(4) yazdır           # dördüncü
```

### tatiller
```eksi
tatiller.adı("2026-05-27") yazdır                  # Kurban Bayramı 1. gün
tatiller.idari_izin_mi("2026-05-25") yazdır        # doğru (yalnızca kamu)
tatiller.iş_günü_ekle("2026-05-22", 10) yazdır     # 2026-06-10
```
Bilinen yıllar: 2026, 2027. İdari izin resmî tatil sayılmaz; yasal süreleri durdurmaz.

## Kullanmak

1. Programın klasöründe kütüphaneyi indir: `eksi al github.com/eksi-dili/iban`
   (Sürümü ve SHA-256 özeti `eksi.kilit` dosyasına yazılır; derleyici internete hiç çıkmaz.)
2. Kodda kullan: `"github.com/eksi-dili/iban" kullan`, sonra `iban.geçerli_mi(...)`.
3. Klasördeki kütüphaneleri görmek için: `eksi paketler`

## Kendi kütüphaneni yazmak

```
eksi yeni-kütüphane adı      # iskeleti kurar: adı.eksi, ornek.eksi, BENIOKU.md, eksi.paket
eksi test adı.eksi           # testleri çalıştırır
eksi yayınla                 # yayına hazır mı denetler, yapılacakları söyler
```

Kütüphaneyi herkese açık bir GitHub deposuna koyup `v0.1.0` gibi bir sürüm etiketi vermen yeterli.
Bu listeye eklenmesini istersen bir konu (issue) aç.

## Sırada

- SQLite veritabanı ve Excel (xlsx) okuma/yazma
