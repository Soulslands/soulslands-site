---
title: Installare il launcher
slug: installare-il-launcher
category: Generale
visibility: Pubblica
---
# 🧰 Installare il launcher

*Come scaricare il Soulslands Launcher, aprirlo la prima volta su Linux, su macOS e su Windows e dove tiene i suoi file.*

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

Al primo avvio il launcher propone una **cartella dati**, dove mette le versioni del gioco installate e le istanze, e ti lascia sceglierne un'altra. La cartella scelta deve essere vuota o contenere già i dati del launcher. Puoi cambiarla più tardi da **Settings > Folders**: i vecchi dati restano dove sono, e la nuova cartella vale dal riavvio successivo.

| Sistema | Cartella dati (proposta al primo avvio) | Configurazione del launcher |
|---|---|---|
| Linux | `~/.local/share/soulslands-launcher` (oppure `$XDG_DATA_HOME/soulslands-launcher`, se la variabile è impostata) | `~/.config/soulslands-launcher` (oppure `$XDG_CONFIG_HOME/soulslands-launcher`) |
| macOS | `~/Library/Application Support/Soulslands Launcher/Data` | `~/Library/Application Support/Soulslands Launcher` |
| Windows | `%LOCALAPPDATA%\Soulslands` (di solito `C:\Users\<nome>\AppData\Local\Soulslands`) | `%APPDATA%\Soulslands Launcher` (di solito `C:\Users\<nome>\AppData\Roaming\Soulslands Launcher`) |

- **Su Windows il percorso della cartella dati è lungo al massimo 60 caratteri**, perché i file del gioco installati dentro restino nel limite di lunghezza dei percorsi di Windows. La cartella proposta ci sta con un nome utente fino a circa 20 caratteri. Se la cartella è troppo lunga il launcher la rifiuta con il messaggio `The game folder's path is too long`: scegline una con un percorso più corto, per esempio `C:\Soulslands`.
- Nella cartella dati, `versions/` contiene le versioni del gioco installate, condivise da tutte le istanze (con il server di ogni versione, vedi [Ospitare un server](/wiki/ospitare-un-server)), e `instances/<istanza>/game/` la cartella di gioco di ogni istanza: impostazioni, mondi in singolo, log, screenshot e pacchetti di risorse.
- La configurazione (il file `launcher.json`, con la cartella dati scelta) sta sempre fuori dalla cartella dati. L'accesso all'account non è scritto in nessuna delle due cartelle: sta nel portachiavi del sistema (il Portachiavi su macOS, **Gestione credenziali** su Windows).
- La cartella `soulslands` (Linux) o `Soulslands` (macOS) senza la parola "launcher" appartiene al gioco avviato da solo, senza launcher: se contiene solo i file del gioco, il launcher non la propone come cartella dati. Su Windows il gioco avviato da solo usa `%APPDATA%\Soulslands` (in `AppData\Roaming`), una cartella diversa da quella dati del launcher (in `AppData\Local`), anche se hanno lo stesso nome.
- Se usavi già il launcher in una delle cartelle precedenti, `~/.local/share/soulslands` su Linux o `~/Library/Application Support/Soulslands` su macOS, il launcher la ritrova da solo e continua a usarla: non sposta e non copia niente.

## 🔗 Vedi anche

- [Benvenuto in Soulslands](/wiki/benvenuto) — da dove iniziare a leggere la wiki
- [Ospitare un server](/wiki/ospitare-un-server) — aprire un mondo agli amici con il server di una versione installata
