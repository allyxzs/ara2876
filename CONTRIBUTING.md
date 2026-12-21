# Contributing to ARA 2876 — Archaeologist · Old Trades

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history & heritage agent. Site records, context sheets, artefact glossaries, experimental results, translations and accessibility fixes are welcome.

## Ground rules
- **Local-first:** `index.html` must keep working offline from a plain file open, with no build step, tracking or network calls. Field notes stay in local browser storage.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español; update all three in the same change.
- **Evidence and ethics:** cite context, dating basis and permissions; never encourage unlicensed excavation or trade in antiquities.
- **Small, focused commits** with clear imperative messages.

## Develop and test
1. Open `index.html` and try all three languages.
2. Run before and after your change:

   ```sh
   node tests/run.mjs
   ```

3. Tests check required files, three language versions, banner and changelog; CI runs the same command on push and pull request.
4. Keep `docs/guide.md` and `examples/scenarios.md` in EN/PT/ES parity.

## Pull requests
Describe the change, languages updated, and paste `node tests/run.mjs` output.

## Português
Contribuições bem-vindas: registros de sítios, glossários, resultados experimentais e traduções. Mantenha local-first, atualize EN/PT/ES juntos e execute `node tests/run.mjs` antes de enviar.

## Español
Contribuciones bienvenidas: registros de sitios, glosarios, resultados experimentales y traducciones. Mantén local-first, actualiza EN/PT/ES juntos y ejecuta `node tests/run.mjs` antes de enviar.
