# VIP GECE Domain Rotasyon Playbook + Gri Bağlantı Kampanyası

Tarih: 2026-08-15
Model: Her 2-3 ayda bir BTK engeli sonrası yeni domain'e geçiş.
Hedef: Her domain değişiminde sıralamaları 301 + change-of-address ile taşımak;
bağlantı katmanını rotasyon-dostu kurmak.

## Döngü (her rotasyonda)
1. Yeni domain al (Namecheap) -> Cloudflare zone -> origin A kayıtları
2. Siteyi yeni domaine deploy et (canonical + sitemap + GA4 + GSC)
3. Eski domain'i kayıtlı tut, TÜM yolları 301 -> yeni domain (path koruyarak)
4. GSC'de yeni mülk doğrula + change-of-address aç
5. Kontrolümüzdeki linkleri (blog, web 2.0, sosyal) yeni domaine güncelle
6. Eski domainler zinciri: com -> site -> (sonraki) ... (max 5 hop'ta tut)

## Kalıcı marka hub'ları (asla değişmez)
- vip-gece.blogspot.com (marka blogu + parazit yazılar)
- X profil + Telegram kanalı
- GitHub org + repo README'leri

## Gri kampanya - Faz 1 (48 saat)
- Blogger: 10 parazit yazı (para sorguları: cekmekoy, atasehir, istanbul escort + digerleri)
- GitHub/GitLab/Replit repo README linkleri (do-follow, hizli indexlenir)
- Medium/Tumblr/Hashnode/Teletype profilleri + 1'er yazi
- X profil + sabitlenmis tanitim; Telegram kanali
- Dizin pending'lerini durt (tracker CSV)

## Cezasiz sinir (2-3 ay dayanmasi icin)
- Yok: satin alinmis link, enjekte link, gizli/1px link, PBN agi, sahte trafik, sahte sema
- Var: kontrol edilebilir platformlar, duzenli yorum/profil baglantilari, sosyal sinyaller

## Capa dagilimi
- %60 markali: "VIP Gece", "vip-gece.site"
- %25 ciplak URL
- %15 kismi eslesme: "istanbul escort ilanlari", "vip escort"

---

## İlgili bağlantılar
- Ana site: https://vip-gece.site/
- İstanbul hub: https://vip-gece.site/istanbul-escort
- Güncel ilanlar: https://vip-gece.site/ilanlar
