# NOTICE — kaynak ve atıf

Bu depo, Mişkat uygulamasının **âyet sesi aynası**dır. Ses dosyaları burada
üretilmedi; katalogdaki kaynağından (everyayah.com `data/<klasör>/` ya da
Diyanet `Sound/<klasör>/`) kopyalandı.

| Kâri kimliği | Ad | Kaynak klasörü | Paket adı |
| --- | --- | --- | --- |
| `tayyaraltikulac` | Tayyar Altıkulaç | `diyanet:ar_TayyarAltikulac` | `tayyaraltikulac-p01.zip` … |
| `ishakdanis` | İshak Danış | `diyanet:ar_ishakdemir` | `ishakdanis-p01.zip` … |
| `mehmetcevik` | Mehmet Çevik | `diyanet:ar_mehmetcevik` | `mehmetcevik-p01.zip` … |
| `davutkaya` | Davut Kaya | `diyanet:ar_davutkaya` | `davutkaya-p01.zip` … |
| `osmansahin` | Hafız Osman Şahin | `diyanet:ar_OsmanSahin` | `osmansahin-p01.zip` … |
| `mahir` | Mahir el-Muaykıli | `everyayah:MaherAlMuaiqly128kbps` | `mahir-p01.zip` … |
| `sudais` | Abdurrahman es-Sudeys | `everyayah:Abdurrahmaan_As-Sudais_192kbps` | `sudais-p01.zip` … |
| `shuraym` | Suud eş-Şüreyim | `everyayah:Saood_ash-Shuraym_128kbps` | `shuraym-p01.zip` … |
| `hudhaify` | Ali el-Huzeyfî | `everyayah:Hudhaify_128kbps` | `hudhaify-p01.zip` … |
| `husary` | Mahmud Halil el-Husarî | `everyayah:Husary_128kbps` | `husary-p01.zip` … |
| `abdulbasit` | Abdülbasit Abdüssamed | `everyayah:Abdul_Basit_Murattal_192kbps` | `abdulbasit-p01.zip` … |
| `minshawi` | Muhammed Sıddık el-Minşâvî | `everyayah:Minshawy_Murattal_128kbps` | `minshawi-p01.zip` … |
| `alafasy` | Mişari el-Afâsî | `everyayah:Alafasy_128kbps` | `alafasy-p01.zip` … |
| `rifai` | Hânî er-Rifâî | `everyayah:Hani_Rifai_192kbps` | `rifai-p01.zip` … |

## Biçim

- Ürün dosyaları **GitHub Releases** altındadır (`v1` etiketi): her kâri,
  250 âyetlik parçalara bölünmüş `<kari>-pNN.zip` paketleri hâlinde.
- Zip içinde dosyalar **kök seviyededir** ve adları `SSSAAA.mp3` biçimindedir
  (sûre üç hane + âyet üç hane). Uygulama adı çözer, zip'teki sıraya güvenmez.
- Paketler **sıkıştırmasızdır**: mp3 zaten sıkıştırılmıştır.
- `MANIFEST.sha256` yayınlanan paketlerin özetlerini taşır.

```bash
sha256sum -c MANIFEST.sha256   # indirilen dist/*.zip ile karşılaştırır
```

## Lisans

everyayah.com, ses dosyaları için dosya bazında bir lisans metni yayınlamıyor.
Diyanet kayıtları ise kurumun kendi yayımladığı arşivdir (`© T.C. Diyanet İşleri
Başkanlığı`) ve kullanım izni süreci Mişkat deposunda `docs/diyanet-basvuru.md`
ile yürütülür. Bu ayna yalnızca **tek bir uygulamanın** çevrimdışı indirmesi için,
kaynağı belirtilerek kopyalanmıştır; ticari kullanım iddiası yoktur. Kayıtların
hak sahibi itiraz ederse ilgili kâri paketleri **yayından kaldırılır** ve uygulama
o kâri için kaynağa döner.

## Kaynaklar

- [everyayah.com](https://everyayah.com) — Arap kârilerin klasörleri ve dosya
  adlandırması (`SSSAAA.mp3`).
- [kuran.diyanet.gov.tr](https://kuran.diyanet.gov.tr) — Türk hafızların âyet
  kayıtları (`Sound/<klasör>/<sûre>_<âyet>.mp3`). Zip içindeki dosya adları yine
  `SSSAAA.mp3`'tür; kaynak adı yalnızca indirme sırasında kullanılır.
- Kayıtların okunuşu/icrası ilgili kârilere aittir; ayna yalnızca dağıtım
  kolaylığı sağlar.
