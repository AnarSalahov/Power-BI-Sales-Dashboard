# 📊 Satış Analizi Dashboard-u (Power BI)

> **EN summary:** An interactive Power BI dashboard analysing sales, profit and profit margin across 10 cities, 6 product categories and 5 payment methods (2024–2025). Built with Power Query, a star-schema data model and 27 DAX measures (year-over-year comparison, dynamic conditional colours, ranking-based visuals). Report language: Azerbaijani.

Bu layihədə 2024–2025-ci illər üzrə satış datası **Power BI** ilə təhlil edilib. Dashboard aşağıdakı suallara cavab verir:

- Ümumi satış, mənfəət və mənfəət marjası illər üzrə necə dəyişib?
- Hansı şəhərlər, kateqoriyalar və məhsullar ən çox gəlir gətirir?
- Hansı ödəniş üsulları üstünlük təşkil edir və komissiya mənfəətə necə təsir edir?
- Satışda mövsümilik varmı?

---

## 🖼️ Dashboard

### Səhifə 1 — Satış qiymətləndirməsi (ümumi icmal)
![Ümumi icmal](screenshots/overview.png)

### Səhifə 2 — Məhsul, kateqoriya və bölgə göstəriciləri
![Ətraflı təhlil](screenshots/details.png)

---

## 🔍 Əsas nəticələr (2025)

| Göstərici | 2025 | 2024 | Dəyişim |
|---|---:|---:|---:|
| Xalis satış | 172 834 | 147 026 | **+17,6%** |
| Ümumi mənfəət | 45 999 | 37 048 | **+24,2%** |
| Mənfəət marjası | 26,6% | 25,2% | **+1,4 p.p.** |
| Satış əməliyyatları | 217 | 183 | +18,6% |
| Orta endirim | 3,4% | 4,3% | −0,9 p.p. |

1. **Satış və mənfəət artıb, mənfəət satışdan sürətli böyüyüb.** Endirimlərin azalması marjanın artmasına kömək edib.
2. **Bakı satışın 39,3%-ni verir.** Bakı, Sumqayıt və Gəncə birlikdə satışın təxminən 62%-ni təşkil edir. Bu, coğrafi cəhətdən yüksək konsentrasiya deməkdir.
3. **Elektronika ən böyük kateqoriyadır** (satışın 35,9%-i), amma marjası ən aşağı kateqoriyalardandır (21,4%). **Geyim və ayaqqabı** isə 40,1% ilə ən yüksək marjaya malikdir. Bu kateqoriyanın satışı 2024-ə görə çox artıb (aşağı baza təsiri ilə).
4. **Mövsümilik var:** dekabr ən güclü aydır (22 270), Q4 illik satışın təxminən 31%-ni verir. Aprel və iyul ən zəif aylardır.
5. **Ödəniş üsulları:** bank kartı (35,1%) və nağd (29,7%) liderdir. Mobil ödəniş ən yüksək marja ilə (30,1%) fərqlənir. Kredit/taksit satışı 3% komissiya daşıyır və ən bahalı kanaldır.
6. **Bölgələr üzrə dəyişim fərqlidir:** Lənkəran (+113%) və Bakı (+70%) güclü artıb, Qəbələ (−51%) və Gəncə (−35%) geriləyib.

> Məbləğlər AZN ilə göstərilib. Data nümunə (təlim) xarakterlidir.

---

## 🧱 Data modeli

Layihə **ulduz sxemi (star schema)** üzərində qurulub: bir fakt cədvəli və onu əhatə edən ölçü cədvəlləri.

![Data modeli](screenshots/data-model.png)

| Cədvəl | Tip | Təsvir |
|---|---|---|
| `Sales` | Fakt | 400 satış əməliyyatı (tarix, məhsul, region, ödəniş, say, endirim, məbləğ) |
| `Products` | Ölçü | 20 məhsul, 6 kateqoriya, satış qiyməti və maya dəyəri |
| `Regions` | Ölçü | 10 şəhər və iqtisadi rayon |
| `PaymentMethods` | Ölçü | 5 ödəniş üsulu və komissiya faizi |
| `Calendar` | Tarix | `CALENDAR()` ilə yaradılıb: il, rüb, ay, həftə günü |
| `A Measure` | Ölçülər | Bütün DAX ölçüləri bir cədvəldə |

Ətraflı izah: [docs/data-model.md](docs/data-model.md)

---

## 🧮 DAX ölçüləri

Layihədə 27 ölçü var. Əsas qrupları:

- **Maliyyə:** Xalis Satış, Maya Dəyəri, Ümumi Mənfəət, Mənfəət Marjası %, Ödəniş Komissiyası, Komissiyadan Sonrakı Mənfəət
- **Zaman müqayisəsi:** əvvəlki il göstəriciləri (`SAMEPERIODLASTYEAR`), Xalis Satış Artımı %, Marja Dəyişimi (p.p.)
- **Vizual məntiq:** `RANKX` + `SWITCH` ilə dinamik rənglər, "maksimuma qədər boşluq" ölçüləri ilə bar fon effekti
- **Mətn ölçüləri:** `▲ 12,3%` / `▼ 4,1%` formatında dinamik artım göstəricisi

Nümunə:

```DAX
Xalis Satış Artımı % =
DIVIDE (
    [Xalis Satış] - [Xalis Satış (əvvəlki il)],
    [Xalis Satış (əvvəlki il)]
)
```

Bütün ölçülərin siyahısı: [docs/dax-measures.md](docs/dax-measures.md)

---

## 🛠️ İstifadə olunan texnika və alətlər

- **Power BI Desktop**
- **Power Query (M):** Excel mənbəyindən məlumatın yüklənməsi, tip çevirmələri
- **DAX:** time intelligence, `CALCULATE`, `ALLSELECTED`, `RANKX`, `SWITCH`, `SUMX` + `RELATED`
- **Data modelləşdirmə:** ulduz sxemi, Many-to-One əlaqələr
- **Vizualizasiya:** KPI kartları, xətt, sütun və bar qrafikləri, donut, xəritə, cədvəl, slicer-lər, şərti formatlaşdırma

---

## 📁 Repozitoriya strukturu

```
├── Sales_Analysis_Dashboard.pbix   # Power BI faylı
├── data/
│   └── Satis_Data_Power_BI.xlsx    # Mənbə data
├── docs/
│   ├── data-model.md               # Data modeli və data lüğəti
│   └── dax-measures.md             # Bütün DAX ölçüləri
├── screenshots/                    # Dashboard şəkilləri
└── README.md
```

## ▶️ Necə açmaq olar

1. Repozitoriyanı klonlayın və ya ZIP kimi yükləyin.
2. `Sales_Analysis_Dashboard.pbix` faylını **Power BI Desktop** ilə açın (yalnız Windows üçün).
3. Əgər data mənbəyi xətası çıxsa: **Home → Transform data → Data source settings → Change Source** yolu ilə `data/Satis_Data_Power_BI.xlsx` faylının öz kompüterinizdəki yerini göstərin.

---

## 👤 Müəllif

**Anar Salahov**
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
