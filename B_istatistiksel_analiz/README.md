# Ek Açıklama-B. İstatistiksel Analiz Çıktıları

Bu ek açıklama, analiz öncesinde belirlenen istatistiksel analiz planının ara ve nihai çıktılarını içerir. Çizelgelerde Session = Session-Cookie, OAuth2 = OAuth 2.0/OIDC (PKCE) ve VU = eşzamanlı sanal kullanıcı sayısıdır.

## B.1. Betimsel İstatistikler

### Çizelge B.1. Birincil gecikme için hücre bazlı betimsel istatistikler (ms)

CSV: [B01_birincil_gecikme_icin_hucre_bazli_betimsel_istat.csv](B01_birincil_gecikme_icin_hucre_bazli_betimsel_istat.csv)

| Sen. | VU | Yöntem | n | Sansür | Durum | Ort. | SS | Medyan | ÇAG | %95 GA |
|---|---|---|---|---|---|---|---|---|---|---|
| A | 10 | Session | 5 | 0 | GEÇERLİ | 870,7 | 8,7 | 868,3 | 6,4 | [859,9; 881,5] |
| A | 10 | JWT | 5 | 0 | GEÇERLİ | 895,3 | 17,8 | 886,4 | 19,0 | [873,3; 917,4] |
| A | 10 | OAuth2 | 5 | 0 | GEÇERLİ | 812,3 | 7,1 | 810,6 | 8,1 | [803,5; 821,2] |
| A | 100 | Session | 5 | 0 | GEÇERLİ | 7920,1 | 145,1 | 7874,3 | 198,2 | [7740,0; 8100,3] |
| A | 100 | JWT | 5 | 0 | GEÇERLİ | 8014,9 | 36,1 | 8017,8 | 46,5 | [7970,0; 8059,8] |
| A | 100 | OAuth2 | 5 | 0 | GEÇERLİ | 8306,3 | 332,9 | 8188,6 | 76,1 | [7892,9; 8719,7] |
| A | 500 | Session | 5 | 0 | GEÇERLİ | 28 098,7 | 147,0 | 28 133,4 | 154,8 | [27 916,1; 28 281,2] |
| A | 500 | JWT | 5 | 0 | GEÇERLİ | 28 476,4 | 204,3 | 28 374,9 | 363,1 | [28 222,6; 28 730,1] |
| A | 500 | OAuth2 | 5 | 0 | GEÇERLİ | 47 646,3 | 511,7 | 47 739,1 | 252,6 | [47 010,9; 48 281,6] |
| A | 1000 | Session | 5 | 0 | GEÇERLİ | 29 934,5 | 227,6 | 30 024,2 | 143,3 | [29 651,9; 30 217,0] |
| A | 1000 | JWT | 5 | 0 | GEÇERLİ | 30 001,3 | 97,2 | 30 020,3 | 108,3 | [29 880,6; 30 122,0] |
| A | 1000 | OAuth2 | 5 | 0 | HATA YOLU | 37 015,1 | 1579,3 | 37 246,9 | 2439,3 | [35 054,2; 38 976,0] |
| B | 10 | Session | 5 | 0 | GEÇERLİ | 888,2 | 7,7 | 886,2 | 5,2 | [878,7; 897,7] |
| B | 10 | JWT | 5 | 0 | GEÇERLİ | 907,8 | 10,7 | 903,4 | 2,7 | [894,5; 921,0] |
| B | 10 | OAuth2 | 5 | 0 | GEÇERLİ | 871,6 | 58,7 | 887,7 | 111,5 | [798,7; 944,5] |
| B | 100 | Session | 5 | 0 | GEÇERLİ | 9077,2 | 162,3 | 9129,0 | 227,5 | [8875,7; 9278,8] |
| B | 100 | JWT | 5 | 0 | GEÇERLİ | 9172,0 | 39,7 | 9176,6 | 37,4 | [9122,7; 9221,4] |
| B | 100 | OAuth2 | 5 | 0 | GEÇERLİ | 8887,4 | 719,5 | 8885,6 | 1316,9 | [7994,1; 9780,8] |
| B | 500 | Session | 5 | 0 | GEÇERLİ | 44 613,2 | 325,4 | 44 581,5 | 252,6 | [44 209,2; 45 017,3] |
| B | 500 | JWT | 5 | 0 | GEÇERLİ | 45 754,9 | 266,2 | 45 863,6 | 444,6 | [45 424,4; 46 085,5] |
| B | 500 | OAuth2 | 5 | 0 | GEÇERLİ | 52 663,0 | 5229,5 | 50 930,9 | 9681,7 | [46 169,7; 59 156,3] |
| B | 1000 | Session | 1 | 4 | DOYGUN–SANSÜRLÜ | — | — | — | — | NA |
| B | 1000 | JWT | 0 | 5 | DOYGUN–SANSÜRLÜ | — | — | — | — | NA |
| B | 1000 | OAuth2 | 5 | 0 | HATA YOLU | 34 473,1 | 402,7 | 34 338,9 | 401,4 | [33 973,1; 34 973,1] |
| C | 10 | Session | 5 | 0 | GEÇERLİ | 2,3 | 0,2 | 2,2 | 0,0 | [2,1; 2,5] |
| C | 10 | JWT | 5 | 0 | GEÇERLİ | 2,4 | 0,1 | 2,3 | 0,1 | [2,2; 2,5] |
| C | 10 | OAuth2 | 5 | 0 | GEÇERLİ | 2,8 | 0,1 | 2,8 | 0,1 | [2,7; 2,9] |
| C | 100 | Session | 5 | 0 | GEÇERLİ | 77,3 | 9,3 | 72,5 | 3,0 | [65,7; 88,9] |
| C | 100 | JWT | 5 | 0 | GEÇERLİ | 74,2 | 0,4 | 74,0 | 0,6 | [73,7; 74,7] |
| C | 100 | OAuth2 | 5 | 0 | GEÇERLİ | 77,9 | 0,3 | 77,8 | 0,4 | [77,5; 78,3] |
| C | 500 | Session | 5 | 0 | GEÇERLİ | 382,9 | 1,0 | 382,8 | 1,5 | [381,6; 384,2] |
| C | 500 | JWT | 5 | 0 | GEÇERLİ | 391,3 | 1,2 | 391,2 | 0,8 | [389,8; 392,8] |
| C | 500 | OAuth2 | 5 | 0 | GEÇERLİ | 411,2 | 3,3 | 411,5 | 3,6 | [407,1; 415,2] |
| C | 1000 | Session | 5 | 0 | GEÇERLİ | 769,4 | 2,7 | 770,0 | 2,5 | [766,0; 772,7] |
| C | 1000 | JWT | 5 | 0 | GEÇERLİ | 783,8 | 1,5 | 783,8 | 2,5 | [781,9; 785,7] |
| C | 1000 | OAuth2 | 5 | 0 | GEÇERLİ | 820,2 | 4,8 | 819,3 | 8,4 | [814,2; 826,1] |

**Not.** ÇAG: çeyrekler arası genişlik; GA: güven aralığı. Her hücre N = 5 tekrar içerir. Sansürlü hücrelerde gecikme gözlenememiştir (Çizelge B.7).

### Çizelge B.2. Verim, kuyruk gecikmeleri, hata oranı ve zirve bellek kullanımı

CSV: [B02_verim_kuyruk_gecikmeleri_hata_orani_ve_zirve_bel.csv](B02_verim_kuyruk_gecikmeleri_hata_orani_ve_zirve_bel.csv)

| Sen. | VU | Yöntem | Verim (işlem/s) | P95 (ms) | P99 (ms) | P99.9 (ms) | Hata oranı | Servis RAM (MB) | Keycloak RAM (MB) |
|---|---|---|---|---|---|---|---|---|---|
| A | 10 | Session | 11,2 | 924,7 | 988,1 | 1009,5 | 0,00 | 103,0 | — |
| A | 10 | JWT | 10,9 | 982,8 | 1016,8 | 1039,8 | 0,00 | 106,7 | — |
| A | 10 | OAuth2 | 12,0 | 921,5 | 1002,6 | 1019,2 | 0,00 | 116,5 | 504,8 |
| A | 100 | Session | 11,2 | 9125,4 | 9170,6 | 9180,7 | 0,00 | 103,0 | — |
| A | 100 | JWT | 11,0 | 9196,8 | 9241,0 | 9260,6 | 0,00 | 106,9 | — |
| A | 100 | OAuth2 | 11,1 | 11 260,6 | 11 280,2 | 11 287,1 | 0,00 | 115,7 | 507,3 |
| A | 500 | Session | 11,1 | 44 895,3 | 44 974,6 | 45 034,8 | 0,00 | 102,9 | — |
| A | 500 | JWT | 10,8 | 46 133,9 | 46 262,9 | 46 304,4 | 0,00 | 107,0 | — |
| A | 500 | OAuth2 | 9,8 | 48 707,8 | 50 242,6 | 50 570,9 | 1,35 | 116,6 | 508,8 |
| A | 1000 | Session | 11,1 | 56 855,1 | 59 282,5 | 59 814,5 | 0,00 | 103,2 | — |
| A | 1000 | JWT | 10,9 | 56 849,0 | 59 237,5 | 59 788,4 | 0,00 | 106,9 | — |
| A | 1000 | OAuth2 | 0,0 | 56 317,8 | 57 241,0 | 57 448,7 | 100,00 | 116,8 | 511,0 |
| B | 10 | Session | 11,1 | 1193,5 | 1432,6 | 1528,0 | 0,00 | 103,1 | — |
| B | 10 | JWT | 10,8 | 1222,4 | 1380,4 | 1520,1 | 0,00 | 106,9 | — |
| B | 10 | OAuth2 | 11,2 | 1029,3 | 1066,6 | 1084,5 | 0,00 | 116,3 | 504,0 |
| B | 100 | Session | 11,0 | 9266,6 | 10 016,8 | 11 616,6 | 0,00 | 103,1 | — |
| B | 100 | JWT | 10,8 | 9284,3 | 10 201,9 | 12 784,9 | 0,00 | 107,1 | — |
| B | 100 | OAuth2 | 10,4 | 11 753,0 | 11 764,7 | 11 768,5 | 0,00 | 116,2 | 505,6 |
| B | 500 | Session | 11,1 | 44 797,9 | 44 844,6 | 44 860,5 | 0,00 | 103,1 | — |
| B | 500 | JWT | 10,8 | 45 945,9 | 45 983,2 | 46 016,0 | 0,00 | 107,0 | — |
| B | 500 | OAuth2 | 8,9 | 53 593,8 | 54 813,0 | 55 169,6 | 1,63 | 116,2 | 509,6 |
| B | 1000 | Session | — | — | — | — | — | — | — |
| B | 1000 | JWT | — | — | — | — | — | — | — |
| B | 1000 | OAuth2 | 0,0 | 54 717,5 | 55 959,5 | 56 238,9 | 100,00 | 116,2 | 511,2 |
| C | 10 | Session | 1260,2 | 8,8 | 16,2 | 28,0 | 0,00 | 113,5 | — |
| C | 10 | JWT | 1240,3 | 10,2 | 16,8 | 28,5 | 0,00 | 119,4 | — |
| C | 10 | OAuth2 | 1168,0 | 15,4 | 21,6 | 27,2 | 0,00 | 121,7 | 510,0 |
| C | 100 | Session | 1213,5 | 108,4 | 126,6 | 155,6 | 0,00 | 113,3 | — |
| C | 100 | JWT | 1248,9 | 91,6 | 95,4 | 142,6 | 0,00 | 119,2 | — |
| C | 100 | OAuth2 | 1194,7 | 94,8 | 98,4 | 125,1 | 0,00 | 120,9 | 502,9 |
| C | 500 | Session | 1274,2 | 400,6 | 433,6 | 461,4 | 0,00 | 113,3 | — |
| C | 500 | JWT | 1246,6 | 409,8 | 453,6 | 463,6 | 0,00 | 119,4 | — |
| C | 500 | OAuth2 | 1186,0 | 460,2 | 477,0 | 494,3 | 0,00 | 121,5 | 509,3 |
| C | 1000 | Session | 1268,1 | 808,0 | 851,2 | 868,8 | 0,00 | 113,2 | — |
| C | 1000 | JWT | 1244,3 | 835,6 | 871,6 | 881,8 | 0,00 | 119,3 | — |
| C | 1000 | OAuth2 | 1188,4 | 876,6 | 884,8 | 889,4 | 0,00 | 120,4 | 509,3 |

## B.2. Normallik Testi Sonuçları (Shapiro-Wilk)

### Çizelge B.3. Hücre bazlı Shapiro-Wilk normallik testi çıktıları

CSV: [B03_hucre_bazli_shapiro_wilk_normallik_testi_ciktila.csv](B03_hucre_bazli_shapiro_wilk_normallik_testi_ciktila.csv)

| Sen. | VU | Yöntem | Gecikme | Başarılı verim | P95 | P99 | HTTP verimi |
|---|---|---|---|---|---|---|---|
| A | 10 | Session | 0,924 (0,556) | 0,833 (0,146) | 0,842 (0,171) | 0,809 (0,095) | 0,833 (0,146) |
| A | 10 | JWT | 0,850 (0,195) | 0,905 (0,440) | 0,706 (0,011)\* | 0,766 (0,041)\* | 0,905 (0,440) |
| A | 10 | OAuth2 | 0,970 (0,874) | 0,881 (0,314) | 0,908 (0,457) | 0,853 (0,205) | 0,981 (0,942) |
| A | 100 | Session | 0,939 (0,656) | 0,974 (0,899) | 0,840 (0,164) | 0,801 (0,083) | 0,974 (0,899) |
| A | 100 | JWT | 0,969 (0,869) | 0,684 (0,006)\* | 0,920 (0,527) | 0,868 (0,259) | 0,684 (0,006)\* |
| A | 100 | OAuth2 | 0,723 (0,017)\* | 0,683 (0,006)\* | 0,921 (0,538) | 0,921 (0,538) | 0,690 (0,008)\* |
| A | 500 | Session | 0,981 (0,940) | 0,552 (0,000)\* | 0,971 (0,880) | 0,941 (0,672) | 0,552 (0,000)\* |
| A | 500 | JWT | 0,801 (0,082) | 0,905 (0,440) | 0,934 (0,627) | 0,928 (0,586) | 0,859 (0,223) |
| A | 500 | OAuth2 | 0,944 (0,693) | 0,881 (0,314) | 0,952 (0,751) | 0,940 (0,669) | 0,908 (0,455) |
| A | 1000 | Session | 0,884 (0,326) | 0,771 (0,046)\* | 0,927 (0,574) | 0,946 (0,706) | 0,771 (0,046)\* |
| A | 1000 | JWT | 0,981 (0,938) | 0,881 (0,314) | 0,928 (0,582) | 0,934 (0,625) | 0,881 (0,314) |
| A | 1000 | OAuth2 | doygun | sabit | 0,928 (0,586) | 0,913 (0,488) | 0,990 (0,980) |
| B | 10 | Session | 0,872 (0,275) | 0,833 (0,146) | 0,770 (0,045)\* | 0,902 (0,422) | 0,771 (0,046)\* |
| B | 10 | JWT | 0,728 (0,018)\* | 0,552 (0,000)\* | 0,964 (0,835) | 0,859 (0,226) | 0,698 (0,009)\* |
| B | 10 | OAuth2 | 0,830 (0,138) | 0,842 (0,171) | 0,823 (0,123) | 0,883 (0,325) | 0,820 (0,117) |
| B | 100 | Session | 0,930 (0,595) | 0,871 (0,272) | 0,900 (0,413) | 0,982 (0,947) | 0,902 (0,421) |
| B | 100 | JWT | 0,988 (0,971) | 0,684 (0,006)\* | 0,986 (0,965) | 0,908 (0,459) | 0,828 (0,135) |
| B | 100 | OAuth2 | 0,877 (0,296) | 0,879 (0,307) | 0,887 (0,341) | 0,886 (0,339) | 0,868 (0,257) |
| B | 500 | Session | 0,982 (0,946) | 0,828 (0,135) | 0,983 (0,949) | 0,977 (0,918) | 0,956 (0,777) |
| B | 500 | JWT | 0,863 (0,241) | 0,684 (0,006)\* | 0,855 (0,210) | 0,892 (0,365) | 0,902 (0,421) |
| B | 500 | OAuth2 | 0,832 (0,145) | 0,843 (0,172) | 0,838 (0,159) | 0,833 (0,148) | 0,840 (0,164) |
| B | 1000 | Session | doygun | doygun | doygun | doygun | doygun |
| B | 1000 | JWT | doygun | doygun | doygun | doygun | doygun |
| B | 1000 | OAuth2 | doygun | sabit | 0,914 (0,492) | 0,896 (0,387) | 0,902 (0,424) |
| C | 10 | Session | 0,621 (0,001)\* | 0,688 (0,007)\* | 0,881 (0,314) | 0,552 (0,000)\* | 0,687 (0,007)\* |
| C | 10 | JWT | 0,747 (0,028)\* | 0,738 (0,023)\* | 0,552 (0,000)\* | 0,735 (0,021)\* | 0,739 (0,023)\* |
| C | 10 | OAuth2 | 0,951 (0,742) | 0,901 (0,413) | 0,684 (0,006)\* | 0,684 (0,006)\* | 0,901 (0,413) |
| C | 100 | Session | 0,651 (0,003)\* | 0,663 (0,004)\* | 0,590 (0,000)\* | 0,772 (0,047)\* | 0,663 (0,004)\* |
| C | 100 | JWT | 0,804 (0,087) | 0,788 (0,064) | 0,952 (0,754) | 0,932 (0,607) | 0,789 (0,066) |
| C | 100 | OAuth2 | 0,888 (0,348) | 0,819 (0,115) | 0,779 (0,054) | 0,963 (0,826) | 0,819 (0,115) |
| C | 500 | Session | 0,952 (0,748) | 0,905 (0,439) | 0,953 (0,758) | 0,915 (0,499) | 0,901 (0,416) |
| C | 500 | JWT | 0,919 (0,525) | 0,980 (0,933) | 0,853 (0,203) | 0,932 (0,607) | 0,983 (0,949) |
| C | 500 | OAuth2 | 0,994 (0,993) | 0,996 (0,996) | 0,961 (0,814) | 0,794 (0,073) | 0,996 (0,996) |
| C | 1000 | Session | 0,881 (0,314) | 0,910 (0,470) | 0,848 (0,189) | 0,734 (0,021)\* | 0,909 (0,464) |
| C | 1000 | JWT | 0,927 (0,576) | 0,833 (0,146) | 0,868 (0,260) | 0,861 (0,232) | 0,830 (0,138) |
| C | 1000 | OAuth2 | 0,886 (0,336) | 0,919 (0,527) | 0,945 (0,703) | 0,891 (0,364) | 0,920 (0,530) |

**Not.** Hücrelerde Shapiro-Wilk W istatistiği ve parantez içinde p değeri verilmiştir; * p < 0,05 (normallik reddedildi). Değerlendirilen 168 hücre-metrik bileşiminin 35'inde normallik reddedilmiştir. Doygun: sansürlenen hücre; sabit: varyansı sıfır olan ya da test edilemeyen hücre. N = 5 tekrar nedeniyle testin gücü sınırlıdır; sonuçlar karar ağacında tanısal yardımcı olarak kullanılmıştır. Senaryo C değerleri yeniden ölçüme aittir.

## B.3. Varyans Homojenliği Testi (Brown-Forsythe)

### Çizelge B.4. Medyan merkezli Brown-Forsythe varyans homojenliği testi çıktıları

CSV: [B04_medyan_merkezli_brown_forsythe_varyans_homojenli.csv](B04_medyan_merkezli_brown_forsythe_varyans_homojenli.csv)

| Sen. | VU | Gecikme | Başarılı verim | P95 | P99 | HTTP verimi |
|---|---|---|---|---|---|---|
| A | 10 | 0,793 (0,475) | 0,684 (0,523) | 0,263 (0,773) | 0,765 (0,487) | 2,547 (0,120) |
| A | 100 | 0,908 (0,429) | 0,765 (0,487) | 2,313 (0,141) | 2,120 (0,163) | 1,416 (0,281) |
| A | 500 | 1,237 (0,325) | 1,697 (0,224) | 0,052 (0,950) | 0,224 (0,803) | 1,897 (0,192) |
| A | 1000 | 0,739 (0,415) | sıfır varyans | 0,739 (0,415) | 1,065 (0,332) | 2,722 (0,106) |
| B | 10 | 6,946 (0,010)\* | 6,113 (0,015)\* | 0,548 (0,592) | 1,052 (0,380) | 8,105 (0,006)\* |
| B | 100 | 10,750 (0,002)\* | 9,707 (0,003)\* | 2,979 (0,089) | 0,568 (0,581) | 13,531 (0,001)\* |
| B | 500 | 7,473 (0,008)\* | 8,880 (0,004)\* | 8,312 (0,005)\* | 10,781 (0,002)\* | 11,018 (0,002)\* |
| B | 1000 | doygun | doygun | doygun | doygun | doygun |
| C | 10 | 0,065 (0,937) | 0,322 (0,731) | 0,750 (0,493) | 0,261 (0,775) | 0,319 (0,733) |
| C | 100 | 1,260 (0,319) | 1,283 (0,313) | 0,957 (0,411) | 2,015 (0,176) | 1,284 (0,312) |
| C | 500 | 3,012 (0,087) | 2,294 (0,143) | 0,195 (0,825) | 3,360 (0,069) | 2,301 (0,143) |
| C | 1000 | 2,688 (0,108) | 1,988 (0,180) | 2,740 (0,105) | 0,702 (0,515) | 1,964 (0,183) |

**Not.** Hücrelerde medyan merkezli Brown-Forsythe istatistiği ve parantez içinde p değeri verilmiştir; * p < 0,05 (varyanslar homojen değil). Toplam 55 karşılaştırmanın 11'inde eşit varyans varsayımı sağlanmamıştır; bu hücrelerde normallik de sağlanıyorsa Welch ANOVA ve Games-Howell kullanılmıştır. Senaryo C değerleri yeniden ölçüme aittir.

## B.4. Omnibus Test Sonuçları

### Çizelge B.5. Hücre bazlı omnibus testleri, etki büyüklükleri ve VU düzeyleri içinde düzeltilmiş p değerleri

CSV: [B05_hucre_bazli_omnibus_testleri_etki_buyuklukleri_v.csv](B05_hucre_bazli_omnibus_testleri_etki_buyuklukleri_v.csv)

| Sen. | VU | Metrik | Test | İstatistik | sd | p | Etki | p (düzelt.) | Anl. |
|---|---|---|---|---|---|---|---|---|---|
| A | 10 | Gecikme | ANOVA | 61,505 | (2; 12) | < 0,001 | ω² = 0,890 | < 0,001 | Evet |
| A | 100 | Gecikme | KW | 8,820 | 2 | 0,0122 | ε² = 0,568 | 0,0243 | Evet |
| A | 500 | Gecikme | ANOVA | 5763,704 | (2; 12) | < 0,001 | ω² = 0,999 | < 0,001 | Evet |
| A | 1000 | Gecikme | ANOVA | 0,364 | (1; 8) | 0,5628 | ω² = 0,000 | 0,5628 | Hayır |
| A | 10 | Başarılı verim | ANOVA | 81,323 | (2; 12) | < 0,001 | ω² = 0,915 | < 0,001 | Evet |
| A | 100 | Başarılı verim | KW | 2,198 | 2 | 0,3332 | ε² = 0,016 | 0,3332 | Hayır |
| A | 500 | Başarılı verim | KW | 12,797 | 2 | 0,0017 | ε² = 0,900 | 0,0050 | Evet |
| A | 1000 | Başarılı verim | KW | 12,676 | 2 | 0,0018 | ε² = 0,890 | 0,0050 | Evet |
| A | 10 | P95 | KW | 5,040 | 2 | 0,0805 | ε² = 0,253 | 0,1609 | Hayır |
| A | 100 | P95 | ANOVA | 63,921 | (2; 12) | < 0,001 | ω² = 0,893 | < 0,001 | Evet |
| A | 500 | P95 | ANOVA | 88,958 | (2; 12) | < 0,001 | ω² = 0,921 | < 0,001 | Evet |
| A | 1000 | P95 | ANOVA | 0,005 | (1; 8) | 0,9430 | ω² = 0,000 | 0,9430 | Hayır |
| A | 10 | P99 | KW | 2,240 | 2 | 0,3263 | ε² = 0,020 | 0,6526 | Hayır |
| A | 100 | P99 | ANOVA | 61,144 | (2; 12) | < 0,001 | ω² = 0,889 | < 0,001 | Evet |
| A | 500 | P99 | ANOVA | 151,334 | (2; 12) | < 0,001 | ω² = 0,952 | < 0,001 | Evet |
| A | 1000 | P99 | ANOVA | 0,679 | (1; 8) | 0,4339 | ω² = 0,000 | 0,6526 | Hayır |
| A | 10 | HTTP verimi | ANOVA | 39 704,113 | (2; 12) | < 0,001 | ω² = 1,000 | < 0,001 | Evet |
| A | 100 | HTTP verimi | KW | 9,889 | 2 | 0,0071 | ε² = 0,657 | 0,0071 | Evet |
| A | 500 | HTTP verimi | KW | 12,750 | 2 | 0,0017 | ε² = 0,896 | 0,0051 | Evet |
| A | 1000 | HTTP verimi | KW | 12,216 | 2 | 0,0022 | ε² = 0,851 | 0,0051 | Evet |
| B | 10 | Gecikme | KW | 3,780 | 2 | 0,1511 | ε² = 0,148 | 0,3021 | Hayır |
| B | 100 | Gecikme | Welch | 1,056 | (2,0; 5,6) | 0,4077 | η² = 0,088 | 0,4077 | Hayır |
| B | 500 | Gecikme | Welch | 21,360 | (2,0; 7,0) | 0,0010 | η² = 0,633 | 0,0031 | Evet |
| B | 1000 | Gecikme | Doygunluk | — | — | — | — | — | — |
| B | 10 | Başarılı verim | KW | 3,426 | 2 | 0,1804 | ε² = 0,119 | 0,3607 | Hayır |
| B | 100 | Başarılı verim | KW | 1,302 | 2 | 0,5216 | ε² = 0,000 | 0,5216 | Hayır |
| B | 500 | Başarılı verim | KW | 12,704 | 2 | 0,0017 | ε² = 0,892 | 0,0052 | Evet |
| B | 1000 | Başarılı verim | Doygunluk | — | — | — | — | — | — |
| B | 10 | P95 | KW | 7,280 | 2 | 0,0263 | ε² = 0,440 | 0,0263 | Evet |
| B | 100 | P95 | ANOVA | 38,412 | (2; 12) | < 0,001 | ω² = 0,833 | < 0,001 | Evet |
| B | 500 | P95 | Welch | 22,914 | (2,0; 7,0) | < 0,001 | η² = 0,693 | 0,0017 | Evet |
| B | 1000 | P95 | Doygunluk | — | — | — | — | — | — |
| B | 10 | P99 | ANOVA | 7,921 | (2; 12) | 0,0064 | ω² = 0,480 | 0,0070 | Evet |
| B | 100 | P99 | ANOVA | 9,393 | (2; 12) | 0,0035 | ω² = 0,528 | 0,0070 | Evet |
| B | 500 | P99 | Welch | 28,828 | (2,0; 6,9) | < 0,001 | η² = 0,785 | 0,0013 | Evet |
| B | 1000 | P99 | Doygunluk | — | — | — | — | — | — |
| B | 10 | HTTP verimi | KW | 12,455 | 2 | 0,0020 | ε² = 0,871 | 0,0020 | Evet |
| B | 100 | HTTP verimi | Welch | 100,499 | (2,0; 5,7) | < 0,001 | η² = 0,973 | < 0,001 | Evet |
| B | 500 | HTTP verimi | Welch | 85,190 | (2,0; 7,1) | < 0,001 | η² = 0,960 | < 0,001 | Evet |
| B | 1000 | HTTP verimi | Doygunluk | — | — | — | — | — | — |
| C | 10 | Gecikme | KW | 10,538 | 2 | 0,0051 | ε² = 0,711 | 0,0103 | Evet |
| C | 100 | Gecikme | KW | 6,000 | 2 | 0,0498 | ε² = 0,333 | 0,0498 | Evet |
| C | 500 | Gecikme | ANOVA | 236,955 | (2; 12) | < 0,001 | ω² = 0,969 | < 0,001 | Evet |
| C | 1000 | Gecikme | ANOVA | 314,339 | (2; 12) | < 0,001 | ω² = 0,977 | < 0,001 | Evet |
| C | 10 | Başarılı verim | KW | 10,500 | 2 | 0,0052 | ε² = 0,708 | 0,0105 | Evet |
| C | 100 | Başarılı verim | KW | 6,000 | 2 | 0,0498 | ε² = 0,333 | 0,0498 | Evet |
| C | 500 | Başarılı verim | ANOVA | 249,421 | (2; 12) | < 0,001 | ω² = 0,971 | < 0,001 | Evet |
| C | 1000 | Başarılı verim | ANOVA | 274,788 | (2; 12) | < 0,001 | ω² = 0,973 | < 0,001 | Evet |
| C | 10 | P95 | KW | 12,167 | 2 | 0,0023 | ε² = 0,847 | 0,0046 | Evet |
| C | 100 | P95 | KW | 4,566 | 2 | 0,1020 | ε² = 0,214 | 0,1020 | Hayır |
| C | 500 | P95 | ANOVA | 783,878 | (2; 12) | < 0,001 | ω² = 0,991 | < 0,001 | Evet |
| C | 1000 | P95 | ANOVA | 29,985 | (2; 12) | < 0,001 | ω² = 0,794 | < 0,001 | Evet |
| C | 10 | P99 | KW | 10,013 | 2 | 0,0067 | ε² = 0,668 | 0,0268 | Evet |
| C | 100 | P99 | KW | 3,596 | 2 | 0,1657 | ε² = 0,133 | 0,1657 | Hayır |
| C | 500 | P99 | ANOVA | 5,628 | (2; 12) | 0,0189 | ω² = 0,382 | 0,0566 | Hayır |
| C | 1000 | P99 | KW | 5,353 | 2 | 0,0688 | ε² = 0,279 | 0,1376 | Hayır |
| C | 10 | HTTP verimi | KW | 10,500 | 2 | 0,0052 | ε² = 0,708 | 0,0105 | Evet |
| C | 100 | HTTP verimi | KW | 6,000 | 2 | 0,0498 | ε² = 0,333 | 0,0498 | Evet |
| C | 500 | HTTP verimi | ANOVA | 248,376 | (2; 12) | < 0,001 | ω² = 0,971 | < 0,001 | Evet |
| C | 1000 | HTTP verimi | ANOVA | 272,783 | (2; 12) | < 0,001 | ω² = 0,973 | < 0,001 | Evet |

**Not.** Planlanan 60 testin 55'i yürütülmüş, 41'i düzeltme sonrasında anlamlı bulunmuştur. p değerleri her senaryo ve metrik içinde VU düzeyleri boyunca Holm yöntemiyle düzeltilmiştir. ANOVA: tek yönlü ANOVA; KW: Kruskal-Wallis; sd: serbestlik derecesi. Senaryo C değerleri yeniden ölçüme aittir.

## B.5. İkili Karşılaştırma Sonuçları

### Çizelge B.6. Yöntem çiftleri arasındaki ikili karşılaştırmalar, fark değerleri ve etki büyüklükleri

CSV: [B06_yontem_ciftleri_arasindaki_ikili_karsilastirmala.csv](B06_yontem_ciftleri_arasindaki_ikili_karsilastirmala.csv)

| Sen. | VU | Metrik | Karşılaştırma | Test | Fark (1−2) | p | Etki | Anl. |
|---|---|---|---|---|---|---|---|---|
| A | 10 | Gecikme | JWT – OAuth2 | Tukey | 82,99 | < 0,001 | g = 5,533 | Evet |
| A | 10 | Gecikme | JWT – Session | Tukey | 24,62 | 0,0193 | g = 1,588 | Evet |
| A | 10 | Gecikme | OAuth2 – Session | Tukey | −58,37 | < 0,001 | g = −6,615 | Evet |
| A | 10 | Başarılı verim | JWT – OAuth2 | Tukey | −1,12 | < 0,001 | g = −6,599 | Evet |
| A | 10 | Başarılı verim | JWT – Session | Tukey | −0,30 | 0,0162 | g = −1,634 | Evet |
| A | 10 | Başarılı verim | OAuth2 – Session | Tukey | 0,82 | < 0,001 | g = 7,062 | Evet |
| A | 10 | P95 | Session – JWT | Dunn | −62,20 | 0,1794 | δ = −0,520 | Hayır |
| A | 10 | P95 | Session – OAuth2 | Dunn | −26,70 | 0,6714 | δ = 0,040 | Hayır |
| A | 10 | P95 | JWT – OAuth2 | Dunn | 35,50 | 0,1017 | δ = 0,920 | Hayır |
| A | 10 | P99 | Session – JWT | Dunn | −33,88 | 0,5158 | δ = −0,440 | Hayır |
| A | 10 | P99 | Session – OAuth2 | Dunn | −39,56 | 0,4719 | δ = −0,520 | Hayır |
| A | 10 | P99 | JWT – OAuth2 | Dunn | −5,68 | 0,7773 | δ = −0,120 | Hayır |
| A | 10 | HTTP verimi | JWT – OAuth2 | Tukey | −49,12 | < 0,001 | g = −117,119 | Evet |
| A | 10 | HTTP verimi | JWT – Session | Tukey | −0,30 | 0,3275 | g = −1,634 | Hayır |
| A | 10 | HTTP verimi | OAuth2 – Session | Tukey | 48,82 | < 0,001 | g = 121,831 | Evet |
| A | 100 | Gecikme | Session – JWT | Dunn | −143,48 | 0,6714 | δ = −0,280 | Hayır |
| A | 100 | Gecikme | Session – OAuth2 | Dunn | −314,28 | 0,0175 | δ = −0,920 | Evet |
| A | 100 | Gecikme | JWT – OAuth2 | Dunn | −170,80 | 0,0392 | δ = −1,000 | Evet |
| A | 100 | Başarılı verim | Session – JWT | Dunn | 0,20 | 0,5964 | δ = 0,320 | Hayır |
| A | 100 | Başarılı verim | Session – OAuth2 | Dunn | −0,10 | 0,6931 | δ = −0,080 | Hayır |
| A | 100 | Başarılı verim | JWT – OAuth2 | Dunn | −0,30 | 0,4540 | δ = −0,600 | Hayır |
| A | 100 | P95 | JWT – OAuth2 | Tukey | −2063,86 | < 0,001 | g = −5,175 | Evet |
| A | 100 | P95 | JWT – Session | Tukey | 71,41 | 0,9410 | g = 0,301 | Hayır |
| A | 100 | P95 | OAuth2 – Session | Tukey | 2135,27 | < 0,001 | g = 4,686 | Evet |
| A | 100 | P99 | JWT – OAuth2 | Tukey | −2039,25 | < 0,001 | g = −5,049 | Evet |
| A | 100 | P99 | JWT – Session | Tukey | 70,38 | 0,9438 | g = 0,295 | Hayır |
| A | 100 | P99 | OAuth2 – Session | Tukey | 2109,63 | < 0,001 | g = 4,585 | Evet |
| A | 100 | HTTP verimi | Session – JWT | Dunn | 0,20 | 0,5678 | δ = 0,320 | Hayır |
| A | 100 | HTTP verimi | Session – OAuth2 | Dunn | −45,10 | 0,0335 | δ = −1,000 | Evet |
| A | 100 | HTTP verimi | JWT – OAuth2 | Dunn | −45,30 | 0,0091 | δ = −1,000 | Evet |
| A | 500 | Gecikme | JWT – OAuth2 | Tukey | −19 169,89 | < 0,001 | g = −44,441 | Evet |
| A | 500 | Gecikme | JWT – Session | Tukey | 377,71 | 0,2067 | g = 1,917 | Hayır |
| A | 500 | Gecikme | OAuth2 – Session | Tukey | 19 547,60 | < 0,001 | g = 46,900 | Evet |
| A | 500 | Başarılı verim | Session – JWT | Dunn | 0,20 | 0,1473 | δ = 1,000 | Hayır |
| A | 500 | Başarılı verim | Session – OAuth2 | Dunn | 1,30 | 0,0010 | δ = 1,000 | Evet |
| A | 500 | Başarılı verim | JWT – OAuth2 | Dunn | 1,10 | 0,1473 | δ = 1,000 | Hayır |
| A | 500 | P95 | JWT – OAuth2 | Tukey | −2573,94 | < 0,001 | g = −4,753 | Evet |
| A | 500 | P95 | JWT – Session | Tukey | 1238,62 | 0,0030 | g = 2,533 | Evet |
| A | 500 | P95 | OAuth2 – Session | Tukey | 3812,56 | < 0,001 | g = 7,634 | Evet |
| A | 500 | P99 | JWT – OAuth2 | Tukey | −3979,67 | < 0,001 | g = −6,599 | Evet |
| A | 500 | P99 | JWT – Session | Tukey | 1288,30 | 0,0040 | g = 2,310 | Evet |
| A | 500 | P99 | OAuth2 – Session | Tukey | 5267,97 | < 0,001 | g = 10,719 | Evet |
| A | 500 | HTTP verimi | Session – JWT | Dunn | 0,20 | 0,1484 | δ = 1,000 | Hayır |
| A | 500 | HTTP verimi | Session – OAuth2 | Dunn | −38,10 | 0,1484 | δ = −1,000 | Hayır |
| A | 500 | HTTP verimi | JWT – OAuth2 | Dunn | −38,30 | 0,0011 | δ = −1,000 | Evet |
| A | 1000 | Gecikme | JWT – Session | Tukey | 66,80 | 0,5628 | g = 0,345 | Hayır |
| A | 1000 | Başarılı verim | Session – JWT | Dunn | 0,30 | 0,1180 | δ = 0,920 | Hayır |
| A | 1000 | Başarılı verim | Session – OAuth2 | Dunn | 11,20 | 0,0011 | δ = 1,000 | Evet |
| A | 1000 | Başarılı verim | JWT – OAuth2 | Dunn | 10,90 | 0,1180 | δ = 1,000 | Hayır |
| A | 1000 | P95 | JWT – Session | Tukey | −6,14 | 0,9430 | g = −0,042 | Hayır |
| A | 1000 | P99 | JWT – Session | Tukey | −45,04 | 0,4339 | g = −0,471 | Hayır |
| A | 1000 | HTTP verimi | Session – JWT | Dunn | 0,30 | 0,1276 | δ = 0,920 | Hayır |
| A | 1000 | HTTP verimi | Session – OAuth2 | Dunn | −30,50 | 0,1276 | δ = −1,000 | Hayır |
| A | 1000 | HTTP verimi | JWT – OAuth2 | Dunn | −30,80 | 0,0014 | δ = −1,000 | Evet |
| B | 10 | Gecikme | Session – JWT | Dunn | −17,18 | 0,1687 | δ = −0,920 | Hayır |
| B | 10 | Gecikme | Session – OAuth2 | Dunn | −1,53 | 0,5245 | δ = −0,040 | Hayır |
| B | 10 | Gecikme | JWT – OAuth2 | Dunn | 15,65 | 0,4062 | δ = 0,280 | Hayır |
| B | 10 | Başarılı verim | Session – JWT | Dunn | 0,20 | 0,1967 | δ = 0,840 | Hayır |
| B | 10 | Başarılı verim | Session – OAuth2 | Dunn | 0,10 | 0,5575 | δ = 0,120 | Hayır |
| B | 10 | Başarılı verim | JWT – OAuth2 | Dunn | −0,10 | 0,5575 | δ = −0,240 | Hayır |
| B | 10 | P95 | Session – JWT | Dunn | −70,70 | 0,2579 | δ = −0,440 | Hayır |
| B | 10 | P95 | Session – OAuth2 | Dunn | 53,55 | 0,2396 | δ = 0,600 | Hayır |
| B | 10 | P95 | JWT – OAuth2 | Dunn | 124,25 | 0,0216 | δ = 1,000 | Evet |
| B | 10 | P99 | JWT – OAuth2 | Tukey | 313,82 | 0,0210 | g = 2,026 | Evet |
| B | 10 | P99 | JWT – Session | Tukey | −52,20 | 0,8609 | g = −0,253 | Hayır |
| B | 10 | P99 | OAuth2 – Session | Tukey | −366,03 | 0,0082 | g = −2,350 | Evet |
| B | 10 | HTTP verimi | Session – JWT | Dunn | 0,50 | 0,1382 | δ = 0,960 | Hayır |
| B | 10 | HTTP verimi | Session – OAuth2 | Dunn | −32,70 | 0,1382 | δ = −1,000 | Hayır |
| B | 10 | HTTP verimi | JWT – OAuth2 | Dunn | −33,20 | 0,0013 | δ = −1,000 | Evet |
| B | 100 | Gecikme | Session – JWT | G–H | −94,84 | 0,4744 | g = −0,725 | Hayır |
| B | 100 | Gecikme | Session – OAuth2 | G–H | 189,78 | 0,8393 | g = 0,329 | Hayır |
| B | 100 | Gecikme | JWT – OAuth2 | G–H | 284,62 | 0,6777 | g = 0,505 | Hayır |
| B | 100 | Başarılı verim | Session – JWT | Dunn | 0,10 | 0,8429 | δ = 0,440 | Hayır |
| B | 100 | Başarılı verim | Session – OAuth2 | Dunn | 0,60 | 0,8429 | δ = 0,280 | Hayır |
| B | 100 | Başarılı verim | JWT – OAuth2 | Dunn | 0,50 | 0,8429 | δ = 0,200 | Hayır |
| B | 100 | P95 | JWT – OAuth2 | Tukey | −2468,74 | < 0,001 | g = −3,713 | Evet |
| B | 100 | P95 | JWT – Session | Tukey | 17,65 | 0,9984 | g = 0,079 | Hayır |
| B | 100 | P95 | OAuth2 – Session | Tukey | 2486,39 | < 0,001 | g = 3,561 | Evet |
| B | 100 | P99 | JWT – OAuth2 | Tukey | −1562,73 | 0,0108 | g = −2,082 | Evet |
| B | 100 | P99 | JWT – Session | Tukey | 185,08 | 0,9090 | g = 0,272 | Hayır |
| B | 100 | P99 | OAuth2 – Session | Tukey | 1747,81 | 0,0051 | g = 1,982 | Evet |
| B | 100 | HTTP verimi | Session – JWT | G–H | 0,22 | 0,5008 | g = 0,692 | Hayır |
| B | 100 | HTTP verimi | Session – OAuth2 | G–H | −29,94 | < 0,001 | g = −8,443 | Evet |
| B | 100 | HTTP verimi | JWT – OAuth2 | G–H | −30,16 | < 0,001 | g = −8,534 | Evet |
| B | 500 | Gecikme | Session – JWT | G–H | −1141,70 | < 0,001 | g = −3,469 | Evet |
| B | 500 | Gecikme | Session – OAuth2 | G–H | −8049,75 | 0,0554 | g = −1,962 | Hayır |
| B | 500 | Gecikme | JWT – OAuth2 | G–H | −6908,06 | 0,0870 | g = −1,685 | Hayır |
| B | 500 | Başarılı verim | Session – JWT | Dunn | 0,30 | 0,1495 | δ = 1,000 | Hayır |
| B | 500 | Başarılı verim | Session – OAuth2 | Dunn | 2,00 | 0,0011 | δ = 1,000 | Evet |
| B | 500 | Başarılı verim | JWT – OAuth2 | Dunn | 1,70 | 0,1495 | δ = 1,000 | Hayır |
| B | 500 | P95 | Session – JWT | G–H | −1148,01 | < 0,001 | g = −3,480 | Evet |
| B | 500 | P95 | Session – OAuth2 | G–H | −8795,93 | 0,0367 | g = −2,236 | Evet |
| B | 500 | P95 | JWT – OAuth2 | G–H | −7647,92 | 0,0570 | g = −1,945 | Hayır |
| B | 500 | P99 | Session – JWT | G–H | −1138,61 | < 0,001 | g = −3,708 | Evet |
| B | 500 | P99 | Session – OAuth2 | G–H | −9968,37 | 0,0166 | g = −2,823 | Evet |
| B | 500 | P99 | JWT – OAuth2 | G–H | −8829,76 | 0,0254 | g = −2,503 | Evet |
| B | 500 | HTTP verimi | Session – JWT | G–H | 0,56 | < 0,001 | g = 3,622 | Evet |
| B | 500 | HTTP verimi | Session – OAuth2 | G–H | −22,72 | < 0,001 | g = −6,811 | Evet |
| B | 500 | HTTP verimi | JWT – OAuth2 | G–H | −23,28 | < 0,001 | g = −6,980 | Evet |
| C | 10 | Gecikme | Session – JWT | Dunn | −0,08 | 0,2880 | δ = −0,600 | Hayır |
| C | 10 | Gecikme | Session – OAuth2 | Dunn | −0,60 | 0,0043 | δ = −1,000 | Evet |
| C | 10 | Gecikme | JWT – OAuth2 | Dunn | −0,52 | 0,0672 | δ = −1,000 | Hayır |
| C | 10 | Başarılı verim | Session – JWT | Dunn | 24,40 | 0,2888 | δ = 0,600 | Hayır |
| C | 10 | Başarılı verim | Session – OAuth2 | Dunn | 100,30 | 0,0044 | δ = 1,000 | Evet |
| C | 10 | Başarılı verim | JWT – OAuth2 | Dunn | 75,90 | 0,0678 | δ = 1,000 | Hayır |
| C | 10 | P95 | Session – JWT | Dunn | −1,00 | 0,1280 | δ = −0,840 | Hayır |
| C | 10 | P95 | Session – OAuth2 | Dunn | −6,00 | 0,0015 | δ = −1,000 | Evet |
| C | 10 | P95 | JWT – OAuth2 | Dunn | −5,00 | 0,1007 | δ = −1,000 | Hayır |
| C | 10 | P99 | Session – JWT | Dunn | −1,00 | 0,3125 | δ = −0,600 | Hayır |
| C | 10 | P99 | Session – OAuth2 | Dunn | −7,00 | 0,0058 | δ = −0,920 | Evet |
| C | 10 | P99 | JWT – OAuth2 | Dunn | −6,00 | 0,0729 | δ = −1,000 | Hayır |
| C | 10 | HTTP verimi | Session – JWT | Dunn | 24,40 | 0,2888 | δ = 0,600 | Hayır |
| C | 10 | HTTP verimi | Session – OAuth2 | Dunn | 100,10 | 0,0044 | δ = 1,000 | Evet |
| C | 10 | HTTP verimi | JWT – OAuth2 | Dunn | 75,70 | 0,0678 | δ = 1,000 | Hayır |
| C | 100 | Gecikme | Session – JWT | Dunn | −1,48 | 1,0000 | δ = −0,200 | Hayır |
| C | 100 | Gecikme | Session – OAuth2 | Dunn | −5,31 | 0,1017 | δ = −0,600 | Hayır |
| C | 100 | Gecikme | JWT – OAuth2 | Dunn | −3,83 | 0,1017 | δ = −1,000 | Hayır |
| C | 100 | Başarılı verim | Session – JWT | Dunn | 24,90 | 1,0000 | δ = 0,200 | Hayır |
| C | 100 | Başarılı verim | Session – OAuth2 | Dunn | 79,90 | 0,1017 | δ = 0,600 | Hayır |
| C | 100 | Başarılı verim | JWT – OAuth2 | Dunn | 55,00 | 0,1017 | δ = 1,000 | Hayır |
| C | 100 | P95 | Session – JWT | Dunn | 1,00 | 0,1997 | δ = 0,560 | Hayır |
| C | 100 | P95 | Session – OAuth2 | Dunn | −2,00 | 0,7205 | δ = −0,080 | Hayır |
| C | 100 | P95 | JWT – OAuth2 | Dunn | −3,00 | 0,1354 | δ = −0,800 | Hayır |
| C | 100 | P99 | Session – JWT | Dunn | 0,00 | 0,3857 | δ = 0,400 | Hayır |
| C | 100 | P99 | Session – OAuth2 | Dunn | −2,00 | 0,5874 | δ = −0,120 | Hayır |
| C | 100 | P99 | JWT – OAuth2 | Dunn | −2,00 | 0,1952 | δ = −0,760 | Hayır |
| C | 100 | HTTP verimi | Session – JWT | Dunn | 24,80 | 1,0000 | δ = 0,200 | Hayır |
| C | 100 | HTTP verimi | Session – OAuth2 | Dunn | 79,70 | 0,1017 | δ = 0,600 | Hayır |
| C | 100 | HTTP verimi | JWT – OAuth2 | Dunn | 54,90 | 0,1017 | δ = 1,000 | Hayır |
| C | 500 | Gecikme | JWT – OAuth2 | Tukey | −19,85 | < 0,001 | g = −7,244 | Evet |
| C | 500 | Gecikme | JWT – Session | Tukey | 8,43 | < 0,001 | g = 6,802 | Evet |
| C | 500 | Gecikme | OAuth2 – Session | Tukey | 28,28 | < 0,001 | g = 10,458 | Evet |
| C | 500 | Başarılı verim | JWT – OAuth2 | Tukey | 60,54 | < 0,001 | g = 7,398 | Evet |
| C | 500 | Başarılı verim | JWT – Session | Tukey | −27,60 | < 0,001 | g = −6,606 | Evet |
| C | 500 | Başarılı verim | OAuth2 – Session | Tukey | −88,14 | < 0,001 | g = −10,897 | Evet |
| C | 500 | P95 | JWT – OAuth2 | Tukey | −50,40 | < 0,001 | g = −16,145 | Evet |
| C | 500 | P95 | JWT – Session | Tukey | 9,20 | < 0,001 | g = 3,086 | Evet |
| C | 500 | P95 | OAuth2 – Session | Tukey | 59,60 | < 0,001 | g = 25,377 | Evet |
| C | 500 | P99 | JWT – OAuth2 | Tukey | −23,40 | 0,2088 | g = −1,592 | Hayır |
| C | 500 | P99 | JWT – Session | Tukey | 20,00 | 0,3060 | g = 0,847 | Hayır |
| C | 500 | P99 | OAuth2 – Session | Tukey | 43,40 | 0,0147 | g = 1,566 | Evet |
| C | 500 | HTTP verimi | JWT – OAuth2 | Tukey | 60,40 | < 0,001 | g = 7,386 | Evet |
| C | 500 | HTTP verimi | JWT – Session | Tukey | −27,56 | < 0,001 | g = −6,596 | Evet |
| C | 500 | HTTP verimi | OAuth2 – Session | Tukey | −87,96 | < 0,001 | g = −10,868 | Evet |
| C | 1000 | Gecikme | JWT – OAuth2 | Tukey | −36,40 | < 0,001 | g = −9,219 | Evet |
| C | 1000 | Gecikme | JWT – Session | Tukey | 14,42 | < 0,001 | g = 5,936 | Evet |
| C | 1000 | Gecikme | OAuth2 – Session | Tukey | 50,81 | < 0,001 | g = 11,773 | Evet |
| C | 1000 | Başarılı verim | JWT – OAuth2 | Tukey | 55,88 | < 0,001 | g = 8,892 | Evet |
| C | 1000 | Başarılı verim | JWT – Session | Tukey | −23,82 | < 0,001 | g = −5,291 | Evet |
| C | 1000 | Başarılı verim | OAuth2 – Session | Tukey | −79,70 | < 0,001 | g = −11,028 | Evet |
| C | 1000 | P95 | JWT – OAuth2 | Tukey | −40,95 | 0,0017 | g = −2,233 | Evet |
| C | 1000 | P95 | JWT – Session | Tukey | 27,65 | 0,0231 | g = 1,475 | Evet |
| C | 1000 | P95 | OAuth2 – Session | Tukey | 68,60 | < 0,001 | g = 10,526 | Evet |
| C | 1000 | P99 | Session – JWT | Dunn | −8,00 | 0,3785 | δ = −0,240 | Hayır |
| C | 1000 | P99 | Session – OAuth2 | Dunn | −28,00 | 0,0633 | δ = −1,000 | Hayır |
| C | 1000 | P99 | JWT – OAuth2 | Dunn | −20,00 | 0,3785 | δ = −0,360 | Hayır |
| C | 1000 | HTTP verimi | JWT – OAuth2 | Tukey | 55,78 | < 0,001 | g = 8,877 | Evet |
| C | 1000 | HTTP verimi | JWT – Session | Tukey | −23,80 | < 0,001 | g = −5,254 | Evet |
| C | 1000 | HTTP verimi | OAuth2 – Session | Tukey | −79,58 | < 0,001 | g = −10,988 | Evet |

**Not.** Toplam 159 ikili karşılaştırmanın 78'i anlamlıdır. Fark, Tukey ve G–H satırlarında ortalamalar, Dunn satırlarında medyanlar arasındadır; gecikme metriklerinde ms, verim metriklerinde işlem/s birimindedir. Tukey: Tukey HSD; Dunn: Holm düzeltmeli Dunn; G–H: Games-Howell; g: Hedges' g; δ: Cliff's delta. Etki büyüklüğü eşikleri Bölüm 4.5'te verilmiştir. Senaryo C değerleri yeniden ölçüme aittir.

## B.6. Sansürleme ve Doygunluk Sınıflandırması

Gecikmenin ölçüm penceresi içinde gözlenemediği hücreler çıkarımsal analizden çıkarılmış, ancak silinmeyip doygunluk profili olarak raporlanmıştır.

### Çizelge B.7. Sansürlenen ve doygunluk profili olarak raporlanan hücreler

CSV: [B07_sansurlenen_ve_doygunluk_profili_olarak_raporlan.csv](B07_sansurlenen_ve_doygunluk_profili_olarak_raporlan.csv)

| Yöntem | Sen. | VU | Sınıflandırma | Tekrar: geçerli / sansürlü | Toplam işlem hızı (işlem/s) | Gecikme durumu | Açıklama |
|---|---|---|---|---|---|---|---|
| Session-Cookie | B | 1000 | Doygun, sansürlü | 1 / 4 | 0,00 | Dışlandı (sansürlü) | Beş tekrarın dördünde k6 zaman aşımı sınırına ulaşılmış ve uçtan uca işlem tamamlanmamıştır; gecikme koşu süresi (30 s ve 30 s sonlandırma payı) içinde gözlenememiştir. Bir tekrarda gözlenen tek işlem (28 297 ms) hücre düzeyinde çıkarım için yetersizdir. |
| JWT | B | 1000 | Doygun, sansürlü | 0 / 5 | 0,00 | Dışlandı (sansürlü) | Yüksek VU kuyruklanması ve bağlantı birikimi nedeniyle beş tekrarın hiçbirinde uçtan uca işlem tamamlanmamıştır; gecikme koşu süresi içinde gözlenememiştir. |
| OAuth 2.0/OIDC | A | 1000 | Doygun, tümü başarısız | 5 / 0 | 0,18 | Hata yolu gecikmesi | Kimlik doğrulama işlemlerinin %100'ü başarısız olmuştur. Ek deney ve denetimde başarısızlıklar token takasında oluşmuş, servis kayıtlarında Keycloak'a yapılan arka kanal isteğinin 10 s'lik zaman aşımı olarak görülmüştür (Çizelge B.8 ve B.9). Gecikme hata yolunu yansıtır ve başarılı gecikme karşılaştırmalarından dışlanmıştır. |
| OAuth 2.0/OIDC | B | 1000 | Doygun, tümü başarısız | 5 / 0 | 0,20 | Hata yolu gecikmesi | Uçtan uca işlemlerin %100'ü başarısız olmuştur. Giriş akışı Senaryo A ile aynıdır; zaman aşımı denetimi yalnızca Senaryo A akışıyla yapılmıştır. Gecikme hata yolunu yansıtır ve başarılı gecikme karşılaştırmalarından dışlanmıştır. |

**Not.** Toplam 4 sansürlü veya doygun hücre; Senaryo B / 1000 VU'ya ait 5 omnibus test uygulanmamıştır. Toplam işlem hızı sütunu başarısız işlemler dahil bütün işlemleri kapsar; başarılı işlem verimi bu hücrelerde 0'dır. Kalan hücreler geçerli sınıfındadır ve tam çıkarımsal analize dahil edilmiştir.

Yeniden yürütülen 52 koşunun gerekçeleri, eski ve yeni dosya adlarıyla birlikte, tez çalışmasının sürüm denetimli kod ve veri deposundaki izleme kütüğünde kayıtlıdır.

## B.7. Ek Deney: OAuth 2.0/OIDC Giriş Akışının Adımları

### Çizelge B.8. OAuth 2.0/OIDC giriş akışında adım sürelerinin dağılımı (ms)

CSV: [B08_oauth_2_0_oidc_giris_akisinda_adim_surelerinin_d.csv](B08_oauth_2_0_oidc_giris_akisinda_adim_surelerinin_d.csv)

| Adım | 10 VU | 100 VU | 500 VU | 1000 VU |
|---|---|---|---|---|
| 1. Başlatma (servis) | 1,0 (%0,1) | 31,0 (%0,4) | 276,9 (%0,6) | 246,4 |
| 2. Yetkilendirme sayfası (Keycloak) | 7,6 (%1,0) | 551,3 (%6,9) | 5931,0 (%12,8) | 12 189,4 |
| 3. Kimlik bilgisi doğrulaması (Keycloak) | 770,7 (%98,1) | 5650,6 (%70,7) | 23 318,6 (%50,4) | 35 713,8 |
| 4. Geri çağırma, token takası | 5,3 (%0,7) | 1589,8 (%19,9) | 15 440,7 (%33,4) | 17 776,4 |
| 5. Yönlendirilen sayfa (servis) | 1,3 (%0,2) | 173,3 (%2,2) | 1278,9 (%2,8) | — |
| Toplam giriş süresi | 785,9 | 7996,1 | 46 229,7 | Tümü başarısız |
| İşlem hata oranı (%) | 0,00 | 0,00 | 1,31 | 100,00 |
| Başarısız adım | — | — | adım 4: 33 | adım 4: 48 |

**Not.** Senaryo A'nın yük düzeylerinde beş tekrarın ortalaması (ms); parantez içi değer adımın toplamdaki payıdır. 1000 VU'da hiçbir işlem tamamlanmamış, ortalamalar tamamlanan adımlara aittir. Birinci deneyde aynı hücrelerin ortalama giriş süresi 812,3; 8306,3 ve 47 646,3 ms'dir. 500 VU'da 3. adımın payı tekrarlar arasında %49,9–50,7'dir; yük altında adım süreleri sunucudaki beklemeyi de içerir. Ölçüm 18 Ekim 2026'da, düzeltilmiş ağ geçidi ve özet değeriyle sabitlenmiş k6 imajıyla yapılmıştır.

## B.8. Ek Denetim: OAuth 2.0/OIDC Arka Kanal Zaman Aşımı

### Çizelge B.9. OAuth 2.0/OIDC giriş akışında arka kanal zaman aşımının 500 ve 1000 VU'daki etkisi

CSV: [B09_oauth_2_0_oidc_giris_akisinda_arka_kanal_zaman_a.csv](B09_oauth_2_0_oidc_giris_akisinda_arka_kanal_zaman_a.csv)

| Yapılandırma | VU | Tamamlanan / başarılı işlem | Hata (%) | Kimlik bilgisi adımı (ms) | Token takası adımı (ms) | 4. adımda başarısızlık: zaman aşımı / 400 (kod geçersiz) / 5xx |
|---|---|---|---|---|---|---|
| Özgün (10 s) | 500 | 2517 / 2485 | 1,27 | 23 450 | 15 314 | 0 / 0 (0) / 32 |
| Özgün (10 s) | 1000 | 49 / 0 | 100,00 | 34 260 | 20 888 | 0 / 0 (0) / 49 |
| Yükseltilmiş (60 s) | 500 | 2500 / 2500 | 0,00 | 23 555 | 15 752 | 0 / 0 (0) / 0 |
| Yükseltilmiş (60 s) | 1000 | 0 / 0 | — | 35 534 | 30 200 | 0 / 0 (0) / 0 |

**Not.** Değerler beş tekrarın toplamı (işlem ve başarısızlık sayıları) ya da ortalamasıdır (süre ve hata oranı). Koşu düzeni birincil protokolle aynıdır: k6 30 s boyunca yeni yineleme başlatır, sürmekte olanlara 30 s daha tanır; 60 s'de bitmeyen yinelemeler tamamlanmış sayılmaz. Özgün yapılandırmada arka kanal token isteğinin zaman aşımı 10 s, Gunicorn işçi zaman aşımı 30 s; yükseltilmiş yapılandırmada 60 s ve 120 s'dir. Özgün yapılandırmadaki her 5xx başarısızlığına servis kaydında bir arka kanal okuma zaman aşımı (ReadTimeout) karşılık gelmektedir; yükseltilmiş yapılandırmanın servis kayıtlarında hata yoktur. Analiz planında pencere 30 s + 5 s olarak tanımlanmıştı; betiklerdeki 5 s'lik ayar uygulanmadığından gerçek süre 60 s olmuştur. Daha kısa bir pencere yükseltilmiş yapılandırmada 1000 VU'da tamamlanan işlem sayısını artıramayacağından bu sapma karar kuralının sonucunu değiştirmemektedir.

## B.9. Senaryo C'nin İlk Ölçümü

Senaryo C, düzeltilmiş ağ geçidiyle 19 Ekim 2026'da yeniden ölçülmüştür. İlk ölçümün değerleri aşağıda yeni ölçümle birlikte betimsel olarak verilmiştir; iki ölçüm aynı çıkarımsal analizde birleştirilmemiştir.

### Çizelge B.10. Senaryo C'nin ilk ölçümü ve yeniden ölçümü

CSV: [B10_senaryo_c_nin_ilk_olcumu_ve_yeniden_olcumu.csv](B10_senaryo_c_nin_ilk_olcumu_ve_yeniden_olcumu.csv)

| VU | Yöntem | Ort. (ms) ilk / yeni | P99 (ms) ilk / yeni | Başarılı verim (işlem/s) ilk / yeni | Hata (%) ilk / yeni |
|---|---|---|---|---|---|
| 10 | Session-Cookie | 3,3 / 2,3 | 27,1 / 16,2 | 1007,4 / 1260,2 | 1,35 / 0,00 |
| 10 | JWT | 3,6 / 2,4 | 37,4 / 16,8 | 867,8 / 1240,3 | 2,03 / 0,00 |
| 10 | OAuth 2.0/OIDC | 3,0 / 2,8 | 30,1 / 21,6 | 1080,9 / 1168,0 | 6,20 / 0,00 |
| 100 | Session-Cookie | 111,2 / 77,3 | 476,7 / 126,6 | 781,4 / 1213,5 | 0,42 / 0,00 |
| 100 | JWT | 91,0 / 74,2 | 258,6 / 95,4 | 1042,4 / 1248,9 | 0,00 / 0,00 |
| 100 | OAuth 2.0/OIDC | 130,7 / 77,9 | 390,8 / 98,4 | 729,5 / 1194,7 | 0,00 / 0,00 |
| 500 | Session-Cookie | 594,1 / 382,9 | 1995,5 / 433,6 | 848,9 / 1274,2 | 0,00 / 0,00 |
| 500 | JWT | 538,3 / 391,3 | 2047,2 / 453,6 | 918,9 / 1246,6 | 0,02 / 0,00 |
| 500 | OAuth 2.0/OIDC | 630,4 / 411,2 | 2032,9 / 477,0 | 807,8 / 1186,0 | 0,00 / 0,00 |
| 1000 | Session-Cookie | 1256,5 / 769,4 | 5901,0 / 851,2 | 808,1 / 1268,1 | 0,93 / 0,00 |
| 1000 | JWT | 1054,1 / 783,8 | 2959,0 / 871,6 | 942,0 / 1244,3 | 0,01 / 0,00 |
| 1000 | OAuth 2.0/OIDC | 1023,5 / 820,2 | 2364,2 / 884,8 | 973,5 / 1188,4 | 0,00 / 0,00 |

**Not.** İlk ölçüm birinci deneyin oturumunda, varsayılan yerel port aralığıyla çalışan ağ geçidiyle; yeniden ölçüm ikinci deneydeki port ayarlarıyla, özet değeriyle sabitlenmiş k6 imajıyla ve güncel servis sürümleriyle alınmıştır.
