# Bir Simyacının Okulu

Kurucu Saniye Talaslı — Zihin Mimarı · Dönüşüm Tasarımcısı

Tek sayfalık, statik tanıtım web sitesi. Derleme gerektirmez: `index.html` dosyasını herhangi bir statik barındırmaya (GitHub Pages, Vercel, Netlify) yüklemek yeterlidir.

## Dosyalar
- `index.html` — sitenin tamamı (stil ve kod dahil)
- `hero.jpg` — masaüstü açılış görseli
- `hero-m.jpg` — mobil açılış görseli (dikey portre)
- `portre.jpg` — kurucu bölümü portresi
- `nefes.jpg` — nefes ve meditasyon bölümü görseli
- `logo.webp` — okul mührü
- `kirmizi-portre.jpg` — kurucu öğretisi görseli
- `somatik-dans.jpg` — Somatik Boşaltım Dansı bölümü görseli
- `barok.jpg`, `psiko-dans.jpg`, `hayat-haritasi.jpg` — bölüm görselleri
- `kitaplar/` — kitap kapakları
- `imza/` — yazar imza günleri fotoğrafları
- `media/` — nefes egzersizi videosu, Mantralarım ses kayıtları ve fon müziği (`arka-plan-muzigi.mp3`)
- `zihin-kodlama.html` — Zihin Kodlama başvuru formu
- `kitaplarim.html` — Kitaplarım ve yazar imza günleri sayfası
- `yorumlar.html` — müşteri yorumları sayfası. Yeni yorum eklemek için görseli `yorumlar/` klasörüne koyup sayfadaki `const Y=[...]` listesine bir satır ekleyin: `["dosya.jpg","Konu","kısa alıntı"]`
- `rezervasyon.html` — seans rezervasyon talebi formu (doğum tarihi/saati/yeri alanlarıyla)
- `form-config.js` — iki formun ortak gönderim ayarı: `key` alanına web3forms.com erişim anahtarı yazılınca başvurular e-postaya gelir

## Bölümler
Kurucu · Geçmişin Sarayı · En Büyük Farkım · Zihni Nasıl Tasarlıyoruz · SİMYA Metodu · Nefes ve Meditasyon · Somatik Boşaltım Dansı · Psiko Dans ve Flow Dans · Eğitimler · Seanslar (nefes pratikleri, rezervasyon) · Hayat Yolu Haritalarınız · Bilinç Haritalarınız · Meditasyon ve Mantralar · Mantralarım · VIP Dönüşüm Paketleri · Numerolojik Analizler · Astrolojik Analizler · İletişim

## Yapılacaklar
- `form-config.js` içine web3forms erişim anahtarını yaz.
- `index.html` içindeki `const WA=''` satırına WhatsApp numarasını yaz (ör. 905321234567); dans sınıfı kayıt butonları o numaraya yönlenir.
- İletişim bölümüne telefon, e-posta ve Instagram bilgilerini ekle.
