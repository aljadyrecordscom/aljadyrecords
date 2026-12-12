# Tracciamento Hook Audio — ALJADY RECORDS

Lista interna di lavoro (non collegata al sito pubblico) per tenere il conto di quali hook sono già collegati e quali mancano ancora, per canzone e lingua. Aggiornata il 12/12/2026.

Legenda: ✅ collegato · ⬜ da fare · — lingua non prevista

| Canzone | IT | EN | ES | FR | RU |
|---|---|---|---|---|---|
| Ghost Me, I Ghost You | ✅ | ✅ | ✅ | ✅ | — |
| Sono Perfetta | ✅ | ✅ | ⬜ | ✅ | — |
| La Copertina | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ma Karma | ✅ | ⬜ | ⬜ | ⬜ | — |
| Acqua e Fuoco | ⬜ | ⬜ | ⬜ | ✅ | — |
| The Last Day | ⬜ | ⬜ | ⬜ | ✅ | — |
| UFO — Dedica-Mela | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Serata da Leoni | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Dignità Mantra | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Sei il Mio Segreto | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Magic Night | ✅ | ✅ | ✅ | ✅ | — |
| No Fool | ⬜ | ⬜ | ⬜ | ⬜ | — |
| I Will Do It | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Dubai | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Quadrifoglio Blu | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Tutto in una Stanza | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Era Qui | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Silenzio | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Pupsik | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Countdown | ⬜ | ⬜ | ⬜ | ⬜ | — |

**Strategia concordata**: si aggiungono man mano che ogni traccia ha la sua data di uscita. Basta mandare il file audio + nome canzone + lingua; il collegamento richiede pochi minuti.

**Lingue in più (dal 12/12/2026)**: una canzone può avere una bandierina in più (es. 🇷🇺 RU per La Copertina): si aggiunge solo alla sua scheda (bottone `flag-btn` con `data-lang="RU"`), alla sua riga in `audioMap` (`RU: '/audio/…-RU-hook.mp3'`), alla nota «bientôt» e a «LANGUES». Le altre canzoni non cambiano.

**File**: `audio/<CANZONE>-<LINGUA>-hook.mp3` (mp3 160 kb/s, 44,1 kHz). Dopo una sostituzione dello stesso file aumentare `?v=` in `audioMap`.

**Indizio visivo "👈"**: ogni traccia con almeno un hook reale ha una manina grande con lucetta blu soffusa pulsante, a destra del gruppo di bandierine (classe CSS `.hook-hint`, una per riga).
