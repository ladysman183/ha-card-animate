# Piano cottura · gas e induzione

| Gas | Induzione |
|---|---|
| ![Gas](img/gas.png) | ![Induzione](img/induzione.png) |

Due grafiche diverse per lo stesso piano cottura, guidate dal suo **sensore di potenza**. Scegli quella che ti piace, oppure usale tutte e due.

| File | Effetto |
|---|---|
| `card_piano_cottura_gas.yaml` | griglie in ghisa, fiamme blu con la punta arancione che danzano, alone sui fuochi accesi |
| `card_piano_cottura_induzione.yaml` | vetro nero, zone con anelli che pulsano (più veloci a potenza alta), livello 0–9 su ogni zona e barra tasti |

**Cosa mostrano**
- **Potenza** attuale (W o kW).
- **Fuochi accesi:** circa 1 ogni 900 W, fino a 4.
- **Livello 1–9**, calcolato dai watt.
- **Costo all'ora** in €, con la tua tariffa.

## Cosa serve

- **button-card** da HACS.
- Un **sensore di potenza** sul piano cottura: presa smart con misura dei consumi, modulo Shelly, pinza amperometrica sulla linea della cucina…
- Nessun package.

## Installazione passo passo

1. Dashboard → ✏️ **Modifica** → **+ Aggiungi card** → **Manuale**.
2. Cancella il testo di esempio e incolla **tutto** il file che hai scelto.
3. Sotto `variables:` cambia:

| Variabile | Cosa metterci |
|---|---|
| `potenza` | il tuo sensore di potenza, es. `sensor.cucina_potenza` |
| `tariffa` | `input_number` con il prezzo €/kWh; se non c'è usa 0,25 |
| `potenza_zona` | W per ogni fuoco (900 di default) |
| `soglia_w` | sotto questi W il piano risulta spento (30 di default) |

4. **Salva.**

## Problemi

- **"Sensore non trovato: controlla variables":** l'entity_id in `potenza` è sbagliato. Copialo da Impostazioni → Entità.
- **Si accende un solo fuoco anche a piena potenza:** abbassa `potenza_zona`.
- **Costo sbagliato:** controlla che la tariffa sia in €/kWh (es. 0,25), non in centesimi.

> 💡 Su un piano a gas vero non passa corrente. Questa grafica è pensata per chi ha l'induzione ma preferisce l'effetto fiamma.
