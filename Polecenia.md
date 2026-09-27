# Polecenia

```bash
npm start          # dev server pod http://localhost:4200 (patrz Tryby uruchamiania)
npm run tauri:dev  # dev server + okno Tauri
npm run tauri:build # build frontendu + instalatory MSI/NSIS
npm run build      # produkcyjny build frontendu (dist/)
npm run watch      # build dev w trybie watch
npm test           # testy jednostkowe (Vitest)
npm run prettier   # formatowanie kodu
npm run lint       # ESLint
npm run seed:calc  # odświeżenie snapshotu kalkulacji dla trybu przeglądarkowego
npm run release -- X.Y.Z  # przygotowanie wydania (patrz Wydawanie wersji)
```

Pojedynczy plik testowy:

```bash
npx vitest run src/app/services/calculator/calculator.service.spec.ts
```

Opis trybów: [[Tryby uruchamiania|Tryby-uruchamiania]]. Procedura wydania: [[Wydawanie wersji|Wydawanie-wersji]].
