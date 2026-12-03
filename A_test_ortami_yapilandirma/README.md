# Ek Açıklama-A. Test Ortamı Yapılandırma Beyanı

Bu ek açıklama, deneylerin yürütüldüğü test ortamındaki yapılandırma tercihlerini beyan eder. Statik analizde raporlanan 8 bulgunun 6'sı bu tercihlerden kaynaklanmakta olup üretim dağıtımı için geçerli değildir. Maddeler iki kategoriye ayrılmıştır: ölçümü etkilemeyen test ortamı tercihleri ve ölçümü etkileyebilecek tercihler. İkinci gruptaki maddeler, yalnızca OAuth 2.0/OIDC'ye ait 5. madde dışında, üç yönteme eşit uygulanmıştır.

### Çizelge A.1. Doğrulanmış yapılandırma beyan matrisi

CSV: [A01_dogrulanmis_yapilandirma_beyan_matrisi.csv](A01_dogrulanmis_yapilandirma_beyan_matrisi.csv)

| # | Yapılandırma maddesi | Kaynak dosya:satır | Mevcut değer | Ölçümlere etkisi ve gerekçesi | Kategori |
|---|---|---|---|---|---|
| 1 | Django SECRET_KEY hardcoded fallback | service-\*/core/settings.py:10–14 | os.environ.get("DJANGO_SECRET_KEY", "django-insecure-…") | YOK — Compose üzerinden çevre değişkeni atanmış, fallback devreye girmemiştir. | Test ortamı tercihi |
| 2 | DEBUG modunun aktif olması | service-\*/core/settings.py:15–16; docker-compose.yml:54,72,89 | DEBUG = "1" (True) | VAR (tüm servislere eşit) — connection.queries listesi ve ek hata ayıklama katmanı mutlak gecikmeyi minimal artırır; üç serviste özdeş olduğundan karşılaştırmalı farkları bozmaz. | Ölçümü etkileyebilir |
| 3 | ALLOWED_HOSTS izni | service-\*/core/settings.py:17–18 | ALLOWED_HOSTS = ["\*"] | YOK — Host header doğrulamasını atlar; ölçüm farkı yaratmaz. | Test ortamı tercihi |
| 4 | SESSION_COOKIE_SECURE (TLS bayrağı) | service-session-cookie, service-oauth2-oidc | False (varsayılan) | YOK — Test ortamı HTTP üzerinde çalıştığı için çerezin iletilmesi amacıyla zorunlu tercih. | Test ortamı tercihi |
| 5 | OAuth2 oturum motoru ve token depolama | service-oauth2-oidc/core/settings.py:118; auth_api/views.py:84 | SESSION_ENGINE = signed_cookies; request.session["access_token"] | VAR — İmzalı çereze access_token ve refresh_token yazıldığından Senaryo A ve B'de HTTP çerez başlık boyutu ~2–3 KB büyümektedir. Ağ yükünü artıran mimari tercih. | Ölçümü etkileyebilir |
| 6 | Düz metin DJANGO_SECRET_KEY | docker-compose.yml:53,71,88 | dev-secret-key-change-in-production | YOK — Kriptografik performans algoritmaya bağlıdır; anahtarın metin içeriği ölçümü etkilemez. | Test ortamı tercihi |
| 7 | Keycloak yönetici kimlik bilgileri | docker-compose.yml:21–22 | admin / admin | YOK — Yönetici arayüzü kıyaslama sırasında kullanılmamıştır. | Test ortamı tercihi |
| 8 | Keycloak geliştirme modu (start-dev) | docker-compose.yml:19,27,28 | start-dev --import-realm; KC_HTTP_ENABLED=true; KC_HOSTNAME_STRICT=false | YOK — TLS ek yükü olmaksızın saf HTTP üzerinde eşit test koşulu sağlamıştır. | Test ortamı tercihi |
| 9 | API ağ geçidi TLS eksikliği (HTTP 80) | gateway/nginx.conf:34; docker-compose.yml:112 | listen 80; (yalnızca HTTP) | VAR (tüm servislere eşit) — TLS el sıkışma ve şifreleme CPU yükü ölçümler dışındadır; üç mimari de saf uygulama katmanı performansını sergiler. | Ölçümü etkileyebilir |
| 10 | Grafana anonim yönetici erişimi | docker-compose.yml:148–149 | GF_AUTH_ANONYMOUS_ENABLED=true; ORG_ROLE=Admin | YOK — Grafana panelleri k6 yük trafiğini etkilememiştir. | Test ortamı tercihi |
| 11 | Parolasız Redis erişimi (host port 6379) | docker-compose.yml:4–5 | ports: ["6379:6379"] | YOK — Redis komut yürütümü parola doğrulaması olmaksızın minimum gecikmeyle çalışmıştır. | Test ortamı tercihi |
| 12 | SQLite veritabanı kullanımı | service-\*/core/settings.py:76–82 | django.db.backends.sqlite3 | VAR — Session servisi oturumları Redis DB 1'de, JWT kara listesini Redis DB 2'de tutar; SQLite yalnızca kullanıcı auth tabloları içindir. | Ölçümü etkileyebilir |

**Not.** Kategori dağılımı: test ortamı tercihi 8 madde; ölçümü etkileyebilir 4 madde; test ortamı amacı dışında kalan denetimsiz kritik zafiyet 0 madde.

Erişim kontrolü servisi de aynı test ortamı tercihleriyle (geliştirme kipi, geliştirme gizli anahtarı ve tüm ana makine adlarına izin) çalıştırılmıştır. Bu servis statik analizden sonra eklendiği için matriste ayrı satır olarak yer almamaktadır.
