# Weryfikacja cytowań w artykule

Stan na 30.11.2026. Każde zdanie z cytowaniem w `sekcje/*.tex` sprawdziliśmy z tekstem źródła. Teksty źródeł są w [zrodla/teksty/](zrodla/teksty/) (lokalnie, poza gitem). Rozdziały i strony podajemy według wersji, z której jest tekst. Dla prac z arXiv numeracja stron może się różnić od wersji czasopisma, dlatego podajemy też numer rozdziału.

**Oceny:**

- ✅ zgodne ze źródłem
- 🟡 częściowo: sens się zgadza, ale zdanie mówi więcej albo coś upraszcza
- ❌ niezgodne ze źródłem
- 📄 sprawdzone tylko w streszczeniu albo w opisie w innej pracy

## Podsumowanie: co poprawić

**Stan:** punkty 1–7 poprawione w tekście 30.11.2026. Zdanie z punktu 4 usunięte, bo było słabo poparte i niepotrzebne. Punkt 8 zostawiony bez zmian jako dopuszczalne uproszczenie. Oceny ❌/🟡 niżej opisują stan sprzed poprawek.

| # | Gdzie | Źródło | Problem | Proponowana poprawka |
|---|---|---|---|---|
| 1 | Wstęp, „Niejasne pytania” | Montello i in. | ❌ „nie pokrywał się z granicami administracyjnymi”: źródło tego nie mówi. Mówi tylko, że na mapie **nie pokazano** granicy miasta | usunąć ten fragment albo napisać: „…a na mapie celowo nie pokazano granic administracyjnych” |
| 2 | Wstęp, „Niejasne pytania” | Aflaki i in. | ❌ „próg dla near przekracza zwykle 1100 m”: >1100 m to wynik dla Pałacu Buckingham i dla danych łącznie. Przy Hyde Parku i Trafalgar Square próg wynosił ok. 340 m | „próg dla »near« wynosił ok. 340 m przy Hyde Parku i Trafalgar Square, ale ponad 1100 m przy Pałacu Buckingham” |
| 3 | Dyskusja, „Centrum…” | Montello i in. | 🟡 „więc ich centrum miało nieregularny kształt”: 23 z 36 osób narysowało figury wypukłe, a ratusz wskazała jedna osoba | „…albo ratusza, a ich obszary często nie były kołem i nie były symetryczne wokół środka” |
| 4 | Wstęp, PRACTIQ | Dong i in. | 🟡 „czasem lepiej podać zapytanie z jawnym założeniem”: źródło mówi o „pomocnym zapytaniu SQL” i dotyczy innych kategorii (niejasna kolumna), a nie niejasnych kryteriów | „…i czasem lepiej od razu podać pomocne zapytanie” |
| 5 | Dyskusja, „Struktura bazy…” | Wang i in. | 🟡 „SpatiaLite, której funkcje model zna gorzej niż funkcje PostGIS”: to nasza interpretacja. Źródło mówi tylko, że nazwy funkcji różnią się między bazami | „…ale dotyczył bazy SpatiaLite, w której nazwy funkcji różnią się od innych baz. PostGIS model zna prawdopodobnie lepiej.” |
| 6 | Wstęp, „Cel pracy” | Shi i in. | 🟡 „Większość badań dotyczy GPT-4”: źródło mówi „najczęściej używany model” | „Najczęściej używanym modelem w pracach o text-to-SQL jest GPT-4 [2]” |
| 7 | Dyskusja, PRACTIQ | Dong i in. | 🟡 77,4% to wynik z dodatkowymi informacjami (wartości z bazy i 3 przykłady). Bez nich wynik jest niższy | dopisać „(z przykładami i wartościami z bazy)” |
| 8 | Wstęp, „Text-to-SQL…” | Gao i in. | 🟡 zalecają CREATE TABLE **albo** format OpenAI. Artykuł podaje tylko pierwszy | można zostawić, uproszczenie jest dopuszczalne |

Pozostałe cytowania są zgodne ze źródłami (szczegóły niżej).

---

## Szczegóły według źródła

### PostGIS [postgis]
- **Link:** https://postgis.net/2025/09/PostGIS-3.6.0/
- **Artykuł (wstęp):** „PostgreSQL z PostGIS [1]”: ✅ cytowanie narzędzia.

### Shi i in. 2025 [shi2025survey]
- **Link:** https://doi.org/10.1145/3737873, wersja otwarta https://arxiv.org/abs/2407.15186 (tekst z v5)
- **Wstęp:** „opis bazy w prompcie wpływa na wynik”. ✅ §4.1.1, s. 12–13: *„C3 shows a significant drop when changing the layout from clear and structural mode to unstructured mode.”*
- **Wstęp:** „najczęstszym błędem jest zły wybór tabel i kolumn (29–49% błędów)”. ✅ §8.1, s. 28: *„the average error rate in schema-linking is the highest, at 29%-49%.”*
- **Wstęp, Cel pracy:** „Większość badań dotyczy GPT-4”. 🟡 §6.1.1, s. 24: *„GPT-4 is also the most common base model in LLM-based text-to-SQL work.”* Źródło mówi „najczęstszy”, a nie „większość” (poprawka 6).

### Gao i in. 2024 [gao2024dailsql]
- **Link:** https://www.vldb.org/pvldb/vol17/p1132-gao.pdf, DOI https://doi.org/10.14778/3641204.3641221
- **Wstęp:** „zalecają opisywać bazę poleceniami CREATE TABLE… z nazwami kolumn, ich typami i powiązaniami”. 🟡/✅
  - §5, s. 1143: *„Code Representation Prompt and OpenAI Demostration Prompt are recommended”*.
  - §3.1: *„it directly presents “CREAT TABLE” SQLs… such as column types and primary/foreign keys”*.
  - Zaleca też drugi format (poprawka 8).
- **Wstęp:** „Pięć przykładów… z 72,3% do 82,4%”. ✅
  - Tabela 2, s. 1138: wiersz GPT-4, EX 72.3 przy 0 przykładach i 82.4 przy 5 przykładach (DAIL Selection).
  - §4.3.1: *„In 5-shot scenario, equipped with GPT-4, DAIL-SQL achieves 82.4% execution accuracy.”*
- **Dyskusja:** „silny model mało zależy od formy opisu bazy”. ✅ §4.2, s. 1138: *„GPT-4 exhibits a preference for the simple BS_P…, indicating that a powerful LLM can mitigate the complexities associated with representation design.”*
- **Dyskusja:** „+10 pp”. ✅ 82,4 − 72,3 = 10,1 (tabela 2).
- **Dyskusja:** „mieszane efekty dodatkowego kontekstu”. ✅ §4.2, akapit o kluczach obcych: poprawiają wynik przy większości modeli, ale nie przy wszystkich.

### Liu i in. 2023, NALSpatial [liu2023nalspatial]
- **Link:** https://doi.org/10.1145/3589132.3625600
- **Wstęp i Metoda:** cztery typy pytań. ✅📄 Streszczenie: *„support range queries, nearest neighbor queries, spatial joins and aggregation queries.”*

### Jiang i Yang 2024 [jiang2024chatgpt]
- **Link:** https://www.mdpi.com/2220-9964/13/1/26
- **Wstęp:** „GPT-4 na danych Nowego Jorku w PostGIS: trafność była wysoka, ale dla złączeń przestrzennych spadła do 73%”. ✅
  - §3: *„ChatGPT-4… is selected as the LLM for this case study”*, dane NYC w PostGIS.
  - Tabela 1 (temperatura 0) i tabela 2 (GPT-4): zapytania niezwiązane z przestrzenią 0,93, przestrzenne na jednej tabeli 1,0, złączenia przestrzenne 0,73.
- **Dyskusja:** „GPT-4 sam przyjmował metry, choć schemat o nich nie mówił”. ✅ §3.4: *„ChatGPT assumed that the spatial unit to be meters, which is not mentioned anywhere in the database schema”*.

### Wang i in. 2025 [wang2025gpt]
- **Link:** https://www.mdpi.com/2220-9964/14/8/288
- **Wstęp:** „opis funkcji przestrzennych bazy… z 50% do 85%”. ✅
  - Tabela 3 (GPT-4, zbiór 1, bez przykładów): SSpa 85,0, a SSpa-SDBMS (bez opisu funkcji bazy) 50,0.
  - Potwierdza to tabela 9: opis funkcji naprawił 73 z 200 zapytań.
  - Uwaga: baza to SpatiaLite.
- **Dyskusja:** „opis funkcji dał duży zysk, ale dotyczył bazy SpatiaLite, której funkcje model zna gorzej niż PostGIS”. 🟡
  - §2: *„the names of spatial functions corresponding to identical capabilities can differ across various SDBMSs”*.
  - Źródło nie mówi, że model zna SpatiaLite gorzej. To nasza interpretacja (poprawka 5).
- **Dyskusja:** „mieszane efekty”. ✅
  - §5.1: *„increasing the number of examples does not consistently improve performance”*.
  - §5.2: *„incorporating the SDBMS knowledge into the prompt can occasionally lead to errors”*.

### Yu i in. 2025, Monkuu [yu2025monkuu]
- **Link:** https://doi.org/10.1080/13658816.2025.2533322
- **Wstęp:** „dobierają opis bazy do konkretnego pytania”. ✅📄 Streszczenie: *„dynamic context-aware schema mapping mechanism”*.

### Khosravi Kazazi i in. 2026 [kazazi2026questions]
- **Link:** https://doi.org/10.1080/17538947.2026.2687193, wersja otwarta https://arxiv.org/abs/2510.21045 (tekst z v3)
- **Wstęp:** „agenci, którzy planują, piszą i sprawdzają zapytanie”. ✅ §3.2: *„the Query Logic Agent builds a high-level plan… Review Agent validates and repairs the result”*.
- **Dyskusja:** „warunek unit_name = 'Everglades'… prawdopodobnie zbyt ścisły… dopasowanie po fragmencie nazwy”. ✅ §5.3.1, ramka 7: *„it filtered strictly on unit_name = 'Everglades', which was likely too restrictive”*. Poprawka: `ILIKE '%Everglades%'`.

### Hou i in. 2026, GeoSQL-Eval [hou2026geosqleval]
- **Link:** https://doi.org/10.1016/j.eswa.2026.132122, wersja otwarta https://arxiv.org/abs/2509.25264 (tekst z v2)
- **Wstęp:** „poprawna składnia nie gwarantuje poprawnego wyniku”. ✅ §1: *„even pass syntactic validation by a parser, execution often fails due to latent errors or produces results inconsistent with expectations”*.
- **Dyskusja:** „oceniać po wyniku, a nie po tym, czy się wykonują”. ✅ to samo miejsce. Wniosek „oceniać po wyniku” jest nasz, ale z tego wynika.

### Ji i in. 2025 [ji2025foundation]
- **Link:** https://doi.org/10.1080/13658816.2025.2511227, wersja otwarta https://arxiv.org/abs/2505.17136
- **Wstęp:** „modele robią to poprawnie tylko w ok. 60–66% przypadków”. ✅ Streszczenie: *„an accuracy of over 0.6 on average… GPT-4 with few-shot prompting achieved the highest performance with over 0.66 accuracy”*.
- **Wstęp:** „zalecają, aby model tłumaczył pytanie, a obliczenia wykonywała baza”. ✅ §7, s. 27: *„LLMs serve as translators that convert user text input into symbolic representations… the mathematical computation makes LLMs less competent than spatial databases.”*

### Bhaskar i in. 2023, AmbiQT [bhaskar2023ambiqt]
- **Link:** https://aclanthology.org/2023.emnlp-main.436/
- **Wstęp:** „każde pytanie ma dwie poprawne interpretacje, np. przez podobne nazwy kolumn”. ✅ Streszczenie i §1: *„each associating a natural question on a database with two valid SQLs… ambiguous column and table names”*.
- **Wstęp i Dyskusja:** „kolejne próby różniły się zapisem, a nie znaczeniem”. ✅ §1, s. 7054: *„Most outputs are small lexical tweaks of the top choice… Even SOTA LLMs like ChatGPT suffer from this issue.”*

### Saparina i Lapata 2024, AMBROSIA [saparina2024ambrosia]
- **Link:** https://arxiv.org/abs/2406.19073 (NeurIPS 2024)
- **Wstęp:** „nawet najlepsze modele rzadko zauważały, że pytanie jest niejasne, i wyraźnie wolały jedną interpretację”. ✅
  - Streszczenie: *„even the most advanced models struggle to identify and interpret ambiguity”*.
  - Tabela 4: *„there is a clear bias towards one interpretation type”*. Tabela 4 pokazuje tylko Llama3-70B, najlepszy model.
- **Dyskusja:** „najwyżej w 1,9% przypadków, nawet gdy instrukcja uprzedzała, że pytanie może być niejasne”. ✅
  - §4.1: *„the highest AllFound value of 1.9% which is admittedly still very low”*.
  - §4 (Prompting): *„the model is given instructions that acknowledge the potential of ambiguity”*.
  - Wśród badanych modeli nie było Claude.

### Dong i in. 2025, PRACTIQ [dong2025practiq]
- **Link:** https://aclanthology.org/2025.naacl-long.13/, arXiv https://arxiv.org/abs/2410.11076 (tekst z v2)
- **Wstęp:** „niejasne kryteria, takie jak »niepełnoletni«”. ✅ Tabela 2, kategoria „Ambiguous Filter Criteria”: *„Underage is ambiguous: … what specific age can differ and require definition.”*
- **Wstęp:** „nie zawsze warto dopytywać i czasem lepiej podać zapytanie z jawnym założeniem”. 🟡 §3.2.1: *„it is not always helpful for the assistant to ask clarification questions… we also generate helpful SQL responses to the Ambiguous SELECT Column and Ambiguous WHERE Column”* (poprawka 4).
- **Dyskusja:** „niejasne kryteria podobne do naszych, np. »mały«/»duży«”. ✅ dodatek E.3: *„Replacing specific filter values with relative terms like "little/large," "young/old"”*.
- **Dyskusja:** „najlepszy z nich, Claude 3.5 Sonnet, robił to poprawnie w 77,4%”. 🟡 §5: *„Claude 3.5 Sonnet achieves the best accuracy of 77.4%… when Oracle cell values are included in the schema and 3 examples per question type are provided.”* Brakuje tego warunku (poprawka 7).

### Fisher i Orf 1991 [fisher1991near]
- **Link:** https://doi.org/10.1016/0198-9715(91)90043-D
- **Wstęp:** „pytali studentów, co znaczy »blisko« na terenie kampusu, i wyróżnili trzy grupy osób”. ✅📄 tylko z opisu w Worboys 2001, §2: *„Fisher and Orf… worked with students on the campus of Kent State University… They identified three clusters among the subjects”*.

### Worboys 2001 [worboys2001nearness]
- **Link:** https://doi.org/10.1080/13658810110061162, wersja autorska https://worboys.org/publications/ijgis2001.pdf
- **Wstęp:** „granica jest rozmyta”. ✅ streszczenie: *„nearness neighbourhoods as regions with broad boundaries”*.
- **Wstęp:** „zasięg zależy od miejsca odniesienia: skraj kampusu a centrum”. ✅ §6.2: *„the referent creates the scale in which the relation has context”*. Przykład: Library → Lindsay Hall 0,36, a w drugą stronę 0,77.

### Carlson i Covey 2005 [carlson2005near]
- **Link:** https://doi.org/10.1080/01690960400023501
- **Wstęp i Dyskusja:** „odległość dla »w pobliżu« rośnie z wielkością opisywanych obiektów”. ✅📄 tylko streszczenie: *„estimates of distance… were systematically influenced by the size of the objects”*. Badanie dotyczyło przedmiotów, a nie miejsc na mapie.

### Aflaki i in. 2022 [aflaki2022trafalgar]
- **Link:** https://doi.org/10.4230/LIPIcs.COSIT.2022.1 (open access)
- **Wstęp:** „próg dla »near« przekracza zwykle 1100 m, ale wyraźnie zależy od obiektu odniesienia”. ❌ w części „zwykle”.
  - §4: *„The near preposition also has a high threshold: 341m for Hyde Park and 347m for Trafalgar Square… The acceptance threshold for Buckingham Palace (and for the aggregated data) is much higher (>1100m)”*.
  - Zależność od obiektu się zgadza, ale „zwykle ponad 1100 m” nie (poprawka 2).

### Montello i in. 2003 [montello2003downtown]
- **Link:** https://doi.org/10.1080/13875868.2003.9683761
- **Wstęp:** „prosili przechodniów w Santa Barbara, aby zaznaczyli na mapie centrum”. ✅ Method/Participants: *„Participants were pedestrians stopped at one of eleven locations”*. Procedures: *„outline the area of the city that you consider to be downtown”*.
- **Wstęp:** „600–800 m szerokości”. ✅ Results: *„the average 100% region was only 600-800 m in width”*.
- **Wstęp:** „nie był symetryczny wokół środka”. ✅ to samo miejsce: *„graded… but not symmetric around the core of downtown”*.
- **Wstęp:** „nie pokrywał się z granicami administracyjnymi”. ❌ Materials: *„The administrative boundary of the City was not visible on the map.”* Granic nie pokazano, ale autorzy nie porównują obszarów z granicami (poprawka 1).
- **Dyskusja:** „według sklepów, miejsc, po których chodzą turyści, albo ratusza, więc ich centrum miało nieregularny kształt”. 🟡
  - Results: *„The presence of commercial enterprises was a common reason… several people mentioned… tourists… one participant stated that the presence of City Hall…”*.
  - Results: *„Twenty-three participants drew only convex polygons… 13 participants drew at least one of their regions as concave”* (poprawka 3).

### Bhandari i in. 2023 [bhandari2023geospatially]
- **Link:** https://doi.org/10.1145/3589132.3625625, wersja otwarta https://arxiv.org/abs/2310.13002
- **Wstęp:** „sprawdzili na modelu LLaMA-13B, czy »near« sprawia, że model podaje bliżej położone miasta”. ✅ §5.1: *„we only use the 13B variant of the LLaMA model”*.
- **Wstęp:** „tak było dla »near« i »close to«, ale nie dla »far from«”. ✅ §5.2, tabela 2.
- **Wstęp:** „jedna skala i tylko język angielski”. ✅ to nasza charakterystyka badania (miasta USA, angielskie zdania). §7 wymienia inne języki jako dalszą pracę.

### O'Sullivan i in. 2024 [osullivan2024metric]
- **Link:** https://doi.org/10.1145/3678717.3691226
- **Wstęp i Dyskusja:** „modele nie potrafią dopasować znaczenia »near« i »far« do skali”. ✅📄 tylko streszczenie: *„LLMs lack the ability to adapt the meaning of the words 'near' and 'far' to the appropriate scale”*.

### Dane i narzędzia [osm], [geofabrik], [claudeapi]
- https://www.openstreetmap.org, https://download.geofabrik.de/osm-data-in-gis-formats-free.pdf, https://platform.claude.com/docs/
- ✅ cytowania danych i narzędzi, bez tez do sprawdzenia.
