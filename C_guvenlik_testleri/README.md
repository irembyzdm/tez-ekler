# Ek Açıklama-C. Güvenlik Testi Çıktıları

Bu ek açıklama, dinamik (ZAP) ve statik (Semgrep) güvenlik testlerinin çıktılarını içerir. Tüm sayısal değerler araçların ürettiği JSON dosyalarından programatik olarak çıkarılmıştır. Uyarıların adres düzeyindeki dökümü (74 örnek) aynı depoda saklanmaktadır.

## C.1. Kimlik Doğrulamalı ZAP Tarama Bulguları

### Çizelge C.1. Üç yöntem için kimlik doğrulamalı pasif tarama bulguları

CSV: [C01_uc_yontem_icin_kimlik_dogrulamali_pasif_tarama_b.csv](C01_uc_yontem_icin_kimlik_dogrulamali_pasif_tarama_b.csv)

| Kimlik doğrulama yöntemi | Eklenti no | Bulgu adı | Risk | Güven | Örnek sayısı | CWE | WASC |
|---|---|---|---|---|---|---|---|
| Session-Cookie | 10038 | Content Security Policy (CSP) Header Not Set | Orta | Yüksek | 4 | 693 | 15 |
| Session-Cookie | 90004 | Cross-Origin-Resource-Policy Header Missing or Invalid | Düşük | Orta | 1 | 693 | 14 |
| Session-Cookie | 10009 | In Page Banner Information Leak | Düşük | Yüksek | 4 | 497 | 13 |
| Session-Cookie | 10063 | Permissions Policy Header Not Set | Düşük | Orta | 5 | 693 | 15 |
| Session-Cookie | 10036 | Server Leaks Version Information via "Server" HTTP Response Header Field | Düşük | Yüksek | 5 | 497 | 13 |
| Session-Cookie | 10049 | Storable and Cacheable Content | Bilgi | Orta | 5 | 524 | 13 |
| JWT | 10038 | Content Security Policy (CSP) Header Not Set | Orta | Yüksek | 5 | 693 | 15 |
| JWT | 90004 | Cross-Origin-Resource-Policy Header Missing or Invalid | Düşük | Orta | 1 | 693 | 14 |
| JWT | 10009 | In Page Banner Information Leak | Düşük | Yüksek | 4 | 497 | 13 |
| JWT | 10063 | Permissions Policy Header Not Set | Düşük | Orta | 5 | 693 | 15 |
| JWT | 10036 | Server Leaks Version Information via "Server" HTTP Response Header Field | Düşük | Yüksek | 5 | 497 | 13 |
| JWT | 10049 | Non-Storable Content | Bilgi | Orta | 5 | 524 | 13 |
| OAuth 2.0/OIDC (PKCE) | 10038 | Content Security Policy (CSP) Header Not Set | Orta | Yüksek | 4 | 693 | 15 |
| OAuth 2.0/OIDC (PKCE) | 90004 | Cross-Origin-Resource-Policy Header Missing or Invalid | Düşük | Orta | 1 | 693 | 14 |
| OAuth 2.0/OIDC (PKCE) | 10009 | In Page Banner Information Leak | Düşük | Yüksek | 5 | 497 | 13 |
| OAuth 2.0/OIDC (PKCE) | 10063 | Permissions Policy Header Not Set | Düşük | Orta | 5 | 693 | 15 |
| OAuth 2.0/OIDC (PKCE) | 10036 | Server Leaks Version Information via "Server" HTTP Response Header Field | Düşük | Yüksek | 5 | 497 | 13 |
| OAuth 2.0/OIDC (PKCE) | 10049 | Non-Storable Content | Bilgi | Orta | 5 | 524 | 13 |

**Not.** Tarama türü: zap-baseline.py (yalnızca pasif). Üç yöntemde de aynı altı bulgu üretilmiştir; ayrışan tek bulgu önbelleklenebilirliğe ilişkindir (Bölüm 5.1.2). Zaman damgası: 1 Eylül 2026, 14.48.

## C.2. Kimlik Doğrulamalı Yanıt Başlıkları

### Çizelge C.2. Korumalı kaynak isteklerine dönen yanıt başlıkları

CSV: [C02_korumali_kaynak_isteklerine_donen_yanit_baslikla.csv](C02_korumali_kaynak_isteklerine_donen_yanit_baslikla.csv)

| Yöntem | Adres | Durum | Gönderilen yetki başlığı | Server | Cache-Control | Pragma | Vary | X-Frame-Options | X-Content-Type-Options | Referrer-Policy | Cross-Origin-Opener-Policy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Session | /session/api/protected | 200 | sessionid=<redacted:len=32> | nginx/1.25.5 | — | — | Accept, Cookie | DENY | nosniff | same-origin | same-origin |
| JWT | /jwt/api/protected | 200 | Bearer <redacted:len=231> | nginx/1.25.5 | — | — | Accept | DENY | nosniff | same-origin | same-origin |
| OAuth 2.0/OIDC | /oauth2/api/protected/ | 200 | Bearer <redacted:len=1074> | nginx/1.25.5 | — | — | Accept | DENY | nosniff | same-origin | same-origin |

**Not.** Token değerleri uzunluk bilgisi korunarak maskelenmiştir. RFC 9111 (önceki RFC 7234) uyarınca Authorization başlığı taşıyan isteklere verilen yanıtlar, sunucu açıkça izin vermedikçe paylaşımlı önbelleklerde saklanamaz.

## C.3. Statik Kod Analizi Bulguları

### Çizelge C.3. Statik uygulama güvenliği testi (Semgrep) bulgularının tam listesi

CSV: [C03_statik_uygulama_guvenligi_testi_semgrep_bulgular.csv](C03_statik_uygulama_guvenligi_testi_semgrep_bulgular.csv)

| Kural | Dosya | Satır | Önem derecesi | Açıklama |
|---|---|---|---|---|
| header-redefinition | gateway/nginx.conf | 41 | Orta (uyarı) | 'add_header' yönergesi, sunucu bloğunda başlıklar tanımlandıktan sonra bir 'location' bloğunda çağrılmaktadır. Bu çağrı sunucu bloğundaki başlıkları geçersiz kılar. Düzeltmek için tüm başlıklar açıkça tanımlanmalı ya da sunucu bloğunda toplanmalıdır. |
| django-insecure-secret-key | service-jwt/core/settings.py | 11 | Yüksek (hata) | Sabit kodlanmış ya da güvensiz varsayılan yedek değer içeren Django SECRET_KEY bulundu. |
| django-debug-true-in-production | service-jwt/core/settings.py | 16 | Orta (uyarı) | DEBUG modu açık veya varsayılan olarak açık (True/1). Üretim ortamında hassas verileri ifşa edebilir. |
| reflected-data-httpresponsebadrequest | service-oauth2-oidc/auth_api/views.py | 62 | Orta (uyarı) | Kullanıcı denetimindeki istek verisi HttpResponseBadRequest yanıtına aktarılmaktadır. Bu durum XSS'e yol açarak saldırganın kullanıcı çerezlerine ve korumalı bilgilere erişmesine olanak verebilir. İstek verisinin uygun biçimde kaçışlanması ya da temizlenmesi gerekir. |
| django-insecure-secret-key | service-oauth2-oidc/core/settings.py | 10 | Yüksek (hata) | Sabit kodlanmış ya da güvensiz varsayılan yedek değer içeren Django SECRET_KEY bulundu. |
| django-debug-true-in-production | service-oauth2-oidc/core/settings.py | 15 | Orta (uyarı) | DEBUG modu açık veya varsayılan olarak açık (True/1). Üretim ortamında hassas verileri ifşa edebilir. |
| django-insecure-secret-key | service-session-cookie/core/settings.py | 10 | Yüksek (hata) | Sabit kodlanmış ya da güvensiz varsayılan yedek değer içeren Django SECRET_KEY bulundu. |
| django-debug-true-in-production | service-session-cookie/core/settings.py | 15 | Orta (uyarı) | DEBUG modu açık veya varsayılan olarak açık (True/1). Üretim ortamında hassas verileri ifşa edebilir. |

**Not.** Toplam 8 bulgu (3 hata, 5 uyarı düzeyinde). Tarama 253 kural ile 479 dosya üzerinde yürütülmüştür. Bulguların çoğu Ek Açıklama-A'da beyan edilen test ortamı tercihlerinden kaynaklanmaktadır.
