# DAX ölçüləri

Bütün ölçülər `A Measure` cədvəlində saxlanılır (cəmi 27 ölçü).

## 1. Əsas göstəricilər

| Ölçü | Təsvir | DAX |
|---|---|---|
| Xalis Satış | Endirimdən sonrakı satış | `SUM(Sales[TotalAmount])` |
| Ümumi Satış | Endirimdən əvvəlki satış | `SUMX(Sales, Sales[Quantity] * Sales[UnitPrice])` |
| Endirim Məbləği | Verilən endirimin cəmi | `[Ümumi Satış] - [Xalis Satış]` |
| Orta Endirim % | Endirimin ümumi satışa nisbəti | `DIVIDE([Endirim Məbləği], [Ümumi Satış], 0)` |
| Satılan Məhsul Sayı | Satılan vahidlərin cəmi | `SUM(Sales[Quantity])` |
| Satış Əməliyyatlarının Sayı | Unikal əməliyyat sayı | `DISTINCTCOUNT(Sales[SaleID])` |
| Orta Sifariş Məbləği | Bir əməliyyata düşən orta satış | `DIVIDE([Xalis Satış], [Satış Əməliyyatlarının Sayı], 0)` |

## 2. Mənfəət

| Ölçü | Təsvir | DAX |
|---|---|---|
| Maya Dəyəri | Satılan malların maya dəyəri | `SUMX(Sales, Sales[Quantity] * RELATED(Products[UnitCost]))` |
| Ümumi Mənfəət | Xalis satış − maya dəyəri | `[Xalis Satış] - [Maya Dəyəri]` |
| Mənfəət Marjası % | Mənfəətin xalis satışa nisbəti | `DIVIDE([Ümumi Mənfəət], [Xalis Satış], 0)` |
| Ödəniş Komissiyası | Ödəniş üsuluna görə komissiya | `SUMX(Sales, Sales[TotalAmount] * RELATED(PaymentMethods[CommissionPct]))` |
| Komissiyadan Sonrakı Mənfəət | Komissiya çıxıldıqdan sonra | `[Ümumi Mənfəət] - [Ödəniş Komissiyası]` |

## 3. Əvvəlki illə müqayisə (Time Intelligence)

```DAX
Xalis Satış (əvvəlki il) A =
VAR prevDates = SAMEPERIODLASTYEAR ( 'Calendar'[Date] )
RETURN
    CALCULATE (
        [Xalis Satış],
        REMOVEFILTERS ( 'Calendar' ),
        REMOVEFILTERS ( Sales[OrderDate] ),
        prevDates
    )
```

```DAX
Xalis Satış (əvvəlki il) =
CALCULATE (
    [Xalis Satış],
    SAMEPERIODLASTYEAR ( 'Calendar'[Date] ),
    REMOVEFILTERS ( 'Calendar'[İl] ),
    REMOVEFILTERS ( 'Calendar'[İl-Ay] )
)
```

```DAX
Mənfəət (əvvəlki il) =
VAR prevDates = SAMEPERIODLASTYEAR ( 'Calendar'[Date] )
RETURN
    CALCULATE (
        [Ümumi Mənfəət],
        REMOVEFILTERS ( 'Calendar' ),
        REMOVEFILTERS ( Sales[OrderDate] ),
        prevDates
    )
```

```DAX
Əməliyyat (əvvəlki il) =
VAR prevDates = SAMEPERIODLASTYEAR ( 'Calendar'[Date] )
RETURN
    CALCULATE (
        [Satış Əməliyyatlarının Sayı],
        REMOVEFILTERS ( 'Calendar' ),
        REMOVEFILTERS ( Sales[OrderDate] ),
        prevDates
    )
```

```DAX
Xalis Satış Artımı % =
DIVIDE (
    [Xalis Satış] - [Xalis Satış (əvvəlki il)],
    [Xalis Satış (əvvəlki il)]
)
```

```DAX
Mənfəət Marjası % (əvvəlki il) =
CALCULATE ( [Mənfəət Marjası %], SAMEPERIODLASTYEAR ( 'Calendar'[Date] ) )
```

```DAX
Marja Dəyişimi (p.p.) =
( [Mənfəət Marjası %] - [Mənfəət Marjası % (əvvəlki il)] ) * 100
```

```DAX
Xalis Satış Artımı (mətn) =
VAR g = [Xalis Satış Artımı %]
RETURN
    IF (
        ISBLANK ( g ),
        "",
        IF ( g >= 0, "▲ ", "▼ " ) & FORMAT ( ABS ( g ), "0.0%" )
    )
```

## 4. Pay (share) hesablamaları

```DAX
Pay % =
DIVIDE (
    [Xalis Satış],
    CALCULATE ( [Xalis Satış], ALLSELECTED ( Regions[City] ) )
)
```

```DAX
Pay % (cəmsiz) =
IF (
    HASONEVALUE ( Regions[City] ),
    DIVIDE (
        [Xalis Satış],
        CALCULATE ( [Xalis Satış], ALLSELECTED ( Regions[City] ) )
    )
)
```

`HASONEVALUE` cəm (total) sətrində pay göstərilməsinin qarşısını alır.

## 5. Vizual dizayn üçün köməkçi ölçülər

### Dinamik rəng (RANKX + SWITCH)
Reytinqə görə rəng çalarını avtomatik təyin edir. Ən yüksək dəyər ən tünd rəngdə olur.

```DAX
Şəhər Rəng =
VAR r = RANKX ( ALLSELECTED ( Regions[City] ), [Xalis Satış], , DESC, DENSE )
RETURN
    SWITCH (
        TRUE (),
        r = 1, "#0F6F7A",
        r = 2, "#1F8A8A",
        r = 3, "#3AA39B",
        r = 4, "#5FB8AD",
        r <= 7, "#8CCFC5",
        "#B5E0D9"
    )
```

```DAX
Məhsul Rəng =
VAR r = RANKX ( ALLSELECTED ( Products[ProductName] ), [Ümumi Mənfəət], , DESC, DENSE )
RETURN
    SWITCH (
        TRUE (),
        r = 1, "#4A8BD6",
        r = 2, "#6F9FDB",
        r = 3, "#8FB0DE",
        r = 4, "#A9C0E3",
        "#C0D0EA"
    )
```

### "Maksimuma qədər boşluq" ölçüləri
Bar qrafiklərdə hər çubuğun arxasında maksimum dəyərə qədər fon zolağı çəkmək üçün istifadə olunur.

```DAX
Boşluq (maksimuma qədər) =
MAXX ( ALLSELECTED ( Regions[City] ), [Xalis Satış] ) - [Xalis Satış]
```

```DAX
Boşluq (maksimuma mənfəət) =
MAXX ( ALLSELECTED ( Products[ProductName] ), [Ümumi Mənfəət] ) - [Ümumi Mənfəət]
```

```DAX
Boşluq (kateqoriya) =
MAXX ( ALLSELECTED ( Products[Category] ), [Ümumi Mənfəət] ) - [Ümumi Mənfəət]
```

## Hesablanmış cədvəl

```DAX
Calendar =
CALENDAR (
    MIN ( 'Sales'[OrderDate] ),
    MAX ( 'Sales'[OrderDate] )
)
```
