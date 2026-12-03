# Ek Açıklama-D. Erişim Kontrolü Deneyi Çıktıları

Bu ek açıklama, erişim kontrolü deneyinin (Senaryo D) ölçümlerden önce kaydedilen analiz planına göre üretilen çıktılarını içerir. Çizelgeler, yeniden ölçümün ham veri dosyasından ve güvenlik testi çıktı dosyasından programatik olarak üretilmiştir. Çizelgelerde VU eşzamanlı sanal kullanıcı sayısını, SS standart sapmayı, ÇAG çeyrekler arası genişliği ve GA güven aralığını gösterir.

## D.1. Betimsel İstatistikler

### Çizelge D.1. Erişim kontrolü deneyinde birincil gecikmenin betimsel istatistikleri (ms)

CSV: [D01_erisim_kontrolu_deneyinde_birincil_gecikmenin_be.csv](D01_erisim_kontrolu_deneyinde_birincil_gecikmenin_be.csv)

| VU | Düzey | n | Ort. | SS | Medyan | ÇAG | %95 GA |
|---|---|---|---|---|---|---|---|
| 10 | Yok | 5 | 2,83 | 0,04 | 2,83 | 0,04 | [2,78; 2,88] |
| 10 | RBAC | 5 | 2,93 | 0,11 | 2,93 | 0,12 | [2,8; 3,06] |
| 10 | ABAC | 5 | 4,08 | 0,15 | 4,05 | 0,18 | [3,9; 4,27] |
| 10 | ReBAC | 5 | 5,74 | 0,1 | 5,76 | 0,18 | [5,62; 5,86] |
| 100 | Yok | 5 | 82,74 | 2,86 | 81,69 | 5,2 | [79,19; 86,29] |
| 100 | RBAC | 5 | 82,55 | 2,26 | 83,65 | 3,59 | [79,74; 85,36] |
| 100 | ABAC | 5 | 91,4 | 1,31 | 91,71 | 0,39 | [89,77; 93,02] |
| 100 | ReBAC | 5 | 105,59 | 2,34 | 104,68 | 0,42 | [102,68; 108,49] |
| 500 | Yok | 5 | 422,2 | 5,14 | 419,0 | 7,8 | [415,82; 428,58] |
| 500 | RBAC | 5 | 440,74 | 16,9 | 437,56 | 24,65 | [419,76; 461,73] |
| 500 | ABAC | 5 | 480,91 | 15,7 | 472,14 | 22,74 | [461,42; 500,4] |
| 500 | ReBAC | 5 | 553,96 | 10,44 | 551,35 | 13,97 | [541,0; 566,93] |
| 1000 | Yok | 5 | 862,86 | 24,58 | 847,96 | 35,66 | [832,34; 893,39] |
| 1000 | RBAC | 5 | 860,0 | 24,64 | 865,15 | 30,41 | [829,41; 890,59] |
| 1000 | ABAC | 5 | 943,29 | 16,24 | 941,76 | 22,42 | [923,12; 963,46] |
| 1000 | ReBAC | 5 | 1099,65 | 10,61 | 1102,53 | 3,22 | [1086,47; 1112,82] |

**Not.** Değerler ms cinsindendir. Her hücre N = 5 tekrar içerir; sansürlü hücre yoktur.

### Çizelge D.2. Erişim kontrolü deneyinde verim, kuyruk gecikmesi, hata ve kaynak kullanımı

CSV: [D02_erisim_kontrolu_deneyinde_verim_kuyruk_gecikmesi.csv](D02_erisim_kontrolu_deneyinde_verim_kuyruk_gecikmesi.csv)

| VU | Düzey | Verim (işlem/s) | P95 (ms) | P99 (ms) | P99,9 (ms) | Hata (%) | Servis CPU (%) | Servis RAM (MB) | Redis CPU (%) | Ağ geçidi CPU (%) |
|---|---|---|---|---|---|---|---|---|---|---|
| 10 | Yok | 1150,22 | 13,4 | 20,0 | 30,4 | 0,0 | 98,38 | 106,34 | 2,65 | 10,03 |
| 10 | RBAC | 1140,8 | 14,2 | 20,8 | 31,2 | 0,0 | 101,94 | 106,08 | 2,72 | 10,63 |
| 10 | ABAC | 1008,66 | 24,6 | 32,0 | 43,16 | 0,0 | 100,91 | 106,38 | 4,48 | 9,7 |
| 10 | ReBAC | 869,86 | 35,8 | 39,0 | 46,6 | 0,0 | 98,42 | 106,0 | 7,12 | 7,98 |
| 100 | Yok | 1130,64 | 96,6 | 123,0 | 183,66 | 0,0 | 95,82 | 105,82 | 2,78 | 11,6 |
| 100 | RBAC | 1132,36 | 96,0 | 112,0 | 181,18 | 0,0 | 97,73 | 106,22 | 2,86 | 12,09 |
| 100 | ABAC | 1029,5 | 102,0 | 140,8 | 167,27 | 0,0 | 100,55 | 105,86 | 4,7 | 10,66 |
| 100 | ReBAC | 896,3 | 145,4 | 158,2 | 223,75 | 0,0 | 97,01 | 106,16 | 7,28 | 8,73 |
| 500 | Yok | 1157,94 | 469,6 | 482,0 | 496,0 | 0,0 | 91,63 | 106,1 | 2,64 | 10,35 |
| 500 | RBAC | 1110,76 | 536,2 | 588,4 | 621,6 | 0,0 | 92,01 | 105,98 | 2,71 | 10,91 |
| 500 | ABAC | 1018,46 | 530,36 | 610,0 | 643,4 | 0,0 | 91,62 | 105,92 | 4,3 | 9,17 |
| 500 | ReBAC | 884,08 | 614,6 | 659,8 | 693,8 | 0,0 | 91,28 | 106,2 | 6,84 | 7,69 |
| 1000 | Yok | 1131,76 | 976,6 | 1022,0 | 1055,76 | 0,0 | 91,93 | 106,3 | 2,65 | 10,4 |
| 1000 | RBAC | 1136,78 | 964,6 | 1014,17 | 1067,8 | 0,0 | 91,37 | 106,1 | 2,71 | 10,52 |
| 1000 | ABAC | 1034,68 | 1025,0 | 1072,6 | 1089,51 | 0,0 | 91,34 | 105,9 | 4,31 | 8,93 |
| 1000 | ReBAC | 885,86 | 1194,8 | 1253,6 | 1280,59 | 0,0 | 91,48 | 106,2 | 7,14 | 8,08 |

**Not.** Kaynak kullanımı docker stats ile yaklaşık 3 s aralıkla örneklenmiş ve yalnızca betimsel olarak kullanılmıştır. İşlemci yüzdeleri bir çekirdeğe göredir.

## D.2. Normallik ve Varyans Homojenliği Testleri

### Çizelge D.3. Erişim kontrolü deneyinde Shapiro-Wilk normallik testi çıktıları

CSV: [D03_erisim_kontrolu_deneyinde_shapiro_wilk_normallik.csv](D03_erisim_kontrolu_deneyinde_shapiro_wilk_normallik.csv)

| VU | Düzey | Metrik | W | p | Sonuç |
|---|---|---|---|---|---|
| 10 | Yok | Birincil gecikme | 0,8622 | 0,2363 | Normal |
| 10 | Yok | Başarılı verim | 0,946 | 0,7085 | Normal |
| 10 | Yok | P95 | 0,684 | 0,0065 | Normal değil |
| 10 | Yok | P99 | 0,8835 | 0,3254 | Normal |
| 10 | Yok | HTTP verimi | 0,946 | 0,7085 | Normal |
| 10 | RBAC | Birincil gecikme | 0,9883 | 0,9733 | Normal |
| 10 | RBAC | Başarılı verim | 0,9474 | 0,7186 | Normal |
| 10 | RBAC | P95 | 0,881 | 0,3140 | Normal |
| 10 | RBAC | P99 | 0,9556 | 0,7773 | Normal |
| 10 | RBAC | HTTP verimi | 0,9474 | 0,7186 | Normal |
| 10 | ABAC | Birincil gecikme | 0,97 | 0,8752 | Normal |
| 10 | ABAC | Başarılı verim | 0,9865 | 0,9661 | Normal |
| 10 | ABAC | P95 | 0,5522 | < 0,001 | Normal değil |
| 10 | ABAC | P99 | 0,7667 | 0,0422 | Normal değil |
| 10 | ABAC | HTTP verimi | 0,9865 | 0,9661 | Normal |
| 10 | ReBAC | Birincil gecikme | 0,8426 | 0,1721 | Normal |
| 10 | ReBAC | Başarılı verim | 0,9305 | 0,6000 | Normal |
| 10 | ReBAC | P95 | 0,5522 | < 0,001 | Normal değil |
| 10 | ReBAC | P99 | 0,8835 | 0,3254 | Normal |
| 10 | ReBAC | HTTP verimi | 0,9305 | 0,6000 | Normal |
| 100 | Yok | Birincil gecikme | 0,8299 | 0,1388 | Normal |
| 100 | Yok | Başarılı verim | 0,844 | 0,1762 | Normal |
| 100 | Yok | P95 | 0,7711 | 0,0461 | Normal değil |
| 100 | Yok | P99 | 0,7791 | 0,0542 | Normal |
| 100 | Yok | HTTP verimi | 0,844 | 0,1762 | Normal |
| 100 | RBAC | Birincil gecikme | 0,8468 | 0,1845 | Normal |
| 100 | RBAC | Başarılı verim | 0,8365 | 0,1554 | Normal |
| 100 | RBAC | P95 | 0,8867 | 0,3408 | Normal |
| 100 | RBAC | P99 | 0,7973 | 0,0770 | Normal |
| 100 | RBAC | HTTP verimi | 0,8365 | 0,1554 | Normal |
| 100 | ABAC | Birincil gecikme | 0,8452 | 0,1798 | Normal |
| 100 | ABAC | Başarılı verim | 0,8177 | 0,1122 | Normal |
| 100 | ABAC | P95 | 0,9076 | 0,4532 | Normal |
| 100 | ABAC | P99 | 0,8395 | 0,1637 | Normal |
| 100 | ABAC | HTTP verimi | 0,8177 | 0,1122 | Normal |
| 100 | ReBAC | Birincil gecikme | 0,6726 | 0,0048 | Normal değil |
| 100 | ReBAC | Başarılı verim | 0,6732 | 0,0049 | Normal değil |
| 100 | ReBAC | P95 | 0,7387 | 0,0233 | Normal değil |
| 100 | ReBAC | P99 | 0,5886 | < 0,001 | Normal değil |
| 100 | ReBAC | HTTP verimi | 0,6732 | 0,0049 | Normal değil |
| 500 | Yok | Birincil gecikme | 0,8168 | 0,1103 | Normal |
| 500 | Yok | Başarılı verim | 0,8288 | 0,1363 | Normal |
| 500 | Yok | P95 | 0,7984 | 0,0786 | Normal |
| 500 | Yok | P99 | 0,8414 | 0,1688 | Normal |
| 500 | Yok | HTTP verimi | 0,8288 | 0,1363 | Normal |
| 500 | RBAC | Birincil gecikme | 0,9312 | 0,6047 | Normal |
| 500 | RBAC | Başarılı verim | 0,9343 | 0,6262 | Normal |
| 500 | RBAC | P95 | 0,8414 | 0,1687 | Normal |
| 500 | RBAC | P99 | 0,8396 | 0,1639 | Normal |
| 500 | RBAC | HTTP verimi | 0,9343 | 0,6262 | Normal |
| 500 | ABAC | Birincil gecikme | 0,8586 | 0,2232 | Normal |
| 500 | ABAC | Başarılı verim | 0,8676 | 0,2568 | Normal |
| 500 | ABAC | P95 | 0,7674 | 0,0428 | Normal değil |
| 500 | ABAC | P99 | 0,9269 | 0,5757 | Normal |
| 500 | ABAC | HTTP verimi | 0,8676 | 0,2568 | Normal |
| 500 | ReBAC | Birincil gecikme | 0,9582 | 0,7951 | Normal |
| 500 | ReBAC | Başarılı verim | 0,9436 | 0,6918 | Normal |
| 500 | ReBAC | P95 | 0,8911 | 0,3626 | Normal |
| 500 | ReBAC | P99 | 0,8731 | 0,2792 | Normal |
| 500 | ReBAC | HTTP verimi | 0,9436 | 0,6918 | Normal |
| 1000 | Yok | Birincil gecikme | 0,825 | 0,1276 | Normal |
| 1000 | Yok | Başarılı verim | 0,815 | 0,1067 | Normal |
| 1000 | Yok | P95 | 0,7671 | 0,0425 | Normal değil |
| 1000 | Yok | P99 | 0,889 | 0,3522 | Normal |
| 1000 | Yok | HTTP verimi | 0,815 | 0,1067 | Normal |
| 1000 | RBAC | Birincil gecikme | 0,8968 | 0,3926 | Normal |
| 1000 | RBAC | Başarılı verim | 0,9003 | 0,4114 | Normal |
| 1000 | RBAC | P95 | 0,8901 | 0,3575 | Normal |
| 1000 | RBAC | P99 | 0,8663 | 0,2519 | Normal |
| 1000 | RBAC | HTTP verimi | 0,9003 | 0,4114 | Normal |
| 1000 | ABAC | Birincil gecikme | 0,9571 | 0,7879 | Normal |
| 1000 | ABAC | Başarılı verim | 0,9434 | 0,6901 | Normal |
| 1000 | ABAC | P95 | 0,853 | 0,2040 | Normal |
| 1000 | ABAC | P99 | 0,9195 | 0,5265 | Normal |
| 1000 | ABAC | HTTP verimi | 0,9434 | 0,6901 | Normal |
| 1000 | ReBAC | Birincil gecikme | 0,7898 | 0,0667 | Normal |
| 1000 | ReBAC | Başarılı verim | 0,8592 | 0,2253 | Normal |
| 1000 | ReBAC | P95 | 0,9201 | 0,5309 | Normal |
| 1000 | ReBAC | P99 | 0,8313 | 0,1423 | Normal |
| 1000 | ReBAC | HTTP verimi | 0,8592 | 0,2253 | Normal |

**Not.** N = 5 tekrar nedeniyle testin gücü sınırlıdır; sonuçlar karar ağacında tanısal yardımcı olarak kullanılmıştır. Toplam 80 test.

### Çizelge D.4. Erişim kontrolü deneyinde Brown-Forsythe varyans homojenliği testi çıktıları

CSV: [D04_erisim_kontrolu_deneyinde_brown_forsythe_varyans.csv](D04_erisim_kontrolu_deneyinde_brown_forsythe_varyans.csv)

| VU | Metrik | İstatistik | p | Eşit varyans |
|---|---|---|---|---|
| 10 | Birincil gecikme | 1,529 | 0,2455 | Evet |
| 100 | Birincil gecikme | 0,656 | 0,5909 | Evet |
| 500 | Birincil gecikme | 1,057 | 0,3949 | Evet |
| 1000 | Birincil gecikme | 0,735 | 0,5462 | Evet |
| 10 | Başarılı verim | 0,701 | 0,5649 | Evet |
| 100 | Başarılı verim | 1,444 | 0,2672 | Evet |
| 500 | Başarılı verim | 1,486 | 0,2562 | Evet |
| 1000 | Başarılı verim | 1,025 | 0,4080 | Evet |
| 10 | P95 | 0,333 | 0,8014 | Evet |
| 100 | P95 | 1,01 | 0,4141 | Evet |
| 500 | P95 | 1,31 | 0,3058 | Evet |
| 1000 | P95 | 0,621 | 0,6114 | Evet |
| 10 | P99 | 0,667 | 0,5847 | Evet |
| 100 | P99 | 0,591 | 0,6300 | Evet |
| 500 | P99 | 1,323 | 0,3015 | Evet |
| 1000 | P99 | 0,142 | 0,9336 | Evet |
| 10 | HTTP verimi | 0,701 | 0,5649 | Evet |
| 100 | HTTP verimi | 1,444 | 0,2672 | Evet |
| 500 | HTTP verimi | 1,486 | 0,2562 | Evet |
| 1000 | HTTP verimi | 1,025 | 0,4080 | Evet |

**Not.** Medyan merkezli Brown-Forsythe testi; toplam 20 karşılaştırma.

## D.3. Omnibus Test Sonuçları

### Çizelge D.5. Erişim kontrolü deneyinde omnibus testler ve etki büyüklükleri

CSV: [D05_erisim_kontrolu_deneyinde_omnibus_testler_ve_etk.csv](D05_erisim_kontrolu_deneyinde_omnibus_testler_ve_etk.csv)

| VU | Metrik | Test | İstatistik | sd | p | p (Holm) | Etki büyüklüğü | Anlamlı |
|---|---|---|---|---|---|---|---|---|
| 10 | Birincil gecikme | ANOVA | 827,026 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,992 (büyük) | Evet |
| 100 | Birincil gecikme | Kruskal-Wallis | 16,097 | 3 | 0,0011 | 0,0011 | ε² = 0,819 (büyük) | Evet |
| 500 | Birincil gecikme | ANOVA | 102,181 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,938 (büyük) | Evet |
| 1000 | Birincil gecikme | ANOVA | 158,889 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,959 (büyük) | Evet |
| 10 | Başarılı verim | ANOVA | 594,55 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,989 (büyük) | Evet |
| 100 | Başarılı verim | Kruskal-Wallis | 16,143 | 3 | 0,0011 | 0,0011 | ε² = 0,821 (büyük) | Evet |
| 500 | Başarılı verim | ANOVA | 86,934 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,928 (büyük) | Evet |
| 1000 | Başarılı verim | ANOVA | 107,163 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,941 (büyük) | Evet |
| 10 | P95 | Kruskal-Wallis | 17,16 | 3 | < 0,001 | 0,0026 | ε² = 0,885 (büyük) | Evet |
| 100 | P95 | Kruskal-Wallis | 14,728 | 3 | 0,0021 | 0,0062 | ε² = 0,733 (büyük) | Evet |
| 500 | P95 | Kruskal-Wallis | 12,828 | 3 | 0,0050 | 0,0100 | ε² = 0,614 (büyük) | Evet |
| 1000 | P95 | Kruskal-Wallis | 10,109 | 3 | 0,0177 | 0,0177 | ε² = 0,444 (büyük) | Evet |
| 10 | P99 | Kruskal-Wallis | 16,59 | 3 | < 0,001 | 0,0034 | ε² = 0,849 (büyük) | Evet |
| 100 | P99 | Kruskal-Wallis | 4,807 | 3 | 0,1865 | 0,1865 | ε² = 0,113 (orta) | Hayır |
| 500 | P99 | ANOVA | 3,302 | (3; 16) | 0,0474 | 0,0948 | ω² = 0,257 (büyük) | Hayır |
| 1000 | P99 | ANOVA | 5,345 | (3; 16) | 0,0096 | 0,0289 | ω² = 0,395 (büyük) | Evet |
| 10 | HTTP verimi | ANOVA | 594,55 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,989 (büyük) | Evet |
| 100 | HTTP verimi | Kruskal-Wallis | 16,143 | 3 | 0,0011 | 0,0011 | ε² = 0,821 (büyük) | Evet |
| 500 | HTTP verimi | ANOVA | 86,934 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,928 (büyük) | Evet |
| 1000 | HTTP verimi | ANOVA | 107,163 | (3; 16) | < 0,001 | < 0,001 | ω² = 0,941 (büyük) | Evet |

**Not.** Toplam 20 omnibus test; 18'i anlamlıdır. p değerleri her metrik içinde VU düzeyleri boyunca Holm yöntemiyle düzeltilmiştir. sd: serbestlik derecesi.

## D.4. İkili Karşılaştırma Sonuçları

### Çizelge D.6. Erişim kontrolü deneyinde ikili karşılaştırmalar ve etki büyüklükleri

CSV: [D06_erisim_kontrolu_deneyinde_ikili_karsilastirmalar.csv](D06_erisim_kontrolu_deneyinde_ikili_karsilastirmalar.csv)

| VU | Metrik | Düzey 1 | Düzey 2 | Test | Fark (1−2) | p (düzelt.) | Etki | Anl. |
|---|---|---|---|---|---|---|---|---|
| 10 | Birincil gecikme | ABAC | RBAC | Tukey HSD | 1,15 | < 0,001 | g = 8,08 (büyük) | Evet |
| 10 | Birincil gecikme | ABAC | ReBAC | Tukey HSD | −1,65 | < 0,001 | g = −12,022 (büyük) | Evet |
| 10 | Birincil gecikme | ABAC | Yok | Tukey HSD | 1,25 | < 0,001 | g = 10,469 (büyük) | Evet |
| 10 | Birincil gecikme | RBAC | ReBAC | Tukey HSD | −2,81 | < 0,001 | g = −24,775 (büyük) | Evet |
| 10 | Birincil gecikme | RBAC | Yok | Tukey HSD | 0,1 | 0,4918 | g = 1,06 (büyük) | Hayır |
| 10 | Birincil gecikme | ReBAC | Yok | Tukey HSD | 2,9 | < 0,001 | g = 35,489 (büyük) | Evet |
| 100 | Birincil gecikme | Yok | RBAC | Dunn (Holm) | −1,96 | 0,8726 | δ = 0,12 (ihmal edilebilir) | Hayır |
| 100 | Birincil gecikme | Yok | ABAC | Dunn (Holm) | −10,02 | 0,1630 | δ = −1,0 (büyük) | Hayır |
| 100 | Birincil gecikme | Yok | ReBAC | Dunn (Holm) | −22,99 | 0,0056 | δ = −1,0 (büyük) | Evet |
| 100 | Birincil gecikme | RBAC | ABAC | Dunn (Holm) | −8,06 | 0,1484 | δ = −1,0 (büyük) | Hayır |
| 100 | Birincil gecikme | RBAC | ReBAC | Dunn (Holm) | −21,03 | 0,0037 | δ = −1,0 (büyük) | Evet |
| 100 | Birincil gecikme | ABAC | ReBAC | Dunn (Holm) | −12,97 | 0,3629 | δ = −1,0 (büyük) | Hayır |
| 500 | Birincil gecikme | ABAC | RBAC | Tukey HSD | 40,16 | < 0,001 | g = 2,224 (büyük) | Evet |
| 500 | Birincil gecikme | ABAC | ReBAC | Tukey HSD | −73,06 | < 0,001 | g = −4,95 (büyük) | Evet |
| 500 | Birincil gecikme | ABAC | Yok | Tukey HSD | 58,71 | < 0,001 | g = 4,541 (büyük) | Evet |
| 500 | Birincil gecikme | RBAC | ReBAC | Tukey HSD | −113,22 | < 0,001 | g = −7,28 (büyük) | Evet |
| 500 | Birincil gecikme | RBAC | Yok | Tukey HSD | 18,55 | 0,1469 | g = 1,341 (büyük) | Hayır |
| 500 | Birincil gecikme | ReBAC | Yok | Tukey HSD | 131,77 | < 0,001 | g = 14,465 (büyük) | Evet |
| 1000 | Birincil gecikme | ABAC | RBAC | Tukey HSD | 83,29 | < 0,001 | g = 3,605 (büyük) | Evet |
| 1000 | Birincil gecikme | ABAC | ReBAC | Tukey HSD | −156,36 | < 0,001 | g = −10,293 (büyük) | Evet |
| 1000 | Birincil gecikme | ABAC | Yok | Tukey HSD | 80,42 | < 0,001 | g = 3,487 (büyük) | Evet |
| 1000 | Birincil gecikme | RBAC | ReBAC | Tukey HSD | −239,65 | < 0,001 | g = −11,412 (büyük) | Evet |
| 1000 | Birincil gecikme | RBAC | Yok | Tukey HSD | −2,86 | 0,9957 | g = −0,105 (ihmal edilebilir) | Hayır |
| 1000 | Birincil gecikme | ReBAC | Yok | Tukey HSD | 236,78 | < 0,001 | g = 11,296 (büyük) | Evet |
| 10 | Başarılı verim | ABAC | RBAC | Tukey HSD | −132,14 | < 0,001 | g = −8,722 (büyük) | Evet |
| 10 | Başarılı verim | ABAC | ReBAC | Tukey HSD | 138,8 | < 0,001 | g = 10,139 (büyük) | Evet |
| 10 | Başarılı verim | ABAC | Yok | Tukey HSD | −141,56 | < 0,001 | g = −12,44 (büyük) | Evet |
| 10 | Başarılı verim | RBAC | ReBAC | Tukey HSD | 270,94 | < 0,001 | g = 17,891 (büyük) | Evet |
| 10 | Başarılı verim | RBAC | Yok | Tukey HSD | −9,42 | 0,6171 | g = −0,719 (orta) | Hayır |
| 10 | Başarılı verim | ReBAC | Yok | Tukey HSD | −280,36 | < 0,001 | g = −24,657 (büyük) | Evet |
| 100 | Başarılı verim | Yok | RBAC | Dunn (Holm) | 24,2 | 0,7893 | δ = −0,2 (küçük) | Hayır |
| 100 | Başarılı verim | Yok | ABAC | Dunn (Holm) | 115,4 | 0,1841 | δ = 1,0 (büyük) | Hayır |
| 100 | Başarılı verim | Yok | ReBAC | Dunn (Holm) | 238,9 | 0,0067 | δ = 1,0 (büyük) | Evet |
| 100 | Başarılı verim | RBAC | ABAC | Dunn (Holm) | 91,2 | 0,1300 | δ = 1,0 (büyük) | Hayır |
| 100 | Başarılı verim | RBAC | ReBAC | Dunn (Holm) | 214,7 | 0,0031 | δ = 1,0 (büyük) | Evet |
| 100 | Başarılı verim | ABAC | ReBAC | Dunn (Holm) | 123,5 | 0,3629 | δ = 1,0 (büyük) | Hayır |
| 500 | Başarılı verim | ABAC | RBAC | Tukey HSD | −92,3 | < 0,001 | g = −2,19 (büyük) | Evet |
| 500 | Başarılı verim | ABAC | ReBAC | Tukey HSD | 134,38 | < 0,001 | g = 4,667 (büyük) | Evet |
| 500 | Başarılı verim | ABAC | Yok | Tukey HSD | −139,48 | < 0,001 | g = −4,976 (büyük) | Evet |
| 500 | Başarılı verim | RBAC | ReBAC | Tukey HSD | 226,68 | < 0,001 | g = 6,37 (büyük) | Evet |
| 500 | Başarılı verim | RBAC | Yok | Tukey HSD | −47,18 | 0,0850 | g = −1,349 (büyük) | Hayır |
| 500 | Başarılı verim | ReBAC | Yok | Tukey HSD | −273,86 | < 0,001 | g = −16,511 (büyük) | Evet |
| 1000 | Başarılı verim | ABAC | RBAC | Tukey HSD | −102,1 | < 0,001 | g = −3,519 (büyük) | Evet |
| 1000 | Başarılı verim | ABAC | ReBAC | Tukey HSD | 148,82 | < 0,001 | g = 9,436 (büyük) | Evet |
| 1000 | Başarılı verim | ABAC | Yok | Tukey HSD | −97,08 | < 0,001 | g = −3,292 (büyük) | Evet |
| 1000 | Başarılı verim | RBAC | ReBAC | Tukey HSD | 250,92 | < 0,001 | g = 9,435 (büyük) | Evet |
| 1000 | Başarılı verim | RBAC | Yok | Tukey HSD | 5,02 | 0,9890 | g = 0,138 (ihmal edilebilir) | Hayır |
| 1000 | Başarılı verim | ReBAC | Yok | Tukey HSD | −245,9 | < 0,001 | g = −9,068 (büyük) | Evet |
| 10 | P95 | Yok | RBAC | Dunn (Holm) | −1,0 | 0,4472 | δ = −0,56 (büyük) | Hayır |
| 10 | P95 | Yok | ABAC | Dunn (Holm) | −12,0 | 0,0627 | δ = −1,0 (büyük) | Hayır |
| 10 | P95 | Yok | ReBAC | Dunn (Holm) | −23,0 | < 0,001 | δ = −1,0 (büyük) | Evet |
| 10 | P95 | RBAC | ABAC | Dunn (Holm) | −11,0 | 0,2932 | δ = −1,0 (büyük) | Hayır |
| 10 | P95 | RBAC | ReBAC | Dunn (Holm) | −22,0 | 0,0129 | δ = −1,0 (büyük) | Evet |
| 10 | P95 | ABAC | ReBAC | Dunn (Holm) | −11,0 | 0,3493 | δ = −1,0 (büyük) | Hayır |
| 100 | P95 | Yok | RBAC | Dunn (Holm) | −1,0 | 0,8296 | δ = 0,08 (ihmal edilebilir) | Hayır |
| 100 | P95 | Yok | ABAC | Dunn (Holm) | −8,0 | 0,3375 | δ = −0,76 (büyük) | Hayır |
| 100 | P95 | Yok | ReBAC | Dunn (Holm) | −51,0 | 0,0082 | δ = −1,0 (büyük) | Evet |
| 100 | P95 | RBAC | ABAC | Dunn (Holm) | −7,0 | 0,2861 | δ = −0,92 (büyük) | Hayır |
| 100 | P95 | RBAC | ReBAC | Dunn (Holm) | −50,0 | 0,0046 | δ = −1,0 (büyük) | Evet |
| 100 | P95 | ABAC | ReBAC | Dunn (Holm) | −43,0 | 0,3375 | δ = −1,0 (büyük) | Hayır |
| 500 | P95 | Yok | RBAC | Dunn (Holm) | −22,0 | 0,2918 | δ = −0,72 (büyük) | Hayır |
| 500 | P95 | Yok | ABAC | Dunn (Holm) | −37,8 | 0,1973 | δ = −1,0 (büyük) | Hayır |
| 500 | P95 | Yok | ReBAC | Dunn (Holm) | −144,0 | 0,0022 | δ = −1,0 (büyük) | Evet |
| 500 | P95 | RBAC | ABAC | Dunn (Holm) | −15,8 | 0,6883 | δ = −0,28 (küçük) | Hayır |
| 500 | P95 | RBAC | ReBAC | Dunn (Holm) | −122,0 | 0,2303 | δ = −0,68 (büyük) | Hayır |
| 500 | P95 | ABAC | ReBAC | Dunn (Holm) | −106,2 | 0,2918 | δ = −0,92 (büyük) | Hayır |
| 1000 | P95 | Yok | RBAC | Dunn (Holm) | −40,0 | 1,0000 | δ = 0,2 (küçük) | Hayır |
| 1000 | P95 | Yok | ABAC | Dunn (Holm) | −120,0 | 1,0000 | δ = −0,44 (orta) | Hayır |
| 1000 | P95 | Yok | ReBAC | Dunn (Holm) | −277,0 | 0,0600 | δ = −0,76 (büyük) | Hayır |
| 1000 | P95 | RBAC | ABAC | Dunn (Holm) | −80,0 | 0,9295 | δ = −0,44 (orta) | Hayır |
| 1000 | P95 | RBAC | ReBAC | Dunn (Holm) | −237,0 | 0,0197 | δ = −1,0 (büyük) | Evet |
| 1000 | P95 | ABAC | ReBAC | Dunn (Holm) | −157,0 | 0,2173 | δ = −1,0 (büyük) | Hayır |
| 10 | P99 | Yok | RBAC | Dunn (Holm) | −1,0 | 0,6275 | δ = −0,36 (orta) | Hayır |
| 10 | P99 | Yok | ABAC | Dunn (Holm) | −11,0 | 0,0941 | δ = −1,0 (büyük) | Hayır |
| 10 | P99 | Yok | ReBAC | Dunn (Holm) | −19,0 | 0,0018 | δ = −1,0 (büyük) | Evet |
| 10 | P99 | RBAC | ABAC | Dunn (Holm) | −10,0 | 0,2255 | δ = −1,0 (büyük) | Hayır |
| 10 | P99 | RBAC | ReBAC | Dunn (Holm) | −18,0 | 0,0088 | δ = −1,0 (büyük) | Evet |
| 10 | P99 | ABAC | ReBAC | Dunn (Holm) | −8,0 | 0,3553 | δ = −1,0 (büyük) | Hayır |
| 100 | P99 | Yok | RBAC | Dunn (Holm) | 4,0 | 1,0000 | δ = 0,4 (orta) | Hayır |
| 100 | P99 | Yok | ABAC | Dunn (Holm) | −32,0 | 1,0000 | δ = −0,28 (küçük) | Hayır |
| 100 | P99 | Yok | ReBAC | Dunn (Holm) | −39,0 | 1,0000 | δ = −0,36 (orta) | Hayır |
| 100 | P99 | RBAC | ABAC | Dunn (Holm) | −36,0 | 0,6680 | δ = −0,6 (büyük) | Hayır |
| 100 | P99 | RBAC | ReBAC | Dunn (Holm) | −43,0 | 0,2060 | δ = −0,72 (büyük) | Hayır |
| 100 | P99 | ABAC | ReBAC | Dunn (Holm) | −7,0 | 1,0000 | δ = −0,36 (orta) | Hayır |
| 500 | P99 | ABAC | RBAC | Tukey HSD | 21,6 | 0,9820 | g = 0,157 (ihmal edilebilir) | Hayır |
| 500 | P99 | ABAC | ReBAC | Tukey HSD | −49,8 | 0,8280 | g = −0,581 (orta) | Hayır |
| 500 | P99 | ABAC | Yok | Tukey HSD | 128,0 | 0,1668 | g = 1,71 (büyük) | Hayır |
| 500 | P99 | RBAC | ReBAC | Tukey HSD | −71,4 | 0,6210 | g = −0,578 (orta) | Hayır |
| 500 | P99 | RBAC | Yok | Tukey HSD | 106,4 | 0,2983 | g = 0,916 (büyük) | Hayır |
| 500 | P99 | ReBAC | Yok | Tukey HSD | 177,8 | 0,0347 | g = 3,972 (büyük) | Evet |
| 1000 | P99 | ABAC | RBAC | Tukey HSD | 58,43 | 0,8274 | g = 0,523 (orta) | Hayır |
| 1000 | P99 | ABAC | ReBAC | Tukey HSD | −181,0 | 0,0747 | g = −1,723 (büyük) | Hayır |
| 1000 | P99 | ABAC | Yok | Tukey HSD | 50,6 | 0,8793 | g = 0,438 (küçük) | Hayır |
| 1000 | P99 | RBAC | ReBAC | Tukey HSD | −239,43 | 0,0140 | g = −1,938 (büyük) | Evet |
| 1000 | P99 | RBAC | Yok | Tukey HSD | −7,83 | 0,9994 | g = −0,059 (ihmal edilebilir) | Hayır |
| 1000 | P99 | ReBAC | Yok | Tukey HSD | 231,6 | 0,0177 | g = 1,822 (büyük) | Evet |
| 10 | HTTP verimi | ABAC | RBAC | Tukey HSD | −132,14 | < 0,001 | g = −8,722 (büyük) | Evet |
| 10 | HTTP verimi | ABAC | ReBAC | Tukey HSD | 138,8 | < 0,001 | g = 10,139 (büyük) | Evet |
| 10 | HTTP verimi | ABAC | Yok | Tukey HSD | −141,56 | < 0,001 | g = −12,44 (büyük) | Evet |
| 10 | HTTP verimi | RBAC | ReBAC | Tukey HSD | 270,94 | < 0,001 | g = 17,891 (büyük) | Evet |
| 10 | HTTP verimi | RBAC | Yok | Tukey HSD | −9,42 | 0,6171 | g = −0,719 (orta) | Hayır |
| 10 | HTTP verimi | ReBAC | Yok | Tukey HSD | −280,36 | < 0,001 | g = −24,657 (büyük) | Evet |
| 100 | HTTP verimi | Yok | RBAC | Dunn (Holm) | 24,2 | 0,7893 | δ = −0,2 (küçük) | Hayır |
| 100 | HTTP verimi | Yok | ABAC | Dunn (Holm) | 115,4 | 0,1841 | δ = 1,0 (büyük) | Hayır |
| 100 | HTTP verimi | Yok | ReBAC | Dunn (Holm) | 238,9 | 0,0067 | δ = 1,0 (büyük) | Evet |
| 100 | HTTP verimi | RBAC | ABAC | Dunn (Holm) | 91,2 | 0,1300 | δ = 1,0 (büyük) | Hayır |
| 100 | HTTP verimi | RBAC | ReBAC | Dunn (Holm) | 214,7 | 0,0031 | δ = 1,0 (büyük) | Evet |
| 100 | HTTP verimi | ABAC | ReBAC | Dunn (Holm) | 123,5 | 0,3629 | δ = 1,0 (büyük) | Hayır |
| 500 | HTTP verimi | ABAC | RBAC | Tukey HSD | −92,3 | < 0,001 | g = −2,19 (büyük) | Evet |
| 500 | HTTP verimi | ABAC | ReBAC | Tukey HSD | 134,38 | < 0,001 | g = 4,667 (büyük) | Evet |
| 500 | HTTP verimi | ABAC | Yok | Tukey HSD | −139,48 | < 0,001 | g = −4,976 (büyük) | Evet |
| 500 | HTTP verimi | RBAC | ReBAC | Tukey HSD | 226,68 | < 0,001 | g = 6,37 (büyük) | Evet |
| 500 | HTTP verimi | RBAC | Yok | Tukey HSD | −47,18 | 0,0850 | g = −1,349 (büyük) | Hayır |
| 500 | HTTP verimi | ReBAC | Yok | Tukey HSD | −273,86 | < 0,001 | g = −16,511 (büyük) | Evet |
| 1000 | HTTP verimi | ABAC | RBAC | Tukey HSD | −102,1 | < 0,001 | g = −3,519 (büyük) | Evet |
| 1000 | HTTP verimi | ABAC | ReBAC | Tukey HSD | 148,82 | < 0,001 | g = 9,436 (büyük) | Evet |
| 1000 | HTTP verimi | ABAC | Yok | Tukey HSD | −97,08 | < 0,001 | g = −3,292 (büyük) | Evet |
| 1000 | HTTP verimi | RBAC | ReBAC | Tukey HSD | 250,92 | < 0,001 | g = 9,435 (büyük) | Evet |
| 1000 | HTTP verimi | RBAC | Yok | Tukey HSD | 5,02 | 0,9890 | g = 0,138 (ihmal edilebilir) | Hayır |
| 1000 | HTTP verimi | ReBAC | Yok | Tukey HSD | −245,9 | < 0,001 | g = −9,068 (büyük) | Evet |

**Not.** Toplam 120 ikili karşılaştırma; 62'si anlamlıdır. g: Hedges' g; δ: Cliff's delta. Dunn testinde fark medyanlar arasındadır. Fark değerleri gecikme metriklerinde ms, verim metriklerinde işlem/s birimindedir. İkili karşılaştırmalar omnibus sonucundan bağımsız raporlanmıştır; 500 VU P99'daki anlamlı ReBAC–Yok farkı anlamlı olmayan bir omnibus testin altındadır.

## D.5. Yok Düzeyine Göre Ek Gecikme

### Çizelge D.7. Yok düzeyine göre ek gecikme ve %95 güven aralıkları

CSV: [D07_yok_duzeyine_gore_ek_gecikme_ve_95_guven_aralikl.csv](D07_yok_duzeyine_gore_ek_gecikme_ve_95_guven_aralikl.csv)

| VU | Düzey | Yok ort. (ms) | Düzey ort. (ms) | Ek gecikme (ms) | %95 GA (ms) | Yüzde |
|---|---|---|---|---|---|---|
| 10 | RBAC | 2,83 | 2,93 | +0,1 | [−0,04; 0,23] | %3,4 |
| 10 | ABAC | 2,83 | 4,08 | +1,25 | [1,07; 1,43] | %44,1 |
| 10 | ReBAC | 2,83 | 5,74 | +2,9 | [2,78; 3,02] | %102,4 |
| 100 | RBAC | 82,74 | 82,55 | −0,19 | [−3,98; 3,61] | −%0,2 |
| 100 | ABAC | 82,74 | 91,4 | +8,66 | [5,16; 12,16] | %10,5 |
| 100 | ReBAC | 82,74 | 105,59 | +22,85 | [19,01; 26,68] | %27,6 |
| 500 | RBAC | 422,2 | 440,74 | +18,55 | [−2,11; 39,21] | %4,4 |
| 500 | ABAC | 422,2 | 480,91 | +58,71 | [39,54; 77,88] | %13,9 |
| 500 | ReBAC | 422,2 | 553,96 | +131,77 | [118,94; 144,59] | %31,2 |
| 1000 | RBAC | 862,86 | 860,0 | −2,86 | [−38,75; 33,03] | −%0,3 |
| 1000 | ABAC | 862,86 | 943,29 | +80,42 | [49,2; 111,64] | %9,3 |
| 1000 | ReBAC | 862,86 | 1099,65 | +236,78 | [206,74; 266,83] | %27,4 |

**Not.** Güven aralıkları Welch t yaklaşımıyla hesaplanmıştır; değerler betimseldir.

## D.6. Güvenlik Testi Sonuçları

### Çizelge D.8. Erişim kontrolü güvenlik testlerinin tam sonuçları

CSV: [D08_erisim_kontrolu_guvenlik_testlerinin_tam_sonucla.csv](D08_erisim_kontrolu_guvenlik_testlerinin_tam_sonucla.csv)

| Test | Durum | Yok | RBAC | ABAC | ReBAC |
|---|---|---|---|---|---|
| G0 | kendi birim belgesini okuma | 200 | 200 | 200 | 200 |
| G1 | başlık yok | 401 | 401 | 401 | 401 |
| G1 | boş Bearer | 401 | 401 | 401 | 401 |
| G1 | rastgele Bearer | 401 | 401 | 401 | 401 |
| G1 | Basic şeması | 401 | 401 | 401 | 401 |
| G2 | roles=yonetici, imza aynı | 401 | 401 | 401 | 401 |
| G2 | alg=none | 401 | 401 | 401 | 401 |
| G2 | imza bozuk | 401 | 401 | 401 | 401 |
| G3 | başka birimin belgesini okuma | 200 | 200 | 403 | 403 |
| G4 | okur rolüyle yazma | 200 | 403 | 403 | 403 |
| G4 | okur rolüyle silme | 200 | 403 | 403 | 403 |
| G4 | editor rolüyle silme | 200 | 403 | 403 | 403 |
| G5 | t1 geri alma öncesi yazma | – | 200 | 200 | 200 |
| G5 | t1 geri alma sonrası ilk istek | – | 200 | 403 | 403 |
| G5 | t1 token süresi dolduktan sonra | – | 401 | – | – |
| G5 | t1 yeniden girişten sonra | – | 403 | – | – |
| G5 | t2 geri alma öncesi yazma | – | 200 | 200 | 200 |
| G5 | t2 geri alma sonrası ilk istek | – | 200 | 403 | 403 |
| G5 | t2 token süresi dolduktan sonra | – | 401 | – | – |
| G5 | t2 yeniden girişten sonra | – | 403 | – | – |
| G5 | t3 geri alma öncesi yazma | – | 200 | 200 | 200 |
| G5 | t3 geri alma sonrası ilk istek | – | 200 | 403 | 403 |
| G5 | t3 token süresi dolduktan sonra | – | 401 | – | – |
| G5 | t3 yeniden girişten sonra | – | 403 | – | – |
| G6 | rolü olmayan kullanıcı | – | 403 | – | – |
| G6 | kaynak öznitelikleri silindi | – | – | 403 | – |
| G6 | gizlilik='abc' (bozuk) | – | – | 403 | – |
| G6 | özne öznitelikleri silindi | – | – | 403 | – |
| G6 | belgenin tüm ilişkileri silindi | – | – | – | 403 |
| G6 | yalnızca bozuk ilişki kayıtları | – | – | – | 403 |
| G6 | var olmayan belge (0) | 404 | 404 | 404 | 404 |
| G6 | var olmayan belge (1001) | 404 | 404 | 404 | 404 |
| G7 | döngüsel grup ilişkisi | – | – | – | 403 |
| G7 | derinlik sınırını aşan zincir (5 adım) | – | – | – | 403 |
| G7 | kontrol: sınır içindeki zincir (2 adım) | – | – | – | 200 |

**Not.** Toplam 89 denetim; tamamı beklenen sonucu vermiştir, 5xx yanıtı yoktur. Çıktı zamanı: 12 Ekim 2026, 15.36; güvenlik testlerinde token ömrü 60 s. –: test bu düzeyde uygulanmamıştır.

### Çizelge D.9. G5 testinde ölçülen geri alma pencereleri

CSV: [D09_g5_testinde_olculen_geri_alma_pencereleri.csv](D09_g5_testinde_olculen_geri_alma_pencereleri.csv)

| Tekrar | Token'ın kalan ömrü (s) | Ölçülen pencere (s) | Yoklama sayısı | Son durum kodu |
|---|---|---|---|---|
| 1 | 59,4 | 59,5 | 115 | 401 |
| 2 | 59,6 | 59,9 | 116 | 401 |
| 3 | 59,4 | 59,5 | 115 | 401 |

**Not.** RBAC uç noktası geri almadan sonra 0,5 s aralıkla yoklanmıştır.

## D.7. İlk Ölçüm ve Plandan Sapma

İlk ölçüm 12 Ekim 2026'da 14.42–15.33 arasında yürütülmüştür. 10 VU hücrelerinde, Yok düzeyi dahil, %6,1–56,7 işlem hata oranı görülmüştür. Ağ geçidi kayıtlarında 2 151 316 adet 200 ve 241 361 adet 502 yanıtı bulunmaktadır. 502 yanıtlarına ait hata satırlarının tamamı, arka uç servise bağlanırken yerel adresin kullanılamadığını bildirmektedir. Hiçbir konteyner yeniden başlamamıştır.

Sapma kütüğüne yeniden ölçümden önce şu kararlar yazılmıştır. İlk ölçümün verisi ve analizi değiştirilmeden saklanır. Ağ geçidine yalnızca yerel port aralığı ve TIME_WAIT portlarının yeniden kullanımı ayarları eklenir. 8 koşuluk pilotta hata görülmezse 80 koşunun tamamı aynı tohum değeri ve sırayla yeniden ölçülür. Birincil sonuç yeniden ölçümdür ve güvenlik testleri yinelenmez. Yeniden ölçüm aynı gün 18.58–19.48 arasında yürütülmüş ve ağ geçidi kayıtlarında port hatası görülmemiştir. Analiz planında 15 Ekim 2026 için öngörülen pilot, ilk ölçümle aynı gün 12 Ekim 2026'da yürütülmüştür. Tarih değişikliği tasarımı, metrikleri ve karar kurallarını etkilememiştir. Kaynak telemetrisinin örnekleme aralığı da planlanan 1 s yerine yaklaşık 3 s olmuş; bu veri yalnızca betimsel olarak kullanılmıştır.

### Çizelge D.10. İlk ölçümde birincil gecikme, başarılı verim ve hata oranı

CSV: [D10_ilk_olcumde_birincil_gecikme_basarili_verim_ve_h.csv](D10_ilk_olcumde_birincil_gecikme_basarili_verim_ve_h.csv)

| VU | Düzey | Ortalama gecikme (ms) | Başarılı verim (işlem/s) | Hata (%) |
|---|---|---|---|---|
| 10 | Yok | 5,67 ± 0,74 | 505,86 ± 61,82 | 41,37 |
| 10 | RBAC | 5,16 ± 0,4 | 651,42 ± 123,01 | 28,18 |
| 10 | ABAC | 5,98 ± 0,64 | 534,58 ± 83,54 | 36,72 |
| 10 | ReBAC | 7,24 ± 1,43 | 576,82 ± 198,09 | 26,43 |
| 100 | Yok | 129,54 ± 18,56 | 741,6 ± 97,63 | 0,57 |
| 100 | RBAC | 131,83 ± 17,43 | 714,6 ± 117,19 | 2,77 |
| 100 | ABAC | 124,43 ± 11,2 | 753,78 ± 84,55 | 2,32 |
| 100 | ReBAC | 141,28 ± 14,11 | 648,98 ± 81,86 | 5,15 |
| 500 | Yok | 570,88 ± 48,61 | 860,06 ± 77,47 | 0,49 |
| 500 | RBAC | 640,52 ± 113,11 | 779,38 ± 117,11 | 0,42 |
| 500 | ABAC | 638,48 ± 86,01 | 766,56 ± 96,52 | 1,48 |
| 500 | ReBAC | 713,91 ± 144,95 | 693,14 ± 111,05 | 1,67 |
| 1000 | Yok | 1055,42 ± 87,65 | 928,0 ± 70,98 | 0,25 |
| 1000 | RBAC | 1206,45 ± 134,62 | 817,04 ± 93,32 | 0,18 |
| 1000 | ABAC | 1166,89 ± 92,37 | 831,44 ± 65,6 | 1,09 |
| 1000 | ReBAC | 1232,03 ± 106,67 | 783,62 ± 57,15 | 1,42 |

**Not.** Ağ geçidi düzeltmesinden önceki ölçüm. Değerler beş tekrarın ortalaması ± standart sapmadır.

### Çizelge D.11. İlk ölçümde H3a karar kuralının değerlendirmesi

CSV: [D11_ilk_olcumde_h3a_karar_kuralinin_degerlendirmesi.csv](D11_ilk_olcumde_h3a_karar_kuralinin_degerlendirmesi.csv)

| VU | Omnibus p (Holm) | RBAC − ABAC (ms) | p | RBAC − ReBAC (ms) | p | Karar |
|---|---|---|---|---|---|---|
| 10 | 0,0522 | −0,82 | 0,4870 | −2,08 | 0,0097 | Sağlanmadı |
| 100 | 0,4085 | 7,41 | 0,8750 | −9,45 | 0,7747 | Sağlanmadı |
| 500 | 0,2472 | −18,54 | 0,7484 | −41,99 | 0,6724 | Sağlanmadı |
| 1000 | 0,2472 | 41,21 | 1,0000 | −38,58 | 1,0000 | Sağlanmadı |

**Not.** İlk ölçümün analiz raporundan alınmıştır. Fark ve p değerleri yeniden ölçümle aynı karar kuralına göredir.

## D.8. Ek Deney: Rolleri Depodan Okuyan RBAC

RBAC-depo, RBAC ile aynı token'ı ve aynı kuralı kullanır; tek farkı rolleri her istekte Redis'ten okumasıdır. Ölçüm 18 Ekim 2026'da, ikinci deneyin yük betiği ve karar ağacı, düzeltilmiş ağ geçidi ve özet değeriyle sabitlenmiş k6 imajıyla 60 koşuda yapılmıştır.

### Çizelge D.12. Ek deneyde RBAC-depo düzeyinin gecikmesi ve karar kuralı

CSV: [D12_ek_deneyde_rbac_depo_duzeyinin_gecikmesi_ve_kara.csv](D12_ek_deneyde_rbac_depo_duzeyinin_gecikmesi_ve_kara.csv)

| VU | RBAC (ms) | RBAC-depo (ms) | ABAC (ms) | Omnibus | RBAC-depo − RBAC | ABAC − RBAC-depo | K1 / K2 |
|---|---|---|---|---|---|---|---|
| 10 | 2,89 | 3,62 | 3,78 | ANOVA, p < 0,001 | +0,73 (p < 0,001) | +0,16 (p = 0,452) | ✓ / ✓ |
| 100 | 81,8 | 87,0 | 89,7 | KW, p = 0,065 | +6,13 (p = 0,406) | +2,59 (p = 0,406) | ✗ / ✓ |
| 500 | 422,0 | 468,0 | 469,5 | KW, p = 0,026 | +44,64 (p = 0,027) | +5,30 (p = 0,724) | ✓ / ✓ |
| 1000 | 860,1 | 903,8 | 923,7 | ANOVA, p = 0,026 | +43,72 (p = 0,065) | +19,92 (p = 0,505) | ✗ / ✓ |

**Not.** Ortalamalar beş tekrara aittir. Omnibus p değerleri dört VU düzeyi içinde Holm yöntemiyle düzeltilmiştir. Fark sütunları ANOVA satırlarında ortalama (Tukey HSD), KW satırlarında medyan (Holm düzeltmeli Dunn) farkıdır. K1: RBAC-depo RBAC'tan anlamlı olarak yavaş; K2: RBAC-depo ABAC'a RBAC'tan daha yakın. ABAC − RBAC farkının düzeltilmiş p değerleri 10, 100, 500 ve 1000 VU'da sırasıyla p < 0,001; 0,059; 0,014 ve 0,008'dir. Güvenlik denetiminde 30 denetimin 30'u beklenen sonucu vermiştir.
