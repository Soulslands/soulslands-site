---
title: Sistema di casting
slug: sistema-di-casting
category: Meccaniche
visibility: Pubblica
---
# 🔮 Sistema di casting

*Seleziona, concentra, scatena*

---

## 📜 Panoramica

Il sistema di lancio degli incantesimi di Soulslands, ereditato da Cursed Souls, è diverso da quello dell'Ultima Online tradizionale. Invece di aspettare il tempo di lancio e poi scegliere il bersaglio, qui **scegli prima il bersaglio** e poi il personaggio si concentra per lanciare. Il combattimento magico diventa più dinamico e tattico, e si adatta bene a un mondo a voxel in cui ci si muove, si salta e ci si ripara dietro i blocchi.

Vale per [Magery](/wiki/skill-magery), [Necromancy](/wiki/skill-necromancy) e le altre scuole di magia.

Gli incantesimi sono di tre tipi, e la pagina di ogni incantesimo dice quale:
- **A bersaglio**: seguono le quattro fasi qui sotto. Il colpo parte contro il bersaglio scelto, con un proiettile che lo insegue oppure con un effetto che lo raggiunge subito.
- **Liberi**: si mirano come un arco in Minecraft (vedi [Archery](/wiki/skill-archery)). Dopo la concentrazione il proiettile parte verso il punto in cui guardi e colpisce la prima cosa che incontra, oppure si perde nel vuoto. Senza bersaglio non c'è la verifica della fase 4.
- **Su un punto**: non agiscono su qualcuno ma in un posto, e lo scegli tu: quello che guardi, dove sei tu o dove si trova il tuo bersaglio. Conta il momento in cui l'incantesimo parte, non quello del clic. Il primo è [Teleport](/wiki/skill-magery#teleport), poi verranno [muri, campi e aree](#muri-campi-e-aree).

---

## 🎯 Come funziona

Il lancio segue 4 fasi. Come tutto il combattimento è deterministico ([Regole deterministiche](/wiki/regole-deterministiche)): un incantesimo che parte, con un bersaglio che resta valido e senza interruzioni, **riesce sempre**: non esiste un tiro di fallimento. Per partire ogni cerchio chiede però un [livello di skill](#il-livello-che-chiede-ogni-cerchio).

### Fase 1 — Attivazione
**Deciso da Aruto (24/12/2026):** si lancia dal **libro aperto**, senza bisogno di una macro. Con il libro in mano:

| Comando | Cosa fa |
|---------|---------|
| **Tasto destro** | Apre e chiude il libro. Se miri qualcosa che si usa (una porta, una cassa, una lampada, una stazione, una borsa o un cadavere a terra) quella viene prima. Una persona o un animale davanti a te invece non contano: il libro si apre lo stesso |
| **Rotella**, a libro aperto | Sfoglia: la scelta passa dall'incantesimo della pagina sinistra a quello della destra, poi alle pagine dopo. All'ultima pagina si ferma, non ricomincia da capo |
| **Numeri da `1` a `8`**, a libro aperto | Vanno al cerchio con quel numero; premuto di nuovo, lo stesso numero passa all'incantesimo dopo dello stesso cerchio |
| **Tasto sinistro**, a libro aperto o chiuso | Lancia l'incantesimo scelto su chi miri |
| **`G` tenuto premuto + tasto sinistro** | Lo lancia su te stesso |
| **`Alt`**, a libro aperto | Mostra il puntatore: con un clic scegli una pagina o un incantesimo. Un clic nel libro non lancia mai |
| **`Esc`**, a libro aperto | Chiude il libro |

**Ogni pagina è un incantesimo.** Ci leggi quanto mana costa, che livello chiede, quanti reagenti hai e, se adesso non partirebbe, il motivo: per esempio che indossi un pezzo di armatura o che ti manca un reagente. La pagina scelta ha il **segnalibro**.

A libro aperto cammini, corri e miri come sempre, e nessun colpo ricevuto lo chiude o volta pagina: si chiude da solo soltanto quando lascia la tua mano. Quando lo chiudi, la rotella e i numeri tornano alla barra rapida e l'incantesimo scelto resta scelto: lo leggi accanto al globo del mana. Con il libro in mano il tasto sinistro non scava e non dà pugni. In alternativa lanci da una [macro](/wiki/macro). Gli incantesimi non vanno mai sulla barra rapida.

**Un clic è un lancio solo**, anche se tieni premuto. Se è presto, perché un altro incantesimo sta finendo o il bersaglio è un passo troppo lontano, tenendo premuto il lancio aspetta il suo momento. Il tasto sinistro non interrompe mai un incantesimo in corso.

> 🚧 **Non ancora nel gioco (versione 0.2.0):** il libro aperto, i tasti di questa pagina e i [primi trentaquattro incantesimi](/wiki/skill-magery#i-primi-incantesimi), *Teleport*, i primi sei ad area e i cinque muri e campi compresi, sono pronti, e così le pergamene. Le macro vengono dopo.

Quando lanci, il gioco controlla che:
- tu sia vivo e in grado di lanciare;
- tu abbia **in mano il libro degli incantesimi** che contiene l'incantesimo, con **l'altra mano vuota** (il [libro delle preghiere](#il-libro-delle-preghiere) fa eccezione); lanciando da una **pergamena**, invece, che siano **vuote tutte e due** (vedi [Le mani di chi lancia](#le-mani-di-chi-lancia));
- la tua skill arrivi al [livello del cerchio](#il-livello-che-chiede-ogni-cerchio), anche con una pergamena;
- tu **non indossi armatura**, nemmeno un pezzo solo (vedi [Niente magia in armatura](#niente-magia-in-armatura));
- tu abbia i **reagenti** dell'incantesimo (lanciando da una pergamena non servono);
- tu abbia abbastanza **mana** (il costo scende con la skill: pieno a Magery 0.0, 70% a 100.0);
- tu non sia paralizzato o congelato, e non stia rotolando o parando;
- la zona in cui ti trovi permetta la magia.

Se manca qualcosa l'incantesimo non parte e non costa nulla. La rigenerazione del mana non dipende da questa fase: [Meditation](/wiki/skill-meditation) è passiva e lavora sempre, ridotta solo dal tipo di armatura.

#### Il livello che chiede ogni cerchio

**Deciso da Aruto (23/12/2026):** il primo cerchio è per tutti, gli altri chiedono un livello della skill dell'incantesimo. Sotto quel livello l'incantesimo **non parte**, non costa nulla e il gioco te lo dice; da quel livello in su non fallisce mai. I gradini dopo il secondo cerchio sono una scelta del team.

| Cerchio | 1° | 2° | 3° | 4° | 5° | 6° | 7° | 8° |
|---------|----|----|----|----|----|----|----|----|
| **Skill richiesta** | 0.0 | 30.0 | 40.0 | 50.0 | 60.0 | 70.0 | 80.0 | 90.0 |

Vale per [Magery](/wiki/skill-magery), per gli incantesimi di [Necromancy](/wiki/skill-necromancy) e per le preghiere del [Chierico](/wiki/classe-chierico), ognuno con la propria skill. Una **pergamena** chiede lo stesso livello del libro. Per *scrivere* una pergamena nel tuo libro, invece, non serve nessun livello: il libro può contenere incantesimi che non sai ancora lanciare.

#### Niente magia in armatura

**Deciso da Aruto (23/12/2026):** chi indossa un'armatura non lancia nessun incantesimo di Magery né di Necromancy, **né dal libro né da una pergamena**. Basta un pezzo, di qualsiasi tipo, dal cuoio alle piastre: il gioco ti dice quale togliere. Vestiti, vesti, cappelli e gioielli non sono armatura e vanno bene. Se indossi un pezzo mentre ti concentri, l'incantesimo si annulla e perdi metà del mana. Le preghiere del Chierico non hanno questo divieto.

### Fase 2 — Scelta del bersaglio
Il bersaglio lo scegli con il tasto che premi (**deciso da Aruto, 23/12/2026 e 24/12/2026**; i tasti arrivano con la magia e si cambiano nelle opzioni):

| Tasto | Bersaglio |
|-------|-----------|
| **Tasto sinistro** con il libro in mano, oppure `Y` | **Chi miri**: in prima persona chi è al centro del mirino, in visuale isometrica chi è sotto il cursore |
| `G` tenuto premuto, con uno dei due qui sopra | **Te stesso**. Prima del clic un segno ti avverte che è su di te |
| `J` | **L'ultimo bersaglio** |

Prima del clic vedi su chi va: un **contorno** segna chi verrebbe colpito, con una forma diversa per gli incantesimi che aiutano. Mentre tieni premuto `G` il contorno passa a te.

Un incantesimo **su un punto** non ha bisogno di nessuno nel mirino: senza bersaglio va dove guardi. Con `G` va dove sei tu, con `J` dove si trova l'ultimo che hai colpito.

Un incantesimo **su una cosa** (*Mark*, *Recall*, *Gate Travel*, *Telekinesis*, una serratura, una trappola) **te la chiede dopo che lo lanci**, come in Ultima Online (**deciso da Aruto, 28/12/2026**; non ancora nel gioco). Fai un clic sinistro sulla cosa: a terra nel mondo, oppure nel tuo zaino, se è aperto e il puntatore si vede. Lo zaino non si apre da solo. Finché non clicchi non comincia niente e non spendi mana; puoi camminare, e `Esc` annulla (scelta del team).

Una pergamena si prepara con un **doppio clic**, a mani vuote, e si lancia con `Y` o con `J`, non con il tasto sinistro. Un secondo doppio clic la mette via. Chi vuole un tasto solo per lanciare su di sé lo può scegliere nelle opzioni: di partenza quell'azione non ne ha.

**Su chi lanciare lo decidi tu** (**deciso da Aruto, 24/12/2026**): un amico, un nemico, un mostro, un animale o te stesso. Vale anche per *Protection* e *Reactive Armor*, che in Ultima Online sono solo per chi li lancia. Il bersaglio resta lo stesso fino alla fine del lancio. Se lì non c'è nessuno, un incantesimo a bersaglio non parte e **non costa nulla**, anche se è una cura: nessun incantesimo sceglie il bersaglio da solo.

**Ogni incantesimo che agisce su qualcuno si può lanciare su sé stessi, anche uno che fa male** (**deciso da Aruto, 24/12/2026**): contro gli errori ci sono il tasto da tenere premuto e il segno che vedi prima del clic, non un divieto. Quelli **liberi** partono verso il punto in cui guardi; con `G` colpiscono te, e `J` con loro non fa nulla. Al contrario, *Polymorph* e *Incognito*, che arriveranno più avanti, funzioneranno **solo su chi li lancia**.

**L'ultimo bersaglio** sono in realtà due, che il gioco ricorda separati: l'ultimo che hai **colpito**, per gli incantesimi che fanno male, e l'ultimo che hai **aiutato**, per le cure e gli altri aiuti. Così curare un amico non lo rende mai il bersaglio del colpo dopo. Il gioco dimentica ognuno dei due quando muore, quando muori tu o lasci il mondo, e dopo 10 secondi in cui non lo vedi. Se non lo vedi l'incantesimo non parte, e il gioco non ti dice mai dove si trova.

Puoi bersagliare solo ciò che **vedi**: ciò che è fuori dal campo visivo del personaggio (le zone in grigio) o dietro blocchi solidi non è selezionabile. Un incantesimo passa attraverso sbarre, saracinesche e recinzioni, come un colpo o una freccia; un vetro, le foglie e una porta chiusa lo fermano. Muri, campi e incantesimi ad area hanno regole proprie: vedi [Muri, campi e aree](#muri-campi-e-aree).

### Fase 3 — Concentrazione
Dopo la scelta del bersaglio il personaggio si concentra:
- pronuncia il **mantra** dell'incantesimo;
- le mani mostrano l'**animazione** di lancio;
- una **barra** sotto il mirino mostra quanto manca;
- la durata dipende dal **cerchio** e dal tuo **Faster Casting**.

**Puoi muoverti liberamente** durante questa fase: non sei bloccato come nel lancio tradizionale.

| Cerchio | Tempo base | Con FC +2 |
|---------|-----------|-----------|
| 1° | 1,00 s | 0,50 s |
| 2° | 1,25 s | 0,75 s |
| 3° | 1,50 s | 1,00 s |
| 4° | 1,75 s | 1,25 s |
| 5° | 2,00 s | 1,50 s |
| 6° | 2,25 s | 1,75 s |
| 7° | 2,50 s | 2,00 s |
| 8° | 2,75 s | 2,25 s |

**Faster Casting (FC)**: ogni punto riduce il tempo di 0,25 secondi. Il limite da equipaggiamento per Magery e Necromancy è **FC +2**; la passiva razziale dell'[Elfo Oscuro](/wiki/razza-elfo-oscuro) aggiunge altri +2 (limite totale 4).

### Fase 4 — Esecuzione
Al termine della concentrazione il gioco verifica che il bersaglio sia ancora valido:
- è ancora vivo?
- è ancora nel raggio dell'incantesimo?
- lo vedi ancora (**linea di vista**)? Nel mondo a voxel basta che il bersaglio giri dietro un muro o che qualcuno piazzi un blocco in mezzo per spezzare la linea di vista.

Se **tutto è valido**: l'incantesimo colpisce, mana e reagenti vengono consumati.

Un incantesimo a bersaglio che è partito **non si schiva**: né una capriola né un muro lo fermano (**deciso da Aruto, 23/12/2026**). Chi è attaccato deve colpire il mago in tempo, o essere fuori vista quando la concentrazione finisce. Gli incantesimi liberi, mirati come un arco, possono invece mancare.

Se il **bersaglio non è più valido**: l'incantesimo fallisce. Perdi **metà del mana**; i **reagenti restano** nello zaino, perché si consumano solo quando l'incantesimo parte.

Un incantesimo **su un punto** cerca il suo posto in questo momento, da dove sei e da dove guardi adesso (vedi [Teleport](/wiki/skill-magery#teleport)).

**Nessun tempo di ricarica**: subito dopo puoi lanciarne un altro.

---

## 🧱 Muri, campi e aree

> 🚧 **Non ancora nel gioco (versione 0.2.0):** i sei incantesimi ad area e i cinque muri e campi sono pronti. *Dispel Field* non si può ancora lanciare: fino ad allora un muro lo apre solo il tempo.

### Muri e campi

**Deciso da Aruto (24/12/2026).** Un incantesimo che crea un **muro** o un **campo** (*Wall of Stone*, *Fire Field* e gli altri) si lancia su un punto, e scegli tu quale:

- il **punto che guardi**;
- **dove sei tu**;
- **dove si trova il tuo bersaglio**.

Il muro si alza **di traverso** rispetto a dove guardi. Posto e direzione sono quelli del momento in cui l'incantesimo **parte**, non di quando premi il tasto; poi il muro resta dov'è. Per esempio: lo lanci su te stesso, corri, ti giri di 90 gradi, e quando parte hai il muro alla tua destra e alla tua sinistra.

| Tipo | Se c'è qualcuno in quel punto |
|------|-------------------------------|
| **Si attraversa** (*Fire Field* e simili) | Nasce anche sotto di lui e agisce su chiunque, **anche su chi l'ha lanciato**: il fuoco brucia pure te |
| **Blocca il passaggio** (*Wall of Stone*) | Lascia un **varco** dove si trova un corpo |

| Incantesimo | Alto | Dura | Che cosa fa a chi passa |
|-------------|------|------|-------------------------|
| *Wall of Stone* | 3 blocchi | 10 s | Non si passa e non si rompe |
| *Fire Field* | 1 | 30 s | Toglie 30 punti vita a chi lo attraversa, 5 al secondo; brucia ancora per 5 secondi dopo. L'acqua lo spegne |
| *Poison Field* | 1 | 30 s | Toglie 6 punti vita subito, 3 a chi è già avvelenato, e lascia un veleno da 30 in 30 secondi. *Cure* toglie il veleno |
| *Paralyze Field* | 1 | 30 s | Ferma per 3 secondi, una volta per lancio |
| *Energy Field* | 3 blocchi | 30 s | Non si passa; frecce, colpi e incantesimi sì |

Tutti sono larghi **5 blocchi** e si lanciano fino a **15 blocchi** di distanza. L'armatura non toglie niente al fuoco e al veleno. I numeri sono valori di partenza. Nelle zone protette *Wall of Stone* ed *Energy Field* non si lanciano: chi restasse chiuso non potrebbe scavare.

**Poison Field** (**deciso da Aruto, 27/12/2026**): chi ci passa prende un po' di danno e resta avvelenato. Chi ci ripassa mentre è ancora avvelenato prende di nuovo danno, meno della prima volta, e il tempo del veleno ricomincia da capo.

**Un campo che paralizza prende ognuno una volta sola** (**deciso dal PM per delega di Aruto, 27/12/2026**): chi ci resta dentro non viene bloccato di nuovo quando si libera, e chi ci entra negli 8 secondi in cui [nessuno può paralizzarlo](#chi-e-paralizzato) non viene bloccato nemmeno dopo. Un campo lanciato di nuovo conta come uno nuovo.

**Aprire un varco** (**deciso da Aruto, 26/12/2026**): *Dispel* toglie due blocchi a un muro o a un campo, quello che guardi e quello sotto; se guardi il più basso, quello e quello sopra. *Dispel Field* lo toglie intero.

### Incantesimi ad area

| Incantesimo | Dove | Quanto è larga | Chi prende |
|-------------|------|----------------|------------|
| *Chain Lightning*, *Meteor Swarm*, *Mass Curse* | Su un punto | 3 blocchi intorno | Tutti **tranne chi lo lancia**, amici e animali tuoi compresi |
| *Earthquake* | Intorno a chi lo lancia | 8 blocchi intorno | Tutti **tranne chi lo lancia**, amici e animali tuoi compresi |
| *Arch Cure*, *Arch Protection* | Su un punto | 3 blocchi intorno | **Tutti, anche chi lo lancia** e anche un nemico |

- **Il punto** lo scegli come per i muri: quello che guardi, dove sei tu o dove si trova il tuo bersaglio (**deciso da Aruto, 25/12/2026**). *Earthquake* non chiede un bersaglio; per ora si lancia con `G`, il tasto per lanciare su te stesso.
- **Un muro o una porta chiusa riparano**, le sbarre no. Un'area prende al massimo 32 corpi, i più vicini al centro.
- **Il danno non si divide**: ognuno lo prende tutto, quanti che siano. In cambio, contro uno solo questi incantesimi fanno meno di *Flamestrike*.
- ***Meteor Swarm* cade un secondo e mezzo dopo** (**deciso da Aruto, 28/12/2026**), su chi è lì in quel momento. Un cerchio a terra, che vedono tutti, mostra dove: chi lo vede subito fa in tempo a uscire anche dal centro.
- **Mentre lanci, il segno di dove colpirai lo vedi solo tu** (**deciso da Aruto, 27/12/2026**; in arrivo). Gli altri non lo vedono.
- **Insegna ogni volta che lo completi**, anche se non colpisce nessuno, come *Teleport* (**deciso da Aruto, 27/12/2026**). Una lezione per lancio, quanti che siano i colpiti.
- Alcuni incantesimi di altre scuole, come [*Wither*](/wiki/skill-necromancy#nemici-e-animali-in-fuga), prenderanno solo i **nemici**.

---

## 🌀 Rune, Recall e Gate Travel

> 🚧 **Non ancora nel gioco.** Le regole di *Mark* e *Recall* sono pronte, le rune e gli incantesimi vengono dopo; *Gate Travel* arriva quando c'è tutto.

***Mark*** scrive su una runa il posto dove ti trovi, e tu le dai un nome. Chi ha in mano la runa legge il nome; **dove porta non lo legge nessuno**.

***Recall*** ti porta nel posto della runa, **esattamente** lì, anche se nel frattempo è arrivata la lava (**deciso da Aruto, 27/12/2026**).
- **Legge la runa quando cominci, poi non ne ha più bisogno** (**deciso da Aruto, 28/12/2026**). Un amico può posare la sua runa a terra, tu lanci *Recall* e lui se la riprende: arrivi lo stesso.
- Funziona anche in mezzo a uno scontro (**deciso da Aruto, 25/12/2026**), ma un colpo mentre ti concentri lo interrompe, come ogni incantesimo.
- Nessuno viene con te. Chi porta tanto peso da non poter camminare non parte.

**Se il posto segnato è occupato, *Recall* e *Gate Travel* falliscono** (**deciso da Aruto, 27/12/2026**): basta un muro, una cassa o un altro blocco che ferma un corpo. Resti dove sei e leggi perché. Lava, acqua e fuoco non li fermano, e nemmeno qualcuno che sta lì in piedi (questa è una scelta del team). Porta con te più di una runa.

***Gate Travel*** apre un varco attraverso cui si vede l'altro posto e si cammina, per **30 secondi** (**deciso da Aruto, 27/12/2026**).
- **Dove si apre il tuo lato** (**deciso da Aruto, 28/12/2026**). Con la runa nello zaino, **esattamente su di te**: con un passo avanti o indietro ci sei passato. Con la runa a terra, **sopra la runa**, se in quel momento sei a **3 blocchi** o meno. Se sei più lontano l'incantesimo è perso, per metà del mana.
- **Un *Dispel* chiude solo il lato dove lo lanci** (**deciso da Aruto, 27/12/2026**). Dall'altro si vede ancora e si entra ancora, finché i 30 secondi non finiscono.
- **Chi esce da un lato chiuso spunta da una fessura**, larga quanto basta a lui, che si richiude subito. La vedono e la sentono tutti. Acqua e lava continuano a uscirne: un *Dispel* non ferma un'inondazione.
- Come sta in piedi un varco, e quanto spazio vuole, è in [ADR-0083](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0083-openings-that-one-walks-through.md).

---

## ⛓️ Chi è paralizzato

> 🚧 **Non ancora nel gioco:** le regole sono pronte, arriva con *Paralyze*.

**Deciso da Aruto (27/12/2026):** chi è paralizzato non può fare **niente con il corpo né con le mani**.

| Non può | Può |
|---------|-----|
| Camminare, saltare, rotolare, parare | Guardarsi intorno |
| Colpire, tirare, lanciare incantesimi | Parlare |
| Aprire borse, mangiare, bere, usare pozioni e bende, cambiare arma | Dare ordini alle sue creature |
| Scavare, piazzare, fabbricare, usare oggetti e blocchi | Studiare qualcuno con [Anatomy](/wiki/skill-anatomy) o [Evaluating Intelligence](/wiki/skill-evaluating-intelligence): servono solo gli occhi |

- Dura **4 secondi** al massimo; [Resisting Spells](/wiki/skill-resisting-spells) li accorcia.
- **Il primo danno lo libera**, da chiunque venga. Lo libera anche il *Dispel* di un amico.
- Dopo, per **8 secondi** nessuno può paralizzarlo di nuovo.
- **Si vede**: intorno a chi è paralizzato, giocatore o creatura, girano tre fasce di luce. Lui legge quanti secondi mancano.

---

## 🫥 Chi è invisibile

> 🚧 **Non ancora nel gioco.** Vale per *Invisibility* e per la skill [Hiding](/wiki/skill-hiding): lo stato è lo stesso.

**Deciso da Aruto (28/12/2026):**

| Ti fa scoprire | Non ti fa scoprire |
|----------------|--------------------|
| Colpire, tirare, lanciare un incantesimo, parare | Guardarti intorno |
| Scavare, piazzare, aprire o raccogliere qualcosa | Guardare nelle tue borse |
| Correre, saltare, rotolare, nuotare; con *Invisibility* anche un solo passo | Spostare e indossare le tue cose |
| Mangiare, bere, usare una benda, una lampada o una skill | Dare un nome a una runa |
| Fabbricare o smontare | Dare un ordine alle tue creature |
| Parlare, subire un danno, un *Dispel* | |

- **Quello che avevi cominciato prima non ti tradisce**: una benda che finisce, un incantesimo che parte, un blocco scavato a metà.
- **Nemmeno un campo di fuoco o un'area che avevi già lasciato**, quando brucia qualcuno. Chi ne viene colpito non legge nessun nome.

---

## ✋ Le mani di chi lancia

**Deciso da Aruto (23/12/2026):** una mano tiene il libro, l'altra è quella da cui parte la magia. Quello che hai in mano lo decidi **solo tu**: né un tasto di lancio né una [macro](/wiki/macro) prendono o mettono via qualcosa.

| Situazione | Cosa succede |
|------------|--------------|
| **Prendi il libro** | Lo scegli sulla barra rapida, con il numero o con la rotella, come un'arma a due mani: arma e scudo vanno nello zaino in un solo gesto. Se lo zaino è pieno fino all'ultimo posto e hai in mano spada e scudo, il libro resta dov'è e il gioco ti dice perché |
| **Lanci senza il libro in mano** | L'incantesimo non parte, non costa nulla e il gioco te lo dice. L'arma resta dov'è |
| **Premi il tasto subito dopo la rotella** | L'incantesimo aspetta che il libro sia in mano, poi parte |
| **Scegli altro mentre ti concentri** | Un'arma, un blocco, un cibo o una casella vuota della barra rapida mettono via il libro; uno scudo o una torcia lo rimandano nello zaino. L'incantesimo **si annulla** e perdi metà del mana |
| **Bevi una pozione** | Puoi, anche mentre ti concentri: la bevi con la mano vuota. Usala da uno **slot rapido**, che non tocca le mani |
| **Dopo l'incantesimo** | Il libro resta in mano finché non scegli altro |
| **Hai più libri** | Conta solo quello che tieni in mano |
| **Vuoi colpire con il libro in mano** | Il tasto sinistro lancia. Il pugno ([Wrestling](/wiki/skill-wrestling)) è su `M`, contro l'ultimo che hai colpito. Non puoi parare: non hai scudo |

Un combattente con spada e scudo che vuole curarsi: una tacca di rotella sul libro, il tasto dell'incantesimo, una tacca indietro sulla spada e `Maiusc` + rotella per lo scudo. Continuare a scambiare spada e libro non fa guadagnare niente: ogni volta che riprendi la spada l'attesa del colpo ricomincia.

### Il libro delle preghiere

**Deciso da Aruto (26/12/2026):** il [Chierico](/wiki/classe-chierico) tiene il suo libro in una mano e **un'arma nell'altra**. Il libro delle preghiere sta nella mano sinistra, come uno scudo o una torcia: chi prega non ha quindi un posto per lo scudo, e un'arma a due mani mette via il libro.

> 🚧 **Non ancora nel gioco (versione 0.2.0):** il libro in mano arriva con la magia; il libro delle preghiere nella mano sinistra, con le altre preghiere.

---

## ⏳ Gli effetti che hai addosso

> 🚧 **Non ancora nel gioco (versione 0.2.0):** pronto, arriva con i primi incantesimi.

- **Una riga sopra la barra rapida** mostra un'immagine per ogni effetto, con il tempo che resta. Una freccia verde in su dice che ti aiuta, una arancione in giù che ti fa male. Con il puntatore sopra leggi che cos'è e quanto dura ancora.
- La riga ha posto per **dieci** effetti. Se sono di più vedi prima quelli che ti fanno male.
- **Chi è avvelenato** ha la barra della vita giallo-verde, con una goccia accanto: la tua, quella di un altro giocatore e quella di un animale. Degli altri vedi solo il veleno, non le maledizioni né le benedizioni.
- **Quando un incantesimo ti toglie o ti dà molto mana** in un colpo solo (più di 20), una freccia compare nel globo del mana.
- **Con *Night Sight*** nella tua visuale niente è più scuro del livello di luce 8 (valore di partenza). Gli altri non vedono nessuna differenza. Una torcia serve ancora: ridà i colori.

## 📖 Libro e pergamene

**Deciso da Aruto (20/12/2026):** un **libro degli incantesimi** nuovo è **vuoto**, e gli incantesimi ci entrano dalle **pergamene magiche**, come in Ultima Online.

Una pergamena ha **due usi**, e tutti e due la consumano:

| Uso | Come | Cosa costa |
|-----|------|-----------|
| **Lanciarla** | La lanci una volta, senza libro, senza reagenti, **senza armatura** e **con tutte e due le mani vuote**: mentre la leggi la tieni in mano, e prende il posto dei reagenti. Con il libro in mano il lancio viene rifiutato, e il gioco ti dice cosa mettere via | Mana, skill, bersaglio e tempi sono quelli di un lancio dal libro. La pergamena si consuma solo quando l'incantesimo parte: se il lancio è interrotto, annullato o il bersaglio non è più valido, la pergamena resta tua e perdi metà del mana come sempre |
| **Scriverla nel libro** | La trascini su un libro degli incantesimi della sua skill (una pergamena di Magery su un libro di Magery), nello zaino o aperto | La pergamena sparisce e il suo incantesimo resta nel libro: da quel momento lo lanci dal libro, con i reagenti |

Dal libro lanci solo gli incantesimi che contiene, e solo se lo hai in mano. Le pergamene si scrivono con [Inscription](/wiki/skill-inscription), se hai l'incantesimo nel tuo libro e il livello per lanciarlo, o si trovano nelle casse di alcune strutture (vedi [Dove trovi le prime pergamene](/wiki/skill-magery#dove-trovi-le-prime-pergamene)) e nel bottino di alcuni mostri.

Un [mercante](/wiki/strutture#le-botteghe-e-i-mercanti) **non compra** un libro che contiene incantesimi, nemmeno uno solo: compra solo quelli vuoti (**deciso dal PM per delega di Aruto, 23/12/2026**). I mercanti non sono ancora nel gioco.

---

## 💥 Quanto fa male una magia

Il danno di un incantesimo è un valore unico per incantesimo (nessun intervallo), più INT/10 di chi lancia; dal totale si sottraggono i punti di armatura del bersaglio per quel tipo di danno (vedi [Sistema armature](/wiki/sistema-armature)), con minimo 1 PV. Nessuna skill aggiunge o toglie danno magico: [Magery](/wiki/skill-magery) abbassa solo il mana speso e [Resisting Spells](/wiki/skill-resisting-spells) accorcia gli effetti dannosi che subisci. Lo stesso vale per le cure: valore dell'incantesimo + INT/10.

---

## ⚡ Interruzione

Durante la concentrazione alcuni eventi fanno fallire l'incantesimo. Ogni interruzione costa come un annullamento: **metà del mana**, e i **reagenti non si consumano**.

**Deciso da Aruto (20/12/2026):** un lancio interrotto perde metà del mana, come uno annullato; i reagenti si consumano solo quando l'incantesimo parte; oltre a colpi e frecce interrompe il danno fisico di cadute ed esplosioni, mai il danno che arriva nel tempo (veleno, fiamme, fame).

### Danno fisico
Se subisci **danno fisico** l'incantesimo **fallisce sempre**: un colpo (spada, mazza, arma da lancio...), una freccia, una caduta che ti ferisce, un'esplosione. Nemmeno l'incantesimo *Protection* aiuta.
- **Mana perso**: metà.
- **Reagenti**: non consumati.

### Danno diretto di un incantesimo
Se un incantesimo nemico ti colpisce direttamente (fuoco, freddo, energia...) l'incantesimo **fallisce**, a meno che tu abbia attivo *Protection*: con *Protection* il danno di un incantesimo non ti interrompe mai.
- **Mana perso**: metà.
- **Reagenti**: non consumati.

### Danno nel tempo
Il danno che arriva un po' alla volta **non interrompe mai** il lancio: il veleno, le fiamme che ti bruciano addosso, la fame e la sete. Toglie vita, ma la concentrazione va avanti.

### Capriola, scavo e fabbricazione
Le mani fanno una cosa alla volta. Mentre ti concentri, **finiscono il lancio**, come un annullamento:
- una **capriola** (**deciso da Aruto, 23/12/2026**); quando l'incantesimo è partito puoi rotolare;
- uno **scavo** o una **fabbricazione** che cominciano (**deciso dal PM per delega di Aruto, 24/12/2026**). Un clic che il gioco rifiuta non costa nulla.

Costo:
- **Mana perso**: metà.
- **Reagenti**: non consumati.

### Annullamento volontario
Puoi annullare il lancio:
1. passando dalla modalità guerra a quella pace (o viceversa) con il tasto dedicato;
2. lanciando un altro incantesimo prima che finisca la concentrazione, con `Y` o `J`: il tasto sinistro, invece, non annulla mai un incantesimo in corso;
3. prendendo in mano qualcos'altro.

Premere di nuovo il tasto dell'incantesimo che stai già lanciando non fa nulla.

Costa come un'interruzione:
- **Mana perso**: metà.
- **Reagenti**: non consumati.

### Tabella riassuntiva

| Causa | Mana perso | Reagenti persi | Protection aiuta? |
|-------|-----------|----------------|-------------------|
| Danno fisico (colpi, frecce, cadute, esplosioni) | Metà | No | No: fallimento garantito |
| Danno diretto di un incantesimo | Metà | No | Sì: con Protection attivo non interrompe |
| Danno nel tempo (veleno, fiamme, fame, sete) | Nessuno: non interrompe | No | — |
| Cambio modalità / nuovo incantesimo / qualcos'altro in mano | Metà | No | — |
| Capriola, scavo o fabbricazione che comincia | Metà | No | — |
| Pezzo di armatura indossato | Metà | No | — |
| Bersaglio non valido | Metà | No | — |

I reagenti, o la pergamena se lanci da una pergamena, si consumano solo quando l'incantesimo parte.

> Ogni fallimento produce un **effetto visivo** sopra la testa di chi lancia e un **suono** caratteristico: tu e i tuoi avversari saprete che l'incantesimo è andato a vuoto.

---

## 🛡️ Il ruolo di Protection

*Protection* (secondo cerchio di Magery) si lancia su chi vuoi, te compreso, e dura 60 secondi (valore di partenza). Chi ce l'ha:
- **Non è protetto** dai danni fisici: un colpo di spada, una freccia, una caduta o un'esplosione interrompono sempre.
- **È protetto** dagli incantesimi: il loro danno diretto non interrompe più i suoi lanci. Il danno lo subisce lo stesso.
- **Lancia più piano**: il suo Faster Casting scende di 2, cioè mezzo secondo in più per ogni incantesimo.

Contro altri maghi ti rende più sicuro ma più lento; contro i guerrieri non serve.

**Lanciarlo su un mago nemico è una tattica valida** (**deciso da Aruto, 24/12/2026**): rallenta i suoi incantesimi, ma li protegge anche dalle interruzioni magiche. Se ne libera solo con un [Dispel](/wiki/skill-magery#dispel-mana-drain-e-paralyze), che toglie anche tutto il resto.

---

## ⚔️ Strategie

### Per i maghi
- **Tieni le distanze** dai guerrieri: i loro colpi ti interrompono sempre.
- Usa *Protection* contro altri maghi: su di te per non farti interrompere, su di loro per rallentarli.
- Non indossare **armatura**: con un solo pezzo addosso non lanci nulla.
- **Muoviti** mentre lanci: non restare fermo.
- **Usa il terreno**: lancia da dietro una copertura, sali su un rialzo, metti un blocco tra te e un guerriero che ti carica.
- Sotto pressione puoi **annullare** il lancio: perdi metà del mana, come se ti interrompessero, ma scegli tu quando e puoi subito spostarti o lanciarne un altro.
- Niente tempo di ricarica: se non vieni interrotto puoi lanciare in rapida successione.
- Una freccia arriva più lontano di qualsiasi incantesimo, e resta così (**deciso da Aruto, 25/12/2026**): un mago ha tanti incantesimi, e sta a te usarli. Contro un arciere la risposta sarà [Teleport](/wiki/skill-magery#teleport), per fuggire o per arrivargli davanti.

### Per i guerrieri
- **Resta addosso** ai maghi: ogni colpo fisico li interrompe.
- I maghi devono scegliere se scappare o rischiare il mana.
- *Protection* non li aiuta contro di te.

### Per gli arcieri
- Le frecce sono danno **fisico**: interrompono come le spade.
- Puoi interrompere i maghi **da lontano**.
- Sei il nemico naturale dei maghi che cercano di tenere le distanze.

---

## 💡 Consigli
- Impara a riconoscere il **suono del fallimento**: ti dice che l'avversario ha sprecato un incantesimo.
- Un singolo **colpo fisico** basta a interrompere un mago; anche una caduta o un'esplosione lo interrompono.
- Annullare e subire un'interruzione costano uguale, metà del mana; i reagenti si perdono solo quando l'incantesimo parte.
- Il **Faster Casting** è fondamentale: meno tempo passi a concentrarti, meno occasioni dai di interromperti.
- Un **Elfo Oscuro** con INT totale ≥ 170 ottiene +2 FC razziale: il lancio più veloce del gioco.

---

## ❓ FAQ

**D: Posso muovermi mentre lancio?**
R: Sì, liberamente, anche saltare. Non sei mai bloccato.

**D: Come curo me stesso?**
R: Con il libro in mano scegli la cura, tieni premuto `G` e premi il tasto sinistro (oppure `Y`). Puoi anche farti una [macro](/wiki/macro). Se combatti con spada e scudo, prima prendi il libro con una tacca di rotella.

**D: Come annullo un incantesimo?**
R: Cambiando modalità guerra/pace, lanciando un altro incantesimo con `Y` o `J`, o prendendo in mano qualcos'altro. Lo annullano anche una capriola, uno scavo o una fabbricazione. Perdi metà del mana di quello annullato.

**D: Il danno da veleno interrompe il lancio?**
R: No. Il danno che arriva nel tempo (veleno, fiamme che bruciano addosso, fame e sete) non interrompe mai. Il danno fisico (colpi, frecce, cadute, esplosioni) interrompe sempre, anche con *Protection*; il danno diretto di un incantesimo nemico interrompe, a meno che tu abbia *Protection* attivo.

**D: Posso lanciare un incantesimo che non è nel mio libro?**
R: Solo da una pergamena di quell'incantesimo, se hai il livello del suo cerchio; si consuma quando l'incantesimo parte. Per averlo nel libro trascina la pergamena sul libro (vedi [Libro e pergamene](#libro-e-pergamene)).

**D: Posso lanciare con l'armatura addosso?**
R: No, né dal libro né da una pergamena (vedi [Niente magia in armatura](#niente-magia-in-armatura)). Vesti, vestiti e gioielli vanno bene.

**D: C'è un tempo di ricarica tra un incantesimo e l'altro?**
R: No. I limiti sono il mana e il tempo di concentrazione del successivo.

**D: Protection conviene?**
R: Dipende dal nemico. Contro guerrieri e arcieri non serve e ti rallenta (-2 FC). Contro altri maghi può salvarti incantesimi importanti.

**D: E se il bersaglio esce dal raggio o si nasconde dietro un muro durante la concentrazione?**
R: Alla fine della concentrazione il gioco controlla raggio e linea di vista. Se non sono validi l'incantesimo fallisce: perdi metà del mana, mentre i reagenti restano.

---

*Vedi anche: [Magery](/wiki/skill-magery) | [Skill di combattimento](/wiki/skill-combattimento) | [Statistiche](/wiki/statistiche)*
