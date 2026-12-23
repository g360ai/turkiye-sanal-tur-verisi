# Veri Sözlüğü

`data/isletmeler.csv`, `data/isletmeler.json` ve `data/isletmeler.geojson` dosyalarındaki
alanların tanımı. Üç dosya aynı kayıtları taşır; GeoJSON'da `enlem`/`boylam` alanları
`geometry` içinde durur, kalan alanlar `properties` altındadır.

Sürüm **2026.12** · **1567** kayıt (Türkiye 1484, Kanada 83)

## Alanlar

| Alan | Tip | Dolu | Açıklama | Örnek |
|---|---|---|---|---|
| `id` | metin | 1567 / 1567 | Kayıt anahtarı. `il_ilce_ad` biçiminde üretilmiş yazı-anahtarı; tur adresinde de geçer. | `bolu_mengen_the_uzar_coffee` |
| `ad` | metin | 1567 / 1567 | İşletme adı, Google İşletme Profilindeki hâliyle. | `The Uzar Coffee` |
| `ulke` | metin | 1567 / 1567 | `TR` veya `CA`. Özet tabloları yalnızca `TR` kayıtlarını sayar. | `TR` |
| `il` | metin | 1567 / 1567 | İl. Kanada kayıtlarında eyalet adı (`Alberta`, `Saskatchewan`). | `Bolu` |
| `ilce` | metin | 1567 / 1567 | İlçe. Yazım birliği uygulanmıştır (bkz. METODOLOJI.md, bölüm 4). | `Mengen` |
| `sektor_kod` | metin | 1567 / 1567 | Birincil sektör kodu. Tam liste: `data/sektorler.csv`. | `kafe` |
| `sektor` | metin | 1567 / 1567 | Sektör kodunun okunabilir adı. | `Kafe` |
| `google_puan` | ondalık | 1514 / 1567 | Google İşletme Profili puanı, 0–5. Derleme anındaki değerdir. | `4.6` |
| `google_yorum_sayisi` | tam sayı | 1566 / 1567 | Google yorum sayısı. Derleme anındaki değerdir. | `68` |
| `enlem` | ondalık | 1565 / 1567 | WGS84 enlem. | `40.9571467` |
| `boylam` | ondalık | 1565 / 1567 | WGS84 boylam. | `32.0850739` |
| `google_cid` | metin | 1564 / 1567 | Google Haritalar kalıcı işletme kimliği. Eşleştirmede bunu tercih edin. | `503946768474070321` |
| `google_place_id` | metin | 1563 / 1567 | Google Places kimliği. Zaman içinde değişebilir. | `ChIJ...` |
| `tur_url` | metin | 1567 / 1567 | İşletmenin sanal tur sayfası. | `https://g360.ai/vr/&lt;id&gt;` |
| `sektor_etiketleri` | metin listesi | 1567 / 1567 | Tüm sektör etiketleri. CSV'de `\|` ile ayrık, JSON'da dizi. İlki `sektor_kod` ile aynıdır. | `turistik\|ozel` |
| `sahne_sayisi` | tam sayı | 1566 / 1567 | Turdaki 360° sahne sayısı. Turun büyüklüğünü gösterir. | `6` |
| `street_view_var` | 0/1 | 1567 / 1567 | Tur Google Street View'da da yayınlı mı. CSV'de `1`/`0`, JSON'da `true`/`false`. Türkiye'de 1.476 kayıtta `1`. | `1` |
| `cekim_yili` | tam sayı | 391 / 1567 | Çekim yılı. Yalnızca saha kaydı bulunan kayıtlarda doludur. | `2024` |
| `yayin_yili` | tam sayı | 1506 / 1567 | Yayın yılı. Yalnızca yayın kaydı bulunan kayıtlarda doludur. | `2026` |

**Boş değerler.** CSV'de boş hücre, JSON'da `null`. Puanı olmayan kayıtlar ortalama
hesaplarına katılmaz.

**Kodlama.** Tüm dosyalar UTF-8'dir; CSV ayracı virgül, satır sonu `
`.

## Özet tabloları

| Dosya | Anahtar | Kapsam |
|---|---|---|
| `ozet-sektor.csv` | `sektor_kod` | Yalnızca Türkiye |
| `ozet-il.csv` | `il` | Yalnızca Türkiye |
| `ozet-ilce.csv` | `il` + `ilce` | Yalnızca Türkiye |
| `ozet-il-sektor.csv` | `il` + `sektor_kod` | Yalnızca Türkiye |
| `ozet-yil.csv` | `cekim_yili` | Tüm kayıtlar (çekim yılı bilinenler) |
| `ozet-puan-dagilimi.csv` | `aralik` | Tüm kayıtlar (puanı olanlar) |
| `sektorler.csv` | `sektor_kod` | Tüm kayıtlar |
| `ozet.json` | — | Üst düzey rakamlar |

## Yayınlanmayan alanlar

G360 Sanal Tur'un üretim kaydında bulunan ama bu veri setine **bilerek alınmayan** alanlar:
telefon, adres, web sitesi, çalışma saatleri, Google yorum metinleri, fotoğraflar,
tur şifresi ve iç önceliklendirme alanları. `scripts/veri_uret.py` bu alanların çıktıya
sızmadığını her çalıştırmada denetler.

## Üretim

```bash
python scripts/veri_uret.py <ham-kayit.json>   # yayin dosyalarini uretir
python scripts/ozet_uret.py                    # ozet tablolarini uretir
```

Ham kayıt dosyası G360 Sanal Tur'un kendi üretim veritabanıdır ve yayınlanmaz.
