# Simulasyon.html

Bu proje, TR-Rover otonom navigasyon simülasyonunu içeren tek sayfalık bir HTML uygulamasıdır.

## Ne yapar?
- 16×16 boyutunda bir görev alanı oluşturur.
- "Fog of War" (sis) ile bilinmeyen alanları başlangıçta gizler.
- Bir rover, hedefe ulaşmak için D* Lite tabanlı yol planlama ve hareket kuralı motoru kullanır.
- 5 kurallı karar motoru:
  - K1: Görünen yeşil komşu varsa ilerle
  - K2: Son 6 adımın geçmişindeki Jxx0 komşularında yeşil ara
  - K3: En düşük sarı komşuya geç
  - K4: Son 6 adımın geçmişindeki Jxx0 komşularında sarı ara
  - K5: Son çare olarak en düşük kırmızı komşuya geç
- Hareket sırasında yalnızca rover hareket ettiğinde junction (Jxx0/Jxx1-8) kaydı yapılır.
- Harita üretimi, engel ve risk düzenleme, hedef seçme gibi etkileşimler mevcut.

## Nasıl çalıştırılır?
1. `Simulasyon.html` dosyasını tarayıcıda açın.
2. İnternet bağlantısı varsa stil ve grafik kütüphaneleri (`Tailwind`, `Chart.js`, Google fontları) otomatik yüklenir.
3. Sayfa yüklendikten sonra `OTONOM: BAŞLAT` ile simülasyonu çalıştırabilirsiniz.

## Kontroller
- `OTONOM: BAŞLAT`: Otonom modu başlatır / durdurur.
- `Manuel Adım`: Bir adım ilerletir.
- `Sis: AÇIK`: Sis modunu açıp kapatır.
- `Arazi Üret`: Yeni rastgele risk/engel haritası üretir.
- `Sıfırla`: Simülasyonu başa alır.
- Sol üstteki mod düğmeleri:
  - `Engel`: Hücreye tıklayarak duvar ekle/kaldır.
  - `Risk`: Hücreye tıklayarak risk değeri gir.
  - `Hedef`: Tıklanan hücreyi yeni hedef olarak ayarlar.

## Teknik detaylar
- D* Lite tabanlı yol planlama kullanır.
- Rover görüş açısı R=1 ile etrafındaki 8 komşuyu açar.
- `Fog of War` altında görünmeyen hücreler gizlenir.
- `recordJunctionsOnMove` fonksiyonu sadece rover hareket edince junction kaydı yapar.

## Dosya bağımlılıkları
- `https://cdn.tailwindcss.com`
- `https://cdn.jsdelivr.net/npm/chart.js`
- Google fontları

## Not
Bu klasörde başka bir `README` yoktu, bu dosya `Simulasyon.html` için genel kullanım ve özellik bilgisini içerir.