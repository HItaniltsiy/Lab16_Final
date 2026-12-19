# Лаб 16 — Тасалбарын үнэ ба чанарын шалгалт

**О. Доржсамбуу · B232270071**

```text
openjdk version "25.0.2" 2026-01-20 LTS
OpenJDK Runtime Environment Temurin-25.0.2+10 (build 25.0.2+10-LTS)
OpenJDK 64-Bit Server VM Temurin-25.0.2+10 (build 25.0.2+10-LTS, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\Program Files\Apache\Maven\apache-maven-3.9.16
Java version: 25.0.2, vendor: Eclipse Adoptium, runtime: C:\Users\User\AppData\Local\Programs\Eclipse Adoptium\jdk-25.0.2.10-hotspot
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Локал хувилбарын бүтэн гаралт [results/versions.txt](results/versions.txt)-д бий. GitHub Actions нь Temurin 17 ашигласан.

## Тест дизайн ба олдсон алдаа

[EP/BVA дизайн](test-design.md)-ыг `f6ec9c1` commit-оор, түүнийг хэрэгжүүлсэн 30 тохиолдлыг `fb4b120` commit-оор оруулсан. Эхлэлийн 8 тестийг хадгалсан. [PR #1](https://github.com/HItaniltsiy/Lab16_Final/pull/1) дээрх [улаан CI](https://github.com/HItaniltsiy/Lab16_Final/actions/runs/49905169114) ба [улаан локал гаралт](results/mvn-test-red.txt) хоёул 38 тестээс 4 алдаа бүртгэсэн.

| № | Starter-ийн мөр ба код | Javadoc-ийн шаардлага | Тест ба улаан гаралт | Төрөл |
|---|---|---|---|---|
| 1 | [36-р мөр](https://github.com/HItaniltsiy/Lab16_Final/blob/62093b3/src/main/java/mn/edu/must/sqat/TicketPricing.java#L36) · `age <= 6` | 6 настай хүүхдийн үнэ 5000 ₮ | `basePriceAtBoundaries(6, 5000)` · `expected: <5000> but was: <0>` | Доод зааг |
| 2 | [42-р мөр](https://github.com/HItaniltsiy/Lab16_Final/blob/62093b3/src/main/java/mn/edu/must/sqat/TicketPricing.java#L42) · `age > 65` | 65 настай хүний үнэ 4000 ₮ | `basePriceAtBoundaries(65, 4000)` · `expected: <4000> but was: <10000>` | Доод зааг |
| 3 | [55-р мөр](https://github.com/HItaniltsiy/Lab16_Final/blob/62093b3/src/main/java/mn/edu/must/sqat/TicketPricing.java#L55) · `price + price / 20` | 20% нэмээд бүлгийн хөнгөлөлтийг тооцно | `finalPriceAtGroupAndWeekendBoundaries` · `expected: <12000> but was: <10500>` ба `expected: <10200> but was: <8925>` | Буруу хувь |

`4822088` commit гурван алдааг `src/main` дотор зассан. [Локал засварын гаралт](results/mvn-verify-fixed.txt) болон [GitHub-ийн ногоон build](https://github.com/HItaniltsiy/Lab16_Final/actions/runs/50028588307)-д бүх 38 тест тэнцсэн.

## PIT

| Төлөв | Үүсгэсэн | Алсан | Оноо | Нотолгоо |
|---|---:|---:|---:|---|
| Starter, 8 тест | 31 | 23 | 74% | [pit-start.txt](results/pit-start.txt) |
| Заагийн тест ба засварын дараа | 31 | 31 | 100% | [pit-before.txt](results/pit-before.txt) |
| Давтан ажиллуулалт | 31 | 31 | 100% | [pit-after.txt](results/pit-after.txt) |

Starter-ийн [JaCoCo CSV](results/jacoco-start.csv)-д 18 мөр хамрагдаж, 0 мөр орхигдсон. Засварын дараах PIT ажиллуулалтаар амьд мутант үлдээгүй. Нас болон бүлгийн хэмжээг заагийн хоёр талаас шалгасан тохиолдлууд харьцуулалтын мутантуудыг, нэмэгдэл болон хөнгөлөлтийн яг үнийг шалгасан тохиолдлууд арифметикийн мутантуудыг барьсан. [PR #2](https://github.com/HItaniltsiy/Lab16_Final/pull/2)-т давтан ажиллуулалтын гаралтыг хадгалсан.


### Мутант устгасан жишээнүүд

Доорх жишээнүүдийг PIT-ийн `target/pit-reports/mn.edu.must.sqat/TicketPricing.java.html` тайлан, JUnit-ийн бодит параметрүүдтэй тулгасан.

| Мутантын өөрчлөлт | Мутантыг илрүүлэх тест ба хүлээгдэх үр дүн |
|---|---|
| `age < 6` → `age <= 6` | `basePriceAtBoundaries(6, 5000)` — 5000-ийн оронд 0 гарна. |
| `age <= 17` → `age < 17` | `basePriceAtBoundaries(17, 5000)` — 5000-ийн оронд 10000 гарна. |
| `age >= 65` → `age > 65` | `basePriceAtBoundaries(65, 4000)` — 4000-ийн оронд 10000 гарна. |
| `groupSize >= 10` → `groupSize > 10` | `groupDiscountWeekday()` болон `finalPriceAtGroupAndWeekendBoundaries(30, false, 10, 8500)` — 8500-ийн оронд 10000 гарна. |
| `groupSize < 1` → `groupSize <= 1` | `weekendCostsMore()` болон `finalPriceAtGroupAndWeekendBoundaries(30, false, 1, 10000)` — зөвшөөрөгдсөн бүлэгт exception гарна. |
| `price * 120 / 100` дахь `*` → `/` | `weekendCostsMore()` болон `finalPriceAtGroupAndWeekendBoundaries(30, true, 9, 12000)` — 12000-ийн оронд бүхэл хуваалтаар 0 гарна. |
| `price * 120 / 100` дахь сүүлийн `/` → `*` | `finalPriceAtGroupAndWeekendBoundaries(30, true, 10, 10200)` — 10200-ийн оронд 102000000 гарна. |

PIT-ийн [эцсийн текст гаралт](results/pit-after.txt) нь заагийн 7/7, арифметикийн 4/4 мутант устсаныг батална. Starter-ийн 8 тест насны зарим ангийн дундах утга, exception болон бүлгийн хөнгөлөлтийг шалгасан. Амралтын өдөр үнэ өсөхийг `assertTrue`-гаар шалгасан тул өсөлтийн яг 20 хувийг баталгаажуулж чадаагүй. Шинэ тестүүд заагийн яг утга, нэмэгдэл ба хөнгөлөлтийн хосолсон үнийг шалгаснаар нийт 31 мутантыг бүгдийг устгасан.

## Git хамгаалалт

`main`-д идэвхтэй ruleset нь PR, ногоон `build`, суурь салбарын шинэ хувилбар, force push хориглох нөхцөлтэй. Ганцаарчилсан review-д шаардах approval-ийн тоо 0. [Ruleset-ийн гаралт](results/main-rules.txt) болон [татгалзсан push](results/direct-push-rejected.txt)-ийг хадгалсан. Хамгаалалт идэвхжихээс өмнөх туршилтаар файлын өөрчлөлтгүй нэг commit `main`-д орсон. Хамгаалалт идэвхжсэний дараах оролдлогыг GitHub `GH013` алдаагаар татгалзсан.

## Дүгнэлт

EP нь насны зургаан ангид ямар үнэ, эсвэл ямар exception хүлээхийг тогтоосон. BVA нь 6 настай хүүхэд болон 65 настай ахмадын буруу үнийг илрүүлсэн. Амралтын өдрийн яг үнийг шалгасан тест 20 хувийн оронд 5 хувь нэмснийг барьсан. Бүлгийн хөнгөлөлттэй амралтын өдрийн тест ижил алдаа эцсийн үнэд шилжиж байгааг харуулсан. Starter-ийн тестүүд насны ангиудын дундаас утга авч, амралтын өдөр үнэ өссөнийг л шалгасан. JaCoCo 18 мөр бүгд ажилласныг харуулсан. PIT энэ тестийн багц кодын 31 зориудын өөрчлөлтөөс 23-ыг илрүүлснийг хэмжсэн. Зааг болон яг үнийг шалгасан багц зассан кодын 31 мутантыг бүгдийг барьсан. Энэ урсгалыг бодит ажилд хэрэглэхдээ эхлээд гэрээний заагийг тэмдэглэж, улаан тестээр алдааг баталгаажуулаад ногоон CI-тай PR дээр review хийнэ.
