# Zmiana bazy i macierz przejścia *P*

[![Visit Site](https://img.shields.io/badge/VISIT_SITE-0284c7?style=for-the-badge)](https://rajmundl.github.io/Zmiana-Bazy-i-Macierz-Przejscia-P/)
[![Status](https://img.shields.io/badge/STATUS-BETA_(PRZED_SESJ%C4%84)-d97706?style=for-the-badge)](#status-projektu-wersja-beta)
[![Tech](https://img.shields.io/badge/HTML5%20%7C%20CSS3%20%7C%20JS-100%25_OFFLINE-1e293b?style=for-the-badge)](#jak-uruchomi%C4%87)

Interaktywny, jednoplikowy moduł edukacyjny w ciemnym motywie inspirowanym **3Blue1Brown**, poświęcony zagadnieniu, na którym najłatwiej wyłożyć się na kolokwium z algebry liniowej: **zmianie bazy, macierzy przejścia *P* oraz jej bezpośredniemu powiązaniu z diagonalizacją**.

---

## Status projektu: wersja BETA

> [!NOTE]
> To jest wczesna, robocza **wersja absolutnie BETA** — w dużej mierze *vibe-coded* (zbudowana z pomocą AI pod własne powtórki), ale merytorycznie i rachunkowo sprawdzona na konkretnych zadaniach ze studiów.
>
> Wrzucam ją w obecnym stanie przed sesją, żeby już teraz dało się z niej korzystać podczas nauki do kolokwiów i egzaminów. **Po sesji wracam do tematu**, żeby dopracować kod, rozbudować wizualizacje i spiąć ten moduł z resztą powstającego kursu algebry liniowej.

---

## Po co powstał ten moduł?

Podczas nauki algebry liniowej trzy rzeczy mieszają się niemal każdemu:
1. Dlaczego macierz przejścia *P* z *B*<sub>*k*</sub> do *B* przenosi wektory bazowe w jedną stronę, a współrzędne konkretnego wektora trzeba mnożyć odwrotnie — przez *P*<sup>−1</sup>.
2. Co w ogóle oznacza polecenie w stylu *„wyznacz f(0, 1, 2) mając daną macierz M<sub>B</sub>(f)”* i dlaczego wrzucenie `(0, 1, 2)` wprost do *M*<sub>*B*</sub>(*f*) daje błędny wynik.
3. Że diagonalizacja (*A* = *P* · *D* · *P*<sup>−1</sup>) nie jest żadnym osobnym działem, tylko dokładnie tym samym mechanizmem zmiany bazy w najlepiej dobranym układzie.

Ten moduł układa to wszystko w jednej kolejności: od prostej intuicji geometrycznej, przez interaktywną zabawę w ℝ², aż po pełne, rozpisane krok po kroku zadanie egzaminacyjne w ℝ³.

---

## Zawartość modułu (5 rozdziałów)

| Rozdział | Temat | Co znajdziesz w środku |
| :---: | :--- | :--- |
| **1** | **Intuicja i podstawy** | 4 zapętlone mini-animacje w stylu 3Blue1Brown: przenikanie siatek *B*<sub>*k*</sub> ↔ *B*, przykład linijki 1D (dlaczego większa jednostka skraca współrzędne), składanie kombinacji liniowej α·*e*<sub>1</sub>' + β·*e*<sub>2</sub>' przez *P* oraz prostowanie siatki przez *P*<sup>−1</sup>. |
| **2** | **Laboratorium ℝ²** | Interaktywna płaszczyzna z dwoma trybami (szczegóły poniżej), przeciąganiem wektorów bezpośrednio na wykresie i klikalnym diagramem przemiennym SVG. |
| **3** | **Most do diagonalizacji** | Zestawienie ogólnej zmiany bazy *P* · *M*<sub>*B*</sub>(*f*) · *P*<sup>−1</sup> z diagonalizacją *P* · *D* · *P*<sup>−1</sup> oraz szybki kalkulator potęg *A*<sup>*k*</sup>. |
| **4** | **Zadanie 10 w ℝ³** | Kompletne rozwiązanie krok po kroku: wyznaczenie *M*<sub>*B*</sub>(*f*), sprawdzenie izomorfizmu (spłaszczenie 3D → 2D), odczyt bazy *B*, obliczenie *f*(0, 1, 2) dwoma sposobami oraz 5-sekundowy test kontrolny kierunku *P* i *P*<sup>−1</sup>. |
| **5** | **Ściąga i mini-quiz** | Zbiorcza lista najczęstszych pułapek na kolokwium (konwencje, kolejność mnożenia, indeksy) oraz krótki test utrwalający. |

### Interaktywne tryby w Laboratorium ℝ² (Rozdział 2)

- **Pod-tryb A — Czysta zmiana bazy (bez przekształcania przestrzeni):** przeciągasz wektor *x* oraz wektory nowej bazy *e*<sub>1</sub>', *e*<sub>2</sub>' i sprawdzasz, jak zmienia się sam zapis liczbowy [*x*]<sub>*B*</sub> przy przełączeniu perspektywy przez *P*<sup>−1</sup>, podczas gdy sam wektor fizycznie pozostaje na swoim miejscu.
- **Pod-tryb B — Wycieczka przez bazę *B* (*P*<sup>−1</sup> → *M*<sub>*B*</sub>(*f*) → *P*):** animacja trzech kroków zsynchronizowana z klikalnym diagramem przemiennym SVG, celownikiem z drogi bezpośredniej *M*<sub>*B*<sub>*k*</sub></sub>(*f*), presetem spłaszczenia (2D odpowiednik Zadania 10) oraz przełącznikiem **„Pokaż pułapkę”**, wizualizującym błąd pomylenia bazy wejściowej.

---

## Przyjęta konwencja matematyczna

> Materiał ma charakter pomocniczy — przed kolokwium zawsze porównaj definicję macierzy przejścia ze swoimi notatkami z wykładu.

W całym module stosowana jest standardowa konwencja podręcznikowa, w której **kolumny macierzy *P* to wektory nowej bazy *B* zapisane w bazie kanonicznej *B*<sub>*k*</sub>**:

| Operacja | Wzór | Intuicja |
| :--- | :--- | :--- |
| Przeliczenie współrzędnych *B* → *B*<sub>*k*</sub> | [*x*]<sub>*B*<sub>*k*</sub></sub> = *P* · [*x*]<sub>*B*</sub> | Złożenie kombinacji liniowej α·*e*<sub>1</sub>' + β·*e*<sub>2</sub>' |
| Przeliczenie współrzędnych *B*<sub>*k*</sub> → *B* | [*x*]<sub>*B*</sub> = *P*<sup>−1</sup> · [*x*]<sub>*B*<sub>*k*</sub></sub> | „Wyprostowanie” skośnej siatki i odczyt współczynników |
| Macierz odwzorowania w bazie kanonicznej | *M*<sub>*B*<sub>*k*</sub></sub>(*f*) = *P* · *M*<sub>*B*</sub>(*f*) · *P*<sup>−1</sup> | Złożenie od prawej do lewej: *B*<sub>*k*</sub> → *B* → *B* → *B*<sub>*k*</sub> |
| Macierz odwzorowania w nowej bazie | *M*<sub>*B*</sub>(*f*) = *P*<sup>−1</sup> · *M*<sub>*B*<sub>*k*</sub></sub>(*f*) · *P* | Ten sam operator widziany oczami nowej bazy *B* |

Jeśli Twój prowadzący definiuje „macierz przejścia z *B*<sub>*k*</sub> do *B*” odwrotnie (jako macierz przeliczającą wprost współrzędne [*x*]<sub>*B*</sub> = *P* · [*x*]<sub>*B*<sub>*k*</sub></sub>), role *P* i *P*<sup>−1</sup> zamieniają się miejscami, a wektorami bazy *B* są kolumny *P*<sup>−1</sup>.

---

## Jak uruchomić

Aplikacja jest spakowana w jednym pliku `index.html` — bez frameworków, bez budowania i bez konieczności dostępu do internetu.

1. **Online (najszybciej):** kliknij przycisk **VISIT SITE** na górze strony lub przejdź na [rajmundl.github.io/Zmiana-Bazy-i-Macierz-Przejscia-P](https://rajmundl.github.io/Zmiana-Bazy-i-Macierz-Przejscia-P/).
2. **Lokalnie (offline):** pobierz plik `index.html` z tego repozytorium i otwórz go dwukrotnym kliknięciem w dowolnej przeglądarce.

---

## Plany rozwoju (po sesji)

- [x] 4 zapętlone mini-animacje w Rozdziale 1 i jednolita notacja *e*<sub>1</sub>', *e*<sub>2</sub>'
- [x] Interaktywne Laboratorium ℝ² z diagramem przemiennym SVG i wizualizacją pułapki bazowej
- [x] Rozwiązanie Zadania 10 w ℝ³ + ściąga i mini-quiz
- [ ] Poprawki UX/UI i pełna responsywność pod ekrany mobilne po zebraniu feedbacku z sesji
- [ ] Przełącznik konwencji macierzy przejścia (*P* vs *P*<sup>−1</sup>) bezpośrednio w aplikacji
- [ ] Integracja modułu z pozostałymi narzędziami w jeden spójny kurs algebry liniowej
- [ ] Krótkie materiały wideo na YouTube omawiające kolejne moduły krok po kroku

---

## Wkład, forki i feedback

To moja autorska koncepcja ułożenia tego materiału, ale repozytorium jest otwarte do swobodnej modyfikacji. Możesz:
- **zrobić forka** i dopasować projekt pod własne notatki z wykładu,
- **założyć własnego brancha** i podrzucić Pull Requesta z poprawkami lub nowymi zadaniami,
- **zostawić opinię, pytanie lub zgłoszenie błędu** w zakładce **[Discussions](https://github.com/RajmundL/Zmiana-Bazy-i-Macierz-Przejscia-P/discussions)** lub **[Issues](https://github.com/RajmundL/Zmiana-Bazy-i-Macierz-Przejscia-P/issues)**.

---

## Inne projekty z tej serii

To repozytorium jest częścią większego, rozwijanego stopniowo zbioru interaktywnych narzędzi do algebry liniowej i fizyki:

| Projekt | Opis | Linki |
| :--- | :--- | :--- |
| **Laboratorium Algebry Liniowej ℝ²** | Galeria macierzy 2×2, Geometria diagonalizacji (*A* = *P*·*D*·*P*<sup>−1</sup>) oraz Transformacja Lorentza w czasoprzestrzeni (*x*, *ct*). | [Wersja online](https://rajmundl.github.io/Rajmund-Lazniczka-Labolatorium-Algebry-R2/) · [Repozytorium](https://github.com/RajmundL/Rajmund-Lazniczka-Labolatorium-Algebry-R2) |

---

## O autorze

<img src="https://github.com/RajmundL.png" alt="Rajmund Łaźniczka" width="120" align="left">

**Rajmund Łaźniczka** — student 1. roku Automatyki i Robotyki (AiR) na WEAIiIB AGH. Na co dzień udzielam korepetycji z fizyki i rozwijam interaktywne materiały dydaktyczne po polsku z matematyki oraz fizyki.

Projekt traktuję jako kolejny krok w stronę większych, pełnoprawnych kursów z algebry liniowej i fizyki (w przyszłości również z nagraniami na YouTube). Jeśli masz pomysł na rozwój albo wyłapałeś błąd merytoryczny lub rachunkowy — śmiało odzywaj się w zakładce **Discussions**.

<br clear="left"/>
