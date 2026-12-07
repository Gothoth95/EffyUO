# EffyUO

Client Ultima Online (Dust765/ClassicUO) per **UODreams** con assistant integrato
(macro Python stile ClassicAssist, hotkey, agenti, PvP) e possibilità di usare ClassicAssist come plugin.

## Installazione (solo la prima volta)

1. Scarica il repository: pulsante verde **Code → Download ZIP**.
2. Estrai la cartella `client` dove vuoi, per esempio `C:\EffyUO`.
3. Rinomina `settings.default.json` in `settings.json` e controlla `ultimaonlinedirectory`
   (la cartella di Ultima Online Classic).
4. Serve il **.NET Desktop Runtime 10 (x64)**: <https://dotnet.microsoft.com/download/dotnet/10.0>

## Aggiornare

Nella schermata di login c'e' il pulsante **Aggiorna EffyUO** (anche in Opzioni → Effy → Aggiornamenti):
il client scarica da GitHub **solo i file cambiati**, li controlla (SHA256), li installa e si riavvia da solo.
Sotto il pulsante compare *Aggiornamento disponibile!* quando c'e' una versione nuova.
Le tue impostazioni, i profili e le macro non vengono toccati.

Il repository da cui scaricare si cambia in `settings.json`:

```json
"update_repository": "Gothoth95/EffyUO",
"update_branch": "main",
"update_check_on_start": true
```

**Hai una versione vecchia senza il pulsante?** Usa ancora una volta `Aggiorna EffyUO.bat`:
scarica questa versione, e da li' in poi ti basta il pulsante nel client.

## Avvio

- `Avvia - Assistant interno.bat` → client con l'assistant integrato (`-assist`, `-pyedit`).
- `Avvia - ClassicAssist.bat` → client con ClassicAssist come plugin: metti il percorso di
  `ClassicAssist.dll` in `settings.json` → `"plugins": ["C:\\...\\ClassicAssist.dll"]`.

## Opzioni → Effy

- **Timer personalizzati** – crei i tuoi timer con nome, durata, grafica e forma
  (circolare, barra orizzontale o barra verticale). Partono da un testo del journal, usando un
  oggetto, con `-timer <nome>` o dalle macro (`StartTimerGump`, `StopTimerGump`, `TimerGumpRemaining`).
  Finestra di gestione: pulsante *Gestisci timer* oppure `-timers`.
- **Barre della vita** – larghezza e altezza delle barre personalizzate.
- **Name plates** – barra della vita dentro il name plate, larghezza e altezza regolabili,
  *solo barra* (senza nome), linea della vita, sfondo e opacita', e scelta delle **notoriety**
  su cui mostrarli (innocenti, alleati, grigi, criminali, nemici, assassini, invulnerabili).
- **Grid container** – attivazione, colore dello sfondo e del bordo scelti dalla tavolozza,
  opacita', grandezza delle caselle, colonne e righe iniziali, anteprima, modalita' di ricerca.
- **Curse**, **Mortal Strike**, **Trappole**, **Caller / Last Target**, **Colori oggetti persistenti**.
- **Aggiornamenti** – versione installata e controllo aggiornamenti.

### Tolto in questa versione

- Timer fissi di Enchanted Apple e Heal Potion (sostituiti dai timer personalizzati).
- Corpse Skin e Hit Lower Attack/Defense sui nemici.
- Barra Dismount Prevention sotto il player.
- Blocco movimento.
- Gump "Macro" con l'elenco delle macro in esecuzione.

## Struttura

- `client/` – i file del client (pubblicati così come sono, controllati con SHA256)
- `manifest.json` – elenco dei file con dimensione e hash, letto dall'updater
- `updater/` – `Aggiorna EffyUO.bat` e `updater.ps1`, solo per chi aggiorna da una versione vecchia
- `tools/` – script per pubblicare una nuova versione (`publish.ps1`, `make-manifest.ps1/.py`)
