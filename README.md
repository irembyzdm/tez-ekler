# Tez Ek Açıklamaları

“RESTful Mimarilerde Kimlik Doğrulama ve Erişim Kontrol Yöntemlerinin Güvenlik ve Performans Açısından İncelenmesi” başlıklı yüksek lisans tezinin (İrem Beyazadam Arvasi; danışman Prof. Dr. Alper Odabaş; Eskişehir Osmangazi Üniversitesi Fen Bilimleri Enstitüsü) ek açıklamalarıdır. Tezin sayfa sayısını sınırlamak için bu çizelgeler tez metninden çıkarılarak burada yayımlanmıştır. Tez metnindeki “Ek Çizelge A.1–D.12” atıfları bu depodaki aynı numaralı çizelgeleri gösterir.

Her ek için klasördeki `README.md` dosyası, ekin açıklama metinlerini, çizelgeleri ve notlarını tezdeki sırayla verir. Her çizelge ayrıca virgülle ayrılmış UTF-8 CSV dosyası olarak bulunur; ondalık ayırıcı tezdeki gibi virgüldür.

Değerler tezin ek açıklamalarından birebir aktarılmıştır. Bu depoda yalnızca ek açıklamalar yer almaktadır; test ortamının kaynak kodu, analiz betikleri ve ham ölçüm verileri makul talep üzerine yazardan temin edilebilir.

## [Ek Açıklama-A. Test Ortamı Yapılandırma Beyanı](A_test_ortami_yapilandirma/README.md)

| Çizelge | Başlık | Satır | CSV |
|---|---|---|---|
| A.1 | Doğrulanmış yapılandırma beyan matrisi | 12 | [A01_dogrulanmis_yapilandirma_beyan_matrisi.csv](A_test_ortami_yapilandirma/A01_dogrulanmis_yapilandirma_beyan_matrisi.csv) |

## [Ek Açıklama-B. İstatistiksel Analiz Çıktıları](B_istatistiksel_analiz/README.md)

| Çizelge | Başlık | Satır | CSV |
|---|---|---|---|
| B.1 | Birincil gecikme için hücre bazlı betimsel istatistikler (ms) | 36 | [B01_birincil_gecikme_icin_hucre_bazli_betimsel_istat.csv](B_istatistiksel_analiz/B01_birincil_gecikme_icin_hucre_bazli_betimsel_istat.csv) |
| B.2 | Verim, kuyruk gecikmeleri, hata oranı ve zirve bellek kullanımı | 36 | [B02_verim_kuyruk_gecikmeleri_hata_orani_ve_zirve_bel.csv](B_istatistiksel_analiz/B02_verim_kuyruk_gecikmeleri_hata_orani_ve_zirve_bel.csv) |
| B.3 | Hücre bazlı Shapiro-Wilk normallik testi çıktıları | 36 | [B03_hucre_bazli_shapiro_wilk_normallik_testi_ciktila.csv](B_istatistiksel_analiz/B03_hucre_bazli_shapiro_wilk_normallik_testi_ciktila.csv) |
| B.4 | Medyan merkezli Brown-Forsythe varyans homojenliği testi çıktıları | 12 | [B04_medyan_merkezli_brown_forsythe_varyans_homojenli.csv](B_istatistiksel_analiz/B04_medyan_merkezli_brown_forsythe_varyans_homojenli.csv) |
| B.5 | Hücre bazlı omnibus testleri, etki büyüklükleri ve VU düzeyleri içinde düzeltilmiş p değerleri | 60 | [B05_hucre_bazli_omnibus_testleri_etki_buyuklukleri_v.csv](B_istatistiksel_analiz/B05_hucre_bazli_omnibus_testleri_etki_buyuklukleri_v.csv) |
| B.6 | Yöntem çiftleri arasındaki ikili karşılaştırmalar, fark değerleri ve etki büyüklükleri | 159 | [B06_yontem_ciftleri_arasindaki_ikili_karsilastirmala.csv](B_istatistiksel_analiz/B06_yontem_ciftleri_arasindaki_ikili_karsilastirmala.csv) |
| B.7 | Sansürlenen ve doygunluk profili olarak raporlanan hücreler | 4 | [B07_sansurlenen_ve_doygunluk_profili_olarak_raporlan.csv](B_istatistiksel_analiz/B07_sansurlenen_ve_doygunluk_profili_olarak_raporlan.csv) |
| B.8 | OAuth 2.0/OIDC giriş akışında adım sürelerinin dağılımı (ms) | 8 | [B08_oauth_2_0_oidc_giris_akisinda_adim_surelerinin_d.csv](B_istatistiksel_analiz/B08_oauth_2_0_oidc_giris_akisinda_adim_surelerinin_d.csv) |
| B.9 | OAuth 2.0/OIDC giriş akışında arka kanal zaman aşımının 500 ve 1000 VU'daki etkisi | 4 | [B09_oauth_2_0_oidc_giris_akisinda_arka_kanal_zaman_a.csv](B_istatistiksel_analiz/B09_oauth_2_0_oidc_giris_akisinda_arka_kanal_zaman_a.csv) |
| B.10 | Senaryo C'nin ilk ölçümü ve yeniden ölçümü | 12 | [B10_senaryo_c_nin_ilk_olcumu_ve_yeniden_olcumu.csv](B_istatistiksel_analiz/B10_senaryo_c_nin_ilk_olcumu_ve_yeniden_olcumu.csv) |

## [Ek Açıklama-C. Güvenlik Testi Çıktıları](C_guvenlik_testleri/README.md)

| Çizelge | Başlık | Satır | CSV |
|---|---|---|---|
| C.1 | Üç yöntem için kimlik doğrulamalı pasif tarama bulguları | 18 | [C01_uc_yontem_icin_kimlik_dogrulamali_pasif_tarama_b.csv](C_guvenlik_testleri/C01_uc_yontem_icin_kimlik_dogrulamali_pasif_tarama_b.csv) |
| C.2 | Korumalı kaynak isteklerine dönen yanıt başlıkları | 3 | [C02_korumali_kaynak_isteklerine_donen_yanit_baslikla.csv](C_guvenlik_testleri/C02_korumali_kaynak_isteklerine_donen_yanit_baslikla.csv) |
| C.3 | Statik uygulama güvenliği testi (Semgrep) bulgularının tam listesi | 8 | [C03_statik_uygulama_guvenligi_testi_semgrep_bulgular.csv](C_guvenlik_testleri/C03_statik_uygulama_guvenligi_testi_semgrep_bulgular.csv) |

## [Ek Açıklama-D. Erişim Kontrolü Deneyi Çıktıları](D_erisim_kontrolu/README.md)

| Çizelge | Başlık | Satır | CSV |
|---|---|---|---|
| D.1 | Erişim kontrolü deneyinde birincil gecikmenin betimsel istatistikleri (ms) | 16 | [D01_erisim_kontrolu_deneyinde_birincil_gecikmenin_be.csv](D_erisim_kontrolu/D01_erisim_kontrolu_deneyinde_birincil_gecikmenin_be.csv) |
| D.2 | Erişim kontrolü deneyinde verim, kuyruk gecikmesi, hata ve kaynak kullanımı | 16 | [D02_erisim_kontrolu_deneyinde_verim_kuyruk_gecikmesi.csv](D_erisim_kontrolu/D02_erisim_kontrolu_deneyinde_verim_kuyruk_gecikmesi.csv) |
| D.3 | Erişim kontrolü deneyinde Shapiro-Wilk normallik testi çıktıları | 80 | [D03_erisim_kontrolu_deneyinde_shapiro_wilk_normallik.csv](D_erisim_kontrolu/D03_erisim_kontrolu_deneyinde_shapiro_wilk_normallik.csv) |
| D.4 | Erişim kontrolü deneyinde Brown-Forsythe varyans homojenliği testi çıktıları | 20 | [D04_erisim_kontrolu_deneyinde_brown_forsythe_varyans.csv](D_erisim_kontrolu/D04_erisim_kontrolu_deneyinde_brown_forsythe_varyans.csv) |
| D.5 | Erişim kontrolü deneyinde omnibus testler ve etki büyüklükleri | 20 | [D05_erisim_kontrolu_deneyinde_omnibus_testler_ve_etk.csv](D_erisim_kontrolu/D05_erisim_kontrolu_deneyinde_omnibus_testler_ve_etk.csv) |
| D.6 | Erişim kontrolü deneyinde ikili karşılaştırmalar ve etki büyüklükleri | 120 | [D06_erisim_kontrolu_deneyinde_ikili_karsilastirmalar.csv](D_erisim_kontrolu/D06_erisim_kontrolu_deneyinde_ikili_karsilastirmalar.csv) |
| D.7 | Yok düzeyine göre ek gecikme ve %95 güven aralıkları | 12 | [D07_yok_duzeyine_gore_ek_gecikme_ve_95_guven_aralikl.csv](D_erisim_kontrolu/D07_yok_duzeyine_gore_ek_gecikme_ve_95_guven_aralikl.csv) |
| D.8 | Erişim kontrolü güvenlik testlerinin tam sonuçları | 35 | [D08_erisim_kontrolu_guvenlik_testlerinin_tam_sonucla.csv](D_erisim_kontrolu/D08_erisim_kontrolu_guvenlik_testlerinin_tam_sonucla.csv) |
| D.9 | G5 testinde ölçülen geri alma pencereleri | 3 | [D09_g5_testinde_olculen_geri_alma_pencereleri.csv](D_erisim_kontrolu/D09_g5_testinde_olculen_geri_alma_pencereleri.csv) |
| D.10 | İlk ölçümde birincil gecikme, başarılı verim ve hata oranı | 16 | [D10_ilk_olcumde_birincil_gecikme_basarili_verim_ve_h.csv](D_erisim_kontrolu/D10_ilk_olcumde_birincil_gecikme_basarili_verim_ve_h.csv) |
| D.11 | İlk ölçümde H3a karar kuralının değerlendirmesi | 4 | [D11_ilk_olcumde_h3a_karar_kuralinin_degerlendirmesi.csv](D_erisim_kontrolu/D11_ilk_olcumde_h3a_karar_kuralinin_degerlendirmesi.csv) |
| D.12 | Ek deneyde RBAC-depo düzeyinin gecikmesi ve karar kuralı | 4 | [D12_ek_deneyde_rbac_depo_duzeyinin_gecikmesi_ve_kara.csv](D_erisim_kontrolu/D12_ek_deneyde_rbac_depo_duzeyinin_gecikmesi_ve_kara.csv) |
