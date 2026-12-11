# Aspiratore · bidone ciclone e HUD vortice

| A · Bidone ciclone | C · HUD vortice | C · spento |
|---|---|---|
| ![A](img/A_ciclone.png) | ![C](img/C_hud.png) | ![C spento](img/C_spento.png) |

Due card per un aspiratore collegato a una **presa smart con misura dei consumi**. Possono usare lo stesso package.

**A · Bidone ciclone**
- Bidone in acciaio con il tubo. Quando aspira, la polvere scorre nel tubo e dentro gira un vortice a tornado, più veloce a potenza alta.
- **Livello del bidone:** si riempie in base alle ore di uso. Il colore passa da azzurro a giallo e poi a rosso, e all'85% compare "da svuotare!".
- **Pulsante Svuotato:** riporta il bidone a 0%, con conferma.

**C · HUD vortice**
- Quadrante tondo con l'anello della potenza, due spirali che girano in versi opposti e la polvere risucchiata al centro.

**Cosa mostrano tutte e due**
- Watt attuali e costo all'ora
- Tempo di aspirazione di oggi
- kWh ed € di oggi (in C anche quelli del mese)
- Pulsanti Accendi/Spegni e Storico

**Protezione per le prese "bloccate".** Alcune prese Wi-Fi restano su valori alti anche da spente. La card considera l'aspiratore acceso solo se la presa è accesa **e** i watt superano la soglia. Il package ricalcola i kWh da una potenza "pulita", che vale 0 a presa spenta.

## File

| File | Dove va |
|---|---|
| `aspiratore_card.yaml` | `/config/packages/` |
| `card_aspiratore_A_ciclone.yaml` | dashboard → card Manuale |
| `card_aspiratore_C_hud.yaml` | dashboard → card Manuale |

## Installazione passo passo

1. **Package.** Copia `aspiratore_card.yaml` in `/config/packages/`. Sostituisci `switch.aspiratore` e `sensor.aspiratore_potenza` con la presa e il sensore di potenza del tuo aspiratore. Poi **Verifica configurazione** e **Riavvia**.
2. **Aiutante.** In Impostazioni → Aiutanti, imposta **Aspiratore capacità bidone**: quante ore di aspirazione servono per riempirlo, per esempio 8. Serve solo per la card A.
3. **Card.** Dashboard → ✏️ → **+ Aggiungi card** → **Manuale**, poi incolla tutto il file.
4. **Variabili.** Sotto `variables:` cambia le righe commentate. Nella card c'è anche `switch.aspiratore` nei pulsanti in fondo: cercalo con Cmd/Ctrl + F.

| Variabile | Cosa metterci |
|---|---|
| `interruttore` | presa smart dell'aspiratore |
| `potenza` / `corrente` | sensori della presa (W o kW, A) |
| `soglia_w` | sopra questi W la card scrive "Sta aspirando" (150 di default) |
| `potenza_max` | W a piena potenza: regola la velocità del vortice e la barra (1800 di default) |
| `tariffa` | `input_number` con il prezzo in €/kWh (se non c'è usa 0,25) |
| `titolo` | scritta in alto |

> Il contatore del bidone parte da zero quando installi il package. Premi **Svuotato** la prima volta che vuoti il bidone.
