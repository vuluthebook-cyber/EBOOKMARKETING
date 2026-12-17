# Marketing małej firmy — landing page e-booka

Statyczna, responsywna strona sprzedażowa jednego produktu cyfrowego. Strona jest samowystarczalna (SVG, CSS i JavaScript w index.html), nie wymaga kompilacji ani zależności zewnętrznych.

## Uruchomienie lokalne

```bash
python -m http.server 8000
```

Otwórz http://localhost:8000.

## Konfiguracja przed sprzedażą

Na dole pliku `index.html` znajdź obiekt `CONFIG` i uzupełnij:
- `PRICE_LABEL` — potwierdzona cena brutto, np. 79 zł;
- `CHECKOUT_URL` — pełny adres HTTPS koszyka Naffy, Easycart lub innej platformy;
- `SELLER_NAME` i `SELLER_EMAIL` — prawdziwe dane sprzedawcy.

Pusty `CHECKOUT_URL` pozostawia przyciski Kup teraz w trybie demo. Nie dochodzi do płatności ani tworzenia zamówienia.

## Dostarczanie pliku

Pełny PDF nie znajduje się w publicznym repozytorium ani katalogu hostingu. Dodaj plik do panelu platformy sprzedażowej i skonfiguruj automatyczne dostarczenie po opłaceniu zamówienia.

## Publikacja na Netlify

Połącz repozytorium lub przeciągnij katalog projektu do Netlify. Plik `netlify.toml` wskazuje katalog publikacji `.`.

## Ważne

- Nie dodano fikcyjnych opinii ani niepotwierdzonych wyników.
- Nie podano ceny, ponieważ nie została dostarczona.
- Dokumenty prawne są polami do uzupełnienia, nie gotowymi wzorami.
- Topview nie jest dostępny jako połączone narzędzie w tej sesji.
- Teksty produktowe wynikają z e-booka, który wskazuje, że żaden kanał nie gwarantuje klientów.
