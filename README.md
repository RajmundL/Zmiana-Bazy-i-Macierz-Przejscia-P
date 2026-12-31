# Zmiana bazy i macierz przejścia P

Interaktywny moduł edukacyjny (pojedynczy plik HTML, bez instalacji i zależności) w ciemnym motywie inspirowanym 3Blue1Brown, poświęcony zmianie bazy, macierzy przejścia *P* oraz powiązaniu z diagonalizacją.

[![Visit Site](https://img.shields.io/badge/VISIT_SITE-0284c7?style=for-the-badge)](https://rajmundl.github.io/Zmiana-Bazy-i-Macierz-Przejscia-P/)

Projekt jest w dużej mierze *vibe-coded* (tworzony z pomocą AI pod własne powtórki przed sesją), ale merytorycznie zweryfikowany na konkretnych zadaniach ze studiów. To kolejna część większego, rozwijanego stopniowo kompendium do algebry liniowej — udostępniam ją przed egzaminami z myślą, że komuś również pomoże poukładać intuicję.

## Jak uruchomić

1. Kliknij przycisk **VISIT SITE** powyżej (GitHub Pages), **lub**
2. Pobierz plik `index.html` i kliknij go dwukrotnie — aplikacja działa w pełni offline w przeglądarce.

## Co jest w środku

1. **Intuicja i podstawy (4 mini-animacje w pętli)** — przenikanie siatek *B*<sub>*k*</sub> ↔ *B*, przykład z linijką 1D, składanie kombinacji liniowej α·*e*<sub>1</sub>' + β·*e*<sub>2</sub>' za pomocą macierzy *P* oraz prostowanie siatki przez *P*<sup>−1</sup>.
2. **Laboratorium ℝ²** — dwa tryby interaktywne:
   - zmiana bazy bez przekształcania przestrzeni (przeciąganie wektora *x* i wektorów nowej bazy *e*<sub>1</sub>', *e*<sub>2</sub>'),
   - przejście krok po kroku *P*<sup>−1</sup> → *M*<sub>*B*</sub>(*f*) → *P* z klikalnym diagramem przemiennym oraz podglądem błędu wynikającego z wrzucenia [*x*]<sub>*B*<sub>*k*</sub></sub> bezpośrednio do *M*<sub>*B*</sub>(*f*).
3. **Powiązanie z diagonalizacją (*A* = *P*·*D*·*P*<sup>−1</sup>)** — porównanie ogólnej zmiany bazy z bazą wektorów własnych oraz kalkulator potęg *A*<sup>*k*</sup>.
4. **Rozwiązanie Zadania 10 w ℝ³** — pełny rachunek krok po kroku (*M*<sub>*B*</sub>(*f*), sprawdzenie izomorfizmu, wyznaczenie bazy *B*, obliczenie *f*(0, 1, 2) dwoma sposobami oraz szybki test kontrolny kierunku *P* i *P*<sup>−1</sup>).
5. **Ściąga i mini-quiz** — zestawienie najczęstszych pułapek przed kolokwium.

## Konwencja i uwaga edukacyjna

Materiał ma charakter pomocniczy — zawsze porównuj oznaczenia ze swoim wykładem. W module przyjęto standardową konwencję, w której kolumny macierzy *P* są wektorami nowej bazy *B* zapisanymi w bazie kanonicznej *B*<sub>*k*</sub>:

- [*x*]<sub>*B*<sub>*k*</sub></sub> = *P* · [*x*]<sub>*B*</sub>
- *M*<sub>*B*<sub>*k*</sub></sub>(*f*) = *P* · *M*<sub>*B*</sub>(*f*) · *P*<sup>−1</sup>

## Własne modyfikacje i rozwój

To moja autorska koncepcja ułożenia tego materiału, ale repozytorium jest otwarte do swobodnej zabawy. Można robić forki, zakładać własne branche, przerabiać kod pod inne konwencje lub własne zadania z wykładu, a także zgłaszać uwagi i poprawki w zakładce **Issues** lub **Discussions**.

## Inne projekty z tej serii

- [Laboratorium Algebry Liniowej ℝ²](https://github.com/RajmundL/Rajmund-Lazniczka-Labolatorium-Algebry-R2) ([wersja online](https://rajmundl.github.io/Rajmund-Lazniczka-Labolatorium-Algebry-R2/)) — Galeria macierzy 2×2, Geometria diagonalizacji oraz Transformacja Lorentza.

## O autorze

**Rajmund Łaźniczka** — student Automatyki i Robotyki na WEAIiIB AGH. Na co dzień udzielam korepetycji z fizyki i tworzę interaktywne materiały dydaktyczne po polsku z matematyki oraz fizyki.

Ten projekt jest częścią większej serii, którą rozwijam w stronę pełnych kursów z algebry liniowej i fizyki — w przyszłości uzupełnianych również nagraniami na YouTube. Jeśli masz uwagi, pomysł na rozbudowę albo chcesz podyskutować o projekcie, śmiało pisz w zakładce **Discussions**.