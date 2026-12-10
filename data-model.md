# Data modeli

## Ulduz sxemi

```
                 Regions (10)
                     │ 1
                     │
                     ▼ *
Products (20) 1 ──► Sales (400) ◄── 1 PaymentMethods (5)
                     ▲ *
                     │
                     │ 1
                 Calendar
```

`Sales` fakt cədvəlidir. Digər cədvəllər ölçü (dimension) cədvəlləridir. Əlaqələr **Many-to-One**, filtr istiqaməti **Single** (ölçüdən fakta doğru).

| Əlaqə | Tip |
|---|---|
| `Sales[ProductID]` → `Products[ProductID]` | M:1 |
| `Sales[RegionID]` → `Regions[RegionID]` | M:1 |
| `Sales[PaymentID]` → `PaymentMethods[PaymentID]` | M:1 |
| `Sales[OrderDate]` → `Calendar[Date]` | M:1 |

## Data lüğəti

### Sales (fakt)
| Sütun | Tip | Təsvir |
|---|---|---|
| SaleID | Tam ədəd | Əməliyyatın unikal nömrəsi |
| OrderDate | Tarix | Sifariş tarixi (01.01.2024 – 31.12.2025) |
| ProductID | Tam ədəd | Məhsul açarı |
| RegionID | Tam ədəd | Region açarı |
| PaymentID | Tam ədəd | Ödəniş üsulu açarı |
| Quantity | Tam ədəd | Satılan say |
| UnitPrice | Tam ədəd | Satış zamanı vahid qiymət |
| DiscountPct | Onluq | Endirim faizi |
| TotalAmount | Onluq | Endirimdən sonrakı məbləğ (xalis satış) |
| İl | Tam ədəd | Əməliyyatın ili |

### Products
| Sütun | Təsvir |
|---|---|
| ProductID | Məhsul açarı |
| ProductName | Məhsulun adı |
| Category | Kateqoriya (Elektronika, Məişət texnikası, Mebel, Ofis ləvazimatları, Geyim və ayaqqabı, İdman) |
| UnitPrice | Siyahı qiyməti |
| UnitCost | Vahid maya dəyəri |

### Regions
| Sütun | Təsvir |
|---|---|
| RegionID | Region açarı |
| City | Şəhər |
| EconomicZone | İqtisadi rayon |

### PaymentMethods
| Sütun | Təsvir |
|---|---|
| PaymentID | Ödəniş açarı |
| PaymentMethod | Üsul (Bank kartı, Nağd, Mobil ödəniş, Kredit / Taksit, Bank köçürməsi) |
| PaymentType | Qrup (Nağdsız, Nağd, Kredit) |
| CommissionPct | Komissiya faizi (0%–3%) |

### Calendar (hesablanmış cədvəl)
`CALENDAR(MIN(Sales[OrderDate]), MAX(Sales[OrderDate]))` ilə yaradılıb. Əlavə sütunlar: İl, İl-Ay, Rüb, Ay adı, Ay rəqəmi, Həftənin adı, Həftənin günü, Gün.

## Power Query
Bütün cədvəllər bir Excel faylından (`Satis_Data_Power_BI.xlsx`) yüklənir. Hər sorğuda addımlar: mənbənin oxunması → başlıqların yüksəldilməsi → data tiplərinin təyini.
