---
title: Benchmark M0, le fondamenta
slug: benchmark-m0
category: Generale / Benchmark
visibility: Pubblica
---
# 📊 Benchmark M0, le fondamenta

*I numeri con cui abbiamo chiuso M0, il primo traguardo del piano: quanto ci vuole a ricompilare e riavviare il server dopo una modifica, come parte il server in un container su un disco vuoto, e cosa hanno detto i controlli della notte. Sono tutte misure nostre, fatte sul PC su cui lavoriamo.*

---

M0 è il traguardo delle **fondamenta**: il progetto in Rust, i controlli automatici, il server dedicato che parte in un container e genera un mondo senza schermo, i bot di prova e il test che controlla che lo stesso seme generi sempre gli stessi chunk. Questa pagina raccoglie le misure del controllo di uscita. Le stesse misure, con tutti i dettagli dei file, sono nella pagina [Benchmark M0](/benchmark/m0) del sito.

## 🖥️ La macchina e le versioni

Tutte le misure di questa pagina vengono dalla stessa macchina.

| Voce | Valore |
|---|---|
| Macchina | PC desktop (`aruto-linux-pc`), la stessa su cui lavora il team |
| CPU | Intel Core i9-9900K a 3,60 GHz, 8 core e 16 thread |
| RAM | 64 GB (64.205 MiB) |
| Sistema operativo | CachyOS Linux, kernel 7.3.8-1-cachyos, x86_64 |
| Compilatore | rustc 1.99.1 |
| Libreria del mondo | slworld v0.3.1 |
| Commit misurato (compilazione e container) | `ec01851c` di soulslands-game, 15/12/2026 |
| Commit dei controlli della notte | `6f2cce17` di soulslands-game, 16/12/2026 |

Tra i due commit il codice che le misure di compilazione e del container toccano è cambiato solo nei nomi (due nomi di file diventati costanti, con gli stessi valori): per questo le misure del primo commit valgono anche per il secondo.

## ⏱️ Ricompilare e riavviare il server

La prova: si cambia davvero una riga di codice (una costante nuova, così né cargo né la cache possono rispondere da memoria), si ricompila il server dedicato e lo si avvia fino alla riga di log `ready:`. Una **crate foglia** è una parte del codice da cui non dipende nessun'altra, quindi la più veloce da ricompilare; `ss-core` è all'opposto, la base da cui dipendono tutte le altre. Ogni caso è ripetuto 5 volte dopo un giro di riscaldamento non misurato; con 5 ripetizioni i file danno la mediana (p50) e il massimo, non il p99.

| Caso | p50 | max | Soglia di M0 | Esito |
|---|---|---|---|---|
| Modifica a una crate foglia, compilazione e riavvio | 1,12 s | 1,13 s | ≤ 5 s | ✅ |
| Modifica a `ss-core`, compilazione e riavvio | 3,91 s | 4,12 s | ≤ 15 s | ✅ |

I due tempi si dividono così:

| Parte | Crate foglia, p50 / max | `ss-core`, p50 / max |
|---|---|---|
| Compilazione (`cargo build -p dedicated-server`) | 0,92 s / 0,93 s | 3,71 s / 3,92 s |
| Avvio del server fino a `ready:` | 0,20 s / 0,20 s | 0,20 s / 0,20 s |

La compilazione è incrementale, come in una copia normale del progetto sul PC di chi sviluppa, con la cache di compilazione già calda. Durante le ripetizioni il carico medio del PC (load a 1 minuto) era tra 4,0 e 4,77 su 16 thread.

Misurato da noi il 15/12/2026: [risultato](/benchmark/m0#build-dev-relaunch--aruto-linux-pc), [file grezzo con ogni ripetizione](/benchmark/m0/raw/build-dev-relaunch--aruto-linux-pc.runs.json).

### La build di rilascio su 2 core

La stessa modifica a una crate foglia, ma con la build ottimizzata che finisce nei pacchetti (profilo `dist`), su soli 2 thread della CPU (`taskset -c 0,1`, 2 lavori di compilazione alla volta). La soglia viene dall'obiettivo di una build di rilascio in 4 minuti su una macchina di CI da 2 core; noi abbiamo misurato su 2 thread dello stesso i9, non su una macchina di CI.

| Caso | p50 | max | Soglia | Esito |
|---|---|---|---|---|
| Build `dist` dopo una modifica a una crate foglia, 2 thread | 108,62 s | 111,14 s | ≤ 240 s | ✅ |

Il carico a 1 minuto è stato tra 2,0 e 2,55 nelle cinque ripetizioni misurate. Misurato da noi il 15/12/2026: [risultato](/benchmark/m0#build-dist-2core--aruto-linux-pc), [file grezzo](/benchmark/m0/raw/build-dist-2core--aruto-linux-pc.runs.json).

## 🐳 Il server in un container, su un disco vuoto

La prova: si costruisce l'immagine Docker del server dedicato, la si avvia su un volume nuovo e vuoto (un **volume** è la cartella in cui il container tiene i suoi file), si aspetta che Docker la segni come `healthy` (sana), la si ferma con `docker stop` e si guarda cosa è rimasto sul volume. Il server usa il `server.toml` che scrive da solo al primo avvio, e prima di aprire la porta genera in anticipo il mondo in un raggio di 1.024 blocchi.

| Misura | Valore |
|---|---|
| Chunk generati in anticipo | 50.700, con 14 thread |
| Tempo della generazione in anticipo | 13,43 s |
| Da `docker run` allo stato `healthy` | 15,7 s |
| Picco di memoria del container | 356,1 MiB |
| Arresto con `docker stop` | 0,3 s: il server riceve SIGTERM, scrive "world saved" ed esce con codice 0 |
| File sul volume dopo l'arresto | 253, di cui 243 file di regione e `world/level.toml` |
| Spazio occupato dal mondo | 256.408 KiB, circa 250 MiB |
| Dimensione dell'immagine | 171.592.653 byte, circa 164 MiB |

La prova è stata fatta due volte. Questi sono i numeri della seconda, a PC tranquillo (load 0,53 prima dell'avvio); la prima, con altri lavori in corso sul PC, ha dato 14,02 s di generazione e 16,0 s fino a `healthy`, ed è nel file grezzo. Misurato da noi il 15/12/2026: [risultato](/benchmark/m0#docker-headless--aruto-linux-pc), [file grezzo con le due prove](/benchmark/m0/raw/docker-headless--aruto-linux-pc.runs.json).

## 🌙 I controlli della notte

Il **nightly** è il giro lungo di controlli: tutti i test, i benchmark, un server ucciso di colpo cento volte e il **fuzzing** (si danno ai lettori di file e di pacchetti di rete moltissimi dati casuali o rovinati, per vedere se qualcosa si rompe). Per il controllo di uscita è stato fatto girare sul commit `6f2cce17` il 16/12/2026, e ha passato tutti i suoi 25 passi.

| Passo | Risultato |
|---|---|
| Test | 7.347 passati, 147 saltati, nessuno fallito |
| Benchmark | 107 su 107 entro il limite rispetto ai migliori valori registrati |
| Server ucciso di colpo | 100 giri su 100 riusciti: dopo ogni riavvio il mondo si rilegge senza errori, e le modifiche perse erano al massimo quelle degli ultimi 6,63 s prima del colpo |
| Fuzzing | 12 bersagli del gioco per 300 s ciascuno e 3 della libreria del mondo per 600 s ciascuno, nessun crash |
| Test degli hash dei chunk | passato su x86_64 con tre semi diversi |

Prima di questo giro, un nightly del commit precedente aveva trovato tre benchmark più lenti di oltre il 10% rispetto alla loro base. Due dipendevano solo da dove il compilatore aveva sistemato un ciclo in memoria, un effetto di un difetto noto di questa CPU Intel (l'erratum JCC): ora i benchmark del nightly si compilano con un allineamento fisso dei salti, perché una modifica lontana non sposti più i numeri. Il terzo era soprattutto il costo vero di un sistema nuovo del server, quello dei parametri vitali (vita, fame, sete), che lavora a ogni tick. Gli stessi tre benchmark, sul commit `6f2cce17`: 15,56 ms, 1,928 ms e 1,221 µs.

Misurato da noi; questi numeri vengono dal registro del nightly, che non è pubblicato come file di risultati.

## ⚠️ Cosa questo controllo non copre

- **Solo Linux x86_64.** I controlli completi girano sul PC del team, con Linux x86_64. Per Linux aarch64 il server è stato compilato nel giro completo di controlli, ma non eseguito, e il confronto degli hash dei chunk su aarch64 non è stato fatto.
- **Niente Raspberry Pi 5.** **Deciso da Aruto (18/10/2026):** il Raspberry Pi 5 è tolto, per ora, dai criteri di uscita di M0; la prova del container qui sopra è su x86_64.
- **Nessun confronto con Minecraft.** I risultati di M0 non hanno una colonna Minecraft: misurano solo la velocità del nostro lavoro e il server in un container.
- **Un PC che lavora.** Le misure di compilazione sono fatte sul PC su cui il team lavora, con il carico scritto accanto a ogni misura. Su un PC diverso i numeri cambiano.

## 🔗 Vedi anche

- [Benchmark M0](/benchmark/m0) — i file dei risultati, con commit, hardware, impostazioni e file grezzi
- [Ospitare un server](/wiki/ospitare-un-server) — come avviare il server dedicato sul tuo computer
- [Persistenza del mondo](/wiki/persistenza-del-mondo) — cosa viene salvato e quando
