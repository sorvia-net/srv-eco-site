# Sorvia Eco tanıtım sitesi

Sorvia Eco'nun (Sorvia'nın hosting hizmeti) ana sayfası. Tek sayfa, düz HTML ve CSS; inşa adımı yok.
Tema panelle aynı: siyah zemin, gümüş hap düğmeler, CSS ile çizilmiş krom halka (srv-eco deposunda
`docs/TEMA.md`, karar K-24). Figma dosyasından görsel alınmadı; halkalar CSS ile çiziliyor.

## Klasörler

| Yol | Ne |
|---|---|
| `site/` | Yayına giden her şey: `index.html`, `robots.txt`, `assets/` |
| `site/assets/site.css` | Bütün stil |
| `site/assets/fonts/` | Poppins 400, 500, 600 (SIL OFL 1.1, `OFL.txt`) |
| `site/assets/panel/` | Panel görüntüleri (WebP), örnek verilerle gerçek panelden alındı |
| `kaynak/` | Paylaşım görselinin ve iPhone simgesinin kaynak sayfaları; yayına gitmez |

## Önizleme

```bash
cd site
python -m http.server 4610
```

Sonra http://127.0.0.1:4610 adresini açın.

## Yayına alma

Sorvia Eco panelinde: Yeni site, Statik site, Git deposu. Çıktı klasörü `site/`, inşa adımı boş.

Panel şimdilik yalnız herkese açık depoları çekebiliyor. Bu depo özel kaldıkça, özel depo desteği
gelene kadar ya depoyu açık yapın (içinde gizli bir şey yok) ya da `site/` klasörünü sunucuya elle
kopyalayın.

## Yayından önce değişecekler

- **Panel adresi.** "Müşteri girişi" bağlantıları şimdilik test paneline gidiyor
  (`https://eco-test.sorvia.net/giris`). Panelin asıl adresi belli olunca hepsini değiştirin:
  `grep -rn eco-test site/`
- **Paylaşım görseli.** `index.html` içindeki `og:image` göreli yazıldı. Sitenin alan adı belli olunca
  tam adres yapın (`https://<alan-adı>/assets/og.png`); `og:url` ve `<link rel="canonical">` de eklenir.
- **Fiyatlar.** Paket fiyatları belli olmadığı için sitede fiyat yok; düğmeler e-postayla teklif istiyor.
- **Hizmet sözleşmesi.** Sayfanın altındaki gizlilik ve KVKK bağlantıları sorvia.net'teki genel
  metinlere gidiyor. Satışa başlamadan önce hosting hizmetine özel bir hizmet sözleşmesi gerekiyor.

## İçerik kuralları

- Sitede yalnız bugün panelde çalışan özellikler "var" diye yazılır. Gelmeyenler "Yakında" listesinde
  durur; bir özellik panele gelince oradan çıkarıp "Bugün panelde olanlar" listesine taşıyın.
- Uydurma müşteri yorumu, sayı ya da logo konmaz.
- Dış kaynak yok: yazı tipi, görsel ve stil siteyle gelir; çerez ve izleme kodu kullanılmaz. Sayfanın
  altındaki "Bu site çerez ve izleme kodu kullanmaz" cümlesi buna dayanıyor. Analiz aracı eklenirse o
  cümle ve gizlilik metni de değişmeli.
- Hareket yalnız üst bölümdeki kurulum kartında var ve bir kez oynar. "Hareketi azalt" ayarı açık
  ziyaretçi kartın son hâlini görür.

## Panel görüntülerini yenilemek

Görüntüler yerel geliştirme panelinde örnek verilerle alındı: müşteri "Örnek Mağaza", alan adları
`*.example.com`, düğüm `web-01.example.net`. Örnek veriyi srv-eco deposundaki `panel/scripts/vitrin.ts`
kurar; betik yalnız yerel veritabanında çalışır, başka bir `DATABASE_URL` görürse durur.

1. srv-eco deposunda yerel paneli açın (`panel/` içinde `npm run dev`, adres http://127.0.0.1:3740).
2. Örnek veriyi kurun: `npx tsx scripts/vitrin.ts --hazirla`
3. Çıktıdaki `oturum` değerini tarayıcıda `srveco_oturum` çerezine yazın; müşteri paneli
   Örnek Mağaza olarak açılır.
4. Pencere 1440×900 (telefon 390×844), cihaz ölçeği 2. Çekmeden önce Next geliştirme göstergesini
   kaldırın: `document.querySelector('nextjs-portal')?.remove()`. Masaüstü görüntülerini 1920×1200'e
   küçültüp WebP (kalite 84) olarak `site/assets/panel/` altına kaydedin.
5. İş bitince örnek veriyi silin: `npx tsx scripts/vitrin.ts --temizle`

## Paylaşım görseli ve simge

`kaynak/og.html` 1200×630, `kaynak/ikon.html` 180×180 pencerede açılıp ekran görüntüsü alınır ve
`site/assets/og.png`, `site/assets/apple-touch-icon.png` olarak kaydedilir. İkisi de `site/assets`
altındaki yazı tipini ve simgeyi kullandığı için depo kökünden sunun:

```bash
python -m http.server 4611
```

Sonra http://127.0.0.1:4611/kaynak/og.html adresini açın.
