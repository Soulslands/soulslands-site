---
title: Soulslands 0.2.0, si parte a mani nude
slug: soulslands-0-2-0
date: 2026-12-25
summary: Attrezzi, artigianato, abilità, armature. La sopravvivenza comincia dal niente. Ecco cosa c'è di nuovo, cosa manca ancora e come aggiornare.
author: Il team di Soulslands
---
# Soulslands 0.2.0, si parte a mani nude

Nella versione 0.1.4 si poteva esplorare il mondo, scavare e costruire. Con la 0.2.0 il tuo personaggio comincia senza niente in mano, e tutto quello che ha se lo è fatto.

## Cosa c'è di nuovo

- **Dal niente al ferro.** A mani nude raccogli legna e ghiaia. Con quelle fai i primi attrezzi di pietra, poi un fuoco, un banco da lavoro e una forgia. Per la forgia serve il pietrisco della pietra grigia, che va bene anche per gli attrezzi: calcare, granito, ardesia e arenaria sono per costruire. La forgia vuole anche l'argilla, che a volte è lontana. Alla forgia fondi 21 metalli e ne fai attrezzi, armi, scudi e armature. La finestra dell'artigianato (tasto L) dice cosa puoi fare adesso, cosa ti manca e quanto tempo ci vuole.
- **Gli attrezzi contano.** Pietra e minerali vogliono un piccone, gli attrezzi si consumano, e più sei bravo più scavi in fretta.
- **Gli alberi cadono.** Tieni premuto il tasto sinistro sul tronco finché l'albero viene giù intero. Le cose a terra si raccolgono con un **doppio clic sinistro**.
- **Venti abilità, da 0 a 100.** Crescono con il lavoro che fai (tasto K). Forza, destrezza e intelligenza decidono vita, stamina e mana (tasto O). Se porti troppo peso rallenti, poi ti fermi.
- **Armature e mani.** Ti vesti trascinando i pezzi sulla figura del personaggio (tasto P). Una torcia o una lanterna nella mano sinistra ti fa luce.
- **Si combatte.** Il tasto sinistro colpisce, F alza la guardia, N rotola via. Una guardia alzata all'ultimo momento lascia scoperto chi ti attacca. Chi sta per colpirti diventa arancione, chi è scoperto diventa giallo, e un segno ti avvisa se il colpo arriva da dietro. Attenzione: anche gli altri giocatori possono colpirti, ovunque.
- **I primi animali.** Qualcuno scappa, qualcuno si difende, qualcuno ti attacca, e il colpo lo vedi arrivare. Prima di andare nel bosco fatti una clava: bastano due tronchi. A mani nude un branco di lupi ti uccide, e di corsa non lo semini. Per combattere serve una connessione sotto i 150 millisecondi.
- **Decide solo il seme.** Un mondo può cominciare in un bosco, in un deserto o su un'isola di ghiaccio.
- **Mondi, chat e server.** Ogni mondo ha la sua immagine nella lista. Nella chat il tasto `/` apre i comandi, che si completano con Tab. La lista dei server mostra icona e segnale.
- **Il launcher 0.2.1** controlla la connessione, sa cancellare tutto quello che ha creato e aggiorna il gioco più in fretta.

## Cosa non c'è ancora

- **Suoni e musica.** Il gioco è muto.
- **I corpi degli animali.** Per ora sono scatole colorate. Quando muoiono non lasciano niente: né carne né pelli.
- **Magia, archi e armature di cuoio.**

## Un difetto che conosciamo

In un mondo nuovo gli animali di un branco possono nascere uno dentro l'altro: di solito si separano da soli entro mezzo minuto, i branchi fitti di cavalli entro due minuti circa. La prossima versione lo corregge.

## Come si aggiorna

1. Scarica il launcher nuovo dalla [pagina Download](https://account.mahoroba.studio/download/soulslands): il launcher non si aggiorna da solo. Quello vecchio ti avvisa che ce n'è uno più recente.
2. Nel launcher scegli la tua istanza, premi **Edit**, in **Game version** scegli **Newest release (0.2.0)** e premi **Save**. Senza questo passo l'istanza continua ad avviare la 0.1.4. Impostazioni, tasti ed elenco dei server restano.
3. Comincia un mondo nuovo. Un mondo della 0.1.4 si apre solo se accetti di convertirlo. Il gioco ne fa prima una copia, ma il terreno generato da questa versione è un altro: dove finisce quello vecchio trovi scogliere e coste tagliate dritte.

La versione deve essere la stessa per tutti: con la 0.1.4 non si entra in un server della 0.2.0, e viceversa.

## Se ospiti un server

- Cancella la sezione `[admin]` da `server.toml`, altrimenti il server non parte. Gli operatori ora si nominano dalla console, con `op <nome>`.
- Per tenere un mondo della 0.1.4, avvia il server una volta con `--upgrade-world`: prima di convertirlo ne fa una copia.
- Il `server.toml` della 0.1.4 contiene `drops_need_tool = false`: così pietra e minerali si raccolgono anche a mani nude. Scrivi `true` per la regola nuova.

Il resto è in [Ospitare un server](/wiki/ospitare-un-server) e in [Installare il launcher](/wiki/installare-il-launcher).

È una pre-alpha: mondi e chiavi di questa versione non saranno conservati oltre l'alpha chiusa.
