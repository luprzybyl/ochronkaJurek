# AGENTS.md

Strona WWW **Towarzystwa Przywracania Rodziny (TPR)** i **Ochronki „Jurek”** w Poznaniu (produkcja: `https://tprngo.pl/`).

## Stack i narzędzia

- **React 18** + **React Router DOM v7** (`createBrowserRouter`)
- **Vite 6** (bundler i dev server)
- **SCSS** (`src/index.scss`)
- **ESLint 9** (`eslint.config.js`)
- Brak backendu i bazy danych — statyczna aplikacja SPA z osadzonymi dokumentami PDF i grafikami.

## Komendy

```bash
npm install          # instalacja zależności (lub npm ci)
npm run dev          # dev server (http://localhost:5173)
npm run build        # build z domyślnym base="/ochronkaJurek" (GitHub Pages)
npm run build:ftp    # build z --base=/ pod serwer produkcyjny (tprngo.pl / FTP)
npm run lint         # sprawdzenie ESLint
npm run preview      # lokalny podgląd buildu
```

> Uwaga: produkcyjny deploy na serwer FTP wymaga **`npm run build:ftp`** (`--base=/`), nie `npm run build` (`vite.config.js` ma na sztywno `base: "/ochronkaJurek"`).

## Struktura projektu

- `src/App.jsx` — routing SPA:
  - `/` → `src/pages/Towarzystwo.jsx` (Towarzystwo Przywracania Rodziny: o nas, misja, historia, **dokumenty**, kontakt)
  - `/ochronkaJurek` → `src/pages/HomePage.jsx` (Ochronka Jurek: **o nas** z linkami do deklaracji dostępności i standardów, zdjęcia domu, wsparcie, 1,5%, kontakt)
  - `/ośrodekProFamilia` → `src/pages/Familia.jsx` (komunikat o likwidacji ośrodka i przekierowanie kontaktu)
- `src/pages/Root.jsx` — layout wspólny (`<Outlet />` + `<Footer />`).
- `src/components/` — `Navbar.jsx`, `Hero.jsx`, `Header.jsx`, `Footer.jsx`, `Photos.jsx`.
- `src/pdf/` — wszystkie dokumenty do pobrania (PDF). Importowane bezpośrednio jako moduły ES w plikach JSX, dzięki czemu Vite haszuje je i dołącza do `dist/assets/`.
- `src/img/` — grafiki, ikony, zdjęcia domu (`src/img/house/`).

## Konwencje pracy z dokumentami

- Dokumenty publikujemy na stronie w formacie **PDF** w `src/pdf/`.
- Jeśli nowy dokument przychodzi w `.docx` / `.doc`, skonwertuj go do PDF przed wrzuceniem do `src/pdf/` (np. `libreoffice --headless --convert-to pdf`) i sprawdź, czy polskie znaki oraz układ stron są poprawne.
- **Podmiana istniejącego dokumentu** (np. Statut, Standardy ochrony małoletnich, Deklaracja dostępności): nadpisz istniejący plik pod tą samą nazwą w `src/pdf/` (nie trzeba zmieniać importów w JSX):
  - Statut TPR (`Towarzystwo.jsx` → sekcja `#documentsTPR` / „Statut”): `src/pdf/StatutTowarzystwaPrzywracaniaRodziny.pdf`
  - Standardy ochrony małoletnich (`HomePage.jsx` → sekcja `#aboutJUREK` / „O nas”): `src/pdf/standardy.pdf`
  - Deklaracja dostępności (`HomePage.jsx` → sekcja `#aboutJUREK` / „O nas”): `src/pdf/dostepnosc.pdf`
- **Nowy dokument** (np. kolejne roczne sprawozdanie finansowe): dodaj PDF do `src/pdf/`, zaimportuj go w `src/pages/Towarzystwo.jsx` i dopisz link `<a href={...} target="_blank">` w sekcji `#documentsTPR`.

## Zasady bezpieczeństwa i higieny repo

- Nigdy nie commituj haseł FTP, kluczy ani danych dostępowych do serwera.
- Przed commitem uruchom przynajmniej `npm run build:ftp` (i `npm run build`), aby potwierdzić, że Vite poprawnie bundluje wszystkie importy i assety.
- Zmiany wprowadzaj na osobnym branchu i wystawiaj przez Pull Request.
