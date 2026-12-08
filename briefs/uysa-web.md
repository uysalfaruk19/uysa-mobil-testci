# Görev: siteyi gerçek bir yeni kullanıcı gibi telefonda test et (UYSA)

Önce `AGENT_BRIEF.md` dosyasını oku: araçlar, kurallar, ekran görüntüsü düzeni ve son rapor biçimi
oradaki gibidir. Bu dosya yalnız şunları ekler ya da değiştirir:

## Ek kurallar (kesin)

- Hiçbir iletişim, teklif, sipariş, kayıt veya "bize ulaşın" formunu GÖNDERME. Formu doldurabilirsin,
  son gönder düğmesine basma; "gönderilseydi ne olurdu" diye not et.
- `wa.me`, `api.whatsapp.com`, `tel:`, `mailto:` bağlantılarına dokunma; yalnız nerede olduklarını yaz.
- Ödeme, abonelik, satın alma adımına girme.
- Giriş gerekiyorsa yalnız komutta sana verilen test hesabını kullan; yoksa giriş ekranını test edip
  girişsiz kısımlarla devam et. Şifre denemesi yapma, başka hesap uydurma.
- Demo hesapta mevcut bir kaydı silme ya da değiştirme. Yeni kayıt eklemen gerekiyorsa adını
  `TEST <persona>` diye başlat ve en fazla 1 kayıt ekle.
- Hesaplayıcılarda gerçekçi ve uç değerler dene (0, boş, negatif, çok büyük, virgüllü ondalık `12,5`):
  sonuç makul mü, hata mesajı anlaşılır mı, birimler doğru mu.

## Dil

- Rapor (`report.md`) ve `findings.json` içindeki başlıklar TÜRKÇE yazılsın; personanın dili
  İngilizce ise raporu yine Türkçe yaz, ama İngilizce kullanıcının takıldığı yerleri belirt.
- Sitedeki yazım hatası, yarım çeviri, anlamsız metin de bulgudur.

## Sınıflandırma

- Her bulguya ciddiyet ver: blocker / major / minor / cosmetic.
- Bulgunun gerçekten sitede mi yoksa test aracında mı (Playwright, emülasyon, yazı büyütme
  yaması) olduğundan emin değilsen bunu açıkça yaz: "araç kaynaklı olabilir".
