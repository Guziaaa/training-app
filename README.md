# Mój dziennik treningowy

Aplikacja React + Vite z minimalistycznym stylem CSS. Nie wymaga konta ani bazy danych.

## Uruchomienie

Wymagany Node.js (najlepiej wersja 20 lub nowsza).

```bash
npm install
npm run dev
```

Otwórz adres wyświetlony w terminalu (zwykle http://localhost:5173).

## Funkcje
- Oddzielne, początkowo puste kategorie CrossFit i HYROX.
- Dodawanie własnych ćwiczeń, wyszukiwanie.
- Tylko kilogramy, również wartości dziesiętne.
- Pięć ostatnich obciążeń w wierszu, najnowsze po prawej.
- Kliknięcie pustego pola dodaje wynik; wypełnionego edytuje istniejący.
- Gdy pięć pól jest zajętych, dodawanie kolejnego wyniku odbywa się przez Historia -> Dodaj nowy wynik.
- Pełna historia z datami, edycja i usuwanie.
- Automatyczny zapis lokalny w localStorage.

**Uwaga:** Dane są zapisane tylko w konkretnej przeglądarce i mogą zniknąć po wyczyszczeniu jej danych. Nie ma synchronizacji między urządzeniami.
