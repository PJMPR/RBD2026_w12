# 🗄️ SQL vs NoSQL — pytania, które developer powinien sobie zadać przed wyborem bazy danych

> Ten README pomaga uporządkować decyzję: **czy w projekcie lepiej użyć bazy SQL, NoSQL, czy podejścia hybrydowego**.
>
> Nie ma jednej najlepszej odpowiedzi dla wszystkich projektów. Dobry wybór zależy od modelu danych, wymagań biznesowych, skali, spójności, zespołu i sposobu używania danych.

---

## 🎯 Cel dokumentu

Wybór bazy danych powinien wynikać z odpowiedzi na konkretne pytania techniczne i biznesowe, a nie z popularności technologii.

Ten dokument pomaga developerowi ocenić:

* 🧱 strukturę danych,
* 🔗 relacje między encjami,
* ✅ wymagania dotyczące spójności,
* 🚀 skalowanie i wydajność,
* 🔍 sposób odpytywania danych,
* 🛠️ kompetencje zespołu,
* 💸 koszty utrzymania,
* 🔮 przyszły rozwój systemu.

---

## ⚖️ Krótkie porównanie

| Obszar              | SQL                                     | NoSQL                                       |
| ------------------- | --------------------------------------- | ------------------------------------------- |
| Model danych        | Tabele, kolumny, relacje                | Dokumenty, klucze-wartości, grafy, kolumny  |
| Schemat             | Zwykle sztywny                          | Zwykle elastyczny                           |
| Relacje             | Bardzo dobre wsparcie                   | Zależnie od typu bazy, często ograniczone   |
| Transakcje          | Silne wsparcie ACID                     | Zależnie od silnika, często kompromisy      |
| Skalowanie          | Często pionowe, możliwe poziome         | Często projektowane pod poziome             |
| Zapytania           | SQL, JOIN-y, agregacje                  | API lub język zależny od bazy               |
| Typowe zastosowania | Finanse, ERP, CRM, systemy transakcyjne | Content, logi, IoT, cache, katalogi, eventy |

---

# 🧭 Pytania decyzyjne

## 1. 🧩 Jaki jest charakter danych?

Zadaj sobie pytania:

* Czy dane mają **jasną, stabilną strukturę**?
* Czy encje da się naturalnie opisać tabelami?
* Czy model danych będzie często się zmieniał?
* Czy różne rekordy tego samego typu mogą mieć bardzo różne pola?
* Czy dane są bardziej „rekordami biznesowymi”, czy raczej „dokumentami / zdarzeniami / logami”?

### ✅ Kiedy skłaniać się ku SQL

Wybierz SQL, jeśli dane mają przewidywalny schemat, np.:

* użytkownicy,
* zamówienia,
* płatności,
* faktury,
* produkty,
* rezerwacje,
* role i uprawnienia.

### ✅ Kiedy skłaniać się ku NoSQL

Wybierz NoSQL, jeśli dane są mocno zmienne lub półstrukturalne, np.:

* dokumenty JSON,
* konfiguracje,
* dane telemetryczne,
* logi,
* eventy,
* profile użytkowników o różnych polach,
* dane z wielu źródeł o niejednorodnej strukturze.

---

## 2. 🔗 Jak ważne są relacje między danymi?

Zadaj sobie pytania:

* Czy dane są silnie powiązane?
* Czy będziesz często wykonywać JOIN-y?
* Czy jedna zmiana musi wpływać na wiele powiązanych tabel?
* Czy ważna jest integralność referencyjna?
* Czy system ma wiele encji biznesowych zależnych od siebie?

### ✅ SQL będzie dobrym wyborem, gdy

* relacje są kluczowe,
* potrzebujesz kluczy obcych,
* musisz utrzymać integralność danych,
* często wykonujesz zapytania łączące wiele tabel,
* model domenowy jest relacyjny.

Przykład:

```text
Klient → Zamówienie → Pozycje zamówienia → Produkt → Płatność → Faktura
```

### ✅ NoSQL może być dobrym wyborem, gdy

* dane można przechowywać jako samodzielne dokumenty,
* większość operacji dotyczy jednego agregatu,
* chcesz unikać częstych JOIN-ów,
* dane są odczytywane głównie w formie, w jakiej zostały zapisane.

Przykład dokumentu:

```json
{
  "orderId": "123",
  "customer": {
    "id": "u1",
    "name": "Anna"
  },
  "items": [
    { "productId": "p1", "name": "Laptop", "qty": 1 }
  ]
}
```

---

## 3. ✅ Jakiej spójności danych potrzebujesz?

Zadaj sobie pytania:

* Czy dane muszą być zawsze natychmiast spójne?
* Czy możesz zaakceptować opóźnienie w synchronizacji?
* Czy błąd spójności może oznaczać stratę pieniędzy lub problem prawny?
* Czy operacje muszą być atomowe?
* Czy potrzebujesz transakcji obejmujących wiele rekordów?

### ✅ SQL zwykle wygrywa, gdy potrzebujesz

* silnej spójności,
* transakcji ACID,
* kontroli integralności,
* rollbacków,
* jednoznacznego źródła prawdy.

Typowe przypadki:

* płatności,
* bankowość,
* księgowość,
* rezerwacje,
* stany magazynowe,
* systemy medyczne,
* dane prawne.

### ✅ NoSQL może pasować, gdy

* akceptujesz eventual consistency,
* dane mogą „dogonić się” po chwili,
* ważniejsza jest dostępność lub szybkość zapisu,
* operacje są niezależne,
* konflikt danych da się rozwiązać później.

Typowe przypadki:

* lajki,
* liczniki,
* rekomendacje,
* logi,
* feedy,
* sesje użytkowników,
* dane analityczne.

---

## 4. 🚀 Jak system będzie się skalował?

Zadaj sobie pytania:

* Czy spodziewasz się bardzo dużego ruchu?
* Czy więcej będzie odczytów, czy zapisów?
* Czy dane będą rosnąć bardzo szybko?
* Czy potrzebujesz łatwego shardingu?
* Czy aplikacja będzie działać globalnie?
* Czy ważniejsza jest niska latencja w wielu regionach?

### ✅ SQL może wystarczyć, gdy

* skala jest umiarkowana,
* dane są krytyczne biznesowo,
* możesz użyć replikacji,
* możesz optymalizować indeksy,
* możesz skalować pionowo lub przez read replicas.

### ✅ NoSQL może być lepszy, gdy

* masz ogromną liczbę zapisów,
* dane są rozproszone geograficznie,
* potrzebujesz skalowania poziomego od początku,
* zapisujesz duże wolumeny prostych danych,
* struktura danych jest zoptymalizowana pod konkretne odczyty.

---

## 5. 🔍 Jak będziesz odpytywać dane?

Zadaj sobie pytania:

* Czy zapytania będą proste, czy złożone?
* Czy potrzebujesz raportów i agregacji?
* Czy będziesz filtrować po wielu polach?
* Czy potrzebujesz JOIN-ów?
* Czy zapytania są znane z góry?
* Czy użytkownicy będą tworzyć dynamiczne filtry?

### ✅ SQL jest dobry, gdy

* potrzebujesz elastycznych zapytań,
* tworzysz raporty,
* używasz agregacji,
* często filtrujesz, sortujesz i grupujesz,
* potrzebujesz ad-hoc queries.

### ✅ NoSQL jest dobry, gdy

* znasz wzorce zapytań z góry,
* projektujesz dane pod konkretne przypadki użycia,
* odczytujesz całe dokumenty,
* unikasz złożonych relacji,
* ważna jest szybkość prostych operacji.

---

## 6. 🧠 Jak dobrze znasz swoje dane na starcie?

Zadaj sobie pytania:

* Czy domena biznesowa jest dobrze rozpoznana?
* Czy wymagania są stabilne?
* Czy MVP będzie szybko ewoluować?
* Czy często będą dochodzić nowe typy pól?
* Czy schemat może się zmieniać z tygodnia na tydzień?

### ✅ SQL sprawdzi się, gdy

* domena jest znana,
* struktura danych jest stabilna,
* zespół może zaprojektować dobry model relacyjny,
* migracje schematu są akceptowalne.

### ✅ NoSQL sprawdzi się, gdy

* projekt jest eksperymentalny,
* model danych często się zmienia,
* potrzebujesz elastyczności,
* chcesz szybko iterować nad MVP,
* różne rekordy mogą mieć różną strukturę.

---

## 7. 🛡️ Jakie są wymagania bezpieczeństwa i audytu?

Zadaj sobie pytania:

* Czy musisz przechowywać dane wrażliwe?
* Czy potrzebujesz historii zmian?
* Czy musisz spełnić wymagania compliance?
* Czy dane muszą być łatwo audytowalne?
* Czy potrzebujesz precyzyjnej kontroli dostępu?

### ✅ SQL często jest naturalnym wyborem dla

* audytu,
* danych finansowych,
* danych regulowanych,
* systemów back-office,
* transakcji biznesowych,
* raportowania zgodności.

### ✅ NoSQL też może być bezpieczny, ale sprawdź

* model uprawnień,
* szyfrowanie,
* backupy,
* audyt zmian,
* kontrolę dostępu do dokumentów,
* spójność danych w scenariuszach awarii.

---

## 8. 🧰 Jakie kompetencje ma zespół?

Zadaj sobie pytania:

* Czy zespół dobrze zna SQL?
* Czy potraficie projektować indeksy i relacje?
* Czy macie doświadczenie z wybraną bazą NoSQL?
* Czy zespół rozumie konsekwencje denormalizacji?
* Czy będziecie umieli diagnozować problemy produkcyjne?

### 🟢 Ważna zasada

> Lepiej użyć dobrze znanej technologii, którą zespół potrafi utrzymać, niż modnej technologii, której nikt dobrze nie rozumie.

Wybór bazy danych to nie tylko decyzja architektoniczna. To także decyzja operacyjna.

---

## 9. 💸 Jakie będą koszty utrzymania?

Zadaj sobie pytania:

* Ile będzie kosztować hosting?
* Jak wyglądają backupy?
* Jak łatwo przywrócić dane?
* Czy potrzebujesz administratora bazy danych?
* Czy wybrana technologia ma dobre narzędzia monitoringu?
* Czy koszty rosną przewidywalnie wraz ze skalą?

### Sprawdź szczególnie

* koszt storage,
* koszt odczytów i zapisów,
* koszt transferu danych,
* koszt replikacji,
* koszt indeksów,
* koszt backupów,
* koszt migracji w przyszłości.

---

## 10. 🔮 Czy wybór będzie łatwy do zmiany później?

Zadaj sobie pytania:

* Czy aplikacja będzie silnie zależna od konkretnej bazy?
* Czy łatwo będzie zmigrować dane?
* Czy kod używa abstrakcji dostępu do danych?
* Czy dane są projektowane z myślą o przyszłości?
* Czy wybór bazy nie blokuje rozwoju produktu?

### Dobra praktyka

Oddziel logikę biznesową od szczegółów bazy danych.

```text
Controller / API
      ↓
Service / Use Case
      ↓
Repository / DAO
      ↓
Database
```

Dzięki temu łatwiej zmienić technologię albo dodać drugą bazę w przyszłości.

---

# 🧪 Prosty test decyzyjny

## Wybierz SQL, jeśli większość odpowiedzi brzmi „tak”

* ✅ Dane są relacyjne.
* ✅ Potrzebujesz JOIN-ów.
* ✅ Potrzebujesz transakcji.
* ✅ Spójność danych jest krytyczna.
* ✅ Schemat danych jest znany.
* ✅ Będziesz robić raporty i agregacje.
* ✅ Dane mają znaczenie finansowe, prawne lub operacyjne.

## Wybierz NoSQL, jeśli większość odpowiedzi brzmi „tak”

* ✅ Dane są dokumentowe lub półstrukturalne.
* ✅ Schemat często się zmienia.
* ✅ Dane są odczytywane jako całe dokumenty.
* ✅ Potrzebujesz bardzo szybkich zapisów.
* ✅ Skala pozioma jest ważna od początku.
* ✅ Możesz zaakceptować eventual consistency.
* ✅ Zapytania są proste i znane z góry.

## Rozważ podejście hybrydowe, jeśli

* 🧩 część danych jest transakcyjna,
* 📊 część danych służy do analityki,
* ⚡ potrzebujesz cache,
* 🔎 potrzebujesz wyszukiwarki pełnotekstowej,
* 📈 zapisujesz eventy lub logi,
* 🏦 główna domena wymaga SQL, ale niektóre funkcje lepiej pasują do NoSQL.

Przykład podejścia hybrydowego:

```text
PostgreSQL → dane transakcyjne
Redis      → cache i sesje
MongoDB    → dokumenty i elastyczne profile
Elasticsearch / OpenSearch → wyszukiwanie
Kafka      → eventy
```

---

# 🧱 Przykładowe scenariusze

## 🛒 Sklep internetowy

Najczęściej dobry wybór:

* SQL dla zamówień, płatności, klientów, produktów i stanów magazynowych,
* Redis dla cache,
* Elasticsearch / OpenSearch dla wyszukiwania produktów,
* event store lub kolejka dla zdarzeń biznesowych.

## 📱 Aplikacja społecznościowa

Możliwe podejście:

* NoSQL dla feedów, lajków, aktywności i profili,
* SQL dla kont użytkowników, płatności i uprawnień,
* grafowa baza danych dla relacji społecznościowych, jeśli są kluczowe.

## 🏦 System finansowy

Najczęściej dobry wybór:

* SQL jako główne źródło prawdy,
* silne transakcje,
* audyt,
* backupy,
* ścisła kontrola dostępu.

## 📊 System logów i telemetryki

Najczęściej dobry wybór:

* NoSQL, time-series database lub system wyspecjalizowany,
* szybkie zapisy,
* partycjonowanie po czasie,
* retencja danych,
* agregacje analityczne.

---

# 🧠 Najważniejsze pytanie końcowe

> **Czy baza danych wspiera naturalny sposób, w jaki aplikacja zapisuje, czyta, zmienia i chroni dane?**

Jeśli odpowiedź brzmi „tak”, prawdopodobnie jesteś blisko dobrego wyboru.

---

# ✅ Finalna checklista przed decyzją

* [ ] Czy znam główne encje systemu?
* [ ] Czy wiem, jakie relacje istnieją między danymi?
* [ ] Czy wiem, które dane muszą być silnie spójne?
* [ ] Czy znam najczęstsze zapytania aplikacji?
* [ ] Czy wiem, jak system będzie skalowany?
* [ ] Czy wiem, jak będą wyglądały backupy i recovery?
* [ ] Czy zespół potrafi utrzymać wybraną bazę?
* [ ] Czy rozumiem koszty operacyjne?
* [ ] Czy decyzja nie blokuje przyszłego rozwoju?
* [ ] Czy mam plan migracji, jeśli założenia się zmienią?

---

# 🏁 Rekomendacja praktyczna

Jeżeli nie masz silnych powodów, aby wybrać NoSQL, a system operuje na danych biznesowych, relacjach i transakcjach, **zacznij od SQL**.

Jeżeli dane są bardzo elastyczne, dokumentowe, rozproszone lub wymagają masowego zapisu przy prostych odczytach, **rozważ NoSQL**.

W wielu realnych systemach najlepsze rozwiązanie to nie „SQL albo NoSQL”, ale:

> **SQL jako stabilne źródło prawdy + wyspecjalizowane bazy NoSQL do konkretnych problemów.**
