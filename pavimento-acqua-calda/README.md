# 🔥 Pompa di calore → pavimento · Caldaia a gas → acqua calda

Una card animata per **Home Assistant** che mostra in un colpo d'occhio **tutta la casa che scalda**:
a sinistra la **pompa di calore** che scalda il **pavimento radiante**, a destra la **caldaia a gas**
che prepara l'**acqua calda sanitaria** per il rubinetto.

**Rendi smart una caldaia vecchia con meno di 40 € e senza toccare la caldaia.**

<p align="center"><img src="card.gif" width="420" alt="Card animata pompa di calore e caldaia"></p>

> ⭐ **Ti piace? Lascia una stella in alto a destra!** Mi aiuta a pubblicarne altre, sempre gratis e in italiano.

---

## ✨ Cosa fa

| | |
|---|---|
| 🌀 **Pompa di calore** | ventola che gira, pavimento che si scalda, onde di calore, watt in tempo reale |
| 🔥 **Caldaia** | appena apri l'acqua calda si accende la fiamma e il tubo diventa rosso |
| 🚰 **Rubinetto** | getto d'acqua nel lavandino, vapore quando l'acqua supera i 38° |
| 🌡️ **Temperatura acqua** | letta dalla sonda sul tubo: azzurra, arancione o rossa |
| 📊 **6 riquadri** | kWh e € della pompa oggi, ore accesa, % dal fotovoltaico, gas oggi e del mese in Smc ed €, minuti e numero di accensioni dell'acqua calda |
| 🎛️ **Pulsanti** | −0,5° / +0,5° sulla temperatura obiettivo, storico della temperatura dell'acqua |

**Come fa a sapere quando la caldaia è accesa?** Quando il bruciatore parte, la caldaia assorbe più
corrente (ventilatore e pompa): a riposo ~1–2 W, accesa ~20 W. Un modulo Zigbee lo misura e
Home Assistant calcola tempo di accensione e **gas stimato** (tempo × consumo orario).

---

## 🛒 Cosa ti serve

| Pezzo | A cosa serve | Link |
|---|---|---|
| **SONOFF MINI-ZB1GP** (Zigbee, con misura dei consumi) | va sulla linea elettrica della caldaia e misura i watt: capisce quando il bruciatore è acceso | [Amazon](https://www.amazon.it/s?k=SONOFF+MINI-ZB1GP&tag=ladysman183-21) |
| **SONOFF SNZB-02LD** (termometro Zigbee con sonda) | sonda appoggiata sul tubo dell'acqua calda in uscita: temperatura dell'acqua sanitaria | [Amazon](https://www.amazon.it/s?k=SONOFF+SNZB-02LD&tag=ladysman183-21) |

Ti servono anche: **Home Assistant**, una **chiavetta Zigbee** (Zigbee2MQTT o ZHA) e, per la parte sinistra,
un sensore di potenza sulla pompa di calore (presa smart o salvavita con misura).

> ⚠️ Il MINI-ZB1GP va collegato **sulla 230 V della caldaia**: se non sei pratico fallo fare a un elettricista.
> Il modulo **misura soltanto**, non spegne la caldaia. La sonda si fissa con una fascetta sul tubo dell'acqua calda,
> il più vicino possibile alla caldaia, meglio se coperta con un po' di isolante.

<sub>In qualità di Affiliato Amazon ricevo un guadagno dagli acquisti idonei. A te non costa nulla in più.</sub>

---

## 📦 Installazione passo passo

### 1. button-card
HACS → cerca **button-card** → Scarica → ricarica la pagina.

### 2. Dai un nome ai due sensori
In Zigbee2MQTT chiamali così e le entità saranno già giuste:

| Nome in Zigbee2MQTT | Entità che nasce in Home Assistant |
|---|---|
| `caldaia presa` | `sensor.caldaia_presa_power` |
| `Acqua calda caldaia` | `sensor.acqua_calda_caldaia_temperature` |

Regola: **nome del dispositivo + cosa misura in inglese**, tutto minuscolo, spazi → `_`.

### 3. I package
Se non hai ancora la cartella packages, in `configuration.yaml` aggiungi:
```yaml
homeassistant:
  packages: !include_dir_named packages
```
Poi copia in `/config/packages/`:
- `caldaia_acqua_calda.yaml` (questa cartella)
- `pompa_calore_card.yaml` (cartella [pompa-di-calore](../pompa-di-calore))

**Strumenti per sviluppatori → Verifica configurazione → Riavvia.**

### 4. Imposta i due aiutanti
Impostazioni → Dispositivi e servizi → **Aiutanti** → cerca `gas`, clicca sul nome e scrivi il valore:

| Aiutante | Cosa mettere |
|---|---|
| **Caldaia consumo gas ora** | Smc/h quando la caldaia scalda l'acqua (vedi sotto, per iniziare **1.8**) |
| **Tariffa gas** | €/Smc tutto compreso: totale bolletta ÷ Smc consumati (es. **1.25**) |

**Come calcolo il consumo della mia caldaia?** Sul manuale cerca la *portata termica massima in sanitario* in kW:
`kW ÷ 9,5 × 0,65` ≈ Smc/h. Esempio: 26 kW → 26 ÷ 9,5 × 0,65 ≈ **1,8 Smc/h**.
Poi confronta dopo qualche settimana con il contatore del gas e correggi.

### 5. La card
Dashboard → Modifica → **Aggiungi card → Manuale** → incolla `card_pavimento_acqua_calda.yaml`.
Cambia **solo** le righe numerate dentro `variables:` (i commenti ti dicono cosa mettere).

---

## ❓ Domande frequenti

**La caldaia risulta sempre accesa (o mai).**
Guarda quanti watt fa la tua caldaia a riposo e quando apri l'acqua calda, poi nel package cambia il numero `8`
con un valore a metà strada.

**I riquadri della pompa dicono `--`.**
Manca il package `pompa_calore_card.yaml` o non hai riavviato.

**Non ho la pompa di calore / il fotovoltaico.**
Lascia le righe come sono: la card mostra `--` dove manca il dato e la caldaia funziona lo stesso.

**Il gas è misurato davvero?**
No, è una **stima** (tempo acceso × consumo orario). Con il valore giusto dell'aiutante è molto vicina al contatore.

---

## 📁 File

| File | Cosa contiene |
|---|---|
| `card_pavimento_acqua_calda.yaml` | la card da incollare |
| `caldaia_acqua_calda.yaml` | package: caldaia accesa, minuti, accensioni, gas oggi/mese, aiutanti |
| `card.gif` | animazione della card |

---

Fatto da **Ladysman183** · TikTok e YouTube: **Ladysman183** · [Tutti i link](https://linktr.ee/ladysman183)

Licenza MIT: usala, modificala e condividila liberamente.
