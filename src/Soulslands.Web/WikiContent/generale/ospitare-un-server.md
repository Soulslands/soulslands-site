---
title: Ospitare un server
slug: ospitare-un-server
category: Generale
visibility: Pubblica
---
# 🖥️ Ospitare un server

*Come aprire un mondo ai tuoi amici con il server che il launcher ha già installato: dove si trova, cosa mostra la sua finestra, dove tiene i file, come far entrare gli altri e come fermarlo senza perdere niente.*

---

Ogni versione del gioco installata dal [launcher](/wiki/installare-il-launcher) contiene, accanto al gioco, il **server dedicato** (`dedicated-server`): il programma che tiene acceso un mondo online. Non esiste un server ufficiale: i mondi online li ospitano i giocatori. Questa pagina spiega come avviarlo con un doppio clic dal computer su cui giochi.

> 📌 **Versioni.** Questa pagina descrive il server della versione **0.3.0** del gioco. La finestra del server c'è dalla 0.1.3: nelle versioni 0.1.0 e 0.1.1 un doppio clic avvia il server senza niente sullo schermo, quindi avviale da un terminale. Il server per Windows, con la sua finestra, c'è dalla 0.1.4.

**Deciso da Aruto (08/12/2026):** il server avviato senza terminale (con un doppio clic) apre una finestra con il log, l'indirizzo per entrare, i giocatori online e un pulsante **Stop** che salva ed esce; avviato da un terminale si comporta come sempre. Il server della finestra è aperto agli amici: il suo primo `server.toml` ascolta su tutte le reti IPv4 del computer (`0.0.0.0`), in modalità online, e la finestra mostra sempre chi può raggiungerlo.

**Deciso da Aruto (09/12/2026):** con il doppio clic il server tiene i suoi file accanto al programma, come se lo avessi avviato da un terminale aperto in quella cartella. Un avvio da terminale resta come in Minecraft: usa la cartella da cui lo avvii.

## 📍 Dove si trova il server

Il launcher installa ogni versione del gioco una volta sola, nella cartella `versions/` della sua **cartella dati** (vedi [Dove tiene i suoi file](/wiki/installare-il-launcher#dove-tiene-i-suoi-file)). Il server è nella cartella della versione, accanto al gioco:

| Sistema | Cartella del server (con la cartella dati proposta al primo avvio) |
|---|---|
| Linux | `~/.local/share/soulslands-launcher/versions/<versione>/x86_64-unknown-linux-gnu/` |
| macOS | `~/Library/Application Support/Soulslands Launcher/Data/versions/<versione>/aarch64-apple-darwin/` |
| Windows | `%LOCALAPPDATA%\Soulslands\versions\<versione>\x86_64-pc-windows-msvc\` |

- `<versione>` è la versione del gioco che usa la tua istanza: la cartella con quel nome in `versions/`. Se al primo avvio hai scelto un'altra cartella dati, la cartella `versions/` è lì dentro.
- Nella cartella ci sono `client` (il gioco), `dedicated-server` (il server), `server-window` (la sua finestra) e `content/` (i dati del gioco, che il server legge da solo). Su Windows i tre programmi sono `client.exe`, `dedicated-server.exe` e `server-window.exe`.
- Su macOS la cartella `Libreria` della home è nascosta nel Finder: menu **Vai > Vai alla cartella** (Maiuscole+Cmd+G) e incolla il percorso. Su Windows la cartella `AppData` è nascosta in Esplora file: incolla il percorso, con `%LOCALAPPDATA%` all'inizio, nella barra dell'indirizzo.

### 📦 Il server scaricato a parte

Il server si scarica anche da solo, gratis, dalla pagina Download. Gli archivi per PC hanno la finestra; dalla versione 0.1.4 del gioco:

| Sistema | Archivio | Cosa contiene |
|---|---|---|
| Windows | `soulslands-server-<versione>-x86_64-pc-windows-msvc.zip` | `dedicated-server.exe`, `server-window.exe` e `content/` |
| Linux (PC a 64 bit) | `soulslands-server-<versione>-x86_64-unknown-linux-gnu.tar.gz` | `dedicated-server`, `server-window` e `content/` |
| Linux aarch64 (per esempio Raspberry Pi) | `soulslands-server-<versione>-aarch64-unknown-linux-gnu.tar.gz` | `dedicated-server` e `content/`, senza finestra |

- Estrai l'archivio in una cartella a tua scelta: un doppio clic su `dedicated-server` (su Windows `dedicated-server.exe`) apre la finestra, come per il server di una versione installata dal launcher, e il server tiene i suoi file in quella cartella.
- Il server per aarch64 non ha la finestra: serve a chi lo avvia da terminale o come servizio. Con un doppio clic parte senza finestra, nella sua cartella, e si ferma come un programma in background (vedi [Fermare il server](#fermare-il-server)). Anche l'immagine Docker non ha la finestra.

## 🖱️ Avviarlo con un doppio clic

- **Doppio clic su `dedicated-server`** (su Windows `dedicated-server.exe`): si apre la finestra **Soulslands Server**, che avvia il server e lo tiene sotto controllo. Su Linux il file manager può chiedere prima se eseguire il programma: scegli di eseguirlo.
- **Windows**: i programmi del gioco non hanno ancora la firma del codice. Se Windows mostra l'avviso **Windows ha protetto il PC** su un server scaricato a parte, procedi come per il launcher: **Ulteriori informazioni**, poi **Esegui comunque** (vedi [Installare il launcher](/wiki/installare-il-launcher#windows)).
- **Da un terminale** (`./dedicated-server`, su Windows `.\dedicated-server.exe`) la finestra non si apre: il server scrive il log nel terminale, come sempre, e si ferma con Ctrl+C o con il comando `stop`.

### 🍎 macOS e il Terminale

Su macOS il Finder di solito apre un programma come `dedicated-server` dentro l'app **Terminale**. In quel caso è un avvio da terminale: nessuna finestra del server, e i file finiscono nella **cartella home**, perché è lì che il Terminale si apre. Per tenerli accanto al programma, entra prima nella sua cartella e avvialo da lì:

```sh
cd ~/"Library/Application Support/Soulslands Launcher/Data/versions/<versione>/aarch64-apple-darwin"
./dedicated-server
```

Dalla stessa cartella puoi anche avviare `./server-window`: apre la finestra del server, come il doppio clic, e usa sempre la cartella del programma.

## 🪟 Cosa mostra la finestra

La finestra è in inglese, come il launcher. Dall'alto in basso:

| Parte | Cosa dice |
|---|---|
| **Stato** | `Starting`, `Running`, `Saving the world` (sta salvando), `Stopped` con il codice di uscita |
| **Server folder** e **World folder** | la cartella del server e quella del mondo, ognuna con **Open folder** |
| **Who can join** | chi può entrare (vedi [Chi altro può entrare](#chi-altro-puo-entrare)) e l'indirizzo da dare agli amici, con **Copy** |
| **Players online** | quanti giocatori sono online e i loro nomi |
| **Log** | le ultime 10.000 righe del log del server, selezionabili |
| **Campo dei comandi** | una riga va al server come se la scrivessi nella sua console: `list`, `kick <nome>`, `ban <nome>`, `save`, `announce <testo>`, `op <nome>` e `deop <nome>` (sotto, [Gli operatori](#gli-operatori)), `help` per l'elenco |
| **Stop** | salva il mondo e ferma il server |

Quando la cartella del server è una versione installata dal launcher, una riga in più lo ricorda: una versione nuova ha la sua cartella e lì parte un mondo nuovo (sotto, [Una versione nuova, un mondo nuovo](#una-versione-nuova-un-mondo-nuovo)).

## 📁 Dove finiscono i file

Con il doppio clic il server tiene tutto nella **cartella del server**, cioè la cartella del programma: per una versione installata dal launcher è `versions/<versione>/<sistema>/` della tabella sopra. Al primo avvio ci scrive:

| File o cartella | Cosa contiene |
|---|---|
| `server.toml` | le impostazioni del server, che puoi modificare con un editor di testo a server fermo |
| `server-key.pem` | la chiave del server, con cui il gioco dei tuoi amici riconosce questo server |
| `bans.toml` | gli account banditi |
| `server-icon.png` | l'immagine del server nella lista dei server, se la metti tu: un PNG di 64 × 64 pixel, letto all'avvio (dalla versione 0.2.0) |
| `ops.toml` | gli operatori; nasce al primo `op` (sotto, [Gli operatori](#gli-operatori)) |
| `world/` | il mondo |
| `logs/` | i log del server |
| `mods/` e `packs/` | le mod e i pacchetti del server, se li usi |

- **Avvio da terminale**: il server usa la cartella da cui lo avvii (la cartella di lavoro), non quella del programma. Avvialo dalla cartella del server per ritrovare lo stesso mondo.
- **Il primo `server.toml` non è uguale nei due casi.** Quello scritto dalla finestra ascolta su tutte le reti (`bind = "0.0.0.0"`); quello scritto da un avvio da terminale solo su questo computer (`bind = "127.0.0.1"`): per far entrare gli amici cambia la riga in `bind = "0.0.0.0"` e riavvia. Un `server.toml` che esiste già non viene mai riscritto.

## 🔄 Una versione nuova, un mondo nuovo

Ogni versione installata ha la sua cartella. Quando il launcher installa una versione più nuova e avvii il suo server, quel server parte con un `server.toml` nuovo e un **mondo nuovo**. Il mondo di prima non è perso: è nella cartella della versione precedente.

Per continuare a giocare quel mondo con la versione nuova, a server fermo copia dalla cartella vecchia a quella nuova:

- `server.toml`
- `server-key.pem`: senza, il gioco dei tuoi amici vede una chiave diversa e si ferma con l'avviso di chiave cambiata finché ogni giocatore non accetta la nuova;
- `bans.toml`
- la cartella del mondo (`world/`)
- e `mods/` e `packs/`, se li usi.

**Se il `server.toml` viene dalla 0.2.0** può restare com'è: le impostazioni che non ha prendono il valore di partenza. Nella sezione `[rules]` sono nuove:

- `skill_cap_total`, spenta: con `true` torna il [limite sulla somma delle skill](/wiki/skill#il-cap-totale-se-il-server-lo-accende), che nella 0.2.0 era sempre acceso;
- `fire_spread`, accesa: con `false` niente prende fuoco;
- `ghost_mist`, `ghost_countdown`, `ghost_wait` e `ghost_respawn`, accese: la nebbia, il limite di tempo, l'attesa e il ritorno in vita dei [fantasmi](/wiki/morte-e-fantasmi).

**Se il `server.toml` viene dalla 0.1.4**, prima di avviare il server aprilo con un editor di testo:

- **cancella la sezione `[admin]`**, anche se non ci hai mai scritto niente: con quella il server non parte. Gli operatori si nominano dalla console (vedi [Gli operatori](#gli-operatori));
- **guarda `drops_need_tool`** nella sezione `[items]`: lì vale `false`, e così pietra e minerali si raccolgono anche a mani nude. Scrivi `true` per la regola della 0.2.0, in cui serve il [piccone](/wiki/attrezzi).

È lo stesso gesto con cui in Minecraft si sposta il mondo accanto al server più nuovo.

### ⬆️ Aggiornare un mondo di una versione più vecchia

> ⚠️ **Fino all'alpha chiusa conviene cominciare un mondo nuovo a ogni versione.** Il gioco cambia ancora troppo: nessuna versione converte quello che ha salvato una più vecchia (**deciso da Aruto, 25/12/2026**), e una versione futura può rifiutare un mondo vecchio. Con la 0.3.0 comincia con una cartella del mondo nuova. Un mondo della 0.2.0 si apre solo nel modo scritto qui sotto: la terra già esplorata resta com'era, e qualcosa dentro può non funzionare.

Dalla versione 0.2.0 del gioco il server guarda con quale versione è stato giocato il mondo l'ultima volta, prima di scriverci qualsiasi cosa. Se la versione nuova salva i mondi in un formato più nuovo, il primo avvio con il mondo copiato si ferma senza cambiare niente, con un messaggio in inglese che comincia con `cannot start the world <cartella>: it was last played with game version` e chiede di avviare il server **una volta** con l'opzione `--upgrade-world`. Succede anche con ogni mondo giocato fino alla 0.1.4, che non porta ancora la sua versione. Con il doppio clic la finestra mostra il messaggio nel log.

Il doppio clic non passa opzioni: quell'avvio si fa da un terminale, nella cartella del server (su Windows, `.\dedicated-server.exe --upgrade-world`):

```sh
./dedicated-server --upgrade-world
```

- Prima di aggiornare, il server copia il mondo in `backups/world/`, accanto alla cartella `world/` (in generale `backups/<nome della cartella del mondo>/`), e tiene le 3 copie più recenti. Se sul disco non c'è posto per la copia, l'aggiornamento si rifiuta e il mondo resta com'era.
- L'opzione vale solo per quell'avvio e non si scrive in `server.toml`. Dopo, il mondo aggiornato si apre come sempre, anche con il doppio clic: puoi fermare il server nel terminale (`stop` o Ctrl+C) e riavviarlo con la finestra.
- Se l'aggiornamento si interrompe (un crash, il PC spento), l'avvio seguente lo riprende da solo, senza l'opzione.
- Il terreno già esplorato resta com'era, quello nuovo nasce con le regole della versione nuova. Tra la 0.1.4 e la 0.2.0 i due non combaciano: dove si incontrano ci sono scogliere e coste tagliate dritte.
- Al contrario, un server più vecchio della versione che ha giocato il mondo per ultima si rifiuta di aprirlo e non cambia niente (`newer than this server's`): aggiorna il server, oppure rimetti al posto di `world/` una copia fatta prima.

### 🛡️ Il launcher tiene i file del tuo server

Il launcher non cancella mai i file di un server ospitato dentro `versions/`:

- quando ripara una versione, li sposta da parte e poi li rimette al loro posto;
- quando svuota le versioni installate (o, più avanti, quando ne rimuove una), prima li sposta in `hosted-servers/<versione>-<numero>/` nella sua cartella dati, e poi ti avvisa una volta sola con un messaggio che nomina la cartella e il pulsante **Open folder**;
- se in quel momento il server di quella cartella è acceso, rifiuta e ti chiede di fermarlo prima;
- il **reset pulito** nelle impostazioni del launcher (vedi [Il reset pulito](/wiki/installare-il-launcher#il-reset-pulito)) cancella i server ospitati solo se spunti la loro voce, **Hosted servers**, che parte non spuntata.

### 🧹 Togli i launcher 0.1.x

Dopo aver installato il launcher nuovo (0.2.0 o successivo), cancella ogni copia del launcher 0.1.x che hai ancora: su Linux il vecchio file `.AppImage`, su macOS ogni vecchia copia di **Soulslands Launcher** fuori da Applicazioni. Un launcher 0.1.x non sa dei server ospitati: non riesce più ad aprire la cartella dati che il launcher nuovo ha usato, e se il file `trust.json` di quella cartella venisse cancellato o rovinato a mano la svuoterebbe tutta, mondi ospitati compresi.

## 🌐 Far entrare gli amici

- **Sulla stessa rete** (casa tua): il server compare da solo nella schermata **Multiplayer** del loro gioco. Se non compare, danno l'indirizzo che la finestra mostra in **On this network**, per esempio `192.168.1.20:24800`.
- **Da internet**: nel router devi inoltrare la **porta UDP 24800** (quella di `port` in `server.toml`) verso l'indirizzo di questo computer sulla rete di casa. Poi dai agli amici il tuo **indirizzo pubblico** con la porta. La finestra non lo chiede a nessun servizio esterno e non apre porte nel router: l'indirizzo pubblico lo trovi nella pagina del router.
- **Modalità online**: ogni amico entra con il suo account dello studio Mahoroba, e l'account deve **possedere il gioco**. Il server lo controlla con lo studio a ogni accesso.
- **Stessa versione**: chi entra deve avere la stessa versione del server. Con la 0.2.0 non si entra in un server della 0.3.0, e viceversa.
- **Il firewall chiede il permesso** la prima volta: su Windows il Windows Defender Firewall (rete privata o pubblica), su macOS solo se il firewall è acceso. Consenti l'accesso, altrimenti nessuno da fuori raggiunge il server.
- **macOS e la Rete locale** (macOS 15 e successivi): se la finestra mostra la riga `macOS may be blocking the local network for this server`, apri **Impostazioni di Sistema > Privacy e sicurezza > Rete locale** e consenti l'accesso al server.

## 👀 Chi altro può entrare

Il server della finestra è aperto: non c'è una lista di invitati. Questo è quello che vede chi sta sulle tue reti:

- **Può entrare chiunque raggiunga la porta** con un account che possiede il gioco, anche l'amico di un amico o uno sconosciuto sulla stessa rete. Per tenere fuori qualcuno scrivi `ban <nome>` nel campo dei comandi: il server lo espelle e lo scrive in `bans.toml`.
- **Il server si annuncia sulla rete**: ogni 2 secondi lo vede la schermata Multiplayer di chiunque sia sulle reti del computer, anche quella di un albergo o di un bar.
- **Il server si vede prima di entrare**: chi raggiunge la porta legge la descrizione, la versione e **quanti** giocatori sono online, mai i loro nomi. I nomi li vede solo chi entra.

Su una rete condivisa (albergo, bar, scuola) ferma il server, apri il suo `server.toml` con un editor di testo e scegli una delle due strade, poi riavvialo:

```toml
[server]
# solo questo computer può entrare
bind = "127.0.0.1"
```

```toml
[status]
# il server non si annuncia sulla rete: gli amici scrivono l'indirizzo
announce_lan = false
# chi non è entrato non vede quanti giocatori ci sono
show_players = false
```

Le righe esistono già nel file: cambia solo il valore. La finestra mostra il risultato al riavvio.

## 🛡️ Gli operatori

> 📌 **Versioni.** Gli operatori ci sono dalla versione **0.2.0** del gioco. Fino alla 0.1.4 gli admin di un server si scrivevano a mano nella sezione `[admin]` di `server.toml`.

**Deciso da Aruto (10/12/2026):** come in Minecraft, la console del server dà ogni comando in ogni mondo, anche sopravvivenza e hardcore; in chat danno i comandi da amministratore solo gli **operatori**, che la console nomina con `op` e toglie con `deop`, in una lista accanto a `server.toml`. Fonte tecnica: [ADR-0061](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0061-operators-and-chat-commands.md), sezioni 1-3.

Un operatore scrive in chat, con `/` davanti, i comandi da amministratore (`/kick`, `/ban`, `/tp`, `/give`, `/gamemode`, `/time set`, `/save` e gli altri: `/help` gli mostra l'elenco) e dal menu di pausa salva il mondo e, in un mondo creativo, cambia modalità. I suoi comandi non segnano il mondo "con comandi" (vedi [Modalità di gioco](/wiki/modalita-di-gioco#comandi-da-solo)).

- **Nominare e togliere.** Scrivi `op <nome>` nel campo dei comandi della finestra del server, o nel terminale se l'hai avviato da lì; `deop <nome>` toglie il titolo. Lo fa **solo la console**: in chat `/op` e `/deop` sono rifiutati, così un operatore non può nominarne altri né togliere il titolo a un altro.
- **Il nome è quello di adesso.** `<nome>` è il nome che il personaggio del giocatore ha **ora** in questo mondo, online o no; il giocatore deve avere già un personaggio qui. Il server tiene l'**account**, non il nome: se il personaggio cambia nome, l'account resta operatore. Al posto del nome puoi scrivere l'id dell'account che sta in `ops.toml` (per esempio `deop 0f8fad5b-d9cb-469f-a165-70867728950e`): il server lo chiede quando un nome non basta a capire chi intendi.
- **Vale subito.** Il giocatore legge in chat `You are now an operator of this server: type / and a command.` e da quel momento può dare i comandi; i pulsanti del menu di pausa li vede dall'accesso successivo. `deop` toglie i comandi subito (in chat `You are no longer an operator of this server.`).
- **Il file `ops.toml`** sta accanto a `server.toml` e lo scrive il server a ogni `op` e `deop`; manca finché non nomini il primo operatore. Se vuoi modificarlo a mano, **ferma prima il server**: il server legge il file solo all'avvio, e un file che non riesce a leggere ferma l'avvio con un messaggio che lo nomina. Gli operatori sono al massimo 1.024.
- **Chi può esserlo.** Un giocatore che entra nel server con il suo account dello studio.
- **Da solo non ci sono operatori.** Un mondo per giocatore singolo, anche aperto in LAN, ignora `ops.toml`: lì i comandi del proprietario vengono dalla regola "Consenti comandi" del mondo, e un ospite non è mai operatore.
- **La sezione `[admin]` non c'è più.** Un `server.toml` che la contiene ancora non parte: il server dice di cancellarla e di nominare ogni operatore con `op <nome>` dalla console. Chi era admin va nominato di nuovo.

## ⏹️ Fermare il server

- **Stop**, la chiusura della finestra e Alt+F4 salvano il mondo e fermano il server. La finestra mostra `Saving the world` finché il salvataggio finisce, poi si chiude da sola. Se il server si ferma per un errore, la finestra resta aperta sul log con il motivo e un pulsante **Close**.
- **La finestra non uccide mai il server.** Anche se la finestra si chiude male (un crash, **Uscita forzata** sulla finestra), il server se ne accorge, salva ed esce da solo.
- **macOS, Cmd+Q**: la finestra ferma il server e aspetta che finisca di salvare, al massimo 60 secondi, ma senza mostrare `Saving the world`. Se lo riavvii subito, può dirti che il mondo è ancora aperto (sotto): aspetta qualche secondo.
- **Windows, uscita dalla sessione o spegnimento**: il server salva da solo, ma solo nel tempo che Windows lascia ai programmi prima di chiuderli. Ferma il server con **Stop** prima di spegnere.
- **Da terminale**: Ctrl+C, il comando `stop` o la chiusura della finestra del Terminale salvano ed escono.
- Non usare mai `kill -9`, **Uscita forzata** o **Termina attività** di Windows sul server: lo fermano senza l'ultimo salvataggio.

### ⚠️ "Il mondo è già aperto"

Se un server tiene già il mondo (per esempio uno rimasto acceso da un doppio clic su una versione vecchia, o avviato da uno script), il nuovo avvio si rifiuta con un messaggio in inglese che comincia con `cannot open the world <cartella>: it is already open in another program`. Il messaggio dice:

- **la cartella del mondo** che è già aperta;
- **quale programma la tiene**: il nome del file (`dedicated-server`, `server-window` o il gioco `client`), il suo **numero di processo** (il *PID*, il numero con cui il sistema identifica un programma acceso) e l'ora in cui è partito, in UTC;
- **come fermarlo salvando**, secondo il sistema:

| Sistema | Come fermarlo salvando il mondo |
|---|---|
| Linux | `kill <pid>` in un terminale (salva ed esce), oppure **Termina** (non **Uccidi**) nel monitor di sistema |
| macOS | **Esci** (non **Uscita forzata**) in **Monitoraggio Attività**, oppure `kill <pid>` nel Terminale |
| Windows | **Stop** nella sua finestra, oppure `stop` nella sua console; **Termina attività** in Gestione attività lo ferma **senza** l'ultimo salvataggio (resta quello che il server aveva già scritto) |

In tutti i sistemi un server con la finestra si ferma con il suo **Stop**. Poi avvia di nuovo il server.

- Quando il messaggio dice `A server may be running`, il sistema non può provare che quel processo sia ancora acceso: controlla prima in Monitoraggio Attività (macOS), in Gestione attività > Dettagli (Windows) o nel monitor di sistema (Linux) che ci sia quel programma con quel PID. Se non c'è, il mondo può essere aperto su un altro computer che condivide la cartella (un disco di rete, una macchina virtuale): ferma il server lì.
- Se è occupata la porta (`cannot listen on UDP port 24800`), un altro programma, forse un altro server Soulslands, usa già quella porta: fermalo come sopra, oppure scegli un'altra `port` in `server.toml`.

## 🤖 Servizi, script e `nohup`

Un server avviato senza terminale su un desktop apre la finestra. Per un server che deve restare senza finestra usa **`--nogui`**:

- un avvio con `nohup` da un terminale del desktop: `nohup ./dedicated-server --nogui &` (senza `--nogui` si aprirebbe la finestra);
- un servizio di systemd dell'utente, che può ereditare lo schermo della sessione;
- un servizio Windows (NSSM, WinSW) o un'operazione pianificata;
- ogni script che avvia il server.

In alternativa imposta la variabile d'ambiente **`SOULSLANDS_NOGUI`** con un valore qualsiasi non vuoto (per esempio `SOULSLANDS_NOGUI=1`): vale come `--nogui` per tutti i server avviati in quell'ambiente. `--nogui` non cambia niente in un terminale, e non va scritto in `server.toml`: è solo un'opzione della riga di comando.

## 🔗 Vedi anche

- [Installare il launcher](/wiki/installare-il-launcher) — come scaricarlo su Linux, macOS e Windows e dove tiene i suoi file
- [Modalità di gioco](/wiki/modalita-di-gioco) — sopravvivenza, creativa, difficoltà, la chat, `/help` e i comandi
- [Persistenza del mondo](/wiki/persistenza-del-mondo) — cosa viene salvato e quando
