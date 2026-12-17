# TravelGo · Ülke Rehberi (PWA)

API'den ülke bilgilerini alan ve masaüstüne kurulabilen basit bir Progressive Web App.
Karabük Üniversitesi · Web Tabanlı Mobil Programlama laboratuvar çalışması.

## Özellikler
- APICountries API'sinden `fetch()` ile ülke verisi (anahtar gerekmez)
- Türkçe/İngilizce ad ile arama, bölge filtresi
- Bootstrap 5 ile responsive kartlar (yerel dosya, çevrimdışı da çalışır)
- Web App Manifest + "Masaüstüne yükle" düğmesi (`beforeinstallprompt`)
- Service Worker: uygulama kabuğu için cache-first, API için network-first

## Dosyalar
```
index.html            Arayüz
style.css             Tasarım
app.js                API, kartlar, filtre, kurulum, SW kaydı
manifest.webmanifest  Uygulama kimliği ve ikonlar
sw.js                 Service Worker (önbellek)
vendor/bootstrap.min.css
icons/icon-192.png, icons/icon-512.png
```

## Yerelde çalıştırma
`file://` ile açma; PWA için localhost veya HTTPS gerekir.
```
python -m http.server 8000
```
Ardından tarayıcıda http://localhost:8000 adresini aç (veya VS Code Live Server kullan).

## GitHub Pages
Settings → Pages → Branch: `main`, klasör: `/ (root)` → Save.
Birkaç dakika sonra `https://<kullanıcı-adı>.github.io/<repo-adı>/` adresinde yayına girer.

Veri: [APICountries](https://www.apicountries.com/) · Bayraklar: [FlagCDN](https://flagcdn.com/)

## Not: API adresi
Föydeki `https://www.apicountries.com/countries` adresi artık `https://countries.dev/countries`
adresine yönlendiriyor. Yönlendirme cevabında CORS izni olmadığı için tarayıcıdaki `fetch()` başarısız oluyordu.
Bu yüzden uygulama doğrudan `https://countries.dev/countries` adresini kullanır (aynı JSON formatı, 250 kayıt).
Service Worker önbellek adları `v3` yapıldı ve kurulumda dosyalar `cache: "reload"` ile sunucudan taze alınır
(aksi halde yeni sürüm, tarayıcının HTTP önbelleğindeki eski dosyaları kaydedebiliyordu).
