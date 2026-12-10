# Superstore PBIP: praca projektowa w Power BI z kontrolą wersji

Projekt w formacie PBIP (TMDL + PBIR), który pokazuje, jak wygląda praca zespołowa nad raportem Power BI w Gicie: kilka osób, kilka podejść do analizy, równoległe gałęzie, scalanie, konflikty i wersje raportu.


## 1. Opis i cele projektu

### 1.1 Opis projektu

Projekt powstał jako ćwiczenie portfolio. Zamiast jednego raportu zbudowanego w całości przez jedną osobę, symuluje pracę trzech analityków na wspólnym modelu semantycznym. Każdy z nich pracuje we własnej gałęzi Gita i stosuje inne podejście do analizy w Power BI. Na koniec prace zostały scalone, a z gotowej wersji powstała osobna gałąź z widokiem stworzonym pod urządzenia mobilne typu tablet (Kanwa 1000:1600).

Dane pochodzą z przykładowego zbioru Superstore (sprzedaż, klienci, produkty, regiony). Model zbudowano jako gwiazdę z tabelą faktów `FactSales` i wymiarami `DimCustomer`, `DimProduct`, `DimLocation`, `DimRegion`, `DimSegment`, `DimShipMode` oraz kalendarzem `Date`.

Projekt zrealizowano w Power BI Desktop w formacie PBIP, a pliki edytowano także w Visual Studio Code. Model opisuje TMDL, a raport PBIR, dzięki czemu zmiany są czytelne w diffach i można je scalać.

### 1.2 Cel główny

Pokazać, że rozumiem, jak wygląda praca projektowa nad raportem Power BI: podział na model i raport, równoległa praca w gałęziach, rozwiązywanie konfliktów oraz różne techniki analityczne stosowane w zależności od potrzeby.

### 1.3 Cele szczegółowe

1. **Praca z Gitem i PBIP.** Odtworzyć cykl rozejście gałęzi, scalenie przez pull request, rozwiązanie konfliktu i tagowanie wersji.
2. **Trzy podejścia do analizy.** Zastosować obliczenia wizualne, grupy obliczeń i funkcje DAX tam, gdzie każde z nich ma sens, i opisać różnice.
3. **Wiele wersji jednego raportu.** Przygotować wersję desktopową i wersję pod widok mobilny w osobnych gałęziach.
4. **Dokumentacja decyzji.** Opisać problemy napotkane po drodze i sposób ich rozwiązania.

### 1.4 Przyjęte zasady

- Model semantyczny jest wspólny dla wszystkich gałęzi. Każda strona raportu należy do jednej gałęzi i jednej "osoby".
- Gałąź `main` zawiera ukończoną wersję desktopową. Wersje alternatywne żyją w osobnych gałęziach i nie są scalane do `main`.
- Zmiany w plikach TMDL i JSON są commitowane małymi krokami z opisowymi komunikatami.
- Tam, gdzie wynik zależy od ograniczeń danych lub platformy, jest to opisane wprost (sekcje 2.3 i 5.3).

## 2. Praca z Gitem i napotkane problemy

### 2.1 Podział pracy

| Gałąź | "Osoba" | Strona | Podejście |
|---|---|---|---|
| `Customer-Page` | Analityk klienta | Klienci | obliczenia wizualne (visual calculations) |
| `Product-Page` | Analityk produktu | Produkty | grupa obliczeń (calculation group `Time Calc`) |
| `main` | scalenie | wszystkie strony | wersja ukończona, tag `v1.0-final` |
| `Mobile-View` | widok mobilny | wersja pod telefon lub tablet | tag `v1.0-mobile` |


```mermaid
gitGraph
    commit id: "Model danych"
    branch Customer-Page
    commit id: "Strona Klienci"
    checkout main
    branch Product-Page
    commit id: "Strona Produkty"
    checkout main
    merge Customer-Page
    merge Product-Page
    commit id: "Naprawa po konfliktach" tag: "v1.0-final"
    branch Mobile-View
    commit id: "Widok mobilny" tag: "v1.0-mobile"
```

Diagram jest uproszczony. Faktyczna historia zawiera dodatkowe gałęzie robocze użyte do naprawy scalenia, które po zakończeniu zostały usunięte.

### 2.2 Napotkane problemy i decyzje

Scalenie dwóch gałęzi, które zmieniały te same pliki, wygenerowało konflikty. Pliki ze znacznikami konfliktu trafiły do `main`, przez co Power BI Desktop nie otwierał projektu. Naprawa wymagała kilku iteracji.

| Nr | Plik | Problem | Rozwiązanie |
|---|---|---|---|
| 1 | `report.json` | Obie gałęzie zmieniły nazwę pliku motywu (`customTheme` i `resourcePackages`), znaczniki konfliktu w pliku JSON | Wybór jednej nazwy motywu w obu miejscach, spójnie z plikiem w `RegisteredResources` |
| 2 | `pages.json` | Obie gałęzie dopisały swoją stronę do `pageOrder` | Ręczne połączenie: wszystkie identyfikatory stron w jednej liście, jeden `activePageName` |
| 3 | `MeasureFolder.tmdl` | *Accept Both* skleił dwie wersje tabeli: zdublowane `lineageTag`, miary i `annotation`, przez co parser nie widział partycji tabeli | Odtworzenie pliku z jednej gałęzi i dopisanie miar z drugiej |
| 4 | `model.tmdl` | Zdublowana adnotacja `PBI_ProTooling` | Pozostawienie jednej adnotacji z pełną listą wartości |
| 5 | pliki `.tmdl` | Błąd "UTF-8 BOM": narzędzia zapisały plik z BOM, a Power BI wymaga UTF-8 bez BOM | Zapis w UTF-8 bez BOM i ustawienie `files.encoding` w VS Code |
| 6 | `model.tmdl` | Właściwość Bravo zawierała lokalną ścieżkę z nazwą użytkownika Windows | Usunięcie właściwości przed upublicznieniem repozytorium |
| 7 | `pl-PL.tmdl`, `DAXQueries`, `TMDLScripts` | Pliki generowane przez Desktop, w których konflikt nie wymagał decyzji merytorycznej | Przywrócenie z gałęzi bez konfliktu |

### 2.3 Wnioski z pracy z PBIP w Gicie

| Obserwacja | Konsekwencja |
|---|---|
| Strony i wizualizacje leżą w osobnych folderach, ale lista stron (`pages.json`) i motyw (`report.json`) są wspólne | Konflikt prawie zawsze dotyczy plików wspólnych, a nie samych stron |
| Rozwiązanie konfliktu opcją *Accept Both* działa dla dopisanych elementów, ale nie dla całych tabel TMDL | Po takim scaleniu trzeba sprawdzić duplikaty miar, `lineageTag` i adnotacji |
| Desktop przepisuje część plików przy każdym zapisie (`pl-PL.tmdl`, `diagramLayout.json`, `activePageName`) | Takie zmiany warto commitować osobno jako `chore:` |
| Przed zmianą gałęzi trzeba zamknąć Desktop | Inaczej Desktop może nadpisać pliki podmienione przez Gita |
| Power BI Desktop ma układ telefonu, ale nie ma osobnego układu tabletu | Wersja pod tablet to zmiana rozmiaru strony lub osobna gałąź z układem telefonu |

## 3. Model danych

### 3.1 Struktura modelu

| Tabela | Rola | Opis |
|---|---|---|
| `FactSales` | tabela faktów | sprzedaż, ilość, rabat, zysk; relacje z wymiarami |
| `DimCustomer` | wymiar | klienci |
| `DimSegment` | wymiar | segmenty klientów (Consumer, Corporate, Home Office) |
| `DimProduct` | wymiar | produkty, kategorie i podkategorie |
| `DimLocation`, `DimRegion` | wymiar | lokalizacje, stany i regiony |
| `DimShipMode` | wymiar | tryb wysyłki |
| `Date` | wymiar | kalendarz wygenerowany narzędziem Bravo (SQLBI), oznaczony jako tabela dat |
| `MeasureFolder` | tabela miar | przechowuje miary DAX |
| `Time Operations` | grupa obliczeń | elementy czasowe (Current, YTD, PY, YoY %) |
| `Customer Sales`, `Displayed Measure`, `Sales Values` | pola parametru | Zebranie miar w celu tworzenia wykresów dynamicznych |

### 3.2 Relacje

```mermaid
flowchart LR
    DimCustomer --> FactSales
    DimProduct --> FactSales
    DimLocation --> FactSales
    DimShipMode --> FactSales
    Date --> FactSales
```

| Z tabeli | Kolumna | Do tabeli | Kolumna | Status |
|---|---|---|---|---|
| `FactSales` | `OrderDate` | `Date` | `Date` | aktywna |
| `FactSales` | `ShipDate` | `Date` | `Date` | nieaktywna (`USERELATIONSHIP`) |

### 3.3 Decyzje projektowe

- **Aktywna relacja po dacie zamówienia, nieaktywna po dacie wysyłki.** Dzięki temu analiza domyślnie odpowiada na pytanie "kiedy sprzedano", a sprzedaż według daty wysyłki liczy miara z `USERELATIONSHIP`.
- **Kalendarz z Bravo oraz grupa obliczeń zamiast wielu miar czasowych.** Jeden element grupy obsługuje wiele miar i wizualizacji, więc nie ma osobnych miar `Sales YTD`, `Sales PY` itp.
- **Jawne miary zamiast niejawnych.** Model ma wyłączone miary niejawne (`discourageImplicitMeasures`), bo grupy obliczeń działają wyłącznie na jawnych miarach.
- **Miary w jednej tabeli `MeasureFolder`.** Ułatwia to znalezienie miar i ogranicza konflikty w plikach TMDL.

### 3.3.1 Ważniejsze miary

| Miara | Zastosowanie |
|---|---|
| `Sales Amount`, `Total Quantity`, `Total Discount`, `Total Profit`, `Total Transactions` | miary bazowe |
| `Average Order Value` | średnia wartość zamówienia |
| `Profit Margin %` | marża jako zysk podzielony przez sprzedaż |
| `Sales PY`, `YoY%` | klasyczne porównanie z poprzednim rokiem (w kontraście do grupy obliczeń) |
| `MoM` | zmiana miesiąc do miesiąca |


### 3.4 Ograniczenia modelu

- Dane zamówień kończą się 30.12.2017, a daty wysyłki sięgają 3.01.2018. Kalendarz zawiera więc kilka dni 2018 roku bez sprzedaży, które wyklucza się filtrem roku.
- Elementy czasowe grupy obliczeń (YTD, PY, YoY %) wymagają wybranego jednego roku w kontekście filtra. Bez niego wyniki są mylące.
- Element `YoY %` nie ma sensu dla miar procentowych (np. `Profit Margin %`), bo daje procent z procentu.

## 4. Raport

### 4.1 Klienci

Przed scaleniem

<img width="1152" height="725" alt="Strona1" src="https://github.com/user-attachments/assets/7022e9ca-2a2d-40b7-8322-d4914748dc92" />

Ukończona finalna wersja


<img width="1327" height="730" alt="FinishedPage1" src="https://github.com/user-attachments/assets/70e453b2-b94f-4d70-9153-ba31f1a32c15" />
<img width="1372" height="720" alt="FinishedPage1b" src="https://github.com/user-attachments/assets/907970ef-5abd-47ac-85d0-446a85860bd5" />


Strona analityka klienta, zbudowana w gałęzi `Customer-Page`.

- **Tabela Klientów** - Tabela pozwalająca zobaczyć Nazwiska klientów i ich segment według różnych miar.
- **Wykres Słupkowy** - Wykres pokazuje segmenty klientów według różnych miar
- **Wykres Liniowy** - Sprzedaż w kolejnych kwartał wzbogacona o tooltip pokazujący kolejne miesiące i MoM%

### 4.2 Produkty 

Przed scaleniem

<img width="1147" height="728" alt="Strona2" src="https://github.com/user-attachments/assets/468ad8f8-9f5b-4131-bb0e-9c8b6a4f1341" />

Ukończona finalna wersja

<img width="1346" height="718" alt="Finished Page2" src="https://github.com/user-attachments/assets/9e87621e-7459-4488-a211-01ece0a73256" />
<img width="1346" height="722" alt="Finished page2b" src="https://github.com/user-attachments/assets/d2102448-379d-4a6b-bbdc-52e91f7ee135" />


Strona analityka produktu, zbudowana w gałęzi `Product-Page`.

- **Fragmentatory i Parametry Pola** - przełącza elementy grupy obliczeń (Current, PY, YoY %) dla kart KPI, Przełącznie między grupami produktów ABC. Znajdują się one obok wykresów których dotyczą
- **Wykres liniowy** - bieżący rok kontra poprzedni, bez dodatkowych miar lecz z fragmentatorem kategorii.
- **Wykres słupkowy** - które kategorie rosną (element YoY % z formatem procentowym).
- **Macierz "trzy widoki czasu"** - kategorie w wierszach, elementy grupy obliczeń w kolumnach, wiele miar z parametrem pola.



### 4.4 Wersja mobilna 

Osobna gałąź utworzona z ukończonej wersji. Pokazuje budowę nowej wersji na istniejących zasobach. Zmianie uległa szata wizualna z zachowaniem pierwotnej palety. Strona jest wyszukiwarką klientów która ma wspomóc rozmowę pracowników sprzedaży z konkretnymi klientami. Wymiary 1600:1000 służą zachowaniu istniejących elementów i dopasowaniu ich do urządzeń typu tablet. 

<img width="443" height="662" alt="MobilePage" src="https://github.com/user-attachments/assets/aabd71e9-3469-4009-93b0-2c58551ec4c4" />


- **Wyszukiwarka i fragmentatory** - Pozwalają zidentyfikować konkretnych klientów klientów 
- **Tabela klientów** - Zachowana z wersji desktopowej. Dodane zostały dane lokalizacyjne klientów by uniknąć pomylenia klientów którzy nazywają się tak samo.
- **KPI** - Pokazują sprzedaż i zamówienia danego klienta.  
- **Tabela produktów** -  pozuje dokonane zakupy i ich kwoty.
- **Wykres kolumnowy** - Pozwala określić preferowany sposób dostawy


## 5. Wnioski

### 5.1 Porównanie podejść

| Podejście | Gdzie użyte | Zalety | Ograniczenia |
|---|---|---|---|
| Obliczenia wizualne | Klienci | szybka analiza ad hoc, brak zmian w modelu, brak konfliktów w TMDL | logika jest związana z jedną wizualizacją i nie da się jej użyć ponownie |
| Grupa obliczeń | Produkty | jedna definicja obsługuje wiele miar, brak mnożenia miar czasowych | wymaga jawnych miar, wybranego roku i uwagi przy miarach procentowych |
| Funkcje DAX / klasyczne miary | **[UZUPEŁNIJ]** | czytelny kod, możliwość ponownego użycia | więcej obiektów w modelu, ryzyko konfliktów w plikach TMDL |

### 5.2 Wnioski z pracy w zespole

1. **Podział na strony ogranicza konflikty, ale ich nie eliminuje.** Pliki wspólne (`pages.json`, `report.json`, `model.tmdl`) zawsze są punktem zapalnym.
2. **Obiekty modelu warto dodawać w osobnych plikach.** Konflikty w jednej dużej tabeli miar są trudniejsze do rozwiązania niż w osobnych plikach.
3. **Po każdym scaleniu trzeba otworzyć projekt w Desktopie.** Zielony status pull requestu nie gwarantuje, że pliki TMDL i JSON są poprawne.
4. **Dokumentacja decyzji jest częścią projektu.** Opis problemów (sekcja 2.2) jest tak samo ważny jak sam raport.

### 5.3 Ograniczenia

- Projekt symuluje pracę trzech osób, ale wszystkie zmiany wykonuje jedna osoba, więc część konfliktów została wywołana celowo lub wynikała z braku wprawy z Gitem.
- Dane są przykładowe i kończą się w 2017 roku, więc wnioski analityczne mają charakter demonstracyjny.
- Power BI Desktop nie oferuje osobnego układu tabletu. Wersja pod tablet to zmiana rozmiaru strony albo układ telefonu.


