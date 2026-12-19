# Лаб 16 — Тест дизайн

О. Доржсамбуу · B232270071

Хүлээгдэх үр дүнг [TicketPricing-ийн Javadoc](src/main/java/mn/edu/must/sqat/TicketPricing.java)-оос тооцсон.

## 1. Эквивалент ангиуд

| ID | Аргумент | Утга | Хүлээгдэх үр дүн |
|---|---|---|---|
| E1 | age | < 0 | IllegalArgumentException |
| E2 | age | 0–5 | 0 ₮ |
| E3 | age | 6–17 | 5000 ₮ |
| E4 | age | 18–64 | 10000 ₮ |
| E5 | age | 65–120 | 4000 ₮ |
| E6 | age | > 120 | IllegalArgumentException |
| F1 | weekend | false | Нэмэгдэлгүй |
| F2 | weekend | true | Суурь үнэ × 1.20 |
| F3 | groupSize | < 1 | IllegalArgumentException |
| F4 | groupSize | 1–9 | Хөнгөлөлтгүй |
| F5 | groupSize | ≥ 10 | Нэмэгдэл тооцсоны дараах үнэ × 0.85 |

## 2. Зааг утгууд

| Зааг | Тестлэх утгууд | Ангиуд |
|---|---|---|
| Нас −1 / 0 | −2, −1, 0, 1 | E1 / E2 |
| Нас 5 / 6 | 4, 5, 6, 7 | E2 / E3 |
| Нас 17 / 18 | 16, 17, 18, 19 | E3 / E4 |
| Нас 64 / 65 | 63, 64, 65, 66 | E4 / E5 |
| Нас 120 / 121 | 119, 120, 121, 122 | E5 / E6 |
| Бүлэг 0 / 1 | −1, 0, 1, 2 | F3 / F4 |
| Бүлэг 9 / 10 | 8, 9, 10, 11 | F4 / F5 |
| Өдрийн төрөл | false, true | F1 / F2 |

## 3. JUnit тестийн төлөвлөгөө

| ID | Дуудлага | Хүлээгдэх үр дүн | Анги |
|---|---|---|---|
| T1 | `basePrice(-2)` | IllegalArgumentException | E1 |
| T2 | `basePrice(-1)` | IllegalArgumentException | E1 |
| T3 | `basePrice(0)` | 0 | E2 |
| T4 | `basePrice(1)` | 0 | E2 |
| T5 | `basePrice(4)` | 0 | E2 |
| T6 | `basePrice(5)` | 0 | E2 |
| T7 | `basePrice(6)` | 5000 | E3 |
| T8 | `basePrice(7)` | 5000 | E3 |
| T9 | `basePrice(16)` | 5000 | E3 |
| T10 | `basePrice(17)` | 5000 | E3 |
| T11 | `basePrice(18)` | 10000 | E4 |
| T12 | `basePrice(19)` | 10000 | E4 |
| T13 | `basePrice(63)` | 10000 | E4 |
| T14 | `basePrice(64)` | 10000 | E4 |
| T15 | `basePrice(65)` | 4000 | E5 |
| T16 | `basePrice(66)` | 4000 | E5 |
| T17 | `basePrice(119)` | 4000 | E5 |
| T18 | `basePrice(120)` | 4000 | E5 |
| T19 | `basePrice(121)` | IllegalArgumentException | E6 |
| T20 | `basePrice(122)` | IllegalArgumentException | E6 |
| T21 | `finalPrice(30, false, -1)` | IllegalArgumentException | E4, F1, F3 |
| T22 | `finalPrice(30, false, 0)` | IllegalArgumentException | E4, F1, F3 |
| T23 | `finalPrice(30, false, 1)` | 10000 | E4, F1, F4 |
| T24 | `finalPrice(30, false, 2)` | 10000 | E4, F1, F4 |
| T25 | `finalPrice(30, false, 8)` | 10000 | E4, F1, F4 |
| T26 | `finalPrice(30, false, 9)` | 10000 | E4, F1, F4 |
| T27 | `finalPrice(30, false, 10)` | 8500 | E4, F1, F5 |
| T28 | `finalPrice(30, false, 11)` | 8500 | E4, F1, F5 |
| T29 | `finalPrice(30, true, 9)` | 12000 | E4, F2, F4 |
| T30 | `finalPrice(30, true, 10)` | 10200 | E4, F2, F5 |

Амралтын өдөр 30 настай хүний тасалбар 10000 × 1.20 = 12000 ₮. 10 хүнтэй бүлэгт 12000 × 0.85 = 10200 ₮.
