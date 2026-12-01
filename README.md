# kompodingoapp
# Kompodingo

Kompodingo to natywna aplikacja na system Android do nauki programowania w języku polskim, inspirowana stylem Duolingo i zaprojektowana zgodnie z wytycznymi Material Design 3 (Material You).

## Dostępne kursy

Aplikacja pozwala na naukę trzech języków programowania z podziałem na sekcje, moduły oraz interaktywne lekcje:

- **Python** – podstawy składni, zmienne, instrukcje warunkowe, pętle, funkcje i struktury danych
- **JavaScript** – podstawy języka, operacje na danych, logika i funkcje
- **Kotlin** – podstawy nowoczesnego języka dla Androida

## Główne funkcje

- **Ścieżka nauki:** Sekcje i moduły z węzłami lekcji (zablokowane, aktywne, ukończone i legendarne).
- **Interaktywne zadania:** Wybór jednokrotny, układanie kodu z bloczków, poprawianie błędów składniowych oraz łączenie pojęć z opisami.
- **System motywacji:** Punkty XP, dzienna seria dni (Streak), diamenty (Gemy) oraz system 5 serc (żyć).
- **Wyzwania:** Zadania dzienne oraz wyzwania miesięczne z paskami postępu i nagrodami.
- **Ligi i ranking:** Rywalizacja w 10 ligach (Brązowa, Srebrna, Złota, Szafirowa, Rubinowa, Szmaragdowa, Ametystowa, Perłowa, Obsydianowa, Diamentowa) z 29 botami oraz strefą awansu (Top 10) i spadku (miejsca 26–30). Reset lig odbywa się w każdą niedzielę o 23:59.
- **Personalizacja (Material 3):** Wybór motywu (jasny, ciemny, systemowy), obsługa Dynamic Color (Android 12+), zmiana koloru akcentu, efekty dźwiękowe, wibracje oraz ustawianie dziennego celu XP.
- **Zapis lokalny:** Cały postęp oraz ustawienia są zapisywane w pamięci urządzenia.

## Pobieranie i instalacja (Android)

1. Przejdź do zakładki **Releases** po prawej stronie repozytorium (lub na górze strony).
2. Pobierz najnowszy plik `.apk` (np. `app-debug.apk`).
3. Otwórz pobrany plik na telefonie z systemem Android i zezwól na instalację z nieznanych źródeł, jeśli system o to poprosi.

## Technologie

- Kotlin
- Jetpack Compose
- Material Design 3 (Material You)
- Architektura MVVM (ViewModel + StateFlow)
- Lokalny zapis danych (DataStore / Room)
