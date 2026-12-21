---
title: M0, le fondamenta sono chiuse
slug: m0-le-fondamenta-sono-chiuse
date: 2026-12-16
summary: Il primo traguardo del piano ha passato il suo controllo di uscita. Ecco cosa contiene e cosa il controllo non copre.
author: Il team di Soulslands
---
# M0, le fondamenta sono chiuse

Nel primo post del devlog avevamo promesso che ogni traguardo del piano sarebbe finito con un post qui. Questo è il post di **M0, le fondamenta**: la base tecnica su cui poggia tutto il resto. Il suo controllo di uscita è passato.

Una precisazione onesta: il lavoro sui traguardi successivi è partito mentre le fondamenta si completavano, e il controllo formale di M0 è arrivato dopo: è stato quindi fatto sul codice di oggi, che contiene già molto più di M0.

## Cosa c'è in M0

- **Il progetto in Rust**, con il compilatore fissato a una versione precisa, così ogni macchina compila allo stesso modo.
- **I controlli automatici**: un solo comando esegue formattazione, analisi del codice, licenze delle dipendenze, nomi degli asset e tutti i test. Una modifica al codice entra nel gioco solo dopo averli passati.
- **Il server dedicato in un container Docker**, che parte su un disco vuoto, genera un mondo senza schermo e lo salva quando lo si ferma.
- **I bot**, giocatori simulati che usiamo per mettere il server sotto carico.
- **Il test di determinismo**: lo stesso seme deve generare sempre gli stessi chunk, bit per bit. Lo controlliamo con un'impronta (hash) di ogni chunk.

Le misure del controllo di uscita restano nella documentazione interna del team.

## Cosa il controllo non copre

Diciamo anche cosa manca, perché un controllo vale solo se è chiaro dove finisce:

- i controlli completi girano su Linux x86_64; per Linux aarch64 il server viene compilato ma non è stato eseguito, e il test di determinismo non è stato ripetuto su quella architettura;
- il Raspberry Pi 5, che il piano iniziale metteva nel controllo di M0, ne è stato tolto: la prova del container è su un PC x86_64;
- in M0 non c'è nessun confronto con Minecraft: misuriamo solo la velocità del nostro lavoro e il server in un container.

## Dove seguirci

Il feed del devlog ti avvisa quando c'è qualcosa di nuovo, e la [wiki](/wiki) racconta il mondo e le regole del gioco.
