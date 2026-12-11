# Caldaia a gas · termosifoni

| Sta scaldando | In pausa |
|---|---|
| ![scalda](img/scalda.png) | ![pausa](img/pausa.png) |

Card animata per chi si scalda con la **caldaia a gas e i termosifoni**.

- 🔥 **Fiamma** nella finestrella della caldaia: più alta è la modulazione, più è grande.
- ♨️ **Termosifoni** che passano dal marrone all'arancione e al rosso man mano che la casa si scalda, con le onde di calore che salgono.
- 🔵 **In pausa:** resta acceso solo il pilota blu e i termosifoni restano tiepidi.
- **Barra 15–25°**, con la temperatura di casa e il segno sull'obiettivo.
- **6 riquadri:**
  - mandata ai termosifoni
  - gas di oggi (m³ e €)
  - gas del mese
  - modulazione della fiamma
  - umidità
  - differenza tra dentro e fuori
- **Pulsanti −0,5° / +0,5° e Accendi/Spegni**: comandano **davvero** il termostato.

## Cosa serve

- **button-card** da HACS.
- Un **termostato** della caldaia in Home Assistant (entità `climate.`): Netatmo, tado, Ariston, Vaillant, Bticino, OpenTherm Gateway, ebusd…
- Facoltativi:
  - sensore fiamma o modulazione
  - temperatura di mandata
  - contatore gas (`utility_meter` giornaliero e mensile)
  - `input_number.tariffa_gas` in €/m³

Le parti che non hai mostrano `--` e la card funziona lo stesso.

## Installazione passo passo

1. Dashboard → ✏️ **Modifica** → **+ Aggiungi card** → **Manuale**.
2. Cancella il testo di esempio e incolla **tutto** `card_caldaia_gas_termosifoni.yaml`.
3. Sotto `variables:` cambia le righe: ognuna ha il suo commento numerato.
4. ⚠️ **Il termostato compare anche nei 3 pulsanti in fondo.** Nell'editor premi Cmd/Ctrl + F, cerca `climate.caldaia` e sostituiscilo ovunque con il tuo.
5. **Salva.**

## Come capisce se la caldaia sta scaldando

1. Se hai un sensore `fiamma`, usa quello: `on`, `heating` o un numero maggiore di 0.
2. Altrimenti usa l'attributo `hvac_action: heating` del termostato.
3. Se il termostato è `off`, la card mostra **Spenta**.

## Contatore gas: esempio di `utility_meter`

```yaml
utility_meter:
  gas_oggi:
    source: sensor.contatore_gas   # il tuo sensore in m³ (sempre crescente)
    cycle: daily
  gas_mese:
    source: sensor.contatore_gas
    cycle: monthly
```
