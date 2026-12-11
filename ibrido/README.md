# Centrale termica ibrida

### Pompa di calore + caldaia a gas + termosifoni + pavimento + acqua calda

| Tutte e due accese | Solo pompa di calore |
|---|---|
| ![ibrido](img/ibrido.png) | ![pompa](img/solo_pompa.png) |

Tutto l'impianto in una sola card:

- **3 generatori:**
  - **Pompa di calore**, con la ventola che gira.
  - **Caldaia**, con la fiamma.
  - **Bollitore dell'acqua calda**, che si riempie col colore della temperatura: azzurro, arancione o rosso. Mentre si scalda compaiono le bollicine.
- **Collettore animato**, che si colora a seconda di chi sta lavorando:
  - 🟡 pompa di calore
  - 🔴 caldaia
  - 🟠 tutte e due
- **2 circuiti:** termosifoni e pavimento radiante, che si scaldano insieme alla casa.
- **Stato in chiaro:** "Scalda con la pompa di calore", "Scalda con la caldaia a gas", "Ibrido · pompa di calore + caldaia", "In pausa".
- **6 riquadri:**
  - acqua calda
  - mandata
  - fonte attiva
  - gas di oggi (m³ e €)
  - kWh della pompa di oggi (e €)
  - quota coperta dal fotovoltaico
- **Pulsanti −0,5° / +0,5° e Accendi/Spegni** sul termostato.

## Cosa serve

- **button-card** da HACS.
- Un **termostato** dell'impianto (entità `climate.`).
- Il sensore di **potenza della pompa di calore** (W o kW).
- Tutto il resto è facoltativo:
  - fiamma o modulazione della caldaia
  - temperatura dell'acqua calda
  - mandata
  - gas
  - kWh
  - fotovoltaico

Quello che manca mostra `--`.

> Per avere i **kWh della pompa di oggi**, puoi usare il package della cartella [`pompa-di-calore`](../pompa-di-calore): crea `sensor.pdc_energia_oggi`.

## Installazione passo passo

1. Dashboard → ✏️ **Modifica** → **+ Aggiungi card** → **Manuale**.
2. Cancella il testo di esempio e incolla **tutto** `card_centrale_termica_ibrida.yaml`.
3. Sotto `variables:` cambia le righe: ognuna ha il suo commento numerato.
4. ⚠️ **Il termostato compare anche nei 3 pulsanti in fondo.** Cerca `climate.riscaldamento` (Cmd/Ctrl + F) e sostituiscilo ovunque con il tuo.
5. **Salva.**

## Come decide chi sta scaldando

| Situazione | Come lo capisce |
|---|---|
| Pompa di calore accesa | potenza sopra `pdc_soglia_w` (150 W) |
| Caldaia accesa | sensore `fiamma` acceso, oppure `hvac_action: heating` del termostato se il sensore fiamma non c'è |
| Acqua calda in carica | `acs_in_carica` acceso, oppure temperatura più di 3° sotto l'obiettivo mentre l'impianto lavora |
| Spento | termostato in `off` |
