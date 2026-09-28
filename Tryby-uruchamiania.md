# Tryby uruchamiania w developmencie

Aplikację można rozwijać na dwa sposoby. Różnią się warstwą persystencji.

## Tryb przeglądarkowy (szybki dev / HMR)

```bash
npm start
```

Uruchamia dev server Angulara pod `http://localhost:4200/` (automatyczny reload po zmianach).
Najszybsza ścieżka do pracy nad UI i logiką kalkulacji — **bez** uruchamiania okna desktopowego.

Poza środowiskiem Tauri wtyczki `@tauri-apps/*` nie działają, więc persystencja korzysta z
**fallbacku na `localStorage`**. To odizolowana kopia robocza — nie modyfikuje realnego pliku store'a
aplikacji desktopowej. Przy pierwszym starcie lista kalkulacji jest zasilana snapshotem realnych
danych:

```bash
npm run seed:calc
```

Skrypt kopiuje `%APPDATA%/kalkulator-hippoteczny/calculations.json` do `public/dev-seed/` (asset
serwowany w dev). Jest też uruchamiany automatycznie jako `prestart` przed `npm start`. Gdy realny
plik nie istnieje, dev startuje z pustą listą. Szczegóły:
[`docs/technikalia/persystencja-kalkulacji.md`](https://github.com/gyerosaski/kalkulator-hippoteczny/blob/main/docs/technikalia/persystencja-kalkulacji.md)
(sekcja „Fallback przeglądarkowy”).

## Tryb desktop / Tauri (pełne środowisko)

```bash
npm run tauri:dev
```

Uruchamia dev server Angulara wraz z oknem Tauri (desktop, HMR). Persystencja idzie przez realny store
Tauri — plik `%APPDATA%/kalkulator-hippoteczny/calculations.json`. Ten tryb jest wymagany do
weryfikacji natywnych okien dialogowych (zapis/otwarcie pliku) i realnego zapisu danych.

### Debugowanie frontendu z IntelliJ

W trybie `tauri:dev` (build debug) okno WebView2 wystawia Chrome DevTools Protocol na
`localhost:9222`. W buildzie release (`tauri:build`) port nie jest otwierany.

1. Uruchom `npm run tauri:dev` (albo konfigurację **tauri dev** w IntelliJ) i poczekaj na okno aplikacji.
2. W IntelliJ uruchom w trybie Debug konfigurację **Tauri WebView2 (attach)** (typ „Attach to
   Node.js/Chrome”, port 9222). Obie konfiguracje są w repo w katalogu `.run/` — IntelliJ wczytuje je
   automatycznie.
3. Breakpointy w `src/app/**/*.ts` działają dzięki source mapom z dev servera.

Kontrola: `http://localhost:9222/json` powinien zwrócić cel z adresem `http://localhost:4200/`.
Port 9222 musi być wolny (zajmie go np. Chrome uruchomiony z `--remote-debugging-port=9222`).
Szczegóły:
[`docs/technikalia/tauri.md`](https://github.com/gyerosaski/kalkulator-hippoteczny/blob/main/docs/technikalia/tauri.md)
(sekcja „Debugowanie frontendu z IDE”).

Spakowanie do instalatorów (MSI + NSIS) — artefakty w `src-tauri/target/release/bundle/`:

```bash
npm run tauri:build
```

Pozostałe polecenia: [[Polecenia]].
