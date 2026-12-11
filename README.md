# 🔥 Card animate per Home Assistant · Ladysman183

![Anteprima](anteprima.png)

Card animate per Home Assistant, **gratis**, in italiano, da copiare e incollare.
Ogni file contiene già la guida passo passo nei commenti in cima.

| Card | Cartella | Package |
|---|---|---|
| Pompa di calore · pavimento **V1 BASE** | [`pompa-di-calore`](pompa-di-calore) | sì |
| Pompa di calore · pavimento **V2 PRO** | [`pompa-di-calore`](pompa-di-calore) | sì (lo stesso) |
| Pompa di calore · pavimento **+ acqua calda V3** | [`pompa-di-calore`](pompa-di-calore) | sì (lo stesso) |
| Caldaia **a gas + termosifoni** | [`caldaia-gas`](caldaia-gas) | no (serve un termostato `climate.`) |
| Centrale termica **ibrida** (pompa di calore + gas + termosifoni + pavimento + acqua calda) | [`ibrido`](ibrido) | no (serve un termostato `climate.`) |
| Piano cottura **a gas** | [`piano-cottura`](piano-cottura) | no |
| Piano cottura **a induzione** | [`piano-cottura`](piano-cottura) | no |
| Aspiratore **A · bidone ciclone** (livello bidone + pulsante Svuotato) | [`aspiratore`](aspiratore) | sì |
| Aspiratore **C · HUD vortice** | [`aspiratore`](aspiratore) | sì (lo stesso) |

## Prima di iniziare (una volta sola)

1. **HACS** installato → [hacs.xyz](https://hacs.xyz)
2. **HACS → Frontend → button-card → Scarica**, poi ricarica il browser (Cmd/Ctrl + Shift + R).
3. Per pompa di calore e aspiratore, attiva i **packages**. In File editor (o Studio Code Server) apri `configuration.yaml` e controlla che ci sia:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Poi crea la cartella `/config/packages`.

## Come scaricare

- **Un file solo:** aprilo qui su GitHub → pulsante **Copy raw file** (icona dei due quadratini) → incolla.
- **Tutto:** pulsante verde **Code → Download ZIP**.

## Problemi comuni

| Cosa vedi | Soluzione |
|---|---|
| `Custom element doesn't exist: button-card` | button-card non è installato, oppure il browser non è stato ricaricato |
| `--` al posto di un valore | il sensore indicato in `variables` non esiste: controlla il nome in Impostazioni → Entità |
| Riquadri kWh / ore con `--` | il package non è caricato: Verifica configurazione → **Riavvia** (non basta ricaricare) |
| "Sensore non trovato" sul piano cottura | metti il tuo sensore di potenza in `variables → potenza` |
| I pulsanti ±0,5° della caldaia non fanno niente | il termostato va cambiato anche nei 3 pulsanti in fondo alla card (Cmd/Ctrl + F) |

## Licenza

Gratis per tutti, nello spirito della community di Home Assistant. Se la condividi o la modifichi, cita il canale 🙏
📺 **YouTube / TikTok: Ladysman183**
