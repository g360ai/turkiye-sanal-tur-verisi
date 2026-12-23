# Sürüm geçmişi

Sürüm biçimi `YYYY.AA`. Puan ve yorum sayıları derleme anındaki değerlerdir;
karşılaştırmalı analizde sürüm numarasını belirtin.

## 2026.12 — 24 Aralık 2026

**Kapsam büyüdü**

- Kayıt sayısı 1.540 → **1.567** (Türkiye 1.457 → **1.484**, Kanada 83).
- Toplam tur sahnesi 11.618 → **12.048**.
- Toplam Google yorumu 1.029.954 → **1.051.325**; ortalama puan **4,29** (değişmedi).
- Çekim yılı dolu kayıt 363 → **391**.
- Yeni kayıtlar Ankara, İstanbul, Kocaeli ve Nevşehir'den. Kocaeli'de Gebze, Darıca ve
  Çayırova, İstanbul'da Pendik ilk kez yer alıyor.

**Düzeltmeler**

- İlçe adları düzeltildi: 76 kayıtta yazım hatası giderildi, `Merkez` yerine asıl ilçe adı
  yazıldı, semt adı bağlı olduğu ilçeye alındı. İlçe sayısı bu yüzden 199 → **180**.
  Bu düzeltme sırasında kayıt silinmedi.
- Bir kaydın ili Tekirdağ → Kırklareli olarak düzeltildi.
- Yeni sektör kodu: `firin` (Fırın, 3 kayıt; önceden `kafe` altındaydı). Sektör 25 → **26**.
- Üç kaydın sektörü düzeltildi (`klinik` → `spor`, `klinik` → `diger`, `magaza` → `egitim`).
- Adı eksik olan bir kaydın adı ve `id` değeri düzeltildi: `corum_merkez` →
  `corum-merkez-ozdoganlar-resital-dugun-salonu`. Eski tur adresi yenisine yönlenir.
- METODOLOJI.md'deki eski "sahne sayısı yayınlanmamıştır" notu kaldırıldı; alan 2026.10'dan
  beri yayındadır.

Alan adları ve sırası değişmedi. Önceki kayıtların puan ve yorum sayıları, bir kayıt
dışında 2026.10'daki değerlerdir.

## 2026.10 — 25 Ekim 2026

**Kapsam büyüdü**

- Kayıt sayısı 1.247 → **1.540** (Türkiye 1.202 → **1.457**, Kanada 45 → **83**).
- İl 54 → **55**, ilçe 183 → **199**.
- Toplam Google yorumu 792.602 → **1.029.954**; ortalama puan 4,28 → **4,29**.

**Yeni alanlar** (`isletmeler.csv` / `.json` / `.geojson`)

| Alan | İçerik |
|---|---|
| `sektor_etiketleri` | Kaydın tüm sektör etiketleri; ilki `sektor_kod` ile aynıdır |
| `sahne_sayisi` | Turdaki 360° sahne sayısı — turun büyüklüğü |
| `street_view_var` | Tur Google Street View'da da yayınlı mı |
| `cekim_yili` | Çekim yılı (363 kayıtta dolu) |
| `yayin_yili` | Yayın yılı (1.479 kayıtta dolu) |

Eski 14 alan adı ve sırası korunmuştur; yeni alanlar sona eklenmiştir.
2026.08 için yazılmış kod değişiklik gerektirmez.

**Yeni dosyalar**

- `data/isletmeler.geojson` — harita yazılımları için nokta katmanı (1.538 nokta).
- `data/ozet-yil.csv` — çekim yılına göre dağılım.
- `data/ozet-puan-dagilimi.csv` — Google puanı aralıklarına göre dağılım.
- `data/sektorler.csv` — sektör kodu sözlüğü.
- `VERI-SOZLUGU.md` — alanların tam tanımı, doluluk oranlarıyla.
- `CHANGELOG.md` — bu dosya.
- `scripts/veri_uret.py` — yayın dosyalarını ham kayıttan üreten betik.

**Değişen tablolar**

- `ozet-sektor.csv` ve `ozet-il.csv` tablolarına `toplam_sahne` sütunu eklendi.
- `ozet-ilce.csv` tablosuna `ort_google_puan` sütunu eklendi.
- `ozet.json` içine `toplam_sahne`, `street_view_yayinli` ve `yurtdisi` bloğu eklendi.

**Sektör kodu değişikliği**

Turistik mekânlar 2026.08'de `ozel` kodundaydı; artık **`turistik`** kodundadır.
Eski etiketleri `sektor_etiketleri` alanında korunur. `ozel` kodu birincil sektör
olarak artık kullanılmaz.

**Gizlilik**

Telefon, adres, web sitesi, çalışma saatleri ve Google yorum metinleri bu veri setinde
hiçbir sürümde yer almadı. 2026.10 ile birlikte `scripts/veri_uret.py` bu alanların
çıktıya sızmadığını her çalıştırmada denetler.

## 2026.08 — 3 Ağustos 2026

İlk yayın. 1.247 kayıt (Türkiye 1.202, Kanada 45), 14 alan, 4 özet tablosu.
