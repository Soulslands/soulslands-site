---
title: Installare il launcher
slug: installare-il-launcher
category: Generale
visibility: Pubblica
---
# 🧰 Installare il launcher

*Come scaricare il Soulslands Launcher, aprirlo la prima volta su Linux, su macOS e su Windows, dove tiene i suoi file, come ripartire da zero e come controllare la connessione.*

---

Il **Soulslands Launcher** è il programma che installa il gioco e lo tiene aggiornato. Da lì scegli la versione, crei le istanze (ognuna con le sue impostazioni e i suoi mondi), giochi in locale o entri nei server online. Questa pagina spiega i primi passi su **Linux**, su **macOS** e su **Windows**. Il launcher per Windows c'è dalla versione 0.1.4 del gioco.

## 🔑 Chi può scaricarlo

- Il launcher si scarica solo dalla [pagina Download dello studio Mahoroba](https://account.mahoroba.studio/download/soulslands), e solo con un account che **possiede il gioco** (comprato o attivato con una chiave regalo). Senza, la pagina spiega come comprarlo o attivarlo con una chiave regalo.
- Una volta installato, il launcher funziona anche per giocare in locale con un profilo offline. Per entrare in un server online serve invece l'account che possiede il gioco.
- Il server dedicato è un'altra cosa: si scarica gratis dalla stessa pagina, anche senza il gioco. Ogni versione installata dal launcher ha comunque il suo server accanto al gioco: come avviarlo con un doppio clic e far entrare gli amici è in [Ospitare un server](/wiki/ospitare-un-server).
- Scarica il launcher solo da quella pagina. Il launcher poi controlla ogni file del gioco che scarica con le firme digitali del gioco stesso: un file alterato non viene installato.

## 🐧 Linux

Su Linux il launcher è un unico file **AppImage**, cioè un programma che si avvia senza installazione: `soulslands-launcher-<versione>-x86_64.AppImage`, per PC a 64 bit (x86_64). All'inizio del file c'è il runtime AppImage, un piccolo programma open source separato che apre il file e avvia il launcher: le sue note di licenza sono dentro il file stesso.

1. Scarica il file dalla pagina Download e mettilo dove preferisci (per esempio in una cartella `Applicazioni` nella tua home).
2. Rendilo eseguibile. Dal file manager: tasto destro, **Proprietà**, poi la voce che permette di eseguire il file come programma. Dal terminale:

   ```sh
   chmod +x soulslands-launcher-*-x86_64.AppImage
   ```

3. Avvialo con un doppio clic, oppure dal terminale con `./soulslands-launcher-<versione>-x86_64.AppImage`.

## 🍎 macOS

Su macOS il launcher è l'app **Soulslands Launcher**, in un'immagine disco: `soulslands-launcher-<versione>-aarch64-apple-darwin.dmg`. Solo la prima uscita del gioco, la 0.1.0, dava il launcher in uno zip; dalla 0.1.1 è sempre un `.dmg`.

- **Solo Mac con Apple Silicon** (chip M1 e successivi). I Mac con processore Intel non sono supportati.
- **Non è autenticato da Apple.** L'autenticazione (in inglese *notarization*) richiede un account Apple Developer a pagamento, che lo studio per ora non ha. Per questo la prima apertura va sbloccata a mano, una volta sola. La sicurezza dei file del gioco non cambia: il launcher controlla ogni file che scarica con le firme digitali del gioco, come su Linux.

### 📦 Installare e aprire la prima volta

1. Scarica il file `.dmg` dalla pagina Download e aprilo con un doppio clic: si apre una finestra con l'app **Soulslands Launcher** e un collegamento chiamato **Applications**, che porta alla cartella Applicazioni del Mac.
2. Trascina l'app sul collegamento **Applications**, poi espelli l'immagine disco (nel Finder, il pulsante di espulsione accanto a **Soulslands Launcher** nella barra laterale).
3. Fai doppio clic sull'app. macOS si rifiuta di aprirla, perché l'app non è autenticata: chiudi l'avviso.
4. Apri **Impostazioni di Sistema**, poi **Privacy e sicurezza**. Nella sezione **Sicurezza** fai clic su **Apri comunque** (in inglese *System Settings*, *Privacy & Security*, *Open Anyway*). Il pulsante resta visibile per circa un'ora dopo il tentativo di apertura, e macOS chiede la password con cui accedi al Mac ([guida di Apple](https://support.apple.com/it-it/guide/mac-help/mh40616/mac)).
5. Da quel momento l'app si apre come tutte le altre.

In alternativa ai passi 3 e 4, dal **Terminale**, dopo aver spostato l'app in Applicazioni:

```sh
xattr -dr com.apple.quarantine "/Applications/Soulslands Launcher.app"
```

Il comando toglie dall'app il segno di "scaricato da Internet" che il browser mette sul file scaricato e che fa scattare il blocco. I file del gioco che il launcher scarica dopo non hanno quel segno: il gioco e il server si avviano senza altri avvisi.

### 🔐 Il Portachiavi dopo un aggiornamento

Il launcher tiene l'accesso al tuo account Mahoroba nel **Portachiavi** di macOS. Dopo ogni aggiornamento del launcher, macOS lo vede come un'app nuova e chiede di nuovo il permesso di leggere quella voce: scegli **Consenti sempre** (*Always Allow*). Succede una volta per ogni nuova versione del launcher, non a ogni avvio.

## 🪟 Windows

Su Windows il launcher è un unico programma, senza installazione: `soulslands-launcher-<versione>-x86_64-pc-windows-msvc.exe`, per PC a 64 bit (x86_64).

- **Non ha ancora la firma del codice.** La firma (in inglese *code signing*) è un certificato che dice a Windows chi ha pubblicato il programma; il launcher non ce l'ha ancora. Per questo, la prima volta che lo apri, Windows può bloccarlo con un avviso. Come su macOS, la sicurezza dei file del gioco non cambia: il launcher controlla ogni file che scarica con le firme digitali del gioco.

### 📦 Aprirlo la prima volta

1. Scarica il file `.exe` dalla pagina Download e mettilo in una cartella a tua scelta.
2. Avvialo con un doppio clic.
3. Se compare la finestra **Windows ha protetto il PC** (Microsoft Defender SmartScreen; in inglese *Windows protected your PC*), fai clic su **Ulteriori informazioni** (*More info*), poi su **Esegui comunque** (*Run anyway*).
4. Da quel momento il launcher si apre come gli altri programmi.

## 📁 Dove tiene i suoi file

Al primo avvio il launcher propone una **cartella dati**, dove mette le versioni del gioco installate e le istanze, e ti lascia sceglierne un'altra. La cartella scelta deve essere vuota o contenere già i dati del launcher. Puoi cambiarla più tardi da **Settings > Folders and network**: i vecchi dati restano dove sono, e la nuova cartella vale dal riavvio successivo.

| Sistema | Cartella dati (proposta al primo avvio) | Configurazione del launcher |
|---|---|---|
| Linux | `~/.local/share/soulslands-launcher` (oppure `$XDG_DATA_HOME/soulslands-launcher`, se la variabile è impostata) | `~/.config/soulslands-launcher` (oppure `$XDG_CONFIG_HOME/soulslands-launcher`) |
| macOS | `~/Library/Application Support/Soulslands Launcher/Data` | `~/Library/Application Support/Soulslands Launcher` |
| Windows | `%LOCALAPPDATA%\Soulslands` (di solito `C:\Users\<nome>\AppData\Local\Soulslands`) | `%APPDATA%\Soulslands Launcher` (di solito `C:\Users\<nome>\AppData\Roaming\Soulslands Launcher`) |

- **Su Windows il percorso della cartella dati è lungo al massimo 60 caratteri**, perché i file del gioco installati dentro restino nel limite di lunghezza dei percorsi di Windows. La cartella proposta ci sta con un nome utente fino a circa 20 caratteri. Se la cartella è troppo lunga il launcher la rifiuta con il messaggio `The game folder's path is too long`: scegline una con un percorso più corto, per esempio `C:\Soulslands`.
- Nella cartella dati, `versions/` contiene le versioni del gioco installate, condivise da tutte le istanze (con il server di ogni versione, vedi [Ospitare un server](/wiki/ospitare-un-server)), e `instances/<istanza>/game/` la cartella di gioco di ogni istanza: impostazioni, mondi in singolo, log, screenshot, pacchetti di risorse (`resourcepacks/`) e mod (`mods/`, e `mods-disabled/` per quelle spente; vedi [Pacchetti di risorse e mod](#pacchetti-di-risorse-e-mod)).
- La configurazione (il file `launcher.json`, con la cartella dati scelta) sta sempre fuori dalla cartella dati. L'accesso all'account non è scritto in nessuna delle due cartelle: sta nel portachiavi del sistema (il Portachiavi su macOS, **Gestione credenziali** su Windows).
- La cartella `soulslands` (Linux) o `Soulslands` (macOS) senza la parola "launcher" appartiene al gioco avviato da solo, senza launcher: se contiene solo i file del gioco, il launcher non la propone come cartella dati. Su Windows il gioco avviato da solo usa `%APPDATA%\Soulslands` (in `AppData\Roaming`), una cartella diversa da quella dati del launcher (in `AppData\Local`), anche se hanno lo stesso nome.
- Se usavi già il launcher in una delle cartelle precedenti, `~/.local/share/soulslands` su Linux o `~/Library/Application Support/Soulslands` su macOS, il launcher la ritrova da solo e continua a usarla: non sposta e non copia niente.

## 🔄 Passare alla versione 0.2.0

La versione del gioco uscita il 25/12/2026 è la **0.2.0**, e richiede il launcher **0.2.1**.

1. **Scarica il launcher nuovo** dalla [pagina Download](https://account.mahoroba.studio/download/soulslands): il launcher non si aggiorna da solo. Quello vecchio ti avvisa che ce n'è uno più recente.
2. **Cambia la versione dell'istanza**: scegli l'istanza, premi **Edit**, in **Game version** scegli **Newest release (0.2.0)** e premi **Save**. Senza questo passo l'istanza continua ad avviare la versione di prima. Impostazioni, tasti ed elenco dei server restano.
3. **Comincia un mondo nuovo.** Un mondo della 0.1.4 si apre solo se accetti di convertirlo: il gioco ne fa prima una copia, e dopo la 0.1.4 non lo apre più. Il terreno generato dalla 0.2.0 è un altro, quindi dove finisce quello vecchio trovi scogliere e coste tagliate dritte.

Per giocare insieme serve la stessa versione: con la 0.1.4 non si entra in un server della 0.2.0, e viceversa. Le novità sono nel [post del devlog](/devlog/soulslands-0-2-0).

## 🧩 Pacchetti di risorse e mod

> 📌 **Versioni.** La sezione **Mods** c'è dal launcher **0.2.1**, uscito con il gioco 0.2.0; il launcher 0.2.0 ha solo **Resource packs**. Le domande dei mondi sulle mod e la schermata per modificare un mondo ci sono dalla versione **0.2.0 del gioco**.

Ogni istanza ha i suoi **pacchetti di risorse** (texture, suoni e testi che cambiano l'aspetto del gioco) e le sue **mod** (che aggiungono blocchi, oggetti e regole). Si gestiscono dal launcher: scegli l'istanza, premi **Edit** e apri la sezione **Resource packs** o **Mods**.

### 🛠️ Nel launcher

- **Le modifiche valgono subito.** Ogni pulsante di queste due sezioni cambia i file all'istante: **Save** e **Cancel** della finestra non le annullano.
- **Solo a gioco chiuso.** Mentre l'istanza è avviata i pulsanti sono spenti: chiudi il gioco, poi cambia pacchetti e mod. L'elenco e **Open folder**, che apre la cartella `resourcepacks/` o `mods/` dell'istanza, funzionano anche a gioco aperto.
- **Aggiungere.** Un pacchetto con **Add folder**: solo cartelle, uno zip va prima estratto. Una mod con **Add .zip** o **Add folder**. Puoi anche trascinare la cartella o il file sulla sezione. Il launcher legge prima il pacchetto o la mod: se non è utilizzabile lo rifiuta e dice perché, senza copiare niente. Un pacchetto aggiunto parte spento; una mod aggiunta è subito a disposizione dei mondi. Se la mod ha lo stesso namespace (il prefisso dei suoi id, come `miamod:`) di una che c'è già, il launcher chiede: **Replace** mette la nuova e cancella la vecchia, **Cancel** non cambia niente.
- **Pacchetti: accendere e ordinare.** **Enable** accende un pacchetto e lo mette in cima, **Disable** lo spegne, le frecce lo spostano: un pacchetto più in alto vince su quelli sotto. Si accendono al massimo 64 pacchetti. È la stessa lista che cambi dalle opzioni del gioco.
- **Mod: spegnere e riaccendere.** **Disable** sposta la mod da `mods/` a `mods-disabled/`, **Enable** la rimette in `mods/`. Il gioco legge solo `mods/`: una mod spenta non è offerta a nessun mondo. `mods/` tiene al massimo 256 voci, e **Enable** rifiuta una mod con lo stesso namespace di una già accesa.
- **Togliere.** **Remove** chiede conferma e cancella i file del pacchetto o della mod: non finiscono nel cestino e non si recuperano.

### 🌍 Le mod e i mondi

**Deciso da Aruto (08/12/2026):** le mod accese nell'istanza sono il limite di ogni suo mondo in singolo. Un mondo usa solo mod accese nell'istanza, e può lasciarne fuori alcune.

- **Creare un mondo.** **Create world** spunta tutte le mod utilizzabili di `mods/`: togli la spunta a quelle che il mondo non deve usare, e il mondo non chiederà più di loro.
- **Una mod nuova.** Se accendi o aggiungi una mod dopo aver creato un mondo, all'apertura successiva il gioco chiede *There is a new mod: … Add it to this world?*. **Yes** la aggiunge al mondo, **No** apre il mondo senza e chiede di nuovo la volta dopo, **Never for this world** non chiede più.
- **Una mod spenta o tolta.** Un mondo che la usava lo dice a ogni apertura, nella finestra **Missing mods**: **Open anyway** lo apre senza, e i blocchi e gli oggetti della mod restano fermi nel mondo finché la mod non torna; **Cancel** non lo apre. Quando riaccendi la mod, il mondo la riprende com'era.
- **Modificare un mondo.** Nell'elenco **Single player** scegli il mondo e premi **Edit**: vedi le mod del mondo e quelle dell'istanza. Spunta una mod per aggiungerla, anche una a cui avevi risposto **Never for this world**, poi premi **Save and play**. Una mod "Never" che non è accesa nell'istanza va prima accesa dal launcher. Togliere da un mondo una mod che usa già non si può ancora. **Edit** c'è solo per un mondo già aperto almeno una volta e salvato con il formato dei dati di questa versione del gioco: un mondo di una versione più vecchia va prima aperto con **Play**.

## 🧽 Il reset pulito

> 📌 **Versioni.** Il reset pulito e il [controllo della connessione](#controllo-della-connessione) ci sono dal launcher **0.2.1**, uscito con il gioco 0.2.0.

Il **reset pulito** cancella quello che il launcher ha creato su questo computer, così il suo avvio seguente è come il primo, tranne quello che scegli di tenere. Si apre da **Settings > Folders and network**, con il pulsante **Clean reset…**. Non è una disinstallazione: il programma del launcher (il file AppImage su Linux, l'app su macOS, il file `.exe` su Windows) resta dov'è, e lo togli tu se vuoi.

### ☑️ Cosa scegli di cancellare

Il launcher chiede sempre prima: il pulsante apre la finestra **Clean reset**, con una casella per ogni categoria. Mondi e server partono **non spuntati**, tutto il resto spuntato.

| Casella | All'apertura | Cosa cancella |
|---|---|---|
| **Worlds** | non spuntata | I mondi in singolo di ogni istanza, e quelli delle istanze che avevi già cancellato |
| **Hosted servers** | non spuntata | I file dei server che hai ospitato da una versione installata: mondi, impostazioni e log (vedi [Ospitare un server](/wiki/ospitare-un-server)). Se la lasci vuota ma spunti **Installed game versions**, questi file passano prima nella cartella `hosted-servers/` della cartella dati e restano lì |
| **Saved servers** | non spuntata | La lista dei server di ogni istanza e le chiavi dei server che il gioco conosce già |
| **Instances** | spuntata | Il resto di ogni istanza: impostazioni, screenshot, log, pacchetti di risorse e mod |
| **Installed game versions** | spuntata | Le versioni del gioco scaricate e quello che il launcher tiene per controllarne gli aggiornamenti |
| **Accounts** | spuntata | Fa uscire ogni account dallo studio, toglie gli accessi salvati nel portachiavi del sistema e cancella la lista degli account |
| **Launcher settings** | spuntata | La configurazione del launcher, il tema e la dimensione del testo, le impostazioni di partenza delle istanze e le note delle versioni salvate; su macOS anche le preferenze e lo stato della finestra che macOS tiene per l'app |

- **Vedi tutto prima di confermare.** Sotto ogni casella spuntata la finestra mostra le cartelle che cancellerà e le cose che contano: le istanze con i nomi dei loro mondi, gli account (quelli dello studio vengono prima fatti uscire dallo studio), le versioni installate con la loro dimensione in MB e i server ospitati. La lista cambia mentre spunti o togli le caselle. In fondo, **Left as it is** dice cosa resta e perché.
- **Cancel** è il pulsante già scelto, e Esc vale come **Cancel**. Con nessuna casella spuntata il pulsante che cancella è spento.
- **Delete and close the launcher** cancella per sempre: i file non vanno nel cestino e non si recuperano. Alla fine la finestra **Clean reset done** elenca cosa ha cancellato (**Deleted**) e cosa ha tenuto (**Kept**), e **Close the launcher** chiude il launcher. Lo riapri tu quando vuoi.

### 💾 Se tieni qualcosa

- Un'istanza di cui tieni i mondi o la lista dei server resta con la sua cartella e con quello che hai tenuto, anche con **Instances** spuntata; il resto se ne va. Con **Accounts** spuntata non è più legata a nessun account.
- Se la cartella dati tiene qualcosa, al prossimo avvio il launcher la riapre con quello che hai tenuto, anche con **Launcher settings** spuntata: la finestra del risultato lo dice con *At its next start the launcher opens … again, with what you kept.*
- Per il resto il prossimo avvio è un primo avvio: nessun account, nessuna versione installata, impostazioni di partenza.

### 🛡️ Cosa non tocca mai

- **La cartella del gioco avviato da solo**, con i suoi mondi e le sue impostazioni (vedi [Dove tiene i suoi file](#dove-tiene-i-suoi-file)). Se il launcher usava quella stessa cartella come cartella dati (le cartelle precedenti, su Linux e su macOS), il reset toglie solo i file del launcher e lascia la cartella e i file del gioco.
- **Le cartelle di altri programmi**, come quelle di Prism Launcher, MultiMC o ATLauncher, e la tua cartella home: una cartella che non contiene niente di questo launcher resta com'è, e la finestra la elenca.
- Dentro `instances/`, **tutto ciò che non è un'istanza di questo launcher**.
- **Una cartella dati che usavi prima** di cambiarla da **Settings**: il launcher non tiene l'elenco delle cartelle vecchie, quindi la lascia dov'è.
- **Mondi e file fuori dalle cartelle del launcher.** E non cancella mai passando da un collegamento (un link a un'altra cartella).

### 🔑 Gli account

Prima di togliere un accesso dal portachiavi, il launcher fa uscire quell'account dallo studio, come **Sign out**. Su macOS il Portachiavi può chiedere ancora una volta il permesso.

- **Studio non raggiungibile.** L'accesso viene tolto lo stesso da questo computer, ma resta valido sullo studio finché non scade: il risultato lo dice per ogni account.
- **Portachiavi bloccato o richiesta rifiutata.** Se il launcher non riesce a togliere un accesso dal portachiavi, si ferma lì e non cancella nient'altro: rispondi alla richiesta del portachiavi o sbloccalo, poi rifai il reset.
- **Portachiavi che non si apre.** Se in quella sessione il launcher non è riuscito ad aprire il portachiavi del sistema, gli accessi salvati lì da una sessione precedente restano e valgono sullo studio finché non scadono: puoi toglierli con il gestore delle password del tuo sistema.

### ⛔ Quando rifiuta

In questi casi il reset non parte e **non cancella niente**; la finestra dice cosa fare:

- una versione del gioco si sta scaricando o installando, o un gioco si sta avviando o è aperto: aspetta o chiudi il gioco;
- un'istanza è aperta: chiudi il gioco;
- un altro Soulslands Launcher usa la stessa cartella: chiudilo;
- un server che ospiti è acceso da una delle cartelle: fermalo prima;
- una cartella del piano è un collegamento a un altro posto, o non è il file o la cartella che il launcher ha creato lì;
- qualcosa è cambiato da quando la lista è comparsa (un'istanza, un mondo o una cartella in più o in meno): controlla la lista nuova e conferma di nuovo.

Se il reset si ferma a metà (per esempio un file che non si può cancellare), la finestra si chiama **Clean reset stopped** e nomina quello che non ha potuto cancellare e perché. Riavvia il launcher e rifai il reset: finisce il lavoro.

## 📡 Controllo della connessione

Se il launcher non riesce ad accedere, a scaricare il gioco o a mostrare le novità, apri **Settings > Connection check** e premi **Check now**. Il launcher chiede a ogni indirizzo che usa se risponde, tutti insieme, e mostra una riga per indirizzo. Mentre controlla il pulsante è spento e compare **Checking…**.

Il controllo **non manda nessun accesso** (né account né password), non ti fa entrare o uscire dall'account e **non cambia niente** su questo computer.

| Riga | Cosa controlla |
|---|---|
| **Account and news** | Il servizio dello studio per il launcher: accesso, novità, profilo e skin. Dice anche se lo studio ha messo in pausa il launcher per manutenzione |
| **Game versions** | La lista delle versioni del gioco nello store e le sue firme |
| **Game downloads** | I file del gioco nello store |
| **Download page** | La pagina dello studio che l'avviso di aggiornamento del launcher apre nel browser |
| **Account recovery page** | La pagina che apre **Forgot your username?** nella schermata di accesso |

Ogni riga mostra lo stato, l'indirizzo completo e una frase in inglese che spiega cosa succede. Gli stati sono tre:

- **Reachable**: l'indirizzo risponde come deve;
- **Offline**: nessun nome si trova, il computer sembra senza rete. In cima compare *No address could be found. This computer seems to be offline: check its network connection.*;
- **Failing**: l'indirizzo non risponde, o risponde male; la frase dice perché.

### 🩺 Cosa fare

| La frase dice (in inglese) | Cosa vuol dire | Cosa fare |
|---|---|---|
| *The name of this server cannot be found* | Il nome dell'indirizzo non si trova (DNS): l'indirizzo è sbagliato, o il servizio dei nomi della tua rete non risponde | Controlla la rete del computer, poi riprova |
| *The server refused the connection* | All'indirizzo non risponde niente | Riprova più tardi; se continua, avvisa lo studio |
| *The server did not answer in time* o *The connection broke before the server answered* | La rete o il server sono lenti, o la connessione si è interrotta | Premi di nuovo **Check now** |
| *The proxy set on this computer refused the connection* | Il proxy del computer non lascia passare | Controlla le impostazioni del proxy, o chiedi a chi gestisce la rete |
| *A web page answered instead of the studio's game API* | Risponde un'altra pagina: un proxy, la pagina di accesso di una rete (Wi-Fi di un albergo, di una scuola) o un altro sito | Accedi alla rete dal browser, poi riprova |
| *The server's security certificate …* | Il collegamento sicuro non va: certificato scaduto, per un altro indirizzo, revocato o di un'autorità che il computer non conosce | Il launcher non si collega e non offre modi per aggirarlo. Se la frase parla di data e ora, controlla l'orologio del computer; se nomina un proxy o un programma di sicurezza (un antivirus che controlla le connessioni), controlla quello; altrimenti riprova più tardi |
| *The server is paused for maintenance* | Lo studio ha messo in pausa il launcher | Riprova più tardi |
| *… is busy and asked to wait* | Il server risponde ma chiede di aspettare | La riga resta **Reachable** e il pulsante torna da solo dopo l'attesa: *you can check again in … s* |
| *… in a newer format. Update the launcher.* | Lo store usa un formato più nuovo di questo launcher | Aggiorna il launcher dalla [pagina Download](https://account.mahoroba.studio/download/soulslands) |
| *… dates do not match this computer's clock* o *… dated after this computer's clock* | L'orologio del computer è sbagliato | Controlla data e ora del computer |
| *… expired*, *… older than the one this launcher already has*, *… names a file this server does not have* | Lo store mostra una copia vecchia o non ancora completa | Niente da fare sul tuo computer: riprova più tardi |
| *… not valid for this launcher*, *… not signed by this launcher's root keys*, *… refused by the launcher's checks* | Le firme dello store non tornano con quelle che il launcher conosce | Aggiorna il launcher; se continua, avvisa lo studio |
| *Tell the studio.* | Le chiavi di firma dello store non vanno d'accordo con quelle che il launcher ha già accettato | Avvisa lo studio |
| *Restart the launcher.* | Una parte del launcher non è partita, o le chiavi salvate sul computer sono di un altro launcher | Chiudi e riapri il launcher |
| *This address is not one the launcher can use* o *Something answers at this address, but not the studio's game API* | Un indirizzo nella configurazione del launcher non è giusto | Controlla il file `launcher.json` (vedi [Dove tiene i suoi file](#dove-tiene-i-suoi-file)): di solito non serve scriverci indirizzi, il launcher ha già i suoi |
| *The server gave an unexpected answer (HTTP …)* | Il server ha risposto con un errore | Riprova più tardi; se continua, avvisa lo studio |

## 🔗 Vedi anche

- [Benvenuto in Soulslands](/wiki/benvenuto) — da dove iniziare a leggere la wiki
- [Ospitare un server](/wiki/ospitare-un-server) — aprire un mondo agli amici con il server di una versione installata
