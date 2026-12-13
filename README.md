# EffyUO

Client Ultima Online (Dust765/ClassicUO) per **UODreams** con l'assistant
**Effy Assist** (fork di ClassicAssist: macro, hotkey, agenti, PvP) incluso e aggiornato insieme al client.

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

- `Avvia - ClassicAssist.bat` → client con l'assistant. Non c'e' nulla da configurare:
  l'assistant arriva con il client (vedi sotto).

Il vecchio assistant interno (`-assist`, `-pyedit`, macro Python del client) e' stato tolto:
se ti e' rimasto `Avvia - Assistant interno.bat`, puoi cancellarlo.

## ClassicAssist incluso (Effy Assist)

Il client scarica e aggiorna anche l'assistant, nella cartella `Data\Plugins\ClassicAssist`:
basta premere **Aggiorna EffyUO** e poi avviare con `Avvia - ClassicAssist.bat`.

- Viene usato da solo quando in `settings.json` la lista `"plugins"` e' vuota (o punta a un file
  che non esiste). Se hai gia' un tuo ClassicAssist configurato li', continua a essere usato quello.
- Profili, macro, hotkey e password restano nella cartella dell'assistant e **non vengono mai
  toccati dagli aggiornamenti**.
- I profili vengono salvati in modo sicuro: se un file si rovina (client chiuso durante il
  salvataggio) l'assistant ripristina la copia precedente (`nome.json.bak`) invece di non partire.
- Nuova interfaccia: sezioni in una barra in alto, pagine a schede con interruttori, tema scuro
  con accento verde acqua, stato della connessione e delle macro sempre visibile.
- Ricerche di oggetti piu' veloci (macro, autoloot, organizer, scavenger).
- E' un fork di [ClassicAssist](https://github.com/Reetus/ClassicAssist) (licenza GPLv3, testo in
  `Data\Plugins\ClassicAssist\LICENSE.txt`); sorgente del fork: <https://github.com/Gothoth95/LvX>.

## Opzioni → Effy

- **Timer personalizzati** – crei i tuoi timer con nome, durata, grafica e forma
  (circolare, barra orizzontale o barra verticale). Partono da un testo del journal, usando un
  oggetto oppure con `-timer <nome>`.
  Finestra di gestione: pulsante *Gestisci timer* oppure `-timers`.
  Puoi legare un timer a un **buff o debuff**: parte da solo con la durata del server e sparisce quando l'effetto finisce.
- **Barre della vita** – larghezza e altezza delle barre personalizzate.
- **Name plates** – barra della vita dentro il name plate, larghezza e altezza regolabili,
  *solo barra* (senza nome), linea della vita, sfondo e opacita', e scelta delle **notoriety**
  su cui mostrarli (innocenti, alleati, grigi, criminali, nemici, assassini, invulnerabili).
- **Grid container** – attivazione, colore dello sfondo e del bordo scelti dalla tavolozza,
  opacita', grandezza delle caselle, colonne e righe iniziali, anteprima, modalita' di ricerca.
- **Curse**, **Mortal Strike**, **Trappole**, **Caller / Last Target**, **Colori oggetti persistenti**.
- **Aggiornamenti** – versione installata e controllo aggiornamenti.

### Tolto in questa versione

- Assistant interno del client e macro Python del client (resta Effy Assist).
- Scritte *Support Dust765*, *Website* e *Join Dust765 Discord* nella schermata di login.
- Timer fissi di Enchanted Apple e Heal Potion (sostituiti dai timer personalizzati).
- Corpse Skin e Hit Lower Attack/Defense sui nemici.
- Barra Dismount Prevention sotto il player.
- Blocco movimento.
- Gump "Macro" con l'elenco delle macro in esecuzione.

## Struttura

- `client/` – i file del client (pubblicati così come sono, controllati con SHA256)
- `client/Data/Plugins/ClassicAssist/` – l'assistant incluso (senza profili ne' dati personali)
- `manifest.json` – elenco dei file con dimensione e hash, letto dall'updater
- `updater/` – `Aggiorna EffyUO.bat` e `updater.ps1`, solo per chi aggiorna da una versione vecchia
- `tools/` – script per pubblicare una nuova versione (`publish.ps1`, `make-manifest.ps1/.py`)
