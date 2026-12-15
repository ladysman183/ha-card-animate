# 🔥 Card animate per Home Assistant · Ladysman183

Card animate per Home Assistant, **gratis**, in italiano, da copiare e incollare.
Guarda le anteprime, scegli quella che ti piace e apri la sua cartella: dentro trovi il file YAML e la guida passo passo.

> ⭐ **Ti piacciono? Lascia una stella in alto a destra!** Mi aiuta a pubblicarne altre, sempre gratis.

## 🆕 Novità: caldaia vecchia resa smart con 2 sensori

<table>
<tr>
<td align="center"><a href="pavimento-acqua-calda"><img src="pavimento-acqua-calda/card.gif" width="340"></a><br><b>Pompa di calore → pavimento · Caldaia a gas → acqua calda</b><br>Fiamma, rubinetto che scorre, temperatura dell'acqua, gas stimato in Smc ed €<br><a href="pavimento-acqua-calda">Apri la card →</a></td>
</tr>
</table>

## 🖼️ Galleria

### Pompa di calore · riscaldamento a pavimento

<table>
<tr>
<td align="center" width="33%"><a href="pompa-di-calore"><img src="pompa-di-calore/v1_base.gif" width="260"></a><br><b>V1 BASE</b><br>Scena animata, obiettivo ±0,5°<br><a href="pompa-di-calore">Apri la card →</a></td>
<td align="center" width="33%"><a href="pompa-di-calore"><img src="pompa-di-calore/v2_pro.gif" width="260"></a><br><b>V2 PRO</b><br>+ consumi, costi, ore, fotovoltaico<br><a href="pompa-di-calore">Apri la card →</a></td>
<td align="center" width="33%"><a href="pompa-di-calore"><img src="pompa-di-calore/v3_acqua_calda.gif" width="260"></a><br><b>V3 ACQUA CALDA</b><br>Pavimento + bollitore con valvola 3 vie<br><a href="pompa-di-calore">Apri la card →</a></td>
</tr>
</table>

### Caldaia a gas · centrale termica ibrida

<table>
<tr>
<td align="center" width="50%"><a href="caldaia-gas"><img src="caldaia-gas/caldaia.gif" width="300"></a><br><b>Caldaia a gas + termosifoni</b><br>Fiamma che modula, termosifoni che si scaldano<br><a href="caldaia-gas">Apri la card →</a></td>
<td align="center" width="50%"><a href="ibrido"><img src="ibrido/ibrido.gif" width="300"></a><br><b>Centrale termica ibrida</b><br>Pompa di calore + gas + termosifoni + pavimento + acqua calda<br><a href="ibrido">Apri la card →</a></td>
</tr>
</table>

### Piano cottura

<table>
<tr>
<td align="center" width="50%"><a href="piano-cottura"><img src="piano-cottura/gas.gif" width="300"></a><br><b>Gas</b><br>Fiamme blu che si accendono con i watt<br><a href="piano-cottura">Apri la card →</a></td>
<td align="center" width="50%"><a href="piano-cottura"><img src="piano-cottura/induzione.gif" width="300"></a><br><b>Induzione</b><br>Zone che pulsano, livello 0–9<br><a href="piano-cottura">Apri la card →</a></td>
</tr>
</table>

### Aspiratore

<table>
<tr>
<td align="center" width="50%"><a href="aspiratore"><img src="aspiratore/A_ciclone.gif" width="300"></a><br><b>A · Bidone ciclone</b><br>Vortice, livello del bidone, pulsante Svuotato<br><a href="aspiratore">Apri la card →</a></td>
<td align="center" width="50%"><a href="aspiratore"><img src="aspiratore/C_hud.gif" width="300"></a><br><b>C · HUD vortice</b><br>Quadrante con anello di potenza e polvere risucchiata<br><a href="aspiratore">Apri la card →</a></td>
</tr>
</table>

## 📋 Elenco

| Card | Cartella | Package |
|---|---|---|
| 🆕 Pompa di calore → pavimento **+ caldaia a gas → acqua calda** | [`pavimento-acqua-calda`](pavimento-acqua-calda) | sì (2: questo + pompa di calore) |
| Pompa di calore · pavimento **V1 BASE** | [`pompa-di-calore`](pompa-di-calore) | sì |
| Pompa di calore · pavimento **V2 PRO** | [`pompa-di-calore`](pompa-di-calore) | sì (lo stesso) |
| Pompa di calore · pavimento **+ acqua calda V3** | [`pompa-di-calore`](pompa-di-calore) | sì (lo stesso) |
| Caldaia **a gas + termosifoni** | [`caldaia-gas`](caldaia-gas) | no (serve un termostato `climate.`) |
| Centrale termica **ibrida** | [`ibrido`](ibrido) | no (serve un termostato `climate.`) |
| Piano cottura **a gas** | [`piano-cottura`](piano-cottura) | no |
| Piano cottura **a induzione** | [`piano-cottura`](piano-cottura) | no |
| Aspiratore **A · bidone ciclone** | [`aspiratore`](aspiratore) | sì |
| Aspiratore **C · HUD vortice** | [`aspiratore`](aspiratore) | sì (lo stesso) |

## 🛠️ Prima di iniziare (una volta sola)

1. **HACS** installato → [hacs.xyz](https://hacs.xyz)
2. **HACS → Frontend → button-card → Scarica**, poi ricarica il browser (Cmd/Ctrl + Shift + R).
3. Per le card con package, attiva i **packages**. In File editor (o Studio Code Server) apri `configuration.yaml` e controlla che ci sia:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Poi crea la cartella `/config/packages`.

## ⬇️ Come scaricare

- **Un file solo:** aprilo qui su GitHub → pulsante **Copy raw file** (icona dei due quadratini) → incolla.
- **Tutto:** pulsante verde **Code → Download ZIP**.

## ❓ Problemi comuni

| Cosa vedi | Soluzione |
|---|---|
| `Custom element doesn't exist: button-card` | button-card non è installato, oppure il browser non è stato ricaricato |
| `--` al posto di un valore | il sensore indicato in `variables` non esiste: controlla il nome in Impostazioni → Entità |
| Riquadri kWh / ore con `--` | il package non è caricato: Verifica configurazione → **Riavvia** (non basta ricaricare) |
| "Sensore non trovato" sul piano cottura | metti il tuo sensore di potenza in `variables → potenza` |
| I pulsanti ±0,5° della caldaia non fanno niente | il termostato va cambiato anche nei 3 pulsanti in fondo alla card (Cmd/Ctrl + F) |

## 🔗 Altri progetti
- 🌡️ [Card temperature di casa](https://github.com/ladysman183/ha-card-temperature): tutte le temperature di casa in un pulsante animato
- 📬 [Cassetta della posta smart](https://github.com/ladysman183/ha-card-posta): sai subito quando arriva la posta
- 📆 [Calendario e promemoria](https://github.com/ladysman183/ha-calendario-promemoria)
- 🗑️ [Card raccolta differenziata](https://github.com/ladysman183/ha-card-spazzatura)
- ⏰ [Ulanzi TC001 / AWTRIX NG + Home Assistant](https://github.com/ladysman183/ulanzi-awtrix-ng-home-assistant)
- 💧 [Contatore acqua smart](https://github.com/ladysman183/contatore-acqua-smart)

## ❤️ Licenza

Gratis per tutti, nello spirito della community di Home Assistant. Se la condividi o la modifichi, cita il canale 🙏
📺 **YouTube / TikTok: Ladysman183** · [Tutti i link](https://linktr.ee/ladysman183)

<sub>Alcuni link ai componenti sono affiliati Amazon: in qualità di Affiliato Amazon ricevo un guadagno dagli acquisti idonei, a te non costa nulla in più.</sub>
