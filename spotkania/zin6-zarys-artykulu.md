# Zarys artykułu z zajęć ZIN6 (tablica Mural)

Tekst przepisany z [from-mural.png](../from-mural.png) (commit `acadb98`, „docs: add notes from zin6”). Obrazek zostaje w repozytorium, a ten plik jest jego wersją tekstową.

Pod każdą częścią w nawiasie są pytania pomocnicze z szablonu tablicy.

## Tytuł roboczy

Schemat to za mało? Kontekst bazy danych i niejasne pytania przy generowaniu przestrzennego SQL przez LLM

## Autorzy

Sebastian Abramowski, Aleksander Stanoch

## Historia i przekaz główny

Człowiek pyta normalnie, model pisze SQL, baza odpowiada. Kłopot w tym, że zapytanie działa, ale odpowiedź bywa zła, bo model nie zna naszych danych, a ludzie pytają niedokładnie. Sprawdzamy, co trzeba modelowi powiedzieć o bazie, żeby się nie mylił, i jak sobie radzi z niedokładnymi pytaniami, np. jaką odległość przyjmuje dla „w pobliżu”. Przekaz: sam schemat nie wystarczy, trzeba opisać, co jest w danych. Całość trzyma jeden temat: czego modelowi brakuje do dobrej odpowiedzi.

*(Jaką historię chcesz zaprezentować? Czy artykuł nie jest poświęcony więcej niż jednemu tematowi? Czy czytelnikowi łatwo będzie wychwycić przekaz główny? Czy przekaz główny jest na tyle ważny, żeby powstał artykuł?)*

## Tytuł artykułu

Przekaz: model potrzebuje informacji o tym, co jest w danych, a niejasne określenia interpretuje po swojemu.

Słowa kluczowe: LLM, text-to-SQL, PostGIS, dane przestrzenne, kontekst, niejasne pytania.

Alternatywne tytuły:

- „Wpływ kontekstu na poprawność przestrzennych zapytań SQL generowanych przez modele językowe”
- „Kontekst bazy danych i niejasne określenia geograficzne w generowaniu zapytań PostGIS przez LLM”
- „Apteka w pobliżu, czyli gdzie? Jak model językowy czyta mapę, której nie widział”
- „Model zna Warszawę, ale nie zna Twojej bazy”

*(Jaki jest przekaz główny i słowa kluczowe artykułu? Zaproponuj potencjalne „konwencjonalne” tytuły. Zaproponuj potencjalne „niekonwencjonalne” tytuły.)*

## Wprowadzenie

Modele językowe pozwalają pytać bazy danych przestrzennych zwykłym językiem, bez znajomości SQL. Generowane zapytania często się wykonują, ale zwracają zły wynik, czego użytkownik nie zauważy. Wiadomo, że dodatkowy kontekst w prompcie poprawia wyniki, ale nie wiadomo, jaki rodzaj kontekstu pomaga najbardziej.

- H1: opis zawartości danych poprawia trafność zapytań bardziej niż opis struktury bazy oraz wskazówki i przykłady.
- Pytanie badawcze: jak można wpłynąć na interpretację niejasnego określenia geograficznego przez LLM?

*(Jaka jest dziedzina badań? Jaki problem rozwiązujesz? Dlaczego ten problem jest ważny? Aktualny stan wiedzy (state-of-the-art). Co nowego niesie ta praca? Jaka jest hipoteza? Ostatni paragraf „In this paper…”.)*

## Metody

Dane OSM dla Mazowsza w PostgreSQL z PostGIS. Model Claude (`claude-sonnet-5-5`, effort medium, bez historii rozmowy).

- H1: 20 pytań na czterech poziomach kontekstu (od samych nazw tabel po opis danych z przykładami), każde 5 razy. Poprawne zapytanie zwraca taki sam wynik jak wzorcowe.
- Pytanie badawcze: 37 wariantów pytań z niejasnymi określeniami („w pobliżu”, „w 15 minut”, „w centrum”, „duże/małe”), każdy 5 razy (stały kontekst K2). W pytaniu zmieniamy sposób poruszania się (pieszo, rowerem, samochodem), miejsce (centrum Warszawy, peryferie, małe miasto), rodzaj szukanego obiektu (apteka, szpital) i wielkość punktu odniesienia (kiosk, lotnisko). Porównujemy średnią wartość, którą model przyjmuje w każdym wariancie.

*(Opis aparatury, materiałów, metody, oprogramowania. Wystarczająca ilość informacji do odtworzenia metody badawczej. Co odróżnia użytą metodę badawczą od innych?)*

## Wyniki

- H1: odsetek poprawnych zapytań na każdym poziomie kontekstu i przyrosty między poziomami
- H1: najczęstsze błędy na każdym poziomie
- pytanie badawcze: średnia przyjęta wartość dla niejasnych określeń w zależności od kontekstu
- pytanie badawcze: rozrzut wartości między powtórzeniami

*(Jakie wyniki muszą być zaprezentowane i w jakiej sytuacji. Zbyt mało wyników obniża wartość artykułu. Zbyt dużo wyników zmniejsza czytelność przekazu głównego. Nie analizuj wyników, jedynie je zaprezentuj.)*

## Dyskusja

- które błędy znikają po dodaniu którego rodzaju kontekstu
- dlaczego model radzi sobie nieźle już przy samych nazwach tabel
- czy model dopasowuje niejasne określenia do kontekstu, czy przyjmuje stałe wartości, i na ile jego odpowiedzi są powtarzalne
- co nowego: osobny pomiar wkładu każdego rodzaju kontekstu przy zapytaniach przestrzennych, niejasne określenia geograficzne, nowszy model niż GPT-4

*(Przeanalizuj i wyjaśnij wyniki. Zaproponuj interpretację popartą faktami. Pokaż zależności pomiędzy poszczególnymi wynikami. Wyjaśnij, jak wyniki odnoszą się do obecnego stanu wiedzy. Wyjaśnij, dlaczego wyniki są oryginalne.)*

## Wnioski

- przypomnienie: wpływ rodzaju kontekstu na poprawność zapytań przestrzennych i interpretacja niejasnych określeń geograficznych
- najważniejsze wyniki obu części i co z nich wynika: jaki kontekst warto dawać modelowi i czy przy niejasnych pytaniach model zachowuje się przewidywalnie
- ograniczenia: tylko 20 pytań w H1, jeden model, dane tylko z Mazowsza
- dalsze badania: inne modele, ankieta, jak ludzie rozumieją niejasne określenia

*(Przypomnij tytuł/zakres/tezę pracy. Jakie są najważniejsze wyniki i ich konsekwencje? Jakieś ograniczenia wynikające ze sposobu przeprowadzenia badań? Możesz zaproponować komentarz dot. dalszych badań?)*

## Rysunki i tabele

Potencjalne rysunki i tabele:

- schemat: pytanie → model → SQL → baza → wynik
- tabela poziomów kontekstu (K0–K3)
- wykres poprawności zapytań na każdym poziomie
- tabela najczęstszych błędów
- wykres przyjętych wartości dla niejasnych określeń w zależności od kontekstu

*(Jakie rysunki/tabele muszą być zaprezentowane? Czy istnieje możliwość zgrupowania rysunków? Czy jakość rysunków jest zadowalająca?)*

## Lista referencyjna

- text-to-SQL z LLM: DAIL-SQL, przegląd text-to-SQL
- niejasne pytania w text-to-SQL: AmbiQT
- przestrzenny text-to-SQL: GeoSQL-Eval, Monkuu, GS-SQL, NALSpatial
- rozumienie relacji przestrzennych przez LLM: Foundation Models for Geospatial Reasoning
- dokumentacja: PostGIS, OpenStreetMap/Geofabrik, Claude API
- do uzupełnienia: literatura o interpretacji niejasnych określeń geograficznych („w pobliżu”, „w centrum”)

*(Czy jakość bibliografii jest odpowiednia? Pamiętaj o referencjach stanowiących podstawę dziedziny badawczej. Zidentyfikuj najważniejsze grupy badawcze w dziedzinie artykułu. Jeżeli to możliwe, przytaczaj referencje z ostatnich pięciu lat.)*

## Podział pracy

- jedna osoba: eksperyment H1 (zapytania wzorcowe, ocena wyników)
- druga osoba: eksperyment do pytania badawczego (niejasne określenia)
- wspólnie: analiza zebranych wyników i pisanie artykułu

*(Kto za co jest odpowiedzialny (rysunki, poszczególne sekcje)? Sekwencja działań. Terminy.)*

---

## Uwaga: co zmieniło się od czasu tablicy

Tablica powstała przed końcem eksperymentów. Liczby w części „Metody” są nieaktualne. Stan według [informacje-ogolne.md](../informacje-ogolne.md) i opracowań wyników:

- H1: 20 pytań × 4 poziomy × **3 powtórzenia** (240 zapytań), a nie 5 powtórzeń.
- Pytanie badawcze: **84 warianty w 7 częściach (2a–2g), po 10 prób** (840 wywołań), a nie 37 wariantów po 5 prób. Doszły nazwy potoczne (2e), dodatkowe kontrasty (2f) i próba naprawy (2g).
- W pytaniu badawczym porównujemy **mediany i rozkłady** z 10 prób, a nie średnie.
