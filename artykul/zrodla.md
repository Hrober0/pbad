# Źródła: co z nich bierzemy i gdzie to jest

Sprawdzenie z 28.11.2026. Dla każdego źródła:

- czy je przeczytaliśmy,
- gdzie je cytujemy,
- czy źródło naprawdę to mówi i w którym miejscu,
- z którymi naszymi wynikami można je porównać.

Klucze to klucze z [bibliografia.bib](bibliografia.bib).

**Teksty źródeł:** wyciągnięte z PDF-ów pliki `.txt` są w [zrodla/teksty/](zrodla/teksty/). Folder jest w `.gitignore`, bo to cudze teksty i nie wrzucamy ich do repozytorium. Strony i rozdziały niżej odnoszą się do wersji, z której jest plik tekstowy (dla prac z arXiv to numeracja arXiv, a w wersji czasopisma może być inna).

**Nasze wyniki**, do których się odwołujemy:

- H1: [eksperyment/selected/H1/opracowanie.md](../eksperyment/selected/H1/opracowanie.md)
- PB2: [eksperyment/selected/H2/opracowanie.md](../eksperyment/selected/H2/opracowanie.md) (numery § z tego pliku)

## Podsumowanie

| Klucz | Przeczytane | Gdzie cytujemy | Potrzebne? |
|---|---|---|---|
| shi2025survey | całość (arXiv 2407.15186v5) | wstęp 1.1, luka | **kluczowe** |
| gao2024dailsql | całość (PDF VLDB) | wstęp 1.1 | **kluczowe** (porównanie z H1) |
| bhaskar2023ambiqt | całość (ACL Anthology) | wstęp 1.3 | przydatne |
| saparina2024ambrosia | całość (arXiv 2406.19073v2) | wstęp 1.3 | przydatne |
| dong2025practiq | całość (arXiv 2410.11076v2) | wstęp 1.3, luka | **kluczowe dla PB2** |
| liu2023nalspatial | tylko streszczenie | wstęp 1.2, metoda (kategorie pytań) | **kluczowe** (źródło kategorii) |
| zhang2024gssql | tylko streszczenie | wstęp 1.2 | przydatne, można usunąć |
| jiang2024chatgpt | całość (MDPI) | wstęp 1.2 | **kluczowe** (najbliższe naszemu ustawieniu) |
| wang2025gpt | całość (MDPI) | wstęp 1.2 | **kluczowe** (porównanie z H1) |
| yu2025monkuu | tylko streszczenie | wstęp 1.2 | przydatne (PB2: dopytanie) |
| hou2026geosqleval | całość (arXiv 2509.25264v2) | wstęp 1.2, luka | **kluczowe** |
| kazazi2026questions | całość (arXiv 2510.21045v3) | wstęp 1.2, metoda (kategoria M) | **kluczowe** (najwięcej punktów do Dyskusji) |
| hussein2025spatial | całość (PDF VLDB) | wstęp 1.2 | przydatne, można usunąć |
| li2023autonomous | całość (arXiv 2305.06453v2) | wstęp 1.2 | przydatne |
| ji2025foundation | całość (arXiv 2505.17136v1) | wstęp 1.2 | **kluczowe** (uzasadnienie „model tłumaczy, baza liczy”) |
| bhandari2023geospatially | całość (arXiv 2310.13002v1) | wstęp 1.3 | **kluczowe** (najbliższa praca o „near”) |
| osullivan2024metric | **tylko streszczenie** (brak otwartej wersji) | wstęp 1.3 | **kluczowe**, ale cytować tylko to, co w streszczeniu |
| fisher1991near | **tylko opisy w innych pracach** | wstęp 1.3 | przydatne, można usunąć |
| worboys2001nearness | całość (wersja autorska) | wstęp 1.3 | **kluczowe** |
| montello2003downtown | całość | wstęp 1.3 | **kluczowe** (jedyne źródło do „w centrum”) |
| carlson2005near | **tylko streszczenie** | wstęp 1.3 | **kluczowe** (odpowiednik naszego głównego efektu) |
| aflaki2022trafalgar | całość (LIPIcs, open access) | wstęp 1.3 | przydatne (progi w metrach) |

**Do zrobienia przed oddaniem:**

1. **Monkuu.** Teza „więcej schematu nie zawsze lepiej” z [przeglad-literatury.md](../przeglad-literatury.md) nie jest w streszczeniu. Usunęliśmy ją z tekstu. Jeśli chcemy ją przywrócić, trzeba sprawdzić pełny tekst przez dostęp biblioteki PW.
2. **GS-SQL.** Teza „pomiary są łatwiejsze niż złożone relacje” z przeglądu literatury nie jest w streszczeniu. Usunęliśmy ją. Kategorię M opieramy teraz na Khosravi Kazazi i in. (ich „spatial measurement tasks”, Sec. 4.2.1). Pełny tekst GS-SQL jest w IEEE (dostęp PW).
3. **O'Sullivan i in., Carlson i Covey, Fisher i Orf.** Przeczytaliśmy tylko streszczenia albo opisy w innych pracach, więc nie podajemy z nich szczegółów ani liczb.
4. **Agent Reach.** Narzędzie zadziałało dla 3 źródeł (Shi, Gao, AmbiQT), ale ucinało tekst do ok. 20 tys. znaków. Przy kilku równoległych zapytaniach zablokowało się limitem na godzinę. Resztę pobraliśmy bezpośrednio (curl + pdftotext). Dane bibliograficzne sprawdziliśmy w Crossref.

---

## 1. Co poprawiliśmy w tekście po sprawdzeniu

| Gdzie | Było | Problem | Jest teraz |
|---|---|---|---|
| wstęp 1.1, DAIL-SQL | „najlepiej działał opis w postaci kodu SQL” | częściowo: zalecają kod SQL **albo** format OpenAI; GPT-4 bez przykładów wolał najprostszy format | zalecenie obu formatów, przykłady dobrane po podobieństwie pytania i SQL, liczby 72,3 → 82,4% |
| wstęp 1.1, Shi + Gao | „nie rozdzielają wpływu struktury, opisu danych i przykładów” | przesada: Gao rozdzielają opis i przykłady, Shi opisuje wpływ przykładowych danych | „nie porównują w jednym eksperymencie… tym bardziej dla danych przestrzennych” |
| wstęp 1.2, GS-SQL | „proste pomiary są łatwiejsze” | niesprawdzone (nie ma w streszczeniu) | usunięte |
| wstęp 1.2, Jiang i Yang | „przy łączeniu kilku tabel” | słabe były **złączenia przestrzenne**, a pytanie o 4 tabele wyszło dobrze | „złączenia przestrzenne (73% wobec 93–100%)” |
| wstęp 1.2, Wang i in. | brak informacji o bazie | baza to SpatiaLite, a największy zysk dał opis funkcji bazy | dopisane SpatiaLite i liczby 50 → 85% |
| wstęp 1.2, Monkuu | „więcej informacji o schemacie nie zawsze lepiej” | niesprawdzone | wersja ze streszczenia (RAG gubi informacje) |
| wstęp 1.2, GeoSQL-Eval | „duży zestaw testowy” | GeoSQL-Eval to platforma oceny, a zestaw to GeoSQL-Bench | poprawione |
| wstęp 1.2, Khosravi Kazazi | brak etapu planowania | jest agent planujący | dopisane „planują”, wynik 87,7% |
| wstęp 1.2, Hussein | „przegląd” | to 4-stronicowy tutorial VLDB | „tutorial” |
| wstęp 1.2, Ji i in. | „często mylą się” | autorzy podają ok. 0,6–0,66 trafności | podana liczba i WKT |
| wstęp 1.3, AmbiQT | „kilka interpretacji” | dokładnie dwie, ze schematu (kolumny, tabele) | poprawione |
| wstęp 1.3, AMBROSIA | „nieostrość, czyli słowa bez jednej wartości” | **błąd**: u nich nieostrość to niepewność, o które obiekty chodzi (bank czy oddział) | poprawiona definicja |
| wstęp 1.3, PRACTIQ | „system powinien dopytać” | częściowo: czasem ma podać zapytanie z kilkoma interpretacjami; jest kategoria „niejasne kryteria” | dopisane obie rzeczy |
| wstęp 1.3, Bhandari | „większe modele radziły sobie lepiej” | **błąd**: test „near” był tylko na LLaMA-13B; wielkość modelu dotyczy innego eksperymentu | poprawione, dodane ograniczenia (jedna skala, angielski) |
| wstęp 1.3 | brak | brakowało najbliższej pracy | dodane O'Sullivan i in. 2024 i Aflaki i in. 2022 |
| luka | „Claude pojawia się rzadko” | PRACTIQ i GeoSQL-Eval testują Claude | dodane jako wyjątki |
| metoda, kategoria M | „na podstawie GS-SQL” | niesprawdzone | „dodaliśmy sami; podobną kategorię mają Khosravi Kazazi i in.” |

---

## 2. Źródła po kolei

Przy każdym źródle: co cytujemy (z miejscem w źródle) i co można porównać z naszymi wynikami w Dyskusji.

### shi2025survey: Shi i in., przegląd text-to-SQL z LLM

Plik: `zrodla/teksty/shi2025survey.txt` (arXiv v5, strony „1:N”).

**Co cytujemy:**

- Historia: reguły → sieci neuronowe → LLM. §1, s. 2 i rys. 2: *„Initially, template-based and rule-based methods were employed… PLMs naturally evolve into LLMs.”*
- Dwie grupy metod: §2.1, s. 4: *„prompt engineering and fine-tuning”*.
- Sposób opisu bazy wpływa na wynik: §4.1.1, s. 12–13 (przykład C3: spadek przy nieuporządkowanym opisie).
- Najczęstsze błędy to dopasowanie do schematu: §8.1, s. 28: *„the average error rate in schema-linking is the highest, at 29%-49%.”*
- Trudność oceny: §3.2, s. 7–8: *„EM metric often underestimates”*, *„EX may also overestimate”*.
- Dominacja GPT-4: §6.1.1, s. 24: *„GPT-4 is also the most common base model”*.

**Do Dyskusji:**

- H1, opis danych pomógł: s. 13: *„Sample data is effective, pluggable, and worth consideration.”*
- H1, struktura (K1) nie pomogła: §4.1.2, s. 13: *„Redundant and unrelated schema items probably distract LLM”*. Kontra w §7.3, s. 27: nowe modele są coraz bardziej odporne na nadmiar kolumn.
- H1, wskazówka pomogła jednym pytaniom, a zaszkodziła innym: s. 13: *„more samples are not always better”* (ACT-SQL).
- H1, koszt K3: §4.2.2, s. 19: *„A trade-off between accuracy and token-cost”*.
- PB2: §8.2.5, s. 29: niejasność komplikuje ocenę, gdy kilka różnych zapytań daje poprawne odpowiedzi.

### gao2024dailsql: Gao i in., DAIL-SQL

Plik: `zrodla/teksty/gao2024dailsql.txt`.

**Co cytujemy:**

- Osobne porównanie opisu bazy, doboru przykładów i ich układu: streszczenie, s. 1132.
- Zalecenie opisu w postaci kodu SQL albo formatu OpenAI: §5, s. 1143. Uwaga, §4.2, s. 1138: GPT-4 bez przykładów wolał najprostszy format.
- Przykłady dobierane po podobieństwie pytania i SQL: §3.3, s. 1137.
- Koszt i długość promptu: §4.5, s. 1142.

**Do Dyskusji:**

- **H1, K2 → K3 (+12 pp):** tab. 2, s. 1139: GPT-4 na Spider 72,3% bez przykładów → 82,4% z 5 przykładami (+10 pp). Bardzo podobny przyrost.
- **H1, K0 → K1 (struktura nie pomogła):** §4.2, s. 1138: *„a powerful LLM can mitigate the complexities associated with representation design.”*
- **H1, ten sam kontekst raz pomaga, raz szkodzi:** §4.2: klucze obce podnoszą trafność o 0,6–2,9%, ale w jednym układzie z GPT-4 obniżają (−0,2%).
- **Ich prompty nie zawierają opisu zawartości danych**, tylko `CREATE TABLE` i klucze. To pozwala nam powiedzieć, że K2 jest tym, czego tam nie badano.

### bhaskar2023ambiqt: Bhaskar i in., AmbiQT

Plik: `zrodla/teksty/bhaskar2023ambiqt.txt`.

**Co cytujemy:**

- Dwie poprawne interpretacje na pytanie: §1, s. 7053. Rodzaje niejasności (kolumna, tabela, złączenie, agregat): tab. 1, s. 7055.
- Jedna interpretacja, warianty różnią się zapisem: §1, s. 7054: *„Most outputs are small lexical tweaks of the top choice”*. §6.3, s. 7060: *„the model is naturally biased towards one of the two alternatives.”*

**Do Dyskusji:**

- **PB2, powtarzalność:** §6.3, s. 7060: *„skewed token probabilities. This causes the sampled hypotheses to be often identical.”* To pasuje do naszych 10 prawie identycznych prób.
- Ich niejasność dotyczy nazw w schemacie, a nie wartości liczbowych, więc nie jest to bezpośrednie porównanie z „w pobliżu”.

### saparina2024ambrosia: Saparina i Lapata, AMBROSIA

Plik: `zrodla/teksty/saparina2024ambrosia.txt` (arXiv v2).

**Co cytujemy:**

- Definicja nieostrości: §3.2, s. 4: *„Vagueness occurs when context creates uncertainty about which set of entities is being referred to.”* (Uwaga: nie chodzi o wartości liczbowe.)
- Modele rzadko zauważają niejasność: tab. 2, §4.1, s. 8. Najlepszy model ma 31% trafień na pytaniach niejasnych wobec 66% na jasnych. Odsetek odpowiedzi, które znalazły wszystkie interpretacje, wynosi co najwyżej 1,9%.

**Do Dyskusji:**

- **PB2, jedna interpretacja:** tab. 4, s. 9: wyraźna preferencja jednej interpretacji (np. >97% w jednym typie).
- **PB2, model nie zgłasza niejasności (nasze 11/560):** zgodne z ich wynikiem ≤1,9%. Ich modele były przy tym wprost uprzedzone, że pytanie może być niejasne, a nasz nie był.
- Ograniczenia, §5, s. 10: w prompcie była cała zawartość bazy (*„upper bound”*). To nawiązanie do naszego K2.

### dong2025practiq: Dong i in., PRACTIQ

Plik: `zrodla/teksty/dong2025practiq.txt` (arXiv v2, numeracja inna niż w NAACL).

**Co cytujemy:**

- Rozmowy z dopytaniem: streszczenie.
- Kategoria „Ambiguous Filter Criteria”: tab. 2, s. 3 (przykład „Underage”). Dodatek E.3, s. 17: *„Replacing specific filter values with relative terms like ‘little/large,’ ‘young/old’.”*
- Nie zawsze warto dopytywać: §3.2.1, s. 5: *„it is not always helpful for the assistant to ask clarification questions.”*
- Testują Claude 3 Haiku, Claude 3 Sonnet i Claude 3.5 Sonnet: §5, s. 7.

**Do Dyskusji:**

- **PB2, model podaje przyjętą wartość zamiast dopytać (556/560):** zgodne z ich podejściem, że czasem lepiej odpowiedzieć z jawnym założeniem.
- **PB2, model nie zgłasza niejasności:** §5, s. 8: rozpoznanie niejasności to trudne zadanie (<60% dla większości modeli, Claude 3.5 Sonnet 77,4%). U nich model był o to pytany wprost, a u nas nie. To tłumaczy nasze 11/560.
- **H1, opis zawartości danych:** §5, s. 7: dodanie wartości z komórek pomaga (*„improving cell value retrieval can be an important thing”*).

### liu2023nalspatial: Liu i in., NALSpatial

Przeczytane tylko streszczenie. Istnieje też dłuższa wersja: IEEE TKDE 37(4):2056–2070, 2025, DOI 10.1109/TKDE.2025.3525587.

**Co cytujemy:** cztery typy pytań (zakresowe, najbliższych sąsiadów, złączenia, agregacje) oraz system regułowy dla bazy SECONDO. Streszczenie: *„support range queries, nearest neighbor queries, spatial joins and aggregation queries.”*

**Do Dyskusji:** nic. To nie jest system z LLM.

### zhang2024gssql: Zhang i in., GS-SQL

Przeczytane tylko streszczenie (IJCNN 2024).

**Co cytujemy:** łączy dopasowanie schematu z modelowaniem znaczenia przestrzennego. Streszczenie: *„jointly model the schema item alignment and geospatial semantics”*. To wytrenowany parser, a nie LLM z promptem.

**Do Dyskusji:** nic pewnego. Można je usunąć, jeśli zabraknie miejsca.

### jiang2024chatgpt: Jiang i Yang

Plik: `zrodla/teksty/jiang2024chatgpt.txt` (to „Brief Report”).

**Co cytujemy:**

- Dane Nowego Jorku w PostGIS: §3.1.
- 45 pytań. Trafność: zwykłe 0,93, przestrzenne na jednej tabeli 1,0, złączenia przestrzenne 0,73 (tab. 1).

**Do Dyskusji:**

- **H1, K0 (model zna konwencje):** §3.4: *„ChatGPT assumed that the spatial unit to be meters, which is not mentioned anywhere in the database schema… bias from online training data.”* Odpowiada to temu, że nasz model rzutuje na `geography` już przy K0.
- **H1, złączenia najtrudniejsze:** tab. 1, 0,73. U nas kategoria J przy K0 to 2/12.
- **PB2, dowolne wartości parametrów:** §3.5, rys. 12: *„'0.01' was picked arbitrarily as the buffer size”*.
- **Prompt podobny do naszego K1/K2:** §3.2: `CREATE TABLE` plus kilka przykładowych wierszy, bez porównania wariantów.
- **Kontra do K3:** §5: zysk z przykładów *„tend not to be consistent”*.

### wang2025gpt: Wang i in.

Plik: `zrodla/teksty/wang2025gpt.txt`.

**Co cytujemy:**

- Baza SpatiaLite: §3.2, §4.1.
- Opis funkcji bazy i opisy geograficzne poprawiają trafność. Tab. 3 (GPT-4, zbiór 1): pełna metoda 85,0; bez opisu funkcji 50,0; bez opisów geograficznych 80,5.

**Do Dyskusji:**

- **H1, K1 nic nie dał, a u nich opis funkcji dał najwięcej:** §3.2: nazwy funkcji różnią się między bazami, a PostGIS model zna dobrze. To dobre wyjaśnienie naszego K0 ≈ K1.
- **Odpowiednik K2:** §3.5: model brał „Nanjing” za wartość w kolumnie, a jedno zdanie opisu tabeli to naprawiało. Tab. 7: same przykłady bez opisu mogą pogorszyć wynik (27 → 13).
- **Więcej kontekstu nie zawsze lepiej (nasze 58 → 52%):** §5.1: *„increasing the number of examples does not consistently improve performance”*. §5.2: opis funkcji czasem psuje odpowiedzi, które wcześniej były dobre.
- **Ocena po wyniku:** §4.3.

### yu2025monkuu: Yu i in., Monkuu

Przeczytane tylko streszczenie.

**Co cytujemy:** dynamiczne dopasowanie schematu oraz doprecyzowanie nazw geograficznych z użytkownikiem. Streszczenie: *„human-in-the-loop geographic disambiguation workflow”*. Wyniki ze streszczenia: 82,4% skuteczności w rozstrzyganiu nazw miejsc.

**Do Dyskusji:** PB2, nazwy potoczne. Model przyjmuje najbardziej znane znaczenie, a Monkuu w takiej sytuacji pyta użytkownika. To argument za dopytaniem.

### hou2026geosqleval: Hou i in., GeoSQL-Eval

Plik: `zrodla/teksty/hou2026geosqleval.txt` (arXiv v2).

**Co cytujemy:**

- GeoSQL-Bench: 14 178 zadań, 340 funkcji, 82 bazy (streszczenie).
- Składnia ≠ wynik: §1 i §4.2: *„syntax accuracy does not guarantee execution within the database”*.

**Do Dyskusji:**

- **Claude wypada dobrze:** tab. 10, §4.2. Claude 3.7 Sonnet ma najwyższy odsetek wykonanych zapytań wśród modeli ogólnych (0,877).
- **Kontra do naszych 100% wykonanych zapytań:** §4.7, rys. 22. U nich ok. 70% błędów to błędy funkcji PostGIS i składni. U nas pytania używają popularnych funkcji, więc błędy wynikają z treści danych OSM.
- **Wąskie gardło to dopasowanie do schematu:** §5.1.
- **PB2:** §4.5, rys. 17: niedookreślone pytania obniżają trafność. U nich „niedookreślone” znaczy np. brak SRID, a nie „w pobliżu”.
- **Mylenie geometry i geography to znany błąd:** §1, rys. 2. Nasz model robił to dobrze już przy K0.

### kazazi2026questions: Khosravi Kazazi i in.

Plik: `zrodla/teksty/kazazi2026questions.txt` (arXiv v3).

**Co cytujemy:**

- Agenci: §3.2. Wynik 87,7% (79/90 pytań przestrzennych): tab. 6, §3.3.1.
- Kategoria pomiarów (*„spatial measurement tasks”*): §4.2.1.

**Do Dyskusji (najwięcej trafnych porównań):**

- **H1, zbyt ścisłe zapytania → pusty wynik:** §5.3.1, ramka 7: *„filtered strictly on unit_name = 'Everglades', which was likely too restrictive”*. To ten sam mechanizm co nasz Stadion Narodowy i pomniki.
- **H1, `IS NOT NULL` a pusty napis:** §6, jako dalsza praca: *„normalizing missing-value representations”*.
- **Odpowiednik K2:** §3.1.3, tab. 1: automatyczny opis danych (przykładowe i unikalne wartości, liczba braków).
- **Podobne dane:** tab. 3, POI i drogi z OSM dla Pensylwanii.
- **Pojedynczy agent a nasz K3:** §5.3. Ich wersja z jednym agentem: 4/5, 2/5 i 0/5 na kolejnych poziomach trudności. Nasz jeden prompt przy K3 dał 11/12 na złączeniach. Obie próby są małe.
- **Pomiar w metrach:** §5.3.2 i §6. U nich były błędy z odległościami liczonymi na płaskim układzie EPSG:3857, a nasz model rzutował na `geography` w 83–88% zapytań.
- **PB2, dopytanie:** §6: *„the system should proactively ask the user for clarification”*.
- **Koszt:** §5.3: 11–20 tys. tokenów i 12–27 s na zapytanie.

### hussein2025spatial: Hussein, Hemdan, Mokbel

Plik: `zrodla/teksty/hussein2025spatial.txt`. To tutorial VLDB, 4 strony.

**Co cytujemy:** cztery sposoby użycia LLM. Streszczenie, §1 i rys. 1, s. 5451: *„from employing LLMs as is, to fine-tuning LLMs, to completely retrain LLM architectures, to modifying the LLM internals”*. Tekst nie dotyczy text-to-SQL.

**Do Dyskusji:** §2.2, s. 5451: gotowy model *„is still powerful for many spatial analysis tasks”*. To uzasadnia nasz wybór.

### li2023autonomous: Li i Ning, Autonomous GIS

Plik: `zrodla/teksty/li2023autonomous.txt` (arXiv v2).

**Co cytujemy:** prototyp LLM-Geo z GPT-4 pisze kod w Pythonie (streszczenie, §3).

**Do Dyskusji:**

- §6.1, s. 13: skuteczność *„about 80% based on GPT-4”* na ich przykładach, a większość błędów to zły kod.
- §6.1: *„incapable of knowing the data, such as map projections, data types, and attributes”*. To argument za naszym K2.
- §4.1, s. 7: model trzeba przypominać wskazówkami w prompcie. Pasuje do K3.
- §6.1: model pisze od zera funkcje dostępne w bibliotekach GIS. To argument za tym, żeby liczyła baza.

### ji2025foundation: Ji i in.

Plik: `zrodla/teksty/ji2025foundation.txt` (arXiv v1).

**Co cytujemy:**

- Trafność relacji topologicznych ok. 0,6–0,66 (GPT-4 z przykładami ponad 0,66; streszczenie).
- Model tłumaczy, a liczy baza: §7, s. 27: *„the mathematical computation makes LLMs less competent than spatial databases”*.

**Do Dyskusji:**

- **PB2, wstęp do „w pobliżu”:** §7, s. 27: *„Directional and distance relations introduce more vagueness in language use due to factors such as shape and scale.”*
- **PB2, skala:** §7: *„further investigation into multi-scale spatial relations is still needed”*. Nasze centrum, peryferie, miasta i wieś częściowo na to odpowiadają.
- **„W centrum” jako punkt z pamięci:** §6.3, s. 25–26: *„mismatch between crispy geometry and the vague human perception of place boundaries”*.
- **Kontekst zmienia odpowiedź:** §7, s. 27: zmiana preferowanej odpowiedzi przy różnych kontekstach pokazuje rozumowanie oparte na wiedzy ogólnej. To odpowiada naszemu wpływowi rodzaju obiektu i miejsca.

### bhandari2023geospatially: Bhandari i in.

Plik: `zrodla/teksty/bhandari2023geospatially.txt` (arXiv v1).

**Co cytujemy:**

- Test „near”: §5.1–5.2, s. 4, tylko LLaMA-13B (*„we only use the 13B variant”*).
- Brak związku dla „far from”: §5.2, tab. 2.

**Do Dyskusji:**

- **Współrzędne z pamięci:** tab. 1. Modele pamiętają współrzędne miast, co tłumaczy nasz punkt „centrum Warszawy” wpisany z pamięci (PB2, 48 zapytań).
- **Sformułowanie ma znaczenie:** §4.2: *„different prompts produce different outcomes”*. Porównaj z naszą różnicą między polskim a angielskim.
- **Luka, którą wypełniamy:** jedna skala i tylko angielski. §7 wymienia inne języki jako dalszą pracę.

### osullivan2024metric: O'Sullivan i in.

Przeczytane **tylko streszczenie** (ACM, brak otwartej wersji).

**Co cytujemy:** *„LLMs lack the ability to adapt the meaning of the words 'near' and 'far' to the appropriate scale when provided contextual reference points”* (streszczenie, sprawdzone ponownie 30.11.2026 przez OpenAlex). Nie wiemy, które modele badali ani jak bardzo się mylą: tego nie ma w streszczeniu.

**Do Dyskusji:** nasz wynik częściowo temu przeczy. „Duży park” skaluje się z miastem, a promień zależy od rodzaju obiektu. Częściowo potwierdza: 1000 m wszędzie poza centrum Warszawy, także na wsi, i 1 ha dla „małego parku” w każdym mieście.

### fisher1991near: Fisher i Orf

Przeczytane **tylko opisy w innych pracach**: Worboys 2001, §2 oraz Aflaki i in. 2022, §5.1.

**Co cytujemy:** studenci Kent State University; „near” i „close”; trzy grupy osób o różnym rozumieniu.

**Do Dyskusji:** ludzie różnią się między sobą, a model daje jedną wartość. Jest też „efekt obwarzanka”: budynków tuż obok nie nazywano „blisko”.

### worboys2001nearness: Worboys

Plik: `zrodla/teksty/worboys2001nearness.txt` (wersja autorska, worboys.org).

**Co cytujemy:**

- 22 pracowników Keele University: §3.
- Rozmyta granica: §4.1, streszczenie.
- Zależność od miejsca odniesienia: §6.2: *„the referent creates the scale in which the relation has context”*.

**Do Dyskusji:**

- **PB2, miejsce:** §6.2, rys. 10–11. „Blisko” nie jest symetryczne: z miejsca na skraju kampusu ta sama odległość jest „bliżej” niż z miejsca w centrum (0,36 wobec 0,77). U nas centrum Warszawy dostaje 500 m, a reszta 1000 m. Ludzie robią coś podobnego, ale płynnie.
- **Próg a przejście:** §6.2. U ludzi zależność od odległości ma kształt litery S, a model stawia twardy próg w `ST_DWithin`.

### montello2003downtown: Montello i in.

Plik: `zrodla/teksty/montello2003downtown.txt`.

**Co cytujemy:**

- 36 przechodniów w Santa Barbara: s. 193.
- Rysowanie obszaru „downtown” i jego środka: s. 194.
- Podstawy wyznaczania centrum (sprawdzone 30.11.2026 w PDF): *„The presence of commercial enterprises was a common reason”*; kilka osób: miejsce, gdzie chodzą (zapewne turyści) ludzie; jedna osoba: ratusz i sąd. 13 z 36 osób narysowało co najmniej jeden obszar wklęsły.
- Brak symetrii: *„participants' concepts of downtown were graded […] but not symmetric around the core”*.

**Do Dyskusji (bardzo dobre porównanie z „w centrum”, PB2 §5):**

- Na mapie celowo nie było granic administracyjnych (s. 194). Centrum w głowie to nie jednostka administracyjna. Nasz model też nigdy nie użył granicy dzielnicy (0/50).
- Obszar „na pewno centrum” miał średnio 600–800 m szerokości (s. 199). Koło modelu o promieniu 1,5 km (ok. 3 km średnicy) jest dużo większe, choć Santa Barbara jest dużo mniejsza od Warszawy.
- Centrum nie jest symetryczne wokół środka (s. 199–200). Model rysuje symetryczne koło wokół jednego punktu.
- *„The precise referent of 'downtown' may thus vary somewhat depending on contextual factors”* (s. 200–201).

### carlson2005near: Carlson i Covey

Przeczytane **tylko streszczenie**.

**Co cytujemy:** odległość dla „near” zależy od wielkości opisywanych obiektów. Badanie dotyczyło przedmiotów, a nie mapy. Streszczenie (sprawdzone 30.11.2026 przez OpenAlex): *„estimates of distance associated with both classes of terms were systematically influenced by the size of the objects”*. Kierunku (większy obiekt → większa odległość) streszczenie nie podaje, więc piszemy tylko „zależy”.

**Do Dyskusji:** u ludzi wielkość obiektu zmienia „w pobliżu”. To najsilniejszy czynnik także u modelu: kiosk 300 m, lotnisko 1000 m, apteka 500 m, szpital 2000 m (PB2 §3).

### aflaki2022trafalgar: Aflaki i in.

Plik: `zrodla/teksty/aflaki2022trafalgar.txt`. Uwaga: to analiza tekstów z internetu, a nie badanie z udziałem osób.

**Co cytujemy:** próg zależy od obiektu odniesienia (§5.1).

**Do Dyskusji:** liczby w metrach do zestawienia z modelem (§5.1):

- akceptowany próg dla „near” to ponad 1100 m, a dla „close to” 903 m,
- „close to” to ok. 1 km przy Pałacu Buckingham, a 123 m przy Hyde Parku.

Model przyjmuje 500 / 1000 / 2000 m.

---

## 3. Nasze wyniki a źródła: ściąga do Dyskusji

| Nasz wynik | Gdzie u nas | Zgodne z | Inne niż |
|---|---|---|---|
| K1 (struktura) nie pomógł, model zna konwencje | H1 „Wynik główny” | Gao §4.2; Jiang §3.4 (metry „z treningu”); Wang §3.2 (PostGIS znany) | Wang tab. 3 (opis funkcji SpatiaLite dał +35 pp) |
| K2 (opis danych) usuwa konkretne błędy | H1 „Ciekawe wyniki” 1 | Shi s. 13; Wang §3.5; PRACTIQ §5; Li §6.1; Khosravi Kazazi §3.1.3 | – |
| Więcej wiedzy → ściślejsze zapytania → pusty wynik | H1 pkt 2; PB2 §7.3 | Khosravi Kazazi §5.3.1 (Everglades) | – |
| Wskazówka pomaga jednym pytaniom, a psuje inne | H1 pkt 3; PB2 §7.6 | Gao §4.2 (klucze obce); Wang §5.2; Shi s. 13 | – |
| K2 → K3 +12 pp | H1 tabela | Gao tab. 2 (+10 pp z 5 przykładami) | Jiang §5 (przykłady niestabilne) |
| 100% wykonanych, błędy tylko w treści | H1 pkt 4 | GeoSQL-Eval §1, §4.2; Shi §3.2 | GeoSQL-Eval §4.7 (u nich ok. 70% błędów składni i funkcji) |
| Złączenia najtrudniejsze przy małym kontekście | H1 pkt 1 (J: 2/12) | Jiang tab. 1 (0,73) | – |
| Rzutowanie na `geography` już przy K0 | H1 pkt 5 | Jiang §3.4 | Khosravi Kazazi §6 (błędy EPSG:3857); GeoSQL-Eval rys. 2 |
| Jedna, okrągła, powtarzalna wartość | PB2 §2 A | AmbiQT §6.3; AMBROSIA tab. 4 | ludzie: Fisher i Orf (trzy grupy), Worboys (przejście w kształcie S) |
| Rodzaj obiektu zmienia wartość najmocniej | PB2 §3.2 | Carlson i Covey; Aflaki §5.1; Ji §7 | O'Sullivan (brak skalowania) |
| Miejsce: centrum Warszawy 500 m, reszta 1000 m | PB2 §8.1 | Worboys §6.2 (skraj a centrum) | O'Sullivan (częściowo); Worboys (u ludzi płynnie) |
| „W centrum” = koło 1,5 km wokół punktu z pamięci, nigdy dzielnica | PB2 §5 | Montello s. 194 (nie granica administracyjna); Bhandari tab. 1 (pamięć współrzędnych) | Montello s. 199 (600–800 m, niesymetryczne) |
| Model prawie nie zgłasza niejasności (11/560) | PB2 §9.6 | AMBROSIA tab. 2 (≤1,9%); PRACTIQ §5 (<60%) | PRACTIQ: Claude 3.5 Sonnet 77,4%, gdy pytany wprost |
| Model podaje przyjętą wartość (556/560) | PB2 §9.1 | PRACTIQ §3.2.1 (nie zawsze dopytywać) | Khosravi Kazazi §6, Monkuu (dopytać) |
| Nazwy potoczne: najbardziej znane znaczenie | PB2 §7 | Monkuu (dopytanie o nazwy miejsc) | – |
| Polski a angielski: samochód działa słabiej po angielsku | PB2 §8.4 | Bhandari §4.2 (sformułowanie ma znaczenie) | Bhandari (tylko angielski) |
