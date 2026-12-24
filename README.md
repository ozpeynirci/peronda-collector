# Peronda · veri toplayıcı

[peronda.org](https://peronda.org) için TCDD "Trenim Nerede" sayfasından uzun yol trenlerinin istasyon geçişlerini okuyan toplayıcı.
Okunan ham veri sitenin sunucusuna gönderilir; yorumlama ve gösterim bu depoda değildir.

- `scraper/` — toplayıcı (Playwright)
- `trains.json` — takip edilen seferler ve tarifeleri
- `.github/workflows/collect.yml` — GitHub Actions üzerinde çalıştırma

Sunucuyu yormamak için yalnızca 8 saatten uzun yolculuklar ve gerektiği kadar sorgu yapılır.
