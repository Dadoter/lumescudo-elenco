# Elenco spam di LumeScudo

File `elenco.json` scaricato in automatico dall'app LumeScudo (una volta al giorno).

- `numeri`: numeri di spam completi, in forma `+39...`
- `prefissi`: `{"p": "+39899", "tipo": "spam" | "probabile", "nota": "..."}`
  - `spam` = la regola «Spam noto» dell'app
  - `probabile` = la regola «Probabile spam»
- `versione`: cambiarla a ogni modifica (es. `2026-12-16.2`), così l'app sa che è nuovo.

Nessun dato personale: solo numeri e prefissi usati per spam e truffe.
