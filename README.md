# DOKUMENTACJA PROJEKTOWA: SYMULATOR MOSTKA WHEATSTONE’A

Autor: Nikodem Kwaśniewski
Przedmiot: Fizyka

## 1. OPIS PROJEKTU
Aplikacja jest interaktywną symulacją pomiaru oporu elektrycznego metodą mostkową. Projekt został zrealizowany w formie pojedynczego pliku HTML (Single Page Application), co zapewnia jego uruchomienie w dowolnej przeglądarce internetowej bez konieczności instalacji dodatkowego oprogramowania.

Głównym celem symulacji jest wierne odwzorowanie fizyki zjawiska, w tym wpływu czynników środowiskowych (temperatura) na wynik pomiaru oraz obsługa błędów operatora (zwarcia).

## 2. SPEŁNIENIE KRYTERIÓW OCENY (FUNKCJONALNOŚCI)

### A. Model Fizyczny i Matematyczny
Aplikacja realizuje obliczenia w czasie rzeczywistym w oparciu o prawa fizyki:
1. Warunek równowagi: Zaimplementowano klasyczny wzór mostka:
   Rx = R0 * (L1 / L2)
2. Model termiczny: Rozszerzono model idealny o temperaturowy współczynnik oporu dla miedzi. Przyjęto liniową zależność oporu od temperatury:
   R(T) = R_20 * [1 + alpha * (T - 20)]
   gdzie alpha = 0.0039 [1/K]. Zmiana temperatury wpływa na rzeczywisty opór badanego elementu, co narusza stan równowagi i wymaga korekty pomiaru.
3. Dynamika galwanometru: Wychylenie wskazówki nie jest losowe, lecz wynika bezpośrednio z obliczonej różnicy potencjałów w przekątnej mostka.

### B. Obsługa Stanów Granicznych (Zwarcia)
Zaimplementowano logikę wykrywania błędów pomiarowych w skrajnych pozycjach suwaka:
- Definicja zwarcia: Położenie suwaka poniżej 1% lub powyżej 99% długości drutu oporowego.
- Reakcja systemu:
  a) Blokada wyświetlania wyniku liczbowego (komunikat "OL" – Over Limit).
  b) Wyświetlenie ostrzeżenia tekstowego o ryzyku uszkodzenia miernika.
  c) Symulacja maksymalnego wychylenia wskazówki galwanometru (przeciążenie).

### C. Aspekty Dydaktyczne i Analiza Danych
Projekt zawiera rozwiązania wspierające proces nauczania:
1. Funkcja weryfikacji ("Zdrapka"): Wylosowana wartość oporu wzorcowego jest domyślnie ukryta, aby wymusić na użytkowniku przeprowadzenie procedury pomiarowej. Ujawnienie wartości następuje dopiero po najechaniu kursorem myszy na odpowiednie pole, co pozwala na weryfikację błędu pomiaru.
2. Asystent doboru parametrów: Algorytm analizuje położenie suwaka i wyświetla dynamiczne komunikaty sugerujące zmianę opornika wzorcowego (R0), w celu zapewnienia pomiaru w obszarze najwyższej precyzji.
3. Instrukcja: Wbudowany panel z procedurą pomiarową "krok po kroku".

### D. Weryfikacja Techniczna (Testy Jednostkowe)
W kodzie aplikacji zaimplementowano moduł testowy. Przy każdym uruchomieniu symulacji, w konsoli deweloperskiej przeglądarki (klawisz F12 -> zakładka Console) przeprowadzana jest automatyczna weryfikacja poprawności obliczeń matematycznych względem wzorów fizycznych.

## 3. INSTRUKCJA URUCHOMIENIA
1. Pobrać plik .html.
2. Otworzyć plik w dowolnej nowoczesnej przeglądarce internetowej (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari).
3. Aplikacja uruchamia się automatycznie i jest gotowa do pracy.

## 4. SPECYFIKACJA TECHNICZNA
- Język: HTML5, CSS3, JavaScript (ES6+).
- Grafika: SVG (Scalable Vector Graphics) generowana dynamicznie.
- Zależności: Brak (czysty kod, brak zewnętrznych bibliotek).
