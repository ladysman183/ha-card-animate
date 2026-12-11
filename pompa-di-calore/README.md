# Pompa di calore · riscaldamento a pavimento

| V1 BASE | V2 PRO |
|---|---|
| ![V1](img/v1_base.png) | ![V2](img/v2_pro.png) |

| V3 ACQUA CALDA · scalda il pavimento | V3 ACQUA CALDA · scalda l'acqua |
|---|---|
| ![V3 pavimento](img/v3_pavimento.png) | ![V3 acqua](img/v3_acqua_calda.png) |

Tre versioni della stessa card. Puoi installarne una o tutte: **usano tutte lo stesso package**.

**Cosa fanno tutte e due**
- 🟠 **Sta scaldando:** fulmine acceso, ventola che gira veloce, acqua che scorre nei tubi del massetto e onde di calore che salgono. Più la stanza si avvicina all'obiettivo, più il pavimento passa dall'ambra al rosso.
- 🔵 **In pausa (ECO):** la pompa è accesa ma non consuma, perché l'obiettivo è raggiunto. Ventola lenta, tutto blu.
- ⚫ **Spenta:** tutto grigio.
- **Barra 15–25°** con la temperatura della stanza e il segno sull'obiettivo.
- **Pulsanti −0,5° / +0,5°** sull'obiettivo e **Accendi/Spegni**, con conferma.

**Nella V2 PRO e nella V3**
- Unità della pompa più grande e realistica.
- 6 riquadri:
  - **kWh e € di oggi**
  - **kWh e € del mese**
  - **ore di funzionamento**
  - **% coperta dal fotovoltaico**, con la batteria
  - **umidità**
  - **differenza tra dentro e fuori**

**Solo nella V3 ACQUA CALDA** (pompa di calore che fa anche l'acqua calda)
- Accanto alla pompa c'è il **bollitore dell'acqua calda**, che si riempie col colore della temperatura: azzurro sotto 35°, arancione fino a 48°, rosso sopra.
- **Valvola a 3 vie:** quando la pompa scalda l'acqua il bollitore si illumina e fa le bollicine, la scritta diventa "⇠ acqua calda" e il pavimento si ferma (diventa blu). Quando torna al riscaldamento compare "pavimento ⇢".
- Stato in chiaro: "Sta scaldando il pavimento" oppure "Sta scaldando l'acqua calda".
- Il riquadro "Dentro/fuori" diventa **Acqua calda**, con la temperatura e l'obiettivo oppure la scritta "in carica".

> ℹ️ L'obiettivo è un **valore di riferimento**: la card non comanda il termostato della pompa di calore.

---

## File

| File | Cosa è |
|---|---|
| `pompa_calore_card.yaml` | **package**: crea gli aiutanti e i sensori (serve per tutte e due le versioni) |
| `card_pompa_calore_v1_base.yaml` | card V1 BASE |
| `card_pompa_calore_v2_pro.yaml` | card V2 PRO |
| `card_pompa_calore_v3_acqua_calda.yaml` | card V3 con bollitore dell'acqua calda |

## Installazione passo passo

### 1. Il package
1. In File editor apri `/config/packages/` e crea il file **`pompa_calore_card.yaml`**.
2. Incolla tutto il contenuto del file `pompa_calore_card.yaml` di questa cartella.
3. **Cambia 2 nomi.** Sostituisci `sensor.pompa_di_calore_potenza` con il sensore di **potenza** della tua pompa di calore (W o kW) e `sensor.pompa_di_calore_corrente` con quello della **corrente** (A). Se il sensore di corrente non ce l'hai, lascialo com'è.
4. **Salva** (icona del dischetto). Poi Strumenti per sviluppatori → YAML → **Verifica configurazione** → **Riavvia**.
5. In Impostazioni → Dispositivi e servizi → **Aiutanti** imposta:
   - **Obiettivo riscaldamento** → es. 21
   - **Pompa di calore soglia funzionamento** → es. 100 W (sopra questo valore la card scrive "Sta scaldando")

### 2. La card
1. Dashboard → ✏️ **Modifica** → **+ Aggiungi card** → **Manuale**.
2. Cancella il testo di esempio e incolla **tutto** il file della card.
3. Cambia solo le righe sotto `variables:`. Ogni riga ha il suo commento numerato.

| Variabile | Cosa metterci |
|---|---|
| `interruttore` | switch o presa che accende la pompa di calore |
| `potenza` | sensore di potenza (W o kW, si converte da solo) |
| `corrente` | facoltativo, ampere |
| `temp_interna` / `temp_esterna` | **entity_id** (`sensor.xxx`) oppure **parole del nome** del sensore. Tra `[ ]` puoi metterne più di una: le prova in ordine |
| `umidita_interna` | come sopra, ma per il sensore di umidità (solo V2) |
| `tariffa` | `input_number` con il prezzo €/kWh; se non c'è usa 0,25 (solo V2) |
| `fv` / `consumo_casa` / `batteria` | facoltativi: fotovoltaico (V2 e V3) |
| `acs_temperatura` | solo V3: l'entità **`water_heater.`** del bollitore (Ariston, Daikin, Vaillant…; legge `current_temperature`) oppure un sensore. Se non hai niente, basta una sonda Zigbee appoggiata al serbatoio sotto l'isolante |
| `acs_obiettivo` | solo V3: lo stesso `water_heater.` (legge `temperature`) oppure un sensore o un `input_number` |
| `acs_in_carica` | solo V3, facoltativo: `binary_sensor` che dice **quando** la pompa fa l'acqua calda (valvola a 3 vie, stato ACS/DHW) |
| `zone` | solo V3: elenco dei termostati `climate.` delle zone. Se `acs_in_carica` manca, la card capisce da sola: **la pompa lavora ma nessuna zona chiede calore → sta facendo l'acqua calda** |

4. **Salva.**

### 3. Normale nei primi giorni
I kWh di **oggi** e del **mese** partono da zero quando installi il package e si riempiono col tempo. I giorni precedenti non vengono recuperati.

## Problemi

- **Temperatura `--`:** la parola in `temp_interna` non corrisponde a nessun sensore. Metti direttamente l'entity_id (es. `sensor.soggiorno_temperatura`).
- **Oggi / Mese / In funzione `--`:** il package non è caricato. Ricontrolla packages in `configuration.yaml`, poi **Riavvia**.
- **Resta sempre "In pausa":** abbassa la *soglia funzionamento*, oppure controlla che il sensore di potenza legga i watt veri.
