---
title: M0, le fondamenta sono chiuse
slug: m0-le-fondamenta-sono-chiuse
date: 2026-12-16
summary: Il primo traguardo del piano ha passato il suo controllo di uscita. Ecco cosa abbiamo misurato, i numeri e cosa il controllo non copre.
author: Il team di Soulslands
---
# M0, le fondamenta sono chiuse

Nel primo post del devlog avevamo promesso che ogni traguardo del piano sarebbe finito con un benchmark pubblico e con un post qui. Questo è il post di **M0, le fondamenta**: la base tecnica su cui poggia tutto il resto. Il suo controllo di uscita è passato.

Una precisazione onesta: il lavoro sui traguardi successivi è partito mentre le fondamenta si completavano, e il controllo formale di M0 è arrivato dopo. Le misure qui sotto sono quindi fatte sul codice di oggi, che contiene già molto più di M0.

## Cosa c'è in M0

- **Il progetto in Rust**, con il compilatore fissato a una versione precisa, così ogni macchina compila allo stesso modo.
- **I controlli automatici**: un solo comando esegue formattazione, analisi del codice, licenze delle dipendenze, nomi degli asset e tutti i test. Una modifica al codice entra nel gioco solo dopo averli passati.
- **Il server dedicato in un container Docker**, che parte su un disco vuoto, genera un mondo senza schermo e lo salva quando lo si ferma.
- **I bot**, giocatori simulati che usiamo per mettere il server sotto carico.
- **Il test di determinismo**: lo stesso seme deve generare sempre gli stessi chunk, bit per bit. Lo controlliamo con un'impronta (hash) di ogni chunk.

## I numeri

Tutti i numeri sono misurati da noi, sul PC su cui lavora il team (Intel Core i9-9900K, 64 GB, Linux).

- **Una modifica piccola e il server di nuovo acceso in 1,12 secondi.** Si cambia una riga in una parte del codice da cui non dipende nient'altro, si ricompila e si riavvia il server: 1,12 s di mediana su cinque prove. Il limite che ci eravamo dati era 5 s.
- **Una modifica alla base in 3,91 secondi.** Lo stesso, ma cambiando `ss-core`, la parte da cui dipende tutto il resto: 3,91 s, contro un limite di 15 s.
- **Un mondo pronto in un container in 15,7 secondi.** Su un volume vuoto il server ha generato in anticipo 50.700 chunk in 13,43 s e Docker lo ha segnato come pronto 15,7 s dopo l'avvio, con un picco di 356 MiB di memoria. Fermato con `docker stop`, ha salvato il mondo ed è uscito pulito in 0,3 s.
- **Il giro lungo di controlli, tutto verde.** 7.347 test passati, 107 benchmark su 107 nella norma, nessun crash nel fuzzing (dati casuali o rovinati dati in pasto ai lettori di file e di pacchetti di rete) e un server ucciso di colpo cento volte senza un mondo rovinato: a ogni riavvio mancavano al massimo le modifiche degli ultimi secondi.

Lungo la strada questi controlli hanno anche trovato tre benchmark più lenti del previsto. Ne abbiamo trovato le cause (in due casi solo la posizione del codice in memoria, nel terzo il costo vero di un sistema nuovo del server) e abbiamo sistemato il modo di misurarli prima di dichiarare chiuso il traguardo.

Le tabelle complete, con commit, hardware, versioni e i file grezzi di ogni prova, sono nella pagina [Benchmark M0](/benchmark/m0) e, spiegate in italiano, nella pagina della wiki [Benchmark M0, le fondamenta](/wiki/benchmark-m0).

## Cosa il controllo non copre

Diciamo anche cosa manca, perché un benchmark vale solo se è chiaro dove finisce:

- i controlli completi girano su Linux x86_64; per Linux aarch64 il server viene compilato ma non è stato eseguito, e il test di determinismo non è stato ripetuto su quella architettura;
- il Raspberry Pi 5, che il piano iniziale metteva nel controllo di M0, ne è stato tolto: la prova del container è su un PC x86_64;
- in M0 non c'è nessun confronto con Minecraft: misuriamo solo la velocità del nostro lavoro e il server in un container.

## Dove seguirci

Il feed del devlog ti avvisa quando c'è qualcosa di nuovo, e la [wiki](/wiki) racconta il mondo e le regole del gioco.
