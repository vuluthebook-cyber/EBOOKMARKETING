# Marketing małej firmy — landing page e-booka

Statyczna, responsywna strona sprzedażowa jednego produktu cyfrowego. Szczegóły konfiguracji, uruchomienia lokalnego i publikacji znajdują się w tym pliku; uzupełnij cenę, URL checkoutu i dane sprzedawcy w `js/config.js` przed startem sprzedaży.

## Uruchomienie lokalne

```bash
python -m http.server 8000
```

Następnie otwórz `http://localhost:8000`.

## Publikacja

Repozytorium jest przygotowane jako statyczna strona Netlify. Katalog publikacji to `.` (plik `netlify.toml`).

## Sprzedaż

W `js/config.js` uzupełnij potwierdzoną cenę brutto i bezpieczny adres HTTPS koszyka Naffy / Easycart / innej platformy. Pusty adres pozostawia przyciski w trybie demonstracyjnym. Pełny PDF należy przechowywać i dostarczać przez platformę sprzedażową — nie w publicznym repozytorium.
