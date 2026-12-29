---
title: Modalità di gioco
slug: modalita-di-gioco
category: Regole di gioco
visibility: Pubblica
---
# 🎮 Modalità di gioco
*Creativa per costruire ed esplorare, sopravvivenza per giocare sul serio*

---

## 📜 Panoramica

Ogni mondo di Soulslands nasce **creativo** o **sopravvivenza** e resta così per sempre. Ogni personaggio, dentro il mondo, ha la sua modalità: creativa o sopravvivenza.

> ⚠️ **Stato del lavoro.** Questa pagina descrive le regole decise per le prime versioni giocabili del gioco. In sopravvivenza ci sono già vita, fame, sete e stamina, il fiato sott'acqua, i danni (cadute, lava, magma, annegamento, gas ed esplosioni), la morte con il corpo e il fantasma, la difficoltà e i mondi hardcore; si mangia, si beve e si riempie la borraccia (vedi [Fame, sete e aria](/wiki/fame-sete-e-aria), [Morte e fantasmi](/wiki/morte-e-fantasmi) e [Gas](/wiki/gas)). Da solo la schermata "Create world" offre la sopravvivenza con difficoltà, hardcore e regole del mondo, la durata del giorno e il seme del cielo, e il menu di pausa ferma il mondo. Ci sono anche i comandi da solo ("Consenti comandi", `give`, `time`, `gamemode`; vedi [Comandi da solo](#comandi-da-solo)). Dalla versione 0.2.0 ci sono anche gli [attrezzi](/wiki/attrezzi), la fabbricazione degli oggetti, le [abilità](/wiki/skill) e le [statistiche](/wiki/statistiche), le armature, il combattimento in mischia e i primi animali, la [chat](#la-chat-e-i-comandi) con il tasto `/` e gli operatori dei server dedicati. Dalla versione 0.3.0 ci sono la [magia](/wiki/sistema-di-casting), gli [archi](/wiki/armi-archi), la caccia, la [cucina](/wiki/skill-cooking) e il [libro delle ricette](/wiki/skill-crafting#il-libro-delle-ricette). Mostri e musica non ci sono ancora, di suoni ci sono solo le pagine del libro delle ricette, e gli animali sono scatole colorate.

**Deciso da Aruto (25/10/2026):** il volo è permesso in creativa; la tavolozza creativa contiene ogni blocco, illimitato e gratis; rompere è istantaneo in creativa; in creativa niente danni e niente fame; F5 cambia visuale come in Minecraft; il mondo si salva da solo e con un pulsante, e si salva anche quando esci. Fonte tecnica: [ADR-0025](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0025-creative-exploration-rules.md).

---

## 🌍 Modalità del mondo e del personaggio

| Cosa | Regola |
|------|--------|
| **Modalità del mondo** | Si sceglie quando il mondo viene creato e **non cambia mai**: il comando `gamemode` cambia la modalità di un personaggio, mai quella del mondo |
| **Modalità del personaggio** | Parte uguale a quella del mondo e viene salvata con il personaggio |
| **Mondo creativo** | I giocatori autorizzati possono passare da creativa a sopravvivenza e ritorno, come in Minecraft |
| **Mondo sopravvivenza** | Il menu non fa passare alla creativa nessuno; solo il comando `gamemode` cambia la modalità di un personaggio, e il mondo resta segnato "con comandi" (vedi [Comandi da solo](#comandi-da-solo)) |
| **Mondi nuovi** | Nascono sopravvivenza: da solo la schermata di creazione la propone già selezionata, e un server dedicato crea mondi sopravvivenza a meno che chi lo ospita scelga la creativa nelle impostazioni (`[world] new_world_mode`) |
| **Mondo hardcore** | È sempre un mondo sopravvivenza e si gioca sempre in difficoltà difficile, qualunque difficoltà sia impostata |
| **Mondi creati prima di questa regola** | Si aprono come creativi |

**Deciso da Aruto (17/11/2026):** i mondi sopravvivenza ci sono da subito e sono la scelta di partenza, da solo come su un server dedicato; un mondo non cambia mai modalità; ci sono quattro difficoltà e i mondi hardcore; tre regole del mondo (tenere l'inventario, fame e sete, rigenerazione naturale); il menu di pausa ferma il mondo solo quando giochi da solo.

### Creare un mondo da solo

La schermata **Create world** offre, oltre a nome, personaggio e seme:

| Scelta | Di partenza | Note |
|--------|-------------|------|
| **Modalità** (`Mode`) | **Sopravvivenza**, già selezionata | Oppure creativa |
| **Difficoltà** (`Difficulty`) | Normale | Pacifica, facile, normale o difficile. In pacifica non ci sono mostri (**deciso da Aruto, 23/12/2026**); cos'altro cambia è in [Fame, sete e aria](/wiki/fame-sete-e-aria#difficolta-e-regole-del-mondo) |
| **Hardcore** | Spento | Una vita sola, sempre in difficile: alla morte si resta spettatori per sempre (vedi [Morte e fantasmi](/wiki/morte-e-fantasmi)). Solo per i mondi sopravvivenza |
| **Durata del giorno** (`Day length`) | 2 ore | Un cursore da 20 minuti a 4 ore, a passi di 10 minuti (vedi [Durata del giorno sul server](/wiki/giorno-e-notte#durata-del-giorno-sul-server)) |
| **Seme del cielo** (`Sky seed`) e pulsante **Genera** (`Generate`) | A caso | Decide le nuvole del mondo. Vuoto vuol dire a caso; puoi scrivere un testo, o premere Genera per un seme nuovo da annotare. Un seme nella forma `0x` e 16 cifre esadecimali, quella che l'elenco dei mondi mostra, dà lo stesso cielo di quel mondo. Se è uguale al seme del mondo la schermata avvisa che chi entra può scoprire il seme del mondo (vedi [Il seme del cielo](/wiki/giorno-e-notte#il-seme-del-cielo)) |
| **Altre opzioni** (`More world options...`) | | Le regole del mondo: **tieni l'inventario alla morte** (spenta), **fame e sete** (accesa), **rigenerazione naturale** (accesa) e **il proprietario può rinominare i personaggi** (spenta) e **Consenti comandi** (accesa in creativa, spenta in sopravvivenza e hardcore; vedi [Comandi da solo](#comandi-da-solo)). Dalla versione 0.3.0 anche quattro regole dei [fantasmi](/wiki/morte-e-fantasmi), tutte accese: la nebbia, il limite di tempo, l'attesa prima di tornare in vita e il ritorno in vita di chi è uscito da morto |
| **Mod** (`Mods`) | Tutte quelle utilizzabili spuntate | L'elenco delle mod della cartella `mods/` dell'istanza: il mondo usa quelle spuntate, e per quelle a cui togli la spunta il mondo segna un "no" e non chiede più. Una mod che aggiungi o accendi dopo, il mondo la chiede all'apertura successiva, una domanda per mod (**Yes**, **No** o **Never for this world**); dalla schermata **Edit** del mondo puoi riprendere anche una mod a cui avevi risposto **Never for this world**. Tutto in [Le mod e i mondi](/wiki/installare-il-launcher#le-mod-e-i-mondi). C'è dalla versione 0.2.0 del gioco |

Le scelte finiscono nel file `server.toml` del mondo, che il gioco rilegge a ogni avvio: la difficoltà, la durata del giorno e le regole si possono cambiare più tardi in quel file, la modalità, l'hardcore e il seme del cielo no. Se il file ha un valore che il gioco non conosce, o non si legge, il mondo resta chiuso e il gioco dice quale file correggere (e, per un errore di scrittura, la riga): non lo riapre mai da solo con valori diversi da quelli che hai scelto. Se invece cancelli il file di un mondo già giocato, il mondo si riapre con la difficoltà e le regole di partenza. Su un server dedicato le stesse scelte sono nelle impostazioni del server, e un server senza mondo ne crea uno sopravvivenza in difficoltà normale.

### Chi può cambiare modalità

Dal menu di pausa si cambia modalità **solo in un mondo creativo**. In un mondo sopravvivenza il menu non lo permette a nessuno, nemmeno da solo nel tuo mondo: resta il comando `gamemode`, che però segna il mondo (vedi sotto).

| Dove giochi | Chi cambia modalità (mondo creativo) e salva con il pulsante |
|-------------|---------------------------------------------|
| **Da solo** (mondo locale) | Tu, sempre. In un mondo sopravvivenza resta solo il pulsante Salva |
| **Server dedicato** | **Solo gli operatori** del server, che chi lo ospita nomina dalla console del server con `op <nome>` (vedi [Gli operatori](/wiki/ospitare-un-server#gli-operatori)). Non esiste un'impostazione per lasciar cambiare a tutti. Prima della versione 0.2.0 erano gli admin scritti a mano nelle impostazioni del server |

Chi non ha il permesso non vede il comando nel menu. Se prova lo stesso (client modificato), il server rifiuta con un avviso. Su un server dedicato il menu si decide quando entri: chi diventa operatore vede il comando dall'accesso successivo, mentre a chi smette di esserlo il server rifiuta subito il cambio e il salvataggio, anche se il pulsante resta fino a quando esce. Passando da creativa a sopravvivenza il volo finisce e il personaggio cade; nel verso opposto il volo diventa possibile.

### Comandi da solo

**Deciso da Aruto (29/11/2026):** da solo i comandi da amministratore si accendono con una regola del mondo scelta quando lo crei, **Consenti comandi** (`Allow commands`, tra le "Altre opzioni"), come i trucchi di Minecraft: **accesa di partenza in un mondo creativo, spenta di partenza in un mondo sopravvivenza** (e hardcore). Con la regola accesa tu, il proprietario del mondo che gioca al computer, puoi scrivere in chat i comandi da amministratore; chi entra nel tuo mondo dalla LAN mai.

| Comando | Cosa fa |
|---------|---------|
| `tp` | Porta un giocatore in un punto o da un altro giocatore |
| `give <nome> <oggetto> [quantità]` | Mette una pila nuova di quell'oggetto nello zaino del giocatore (1 se non scrivi la quantità). Se lo zaino non ha posto, il comando non fa niente: non nasce nulla e nulla cade a terra |
| `gamemode <survival o creative> [nome]` | Cambia la modalità del giocatore, o la tua se non scrivi un nome, come in Minecraft. Cambia la modalità del personaggio, **mai quella del mondo**, e funziona anche in un mondo sopravvivenza |
| `time set <dawn, day, dusk o night>` | Porta l'ora del mondo all'inizio dell'alba, del giorno, del tramonto o della notte, sempre in avanti: il giorno e la luna non tornano mai indietro |
| `seed` | Mostra, solo a te, il seme del mondo e quello del cielo |
| `announce`, `save`, `list`, `stop`, `unban` | Un avviso a tutti, salvare subito, l'elenco dei giocatori, chiudere il mondo salvando, togliere un bando |

- **`/help`** lo può scrivere chiunque, anche con "Consenti comandi" spenta, e mostra solo i comandi che chi lo scrive può dare (vedi [La chat e i comandi](#la-chat-e-i-comandi)).

- **Rinominare** un personaggio resta una regola del mondo a parte, spenta se non la accendi quando crei il mondo (vedi [Persistenza del mondo](/wiki/persistenza-del-mondo)): "Consenti comandi" non la accende.
- **Espellere e bandire** (`kick`, `ban`) valgono solo sugli ospiti di un mondo aperto in LAN, mai sul tuo personaggio.
- **Un fantasma non cambia modalità**: `gamemode` non riporta in vita nessuno, e in un mondo hardcore la morte resta definitiva.
- **Mondi creati prima di questa regola**: un mondo creativo ha i comandi, uno sopravvivenza no. Puoi cambiare la regola più tardi nel file `server.toml` del mondo, come le altre.

**Il segno "con comandi".** Un mondo sopravvivenza, anche hardcore, in cui hai usato `tp`, `give`, `gamemode` o `time set` resta segnato per sempre come mondo **"con comandi"**: non conta per i record hardcore né per le classifiche, quando ci saranno (**deciso da Aruto, 29/11/2026**). Per il resto si gioca come prima: un mondo hardcore segnato resta hardcore. Il gioco te lo dice una volta in chat, la prima volta. I dettagli sono una **decisione del PM per delega di Aruto (29/11/2026)**: il segno si scrive appena il comando è accettato, anche se poi non riesce (per esempio con lo zaino pieno); i comandi dati dalla console di un server o dagli operatori di un server dedicato non segnano il mondo; per ora l'elenco dei mondi non mostra il segno.

**Deciso da Aruto (24/11/2026):** un mondo sopravvivenza aperto in LAN dà a chi lo ospita solo tre comandi sugli ospiti: espellerli (`kick`), bandirli (`ban`) e togliere il bando (`unban`). Niente creativa e niente comandi che aiutino a giocare. Con "Consenti comandi" accesa (dal 29/11/2026) chi ospita ha i comandi per sé e per il mondo, ma sugli ospiti restano solo quei tre: `tp`, `give` e `gamemode` non agiscono mai su un ospite. Un mondo si apre in LAN dal menu di pausa, con **Open to LAN**.

---

## 🧱 Cosa cambia tra le due modalità

| | Creativa | Sopravvivenza (prime versioni) |
|---|---|---|
| **Volo** | Sì | No |
| **Rompere un blocco** | Istantaneo | Secondo la durezza del blocco; a mani nude si impiega il triplo dove serve un attrezzo, e più sei bravo più fai in fretta (vedi [Attrezzi](/wiki/attrezzi)) |
| **Oggetti che cadono** | Nessuno: scavare non lascia niente | Il blocco scavato lascia i suoi oggetti a terra, sempre gli stessi; pietra e minerali solo con il piccone (vedi la sezione "Oggetti a terra") |
| **Piazzare un blocco** | Qualsiasi blocco della tavolozza, gratis e illimitato | Prende dallo zaino un oggetto di quel blocco; se non ce l'hai, il blocco non si piazza |
| **Tasto `E`** | Apre la tavolozza e, accanto, lo zaino | Apre lo zaino |
| **Zaino** | Sì, si riempie dalla tavolozza | Sì, si riempie raccogliendo gli oggetti a terra; si riordina e si sposta da e verso i contenitori |
| **Casse** | Si aprono col tasto destro; vi si prende dalla tavolozza | Si aprono col tasto destro; si riordina e si sposta da e verso lo zaino |
| **Danni, fame e sete** | Mai | Sì: fame e sete scendono, i danni tolgono vita e a zero vita si muore (vedi [Fame, sete e aria](/wiki/fame-sete-e-aria) e [Morte e fantasmi](/wiki/morte-e-fantasmi)) |
| **Cadute** | Succedono, senza danni | I primi 3 blocchi di caduta non fanno niente, ogni blocco in più toglie 6 punti vita (4 blocchi: 6; 10 blocchi: 42; 20 blocchi: 102). L'acqua profonda almeno 2 blocchi ferma la caduta |
| **Combattimento** | I tuoi colpi feriscono anche chi gioca in sopravvivenza, ma non consumano l'arma e non allenano nessuna skill (**deciso da Aruto, 18/12/2026 e 20/12/2026**) | I colpi consumano l'arma e allenano la sua skill |
| **Lava e magma** | Niente | La lava toglie 10 punti vita al secondo, il blocco di magma 1 al secondo a chi ci sta sopra (**deciso da Aruto, 17/11/2026**) |

Raggio d'azione e linea di vista valgono in entrambe: **5 blocchi** per scavare e piazzare, **3 blocchi** per aprire una cassa e per lasciare o raccogliere oggetti a terra. Il blocco `world_rock`, il fondo del mondo, resta indistruttibile anche in creativa *(proposta, da confermare)*.

**Cosa puoi toccare** (**deciso da Aruto, 27/12/2026**; dalla versione 0.3.0):

- **Il contorno** compare su un blocco o su una cosa solo mentre lo guardi **e sei abbastanza vicino** per farci qualcosa, come in Minecraft.
- **Scavare, raccogliere e usare dall'alto**: basta che il tuo personaggio veda il blocco **da un lato qualsiasi**, anche se la visuale dall'alto te ne mostra un altro. Se non lo vede da nessun lato, il gioco te lo dice.
- **Piazzare** è più severo: un blocco si posa solo contro **un lato che il tuo personaggio vede**, anche nella visuale dall'alto; altrimenti il gioco ti dice perché.

---

## 🎒 Zaino e contenitori

**Deciso da Aruto (08/11/2026):** lo zaino arriva ora. Contiene **125 oggetti** e **non ha un limite di peso** suo: conta quanto regge il personaggio. Chi porta più del suo [peso trasportabile](/wiki/statistiche#valori-derivati) cammina piano, e oltre 50 pietre in più non si muove finché non lascia qualcosa. Gli oggetti restano nello zaino quando cambia la modalità di gioco, come in Minecraft.

- **Aprire lo zaino.** Il tasto `E` (inventario) lo apre in sopravvivenza; in creativa apre la tavolozza **e** lo zaino affiancati. Premuto di nuovo chiude (in creativa chiude entrambi), come `Esc`. Passando alla sopravvivenza la tavolozza si chiude e lo zaino resta aperto. In sopravvivenza il gioco tiene lo zaino sempre aperto dietro le quinte, perché la barra rapida conta quello che c'è dentro: `E`, `Esc` e il tasto destro sulla finestra lo mostrano e lo nascondono soltanto.
- **Senza griglia.** Come in Ultima Online, lo zaino non ha caselle: ogni oggetto sta dove lo posi, anche sopra altri. Il gioco tiene sempre **l'intera icona dentro l'area** del contenitore (vale per ogni contenitore), così nessun oggetto sporge dal bordo dell'apertura disegnata.
- **In creativa** trascini un blocco dalla tavolozza nello zaino nel punto che vuoi (con Maiusc prendi una pila intera; lasciato su una pila uguale si somma) o nella barra rapida, oppure fai **doppio clic** sulla voce e va nello zaino aperto (**deciso da Aruto, 28/11/2026**); trascini un oggetto dallo zaino alla tavolozza per eliminarlo.
- **In sopravvivenza** apri lo zaino, lo riordini e **sposti gli oggetti tra uno zaino e un contenitore aperto, nei due versi**. Prendere oggetti dalla tavolozza resta solo della creativa.
- **Barili e casse.** Insieme ai forzieri, anche **barili** e **casse** sono contenitori che si piazzano nel mondo: si aprono col tasto destro come il forziere (stessa portata di 3 blocchi), tengono fino a **125 oggetti** e **400 pietre** di peso (dal pacchetto dati del gioco), e il contenuto si salva con il blocco. Chi li apre vede una finestra con la sua apertura disegnata, rotonda per il barile e rettangolare per la cassa.
- **Aprire una cassa.** Il **tasto destro** su un blocco contenitore lo apre prima di usare o posare qualsiasi cosa, con la visuale in prima persona e con le altre. Per **piazzare** un blocco accanto a una cassa invece di aprirla, tieni premuto **Maiusc** mentre fai clic destro. Gli oggetti stanno dove li lasci dentro la cassa, come nello zaino. Ne puoi tenere aperti al massimo **16** (valore nostro) e la cassa si chiude da sola se ti allontani oltre 3 blocchi.
- **Nella cassa, in creativa.** Gli oggetti arrivano dalla tavolozza: trascini un blocco dalla tavolozza dentro la cassa e lo prendi; trascini un oggetto dalla cassa sulla tavolozza e viene buttato via.
- **Nella cassa, in sopravvivenza.** Puoi guardare, riordinare e spostare gli oggetti tra la cassa e lo zaino, nei due versi. Non puoi prenderne dalla tavolozza né buttarli via.
- **Rompere una cassa piena.** **Deciso da Aruto (11/11/2026):** una cassa che contiene ancora oggetti **si rompe**, in entrambe le modalità, anche in creativa: il contenuto vola fuori e si sparge a terra **fino a 1 blocco intorno** alla cassa. Sostituisce la regola del 03/11/2026, per cui una cassa piena non si poteva rompere finché non esistevano gli oggetti a terra.
- **Grandezza delle finestre.** Le finestre dei contenitori sono più grandi di prima: lo zaino occupa il **23 %** della larghezza dello schermo 16:9. Gli oggetti dentro restano della dimensione che avevano, quindi in una finestra più grande ne entrano a vista più di prima. La finestra si ingrandisce ancora con la scala dell'interfaccia (Opzioni, Video). Le finestre si aprono da sole nel **posto libero**: la tavolozza a sinistra, lo zaino a destra, gli altri contenitori in fila verso sinistra a partire dallo zaino. Se in fila non c'è spazio (finestra piccola o scala dell'interfaccia alta) la finestra prova una cascata libera in alto a sinistra e solo senza altro posto si apre sopra qualcosa. Le finestre non si sovrappongono da sole all'HUD (globo, barre, barra rapida) né alla tavolozza, e le trascini dove vuoi, anche sopra altre cose; la finestra spostata si riapre lì, per tipo di contenitore e finché giochi. Cambiando la dimensione della finestra o la scala dell'interfaccia (Opzioni, Video) il posto si ricalcola, ma una finestra che hai spostato resta dov'è (rientra solo nello schermo). Fonte: [ADR-0041](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0041-screen-layout.md), scelte dell'architetto che Aruto rivede.
- **Cosa arriva dopo.** La banca e le borse: le finestre per aprire un contenitore dentro lo zaino ci sono già, ma nel gioco base non c'è ancora nessuna borsa.

### Pile: dividere e unire

**Deciso da Aruto (08/11/2026):** le pile funzionano come in Ultima Online.

| Gesto | Cosa succede |
|-------|--------------|
| **Trascini una pila di 2 o più** | Si apre una piccola **finestra della quantità**, con un cursore e un numero, già impostata sull'intera pila. Conferma con `Invio` o con OK; `Esc` o il tasto destro annulla solo quella finestra. Dopo la conferma la quantità scelta resta attaccata al puntatore finché non fai clic dove vuoi lasciarla |
| **Maiusc + trascina** | Prendi **tutta la pila**, senza finestra |
| **Ctrl + trascina** | Prendi **metà pila**, arrotondata per eccesso (da 5 ne prendi 3) |
| **Maiusc e Ctrl insieme** | Tutta la pila |
| **Un oggetto solo** | Si sposta intero, senza chiedere |

I tasti contano nel momento in cui inizi a trascinare. Mentre la finestra è aperta la pila non si muove.

- **Unire.** Lasciando un oggetto sopra uno **uguale** (stesso tipo) i due diventano una pila sola, fino al **massimo della pila**. Quello che non ci sta resta dov'era, al suo posto. Se la pila di arrivo è già piena, o l'oggetto è diverso, il gioco rifiuta con un avviso. Vale nei contenitori e nello zaino. Sulla barra rapida non si unisce niente: tiene scorciatoie, non oggetti (vedi sotto).
- **In creativa**, un blocco preso dalla tavolozza e lasciato su una pila uguale **si somma** alla pila, fino al massimo.
- **Icona doppia.** Una pila di 2 o più si disegna con la sua icona **due volte**, la seconda poco spostata accanto alla prima, come in Ultima Online; la quantità resta scritta sull'angolo. Tavolozza e barra rapida mostrano una sola icona; in sopravvivenza una casella della barra rapida mostra l'icona e, sopra, quanti oggetti di quel tipo hai nello zaino.
- **Il server decide.** Come per ogni spostamento, la vista cambia solo quando il server risponde: se rifiuta, la pila resta com'era. Ogni divisione e unione è registrata nel libro mastro degli oggetti, così nessun oggetto si perde né si duplica.

Fonte tecnica: ADR-0039, emendamento dell'08/11/2026; per le pile [ADR-0040](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0040-stacks-split-merge.md). Per i contenitori come blocchi vedi [Blocchi da costruzione](/wiki/blocchi-costruzione).

### Barra rapida e slot rapidi in sopravvivenza

**Deciso da Aruto (17/11/2026):** in sopravvivenza la barra rapida ha nove scorciatoie verso gli oggetti dello zaino, con il numero che ne hai; l'oggetto resta nello zaino. I quattro slot rapidi, accanto alla barra rapida, funzionano allo stesso modo.

- **Cosa tiene una casella.** Un **tipo** di oggetto (per esempio le assi di quercia), mai un oggetto preciso né una quantità. Lo stesso tipo può stare in più caselle. Le scorciatoie si salvano sul tuo computer per ogni mondo e ogni server; il server non le conosce.
- **Assegnare.** Trascina un oggetto dallo zaino, da una cassa o da terra sopra una casella: la casella prende quel tipo e l'oggetto non si sposta. Oppure tieni il puntatore sopra un oggetto e premi un numero `1`-`9` o il tasto di uno slot rapido (`Z`, `X`, `C`, `V` di partenza). Trascinando una casella su un'altra le scambi; lasciandola altrove la svuoti.
- **Il numero.** Ogni casella mostra quanti oggetti di quel tipo ci sono nello zaino, anche 1 e 0 (oltre 999 scrive `999+`). A 0 la casella diventa grigia e non si può usare, ma tiene il suo oggetto: si riaccende appena ne hai di nuovo uno. Vale per tutte le barre.
- **Il tasto d'uso** (tasto destro), nell'ordine: su un **cadavere** mirato lo [smembra](/wiki/scuoiare-e-smembrare) con lo strumento che hai in mano, o lo apre; con un combustibile nella casella scelta **alimenta** il fuoco, il forno o la forgia mirati; usa il blocco mirato se si apre o si accende (una cassa, una porta, una lampada), a meno che tu non tenga premuto Maiusc; altrimenti, con la casella scelta, **piazza** il blocco di quel tipo spendendone uno dallo zaino, **mangia** un cibo, **riempie** la borraccia mirando l'acqua dolce o **beve** un sorso; con il libro degli incantesimi in mano lo **apre**, e con un arco o una balestra in mano **mira** finché lo tieni premuto, qualunque casella sia scelta. Con una casella vuota, o che non ha niente da fare, mirando l'acqua dolce bevi dalle mani (vedi [Fame, sete e aria](/wiki/fame-sete-e-aria)).
- **Gli slot rapidi** usano il loro tipo con il loro tasto, senza cambiare la casella scelta della barra rapida.
- **La mano sinistra.** **Deciso da Aruto (23/12/2026):** tre slot in più, sopra l'inizio della barra rapida, per quello che si tiene nella mano sinistra: scudi, torce, lanterne. Li riempi trascinando, come gli altri. Con `Maiusc` + rotella passi dall'uno all'altro e, dopo il terzo, alla mano vuota; gli slot vuoti o grigi si saltano. Un'arma a due mani e il libro degli incantesimi svuotano la mano sinistra; riprendendo la spada, lo scudo lo riprendi tu. Anche la barra rapida e gli slot rapidi continuano a prendere scudi e torce. Se i tre slot sono vuoti, `Maiusc` + rotella è la rotella di sempre.
- **La rotella.** **Deciso da Aruto (23/12/2026):** cambia l'oggetto in **ogni visuale**, anche in quella dall'alto. Lo zoom della visuale dall'alto è `Alt` + rotella. È così dalla versione 0.2.0; prima, nella visuale dall'alto, la rotella faceva lo zoom. Senza rotella: i numeri `1`-`9`, il tasto accanto all'`1` per la mano sinistra, `Pag su` e `Pag giù` per lo zoom; questi tre si cambiano nelle opzioni, e se avevi già dato uno di quei tasti a un'altra azione resta tuo. `Maiusc` fa anche accovacciare: chi costruisce sul bordo di un muro e usa gli slot della mano sinistra sceglie il blocco con i numeri.
- **La descrizione di una casella.** Fermando il puntatore su una casella della barra rapida o di uno slot rapido compare la sua descrizione: il nome del tipo e il peso di un pezzo; per una borraccia anche i sorsi della borraccia che il tasto userebbe per bere. **Deciso da Aruto (29/11/2026):** la casella di una borraccia mostra anche la **barra blu** di quella stessa borraccia (la prima dello zaino con sorsi rimasti, altrimenti la prima), mentre il numero resta quello delle borracce che hai. Vedi [Descrizione degli oggetti](/wiki/descrizione-oggetti).
- **In creativa** la barra rapida tiene i blocchi del catalogo, senza numero, e gli slot rapidi restano vuoti.

**Deciso da Aruto (28/11/2026 e 23/12/2026): la mano.** In sopravvivenza scegliere sulla barra rapida un'arma, un attrezzo o uno scudo lo prende dallo zaino e te lo mette in mano, come in Minecraft; quello che avevi in mano torna nello zaino, e così succede se scegli un blocco, un cibo o una casella vuota. Il [libro degli incantesimi](/wiki/sistema-di-casting#le-mani-di-chi-lancia) si prende come un'arma a due mani. Il paperdoll funziona ancora. **Un'azione che ha bisogno di un oggetto in mano finisce senza effetto quando l'oggetto lascia la mano**: vale per lo scavo e per gli incantesimi. **Gli incantesimi non vanno sulla barra rapida.**

**Indossare con un doppio clic** (**deciso da Aruto, 27/12/2026**; dalla versione 0.3.0). Un **doppio clic** su una cosa nello zaino, o in una borsa nello zaino, la indossa o la mette in mano: elmo, spada, scudo, torcia. Quello che avevi al suo posto torna nello zaino. Vale in sopravvivenza e in creativa.

- **Il resto fa quello che faceva**: il cibo si mangia, una borsa si apre, una benda ti cura, e un attrezzo da artigiano, come il martello da fabbro, apre la finestra della fabbricazione (in mano lo prendi dalla barra rapida).
- Se non hai abbastanza forza, o nello zaino non c'è posto per quello che torna, non cambia niente e il gioco ti dice perché.
- Se continui a cliccare, lo scambio resta uno solo.
- In un forziere o a terra il doppio clic non indossa niente.

---

## 🪙 Oggetti a terra

**Deciso da Aruto (10/11/2026 e 11/11/2026):** gli oggetti si lasciano e si raccolgono dal mondo, scavare in sopravvivenza lascia a terra quello che il blocco contiene, e gli oggetti si muovono con una fisica vera: vengono lanciati, cadono, rimbalzano. Le regole valgono per ogni personaggio vivo, in creativa e in sopravvivenza. Per ora un oggetto a terra non è di nessuno: chi lo raggiunge lo può raccogliere.

### Come si vedono

Un oggetto a terra è la sua **icona in rilievo**, larga **mezzo blocco**, distesa sul blocco su cui poggia. Più avanti un piccolo modello 3D prenderà il posto dell'icona.

### Lasciare un oggetto

- **Trascina** un oggetto fuori da un contenitore aperto (lo zaino o una cassa) e lascialo sul mondo: il personaggio lo **lancia** verso il punto che miri. In prima persona lo vedi partire dal lato destro, come lanciato con la mano destra.
- L'oggetto vola in un **arco basso**, gira su sé stesso mentre vola, **rimbalza** quando tocca terra e si ferma disteso in circa **un secondo**.
- Se miri più lontano di **3 blocchi** il lancio non viene rifiutato: l'oggetto va nella direzione mirata e atterra **al massimo a 3 blocchi** da te.
- Un oggetto **non attraversa mai un blocco**: se miri dietro un muro, si ferma contro il muro dalla tua parte.
- Puoi avere in volo al massimo **32 oggetti lanciati da te** nello stesso momento (scelta del team, 11/11/2026).

### Raccogliere un oggetto

- **Trascina** l'oggetto da terra dentro un contenitore aperto (lo zaino o una cassa), nel punto che vuoi, oppure fai **doppio clic** sull'oggetto: va nello zaino, anche se è chiuso, e prima **riempie le pile uguali** che ci sono già; quello che avanza prende un posto nuovo, e se lo zaino è pieno il resto rimane a terra.
- La raccolta **non è mai automatica**: passarci sopra non raccoglie niente.
- Serve che l'oggetto sia **entro 3 blocchi** e **in linea di vista**.
- Un oggetto si può raccogliere anche **mentre vola o cade**.

### Pile a terra

- Oggetti **uguali** che si fermano **nella stessa cella** (lo spazio di un blocco) diventano **una pila sola**, fino al massimo della pila di quell'oggetto.
- Un oggetto che cade o vola si unisce a una pila solo se **ci sta per intero**; altrimenti resta un oggetto a parte.
- Oggetti in celle diverse non si uniscono mai, e trascinare una pila a terra sopra un'altra viene rifiutato.

### Cadere, sotterrare, affondare

- Se togli il blocco su cui poggia, l'oggetto **cade** e rimbalza dove arriva.
- Un blocco piazzato sopra un oggetto lo **sotterra**: l'oggetto resta lì, nascosto, e non si può vedere né raccogliere finché quel blocco non viene tolto. Lo stesso vale per la sabbia che gli cade sopra.
- In **acqua** un oggetto affonda lentamente e si ferma sul fondo.

### Scavare

- **In sopravvivenza** un blocco scavato lascia i suoi oggetti, **sempre gli stessi** e nella stessa quantità, senza nessun caso. Gli oggetti fanno un piccolo salto e restano nella cella scavata; in una buca scavata verso il basso ci cadono dentro. Così una colonna o un pozzo scavati lasciano una pila sola.
- **Pietra, minerali e coralli vogliono il piccone**: a mani nude o con un altro attrezzo il blocco si rompe ma non lascia niente. Le ragnatele vogliono una spada o le forbici. Terra, sabbia, ghiaia, tronchi e piante lasciano i loro oggetti anche a mani nude (vedi [Attrezzi](/wiki/attrezzi)). Chi ospita un server può spegnere questa regola con `drops_need_tool = false`.
- Una **vena** di minerale dà il suo minerale (una Iron Vein dà Iron Ore).
- Una cella con più **candele** ne dà tante quante ne teneva.
- **In creativa** scavare non lascia niente, come in Minecraft.

### Casse rotte

Rompendo una cassa che contiene oggetti, **anche in creativa**, il contenuto vola fuori e si sparge a terra **fino a 1 blocco intorno** alla cassa. Lo spargimento non dipende dal caso: la stessa cassa si svuota sempre allo stesso modo.

### Piazzare in sopravvivenza

**Deciso da Aruto (10/11/2026):** in sopravvivenza piazzare un blocco **prende un oggetto di quel blocco dallo zaino**. Se nello zaino non c'è, il blocco non si piazza e il gioco lo dice. In creativa si piazza gratis, come sempre. Il tasto destro piazza il blocco della **casella scelta della barra rapida** (vedi "Barra rapida e slot rapidi in sopravvivenza"); l'ultimo blocco scavato non si piazza più da solo.

### Quanto restano

- Un oggetto a terra **scompare dopo 1 ora** di mondo aperto (**deciso da Aruto, 10/11/2026**): il tempo conta solo mentre il mondo o il server è acceso, quindi un mondo da solo chiuso per la notte ritrova i suoi oggetti. Chi ospita un server può cambiare la durata (vedi [Persistenza del mondo](/wiki/persistenza-del-mondo)).
- Un **chunk**, cioè un cubo di mondo di 32 blocchi di lato, tiene al massimo **1.024 oggetti** sciolti a terra (**deciso da Aruto, 10/11/2026**): oltre, i più vecchi scompaiono prima del tempo per fare posto. Gli oggetti dentro i contenitori non contano.

---

## 🗂️ L'inventario creativo

*Il catalogo di ogni blocco e oggetto, solo per chi gioca in creativa. Nelle altre parti di questa pagina lo trovi anche con il vecchio nome "tavolozza".*

**Deciso da Aruto (03/11/2026):** il catalogo è diviso in schede e sottogruppi che seguono le sezioni delle pagine [Blocchi](/wiki/blocchi) e [Blocchi da costruzione](/wiki/blocchi-costruzione); l'icona di ogni scheda è quella di un oggetto rappresentativo; i blocchi con varianti di legno o di colore restano **una sola casella** con il selettore della variante; il catalogo esiste **solo in creativa**. Fonte tecnica: [ADR-0038](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0038-creative-inventory.md).

- **Chi lo vede.** Solo un personaggio in creativa. In sopravvivenza il tasto `E` apre lo zaino e basta; se passi a sopravvivenza col catalogo aperto, il catalogo si chiude e lo zaino resta.
- **Come si apre.** Con `E` in creativa si apre il catalogo **accanto allo zaino**. Si chiude con `E` (fuori dal campo di ricerca) o con `Esc`. Finché è aperto prende la tastiera: scrivere non muove il personaggio.
- **Dove sta.** Contro il bordo sinistro dello schermo, **compatto**: 9 colonne per al massimo 7 righe (almeno 3), le altre voci si raggiungono con la rotella o la barra di scorrimento. Sta sopra le parti fisse dell'interfaccia (globo, barre, barra rapida) senza coprirle; solo in finestre molto strette le colonne scendono fino a 5. Fonte: [ADR-0041](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0041-screen-layout.md), scelta dell'architetto che Aruto rivede (decisione di Aruto dell'08/11/2026: più compatto, niente sovrapposizioni di serie).
- **Schede e gruppi.** In alto una fila di schede: prima **Cerca**, poi le schede dell'albero nell'ordine qui sotto, in fondo **Altro** (le voci che nessun gruppo nomina, così nulla resta fuori). Una scheda senza voci non si vede. Se le schede sono più dello spazio, la fila scorre con la rotella e due frecce. Il nome della scheda compare al passaggio del mouse; dentro ogni scheda i gruppi hanno un'intestazione di testo.

| Scheda | Gruppi (nomi inglesi del gioco, nell'ordine) |
|--------|-----------------------------------------------|
| **Natural blocks** (`natural`) | Soils and clays; Snow and ice; Sands and gravels; Layer rocks; Other rocks; Raw ores; Trees and wood; Plants; Herbs, mosses and roots; Wild flowers; Fruits and special plants; Corals and water plants |
| **Building blocks** (`building`) | Worked stone; Stairs, slabs and walls; Bricks, clay and ice; Worked wood; Roofs; Glass; Doors, windows and passages; Roads and fields |
| **Furnishing** (`furnishing`) | Lights; Beds; Seats; Tables and counters; Training and display; Decorations; Workstations; Containers |
| **Materials** (`materials`) | Ores and ingots; Gems; Wood materials; Stones and shards; Fibres; Fuel; Plant produce; Animal products |
| **Magic** (`magic`) | Reagents |
| **Tools** (`tools`) | Tools |
| **Combat** (`combat`) | Swords; Axes; Maces and staves; Fencing weapons; Polearms; Bows, crossbows and ammunition; Armor; Shields |
| **Food and drinks** (`food`) | Food and drinks |

L'albero è nel file `creative/tree.toml` del pacchetto base del gioco e questa tabella lo copia. La scheda dei vestiti non c'è ancora: la aggiungerà il primo contenuto che porta i suoi oggetti. Un mod può aggiungere schede, gruppi e voci con un suo file dello stesso tipo.

- **Cerca.** Il campo in alto cerca mentre scrivi (scrivere dove capita apre il campo da solo). Trova una voce se il testo è contenuto nel suo nome nella tua lingua, nel suo id (`soulslands:oak_planks`) o nel nome di una sua variante; maiuscole e accenti non contano. I risultati sono senza intestazioni, nell'ordine del catalogo.
- **Blocchi.** Trascini una casella su una casella della barra rapida, oppure premi un numero `1`-`9` con il mouse sopra la casella: quel posto prende il blocco (la variante scelta, se c'è il selettore sotto la griglia). Poi il tasto destro lo piazza. Il tasto centrale continua a copiare il blocco che stai mirando.
- **Oggetti.** Le voci che sono oggetti senza un blocco (gemme, minerali grezzi, semi, reagenti...) non vanno sulla barra rapida, che in creativa tiene solo blocchi: la loro descrizione lo dice. Puoi però trascinare **qualsiasi voce, blocchi e oggetti**, nello zaino o in una cassa aperti, nel punto in cui la lasci (con Maiusc una pila intera, come nelle regole sopra), oppure fare **doppio clic** sulla voce: va nello zaino, che deve essere aperto, e con Maiusc premuto prendi una pila intera (**deciso da Aruto, 28/11/2026**). Un blocco che non è un oggetto lo dice: va messo sulla barra rapida. Un oggetto trascinato dallo zaino o da una cassa sul catalogo viene eliminato.
- **Blocchi gratis.** Tutto è illimitato e gratuito, come per il resto della creativa.

---

## ⌨️ La chat e i comandi

> 📌 **Versioni.** Questa sezione descrive la chat della versione **0.2.0** del gioco. Nella 0.1.4 c'erano solo i tre canali con `/l`, `/w` e `/y`.

**Deciso da Aruto (10/12/2026):** i comandi in chat funzionano come in Minecraft: un tasto `/` che apre la chat, `/help` per tutti che mostra solo i comandi che puoi dare, una riga che insegna i canali e i suggerimenti per completare i comandi e i loro argomenti (nomi, oggetti, modalità), presi dall'elenco che il server manda a ogni giocatore. Fonte tecnica: [ADR-0061](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0061-operators-and-chat-commands.md), sezioni 4-7.

### I canali

La chat si apre con il tasto **T**. Si parla su tre canali, tutti di vicinanza: per ora non c'è un canale per tutto il server.

| Canale | Come si sceglie | Chi lo sente |
|--------|-----------------|--------------|
| **Locale** (`[Local]`) | È quello di partenza; `/l` ci torna | I giocatori intorno a te |
| **Sussurro** (`[Whisper]`) | `/w` | Solo chi ti sta proprio accanto |
| **Urlo** (`[Yell]`) | `/y` | I giocatori anche lontani |

- Scrivi il prefisso all'inizio della riga vuota, seguito da uno spazio (`/w `): la riga passa a quel canale, e il canale **resta** per le righe dopo finché non ne scegli un altro.
- Con la riga vuota la chat mostra in grigio un aiuto, che non viene mai inviato: `Enter speaks nearby, /w whispers, /y yells, /l back to local, /help lists the commands` (al posto di `Enter` c'è il tasto che invia).
- Le distanze a cui si sente ogni canale sono nelle regole del gioco e nelle impostazioni del server, non in questa pagina.

### Il tasto `/`

Il tasto **`/`** apre la chat con `/` già scritto, sul canale che stai usando. Conta il carattere, non il tasto: su una tastiera italiana è **Maiusc+7**. Quando apre la chat non fa nient'altro (Maiusc+7 non sceglie lo slot 7 della barra rapida). Si cambia in **Controls**, alla voce `Chat command`, con un altro carattere o un pulsante del mouse.

### `/help`

Chiunque può scrivere **`/help`**, anche senza nessun comando: un giocatore qualsiasi su un server, un ospite, tu da solo con "Consenti comandi" spenta.

1. Prima il gioco aggiunge tre righe sui canali `/l`, `/w` e `/y` e su chi li sente.
2. Poi arriva la risposta del server: `Commands you can give:` e una riga per ogni comando che **tu** puoi dare, con come si scrive (per esempio `/tp <name> <x> <y> <z>`, una riga per forma). Chi non ha comandi vede solo `/help`.

Le risposte ai comandi che non vanno:

| Cosa scrivi | Cosa risponde il server |
|-------------|-------------------------|
| Un comando che non puoi dare | `Only the server's admins can use commands.` |
| Un comando che non esiste | `There is no such command. Type /help for the list.` |
| `/op` o `/deop` | `Only the server's console can give that command.` (gli operatori li nomina solo la console del server, vedi [Gli operatori](/wiki/ospitare-un-server#gli-operatori)) |

### Suggerimenti e Tab

Quando la riga comincia con `/`, sopra la chat compaiono **fino a 8 suggerimenti** per la parola che stai scrivendo e, in grigio, **come si scrive** il comando (le forme che vanno ancora bene con quello che hai scritto).

- **`/` da solo** propone prima `/l`, `/w`, `/y` e `/help`, poi i comandi che puoi dare.
- **Tab** mette il primo suggerimento al posto della parola; ogni altro Tab passa al successivo (dopo l'ultimo si torna al primo), **Maiusc+Tab** torna indietro. Qualsiasi altro tasto chiude il giro.
- **Gli argomenti.** Si suggeriscono le parole fisse (`survival` e `creative`, `set`, `dawn`, `day`, `dusk` e `night`), gli oggetti (con o senza `soulslands:`: `oak_p` propone `soulslands:oak_planks`; maiuscole e minuscole non contano) e i nomi dei giocatori. Per i numeri e i testi liberi non c'è nessun suggerimento.
- **I nomi dei giocatori** li ricevono solo quelli che possono già vedere chi è online con `/list` (un operatore, il proprietario del mondo con "Consenti comandi" accesa) e chi ospita un mondo aperto in LAN, per espellere o bandire gli ospiti. Gli altri giocatori non ricevono nessun nome.
- **I suggerimenti aiutano e basta.** Invio manda sempre la riga come l'hai scritta, e il server controlla ogni comando. L'elenco dei comandi da suggerire lo manda il server, e cambia subito quando diventi operatore o smetti di esserlo.

---

## 💬 Parole sopra la testa

**Deciso da Aruto (03/11/2026):** quello che si dice sui canali Locale, Sussurro e Urlo si vede anche **sopra la testa di chi parla**, oltre che nel registro della chat.

- **Stile.** Il sussurro è in corsivo, grigio e più piccolo; la voce normale è com'è; l'urlo è in grassetto e più grande (le proporzioni sono proposte nostre, da tarare).
- **La tua testa.** In isometrica e in terza persona la tua riga compare sopra il tuo personaggio; in prima persona la leggi solo nel registro.
- **La testa degli altri.** La riga compare solo se il gioco riconosce chi ha parlato; se la riga arriva prima del personaggio aspetta al massimo 1 secondo, poi resta solo nel registro. Si vedono al massimo poche teste alla volta, le più vicine.
- **Testo formattato.** In ogni canale puoi scrivere `*corsivo*`, `**grassetto**`, `~~barrato~~` e `` `codice` ``, nient'altro (niente link, titoli o colori). I segni contano nei 256 caratteri della riga e quelli non chiusi si vedono come li hai scritti.

Fonte tecnica: [ADR-0039](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0039-chests-and-speech.md), sezioni 6 e 7. Le distanze a cui si sente chi parla sono nelle regole del gioco, non in questa pagina.

---

## 🕊️ Volo

- Il volo esiste **solo in creativa**.
- Si attiva toccando due volte il salto in fretta (circa un terzo di secondo); in volo il salto sale, acquattarsi scende e la corsa vola più veloce *(proposta, come in Minecraft)*.
- **Atterrare finisce il volo**: appena il personaggio tocca terra smette di volare. Per ripartire serve rilasciare e ritoccare due volte il salto: tenere premuto non basta.
- Il server calcola il volo dai tuoi tasti, come la camminata: nessuna velocità la sceglie il client.

Velocità di partenza, prese da Minecraft Java e *da confermare* (le misurerà chi le implementa): camminata 4,3 blocchi al secondo, corsa 5,6, volo 10,9, volo in corsa 21,8, salita e discesa in volo 7,5.

---

## ⛏️ Rompere e piazzare in creativa

- **Rompere è istantaneo.** Tenendo premuto il tasto, il blocco successivo che stai mirando si rompe ogni quarto di secondo circa *(proposta, come Minecraft)*.
- Rompere in creativa non lascia oggetti.
- **Il catalogo** (tasto `E`, vedi la sezione "L'inventario creativo"; nel resto della pagina "tavolozza") mostra ogni blocco che si può piazzare: niente aria, niente liquidi (arriveranno con le regole del loro scorrere), niente blocchi indistruttibili. Una barra rapida da 9 posti, scelta con i tasti 1-9 e la rotella, decide cosa piazza il tasto destro; il tasto centrale copia il blocco mirato *(proposta)*.
- Oltre ai blocchi cubici ci sono le forme (scale, lastre, muretti, porte, mobili): vedi [Blocchi da costruzione](/wiki/blocchi-costruzione).

---

## 💾 Salvataggio

Il mondo si salva in tre modi (dettagli in [Persistenza del mondo](/wiki/persistenza-del-mondo)):

1. **Da solo, ogni pochi secondi**: al massimo circa 10 secondi di gioco si perdono se il computer si spegne di colpo.
2. **Con il pulsante Salva** del menu di pausa (`Esc`): sotto il pulsante compare "Ultimo salvataggio alle 14:32:05", oppure "Non ancora salvato" se non è successo niente, e "Salvataggio..." mentre aspetti.
3. **Quando esci**: "Salva ed esci al titolo" e la chiusura della finestra salvano prima di chiudere, con una schermata "Salvataggio del mondo". Su un server remoto escono semplicemente dal server.

Il personaggio salva posizione, sguardo, modalità e se sta volando, e in sopravvivenza anche vita, stamina, fame, sete e se stava cadendo; al rientro ritrovi tutto com'era.

**La pausa.** Da solo il menu di pausa **ferma il mondo** e mostra "Game paused": fame, sete, aria, danni, il minuto del fantasma, il tempo dei corpi e degli oggetti a terra si fermano tutti. Il salvataggio funziona anche in pausa. Su un server il menu di pausa non ferma niente, nemmeno per gli operatori.

---

## 🎥 Visuali (tasto F5)

F5 fa girare tre visuali, una dopo l'altra, come in Minecraft:

**prima persona → terza persona da dietro → isometrica → prima persona**

| Visuale | Come funziona |
|---------|---------------|
| **Prima persona** | Mirino al centro dello schermo; si parte da questa quando si entra nel mondo |
| **Terza persona** | La camera sta 4 blocchi dietro agli occhi e si avvicina se c'è un muro, per non entrarci; si mira come in prima persona |
| **Isometrica** | Ruotabile, con i tasti relativi alla telecamera; non è la visuale di partenza |

La quarta visuale di Minecraft (di fronte) non c'è. Finché non esistono i personaggi veri, in terza persona e in isometrica il corpo è una scatola segnaposto della misura del personaggio. **Deciso da Aruto (28/11/2026):** con i sistemi di Ultima Online, corpi, creature, armi, armature e scudi possono usare modelli 3D semplici segnaposto, così le regole, l'intelligenza delle creature e le città non aspettano la grafica definitiva; i modelli veri li sostituiranno più avanti. Il gioco non dipende mai dalla visuale scelta.

---

## ❓ FAQ

**D: Posso portare un personaggio creativo in un mondo sopravvivenza?**
R: No. I personaggi vivono nel loro mondo ([Persistenza del mondo](/wiki/persistenza-del-mondo)).

**D: Nel mio mondo creativo passo a sopravvivenza e poi torno creativo?**
R: Sì, ma dal menu solo in un mondo creativo: da solo sempre, su un server solo se sei un operatore. In un mondo sopravvivenza il menu non lo permette a nessuno; il comando `gamemode` sì, a chi ha i comandi, e il mondo resta segnato "con comandi".

---

## 🔗 Vedi anche

- [Persistenza del mondo](/wiki/persistenza-del-mondo) — cosa viene salvato e quando
- [Morte e fantasmi](/wiki/morte-e-fantasmi) — cosa succede quando muori (in sopravvivenza)
- [Regolamento](/wiki/regolamento) — le regole del server
- [Blocchi da costruzione](/wiki/blocchi-costruzione) — forzieri, casse e barili come contenitori
- [Il Mondo](/wiki/mondo) — come è fatto il mondo
- [Descrizione degli oggetti](/wiki/descrizione-oggetti) — la descrizione degli oggetti e le barre sulle icone
- [Ospitare un server](/wiki/ospitare-un-server) — il server dedicato, la sua console e gli operatori
