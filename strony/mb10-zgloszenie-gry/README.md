# Klub gier — zgłoszenie gry (MB10)

Strona ze zgłaszaniem gier do katalogu: formularz z walidacją (Bootstrap + JavaScript)
i tabela gier. Cały wygląd pochodzi z Bootstrapa, bez własnego CSS.

## Uruchomienie

```
npm install
npm start
```

Strona działa pod adresem http://localhost:3000.

## Struktura projektu

```
mb10/
├── package.json
├── serwer.js          serwer Express (pliki statyczne + Bootstrap)
├── public/
│   ├── index.html     strona: formularz i tabela
│   └── skrypt.js      walidacja i komunikat po zgłoszeniu
└── docs/zrzuty/       zrzuty ekranu
```

## Interfejs

| Element strony | Komponent | Klasy |
|---|---|---|
| pasek tytułowy | navbar | `navbar bg-body-tertiary border-bottom` |
| układ strony | siatka | `row g-4`, `col-12 col-lg-5`, `col-12 col-lg-7` |
| pole tekstowe (nazwa) | form-control | `form-label form-control` |
| min. i maks. graczy obok siebie | siatka w formularzu | `row g-3`, `col-6` |
| lista kategorii | form-select | `form-select` |
| cena z jednostką „zł" | input-group | `input-group has-validation`, `input-group-text` |
| przełącznik dostępności | form-switch | `form-check form-switch`, `form-check-input` |
| przyciski | button | `btn btn-primary`, `btn btn-outline-secondary` |
| komunikat po zgłoszeniu | alert | `alert alert-success alert-dismissible d-none` |
| tabela gier | table | `table table-striped table-hover align-middle`, `table-dark`, `table-responsive` |

## Walidacja

Formularz ma `novalidate` — komunikaty pokazuje Bootstrap (`is-invalid`), a reguły sprawdza `skrypt.js`.

| Pole | Reguła | Komunikat |
|---|---|---|
| Nazwa gry | co najmniej 2 znaki (po `trim`) | Wpisz nazwę (co najmniej 2 znaki). |
| Min. graczy | liczba ≥ 1 | Minimum to 1 gracz. |
| Maks. graczy | liczba ≥ minimum (i ≥ 1) | Maksimum musi być co najmniej równe minimum. |
| Kategoria | wybrana opcja inna niż „Wybierz…" | Wybierz kategorię. |
| Cena | liczba całkowita ≥ 1 | Podaj cenę w pełnych złotych (co najmniej 1). |

Po udanym zgłoszeniu pojawia się zielony alert, a formularz jest czyszczony.

## Zrzuty ekranu

![formularz po kliknięciu „Zgłoś grę" przy pustych polach](docs/zrzuty/walidacja.png)

*formularz po kliknięciu „Zgłoś grę" przy pustych polach*


![zielony alert po udanym zgłoszeniu](docs/zrzuty/zgloszenie.png)

*zielony alert po udanym zgłoszeniu*

![cała strona na ekranie 400 px.](docs/zrzuty/waski.png)

*cała strona na ekranie 400 px.*

## Autor

Marcin Dymowski
