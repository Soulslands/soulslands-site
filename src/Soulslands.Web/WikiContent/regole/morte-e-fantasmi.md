---
title: Morte e fantasmi
slug: morte-e-fantasmi
category: Regole di gioco
visibility: Pubblica
---
# 👻 Morte e fantasmi
*La morte non è la fine, ma ti costa tutto ciò che avevi addosso*

> ⚠️ **Stato del lavoro.** Questa pagina descrive le regole complete della morte. Nei mondi sopravvivenza ci sono già: le cause di morte, combattimento compreso (vedi [Come si muore](#come-si-muore)); il corpo con tutto ciò che portavi, che diventa ossa dopo 20 minuti e sparisce dopo 30 lasciando a terra quello che resta; la morte nella lava che distrugge tutto; il fantasma che i vivi non vedono, che non può agire e i cui messaggi arrivano ai vivi solo come lamenti; la vista grigia del fantasma con il conto alla rovescia e il pulsante per tornare in vita allo spawn (vedi [Come tornare in vita](#come-tornare-in-vita)); lo spettatore dei mondi hardcore; la regola del mondo che fa tenere l'inventario alla morte. Sono pronti, ma non ancora nella versione 0.2.0: il ritorno in vita a un **santuario** o da un **guaritore**, e il fantasma che dopo il minuto continua a camminare. Sono decise, ma non ancora nel gioco: la nebbia e il tempo che corre quando un fantasma è [lontano dal suo corpo](#lontano-dal-tuo-corpo); chi [esce dal gioco da morto](#faq) e rientra vivo; la magia che ti rialza [sopra il tuo corpo](#sopra-il-tuo-corpo) con le tue cose addosso; la regola del mondo che permette alle bende di riportare in vita. Chierici, Spirit Speak, il fantasma che si manifesta, la veste grigia, gli oggetti benedetti, mostri e penalità arrivano più avanti.

---

## 📋 Indice

- [Panoramica](#panoramica)
- [Come si muore](#come-si-muore)
- [Cosa succede quando muori](#cosa-succede-quando-muori)
- [Il fantasma](#il-fantasma)
- [Come tornare in vita](#come-tornare-in-vita)
- [Il corpo e il bottino](#il-corpo-e-il-bottino)
- [Penalità](#penalita)
- [FAQ](#faq)

---

## 📜 Panoramica

In Soulslands la morte funziona come in Ultima Online: il personaggio **non riappare** magicamente a casa con il suo equipaggiamento. Diventa un **fantasma**, il suo **corpo resta dove è morto** con tutto ciò che portava, e dopo un minuto da fantasma può tornare in vita al punto di spawn del mondo, senza niente addosso. Tutto avviene nel mondo condiviso: il tuo corpo può essere saccheggiato da chiunque ([full loot](/wiki/full-loot)).

**Deciso da Aruto (17/11/2026):** alla morte resta un corpo che chiunque può saccheggiare, poi le ossa, poi il contenuto a terra; si è fantasmi per 1 minuto, poi si torna in vita allo spawn del mondo con 10 punti vita; morire nella lava distrugge ciò che si portava; nei mondi hardcore si ha una vita sola, poi si resta spettatori.

---

## ⚡ Come si muore

Si muore in sopravvivenza quando la vita arriva a zero. In creativa non si muore mai.

| Causa | Quando | La schermata di morte dice |
|-------|--------|----------------------------|
| **Caduta** | Oltre 3 blocchi, 6 punti vita per ogni blocco in più; l'acqua profonda almeno 2 blocchi la ferma | "You fell to your death." |
| **Lava** | 10 punti vita al secondo finché la tocchi | "You burned in lava." |
| **Magma** | 1 punto vita al secondo stando sopra un blocco di magma | "You burned on magma." |
| **Annegamento** | Finita l'aria con la testa sott'acqua, 10 punti vita al secondo | "You drowned." |
| **Soffocamento** | Finita l'aria con la testa in un gas, 10 punti vita al secondo | "You suffocated." |
| **Gas** | Vapore e gas velenoso feriscono chi ci tiene la testa dentro | "You breathed a deadly gas." |
| **Esplosione** | Il gas di miniera che esplode vicino a te | "You were blown up." |
| **Fame** | Fame a zero | "You starved to death." |
| **Sete** | Sete a zero | "You died of thirst." |
| **Combattimento** | Un colpo in mischia o un proiettile (freccia, arma da lancio) che porta la vita a zero; il gioco la registra con la causa `soulslands:combat` | "You were slain." |

La morte in combattimento c'è dalla versione 0.2.0 del gioco, per mano di un giocatore o di un animale.

I valori di fame, sete e aria sono in [Fame, sete e aria](/wiki/fame-sete-e-aria), i gas e le esplosioni in [Gas](/wiki/gas). Cadute, lava, magma, annegamento, gas ed esplosioni fanno lo stesso danno in ogni difficoltà. Tutti i valori sono quelli di partenza accettati da Aruto il 17/11/2026, da tarare dopo la prima prova.

---

## 💀 Cosa succede quando muori

1. Il personaggio cade e lascia un **corpo** nel punto della morte (vedi [Il corpo e il bottino](#il-corpo-e-il-bottino)).
2. Tutto ciò che indossavi e portavi nello zaino resta **nel corpo**; più avanti faranno eccezione gli oggetti benedetti (vedi [Il corpo e il bottino](#il-corpo-e-il-bottino)).
3. Diventi un **fantasma**; più avanti con indosso una veste grigia.
4. Lo schermo diventa grigio e una scritta dice come sei morto e quanto manca al ritorno in vita. Le finestre dei contenitori aperti si chiudono.

---

## 👻 Il fantasma

| Regola | Dettaglio |
|--------|-----------|
| **Durata minima** | Resti fantasma **almeno 1 minuto** di gioco (il tempo passato disconnesso non conta): prima non puoi tornare in vita in nessun modo |
| **Movimento** | Puoi muoverti liberamente, attraversare l'acqua camminando sul fondale; non puoi attraversare i blocchi solidi |
| **Interazione** | Non puoi raccogliere, usare, piazzare o scavare nulla, né aprire porte e contenitori, nemmeno il tuo corpo. Puoi usare solo santuari e guaritori, per tornare in vita (vedi [Come tornare in vita](#come-tornare-in-vita)). Non puoi cambiare modalità né scrivere nella chat globale |
| **Corpo del fantasma** | Non ti fai male, non ti serve aria e non ostacoli nessuno: chi costruisce può piazzare un blocco dove sei, e tu ne esci camminando |
| **Vicino al tuo corpo** | Fino a **64 blocchi** da dove sei caduto sei libero: vedi bene e, passato il minuto, resti finché vuoi. In alto c'è un piccolo pannello con il tasto per tornare in vita |
| **Lontano dal tuo corpo** | Oltre i 64 blocchi vedi sempre meno e un tempo corre, tanto più in fretta quanto più sei lontano: alla fine torni in vita allo spawn (vedi [Lontano dal tuo corpo](#lontano-dal-tuo-corpo)) |
| **Parlare** | `Invio` apre la chat, come per i vivi, anche passato il minuto (**deciso da Aruto, 26/12/2026**). Gli altri fantasmi ti sentono; ai vivi vicini arriva solo la riga "You hear a ghostly moan.", senza il tuo nome né le tue parole. Più avanti chi ha [Spirit Speak](/wiki/skill-spirit-speak) capirà le tue parole |
| **Visibilità** | I vivi non ti vedono; gli altri fantasmi sì. Più avanti potrai manifestarti |
| **Mostri** | I mostri ignorano i fantasmi |
| **Corpo** | Il gioco **non ti dice** dove si trova né quanto resta: devi ricordartelo tu (**deciso da Aruto, 25/12/2026**). L'unico indizio è la nebbia, che si apre quando ti avvicini |
| **Hardcore** | In un mondo hardcore il fantasma resta per sempre uno **spettatore**: vola, i blocchi lo fermano, vede quello che vedrebbe un personaggio lì e non torna mai in vita. La schermata di morte dice "This was a hardcore world: you cannot return to life." e offre "Spectate" (guardare) o "Quit to title" (uscire al titolo). Uno spettatore **chiuso dentro** (dietro una porta, o in un buco senza uscita) si ritrova entro 10 secondi all'aria aperta sopra quel punto. Se lì dentro con lui c'è un giocatore vivo, resta finché quello non esce |

> 💡 Usa il minuto da fantasma per guardare chi ti ha ucciso, dove sono i nemici e chi sta saccheggiando il tuo corpo: puoi dirlo al tuo party o alla tua gilda.

### Lontano dal tuo corpo

> 🚧 **Non ancora nel gioco.** I 64 blocchi li ha decisi Aruto; gli altri numeri sono valori di partenza, da tarare.

**Deciso da Aruto (27/12/2026):** un fantasma lontano dal suo corpo vede sempre meno, e alla fine viene rimandato indietro. Così nessuno esplora il mondo da morto, dove niente può fargli del male.

| Blocchi dal corpo | Tempo in tutto, se resti lì | Fin dove vedi |
|-------------------|------------------------------|---------------|
| Fino a 64 | Senza limite | Come sempre |
| 70 | 18 minuti | Come sempre |
| 80 | 6 minuti e 45 secondi | 133 blocchi |
| **100** | **3 minuti** | 63 blocchi |
| 200 | 48 secondi | 22 blocchi |
| **300** | **27 secondi** | 16 blocchi |
| 500 | 15 secondi | 12 blocchi |
| **1.000** | **7 secondi** | 10 blocchi |

- **Da dove si misura.** In linea retta da dove è caduto il tuo corpo, in alto e in basso come di lato: 100 blocchi sotto terra valgono 100 blocchi di strada. Se la morte non ha lasciato un corpo conta il punto in cui sei morto. Non cambia nulla se il corpo è stato svuotato o è già sparito, e se sei morto più volte conta l'ultima.
- **La nebbia.** È grigia, ti sta intorno e si stringe mentre ti allontani: dove finisce non vedi più né terra né luci né nomi. Quando torni verso il corpo si riapre. Il pannello, la chat e le finestre si leggono sempre.
- **Il tempo usato non torna** (**deciso da Aruto, 27/12/2026**). Vicino al corpo si ferma e, se ti allontani di nuovo, riprende da dov'era. Ogni tratto ne usa la sua parte: mezzo minuto a 100 blocchi è un sesto del totale, ovunque tu vada dopo.
- **Quanto ti resta** lo dice il pannello in alto, quando sono dieci minuti o meno.
- **Quando finisce** torni in vita allo spawn, come se avessi premuto il pulsante, e una riga in chat ti dice perché. **Mai prima del tuo minuto**: chi corre via appena morto è a circa 340 blocchi quando il minuto finisce, e se è ancora troppo lontano torna in quel momento.
- **Un santuario o un guaritore ferma il tempo.** Fino a 64 blocchi da uno dei due sei libero come vicino al corpo, e la nebbia si apre. Un santuario è quindi alla tua portata **fino a circa 400 blocchi dal corpo**. Chi muore più lontano ha lo spawn, o un amico che lo raggiunge.
- Il tempo è fermo anche con il mondo in pausa e mentre sei scollegato. Uno spettatore di un mondo hardcore non ha questo limite.

---

## ✨ Come tornare in vita

Passato il minuto minimo puoi **tornare in vita da solo** (**deciso da Aruto, 17/11/2026**): un pannello in alto conta i secondi, poi mostra il pulsante **"Return to life"**. Lo premi con un tasto suo, `Home` di partenza, che si cambia nelle opzioni; oppure con un clic, quando il puntatore è visibile. `Invio` serve per la chat e `Spazio` per saltare: nessuno dei due ti riporta in vita. Ti rialzi al punto di spawn del mondo con **10 punti vita**, la stamina e l'aria piene e fame e sete ad almeno 10. Torni senza niente addosso: quello che portavi è rimasto nel corpo (a meno che il mondo abbia la regola "tieni l'inventario"). In un mondo hardcore non si torna in vita.

> 🚧 **Non ancora nel gioco (versione 0.2.0):** il pannello con il suo tasto. Nella 0.2.0, passato il minuto, la schermata di morte prende il puntatore e il fantasma non cammina più.

- Il minuto conta solo mentre sei collegato e il mondo non è in pausa: da solo, con il menu di pausa aperto, il conto si ferma.

Ci sono altri tre modi, senza passare dallo spawn: santuario e guaritore ti rialzano dove sei, la magia di un altro giocatore dove ti ha chiamato. Santuario e guaritore sono pronti e arrivano con una versione dopo la 0.2.0, il chierico verrà più avanti. **Il ritorno allo spawn resta sempre** (**deciso da Aruto, 28/11/2026**): passato il minuto puoi sempre tornare allo spawn, così non resti mai bloccato, e santuari, guaritori e chierici sono un'alternativa più rapida.

| Metodo | Dove | Requisiti | Note |
|--------|------|-----------|------|
| 🏥 **Guaritore NPC** | Feudi, alcune città di gilda | Fantasma blu o grigio, che usa il guaritore | Gratuito. I guaritori **rifiutano** i fantasmi rossi |
| ✝️ **Chierico (giocatore)** | Ovunque | Un giocatore con la spell Resurrection ([Magery](/wiki/skill-magery)) o la resurrezione sacra ([Chivalry](/wiki/skill-chivalry)), tipicamente un [Chierico](/wiki/classe-chierico) | Il modo più veloce sul campo. Il fantasma deve accettare. Se in quel momento sta [sopra il suo corpo](#sopra-il-tuo-corpo) si rialza con le sue cose addosso |
| ⛩️ **Santuario** | Feudi, santuari lungo le strade, alcuni dungeon, [città di gilda](/wiki/citta-di-gilda) che lo costruiscono | Raggiungere il santuario da fantasma e usarlo | Alla tua portata fino a circa 400 blocchi dal corpo (vedi [Lontano dal tuo corpo](#lontano-dal-tuo-corpo)). I fantasmi rossi possono usare solo i **santuari del caos**, rari e mai vicini ai feudi con guardie |

**Una benda non riporta in vita nessuno** (**deciso da Aruto, 27/12/2026**). Chi ha il mondo o il server può permetterlo con la regola `bandages_call_back`, spenta di partenza: allora una benda richiama un morto con qualsiasi skill, ma lui torna **nudo**, anche se sta sopra il suo corpo. La stessa regola vale per gli animali domati (vedi [Veterinary](/wiki/skill-veterinary)).

**Deciso da Aruto (20/12/2026):** a un santuario o a un guaritore chiedi di tornare in vita **usandoli**, con lo stesso tasto con cui usi qualsiasi cosa, senza scrivere nulla. Quando torni in vita con uno di questi modi:
- Hai **10 punti vita, 10 di stamina e 10 di mana**, valori fissi uguali per tutti (**deciso da Aruto, 20/12/2026**).
- Come nel ritorno allo spawn, **fame e sete sono ad almeno 10** e l'**aria è piena**; non hai nessun debito di stamina e la [fatica](/wiki/fame-sete-e-aria#la-fatica) riparte da zero.
- **Nessuna protezione**: i mostri possono attaccarti subito, come i giocatori.
- Sei **nudo**, con solo la veste da fantasma, a meno che la magia ti richiami mentre stai sopra il tuo corpo (vedi sotto).

### Sopra il tuo corpo

> 🚧 **Non ancora nel gioco.** I 30 secondi, i 10 secondi e i 2 blocchi sono valori di partenza.

**Deciso da Aruto (27/12/2026):** chi viene richiamato dalla magia mentre sta sopra il proprio corpo si rialza **dentro** il suo corpo, con le sue cose, "un po' come se non fosse morto".

Quando qualcuno ti richiama leggi il suo nome e se ti rialzerai nel tuo corpo, e hai **30 secondi** per rispondere, ovunque tu sia. Con un no quella persona non può più chiamarti finché non torni in vita; se non rispondi può riprovare dopo 10 secondi.

| Dove sei quando dici sì | Come torni in vita |
|--------------------------|--------------------|
| **Entro 2 blocchi dal tuo corpo**, richiamato da *Resurrection* o dalla preghiera di un chierico | Nel tuo corpo. Ciò che indossavi e tenevi in mano è di nuovo al suo posto, il resto è nello zaino dov'era, con le borse piene |
| Più lontano | **Nudo**, dove ti hanno richiamato. Le tue cose restano nel corpo |
| A un santuario, da un guaritore o allo spawn | **Nudo**, anche se il tuo corpo è lì accanto |

- Hai comunque **10 punti vita, 10 di stamina e 10 di mana**.
- Se dove ti hanno richiamato non c'è posto, o c'è acqua, fuoco o lava, ti rialzi nel posto buono più vicino, **mai dietro un muro** (scelta del team).
- **Ciò che gli altri hanno già preso è loro.** Quello che è ancora nel corpo torna a te, anche se qualcuno lo sta frugando in quel momento.
- Il corpo sparisce. Ciò che non trova posto nello zaino cade ai tuoi piedi.
- Vale anche quando del corpo restano le ossa, e solo per il corpo della tua ultima morte.

> 💡 Torna sopra il tuo corpo **prima** di dire sì. E se sei tu a richiamare un amico, aspetta che ci sia arrivato.

---

## ⚰️ Il corpo e il bottino

| Fase | Tempo dalla morte | Cosa succede |
|------|-------------------|-------------|
| **Corpo fresco** | 0 – 20 minuti | Il corpo contiene tutto. Chiunque può aprirlo e saccheggiarlo (vedi [Full loot](/wiki/full-loot)) |
| **Ossa** | 20 – 30 minuti | Il corpo diventa un mucchio d'ossa; gli oggetti ancora dentro restano nelle ossa |
| **Dispersione** | Dopo 30 minuti | Le ossa scompaiono e gli oggetti rimasti cadono a terra, dove scompaiono dopo 1 ora di mondo aperto come qualsiasi oggetto abbandonato |

- **Dove cade.** Il corpo scende dritto dal punto della morte fino al primo pavimento, attraverso aria, acqua e piante: in acqua si posa sul fondale. Poi **non si sposta** più, qualunque cosa si scavi sotto, e **non si può smembrare** (vedi [Scuoiare e smembrare](/wiki/scuoiare-e-smembrare)).
- **Chi lo apre.** Chiunque sia vivo, anche tu dopo essere tornato in vita, entro 5 blocchi e in linea di vista. Dal corpo si prende e basta: non ci si può mettere niente dentro. Un fantasma non può aprirlo.
- Anche chi muore senza niente lascia un corpo, vuoto.
- Se la magia rialza il morto [sopra il suo corpo](#sopra-il-tuo-corpo), il corpo sparisce con tutto ciò che conteneva ancora: torna a lui.
- I tempi contano solo mentre il mondo è aperto e non in pausa.
- Un pezzo di mondo tiene al massimo 64 corpi (scelta del team): quando ne arriva uno in più, il più vecchio si dissolve prima del tempo e lascia a terra il suo contenuto.
- **Lava.** Se muori nella **lava**, o il corpo cadendo attraverserebbe la lava, tutto ciò che portavi viene distrutto e non resta nessun corpo, qualunque sia la causa della morte (**deciso da Aruto, 17/11/2026**); più avanti faranno eccezione gli oggetti benedetti.
- Più avanti gli oggetti **benedetti** (alcuni oggetti iniziali, oggetti di missione) resteranno sempre con te, in ogni morte, **anche nella lava** (**deciso da Aruto, 20/12/2026**):
  - un oggetto benedetto dentro una borsa normale esce dalla borsa e resta con te, mentre la borsa va nel corpo con il resto del contenuto (**deciso da Aruto, 20/12/2026**);
  - una **borsa benedetta** resta con te con **tutto** ciò che contiene, anche gli oggetti normali (**deciso da Aruto, 21/12/2026**).
- Se il mondo ha la regola **tieni l'inventario** (`keep_inventory`, spenta di partenza), alla morte tieni tutto e non resta nessun corpo, anche nella lava e anche in un mondo hardcore.
- La **banca** e le **case** sono al sicuro: ciò che lasci lì non si perde mai morendo (vedi [Persistenza del mondo](/wiki/persistenza-del-mondo)).

---

## ⚖️ Penalità

| Chi muore | Penalità |
|-----------|----------|
| Personaggio blu o grigio | Nessuna perdita di skill. Perdi ciò che avevi addosso se qualcuno lo saccheggia |
| Personaggio **rosso** con molte uccisioni recenti | Se resuscita mentre ha uccisioni a breve termine attive, perde una parte delle skill e delle statistiche (vedi [Player killer e redenzione](/wiki/player-killer-e-redenzione)) |

La morte fa perdere un po' di **fama** (vedi [Karma e fama](/wiki/karma-e-fama)).

---

## ❓ FAQ

**D: Posso disconnettermi da fantasma?**
R: Sì, ma il tuo corpo continua a decadere mentre sei offline, se il mondo resta aperto. Dipende da quando rientri (**deciso da Aruto, 27/12/2026**; la seconda parte non è ancora nel gioco):
- **entro 30 minuti di mondo aperto dalla morte**, finché il corpo c'è: sei ancora fantasma nello stesso punto, e il minuto da fantasma riprende da dove si era fermato;
- **dopo**, quando il corpo è sparito: sei già **vivo allo spawn del mondo**, con 10 punti vita, e una riga in chat ti dice che il tuo corpo non c'è più. I 30 minuti valgono anche per una morte che non ha lasciato un corpo.

Chi resta collegato vicino al suo corpo non torna in vita da solo, nemmeno quando il corpo sparisce. In un mondo hardcore non si torna mai: resti spettatore. Per ora lo spawn è quello del mondo; uno spawn tutto tuo sarà progettato più avanti.

**D: Il mio pet mi segue se muoio?**
R: No, resta dove si trova e continua a difendere la zona. Un pet morto torna in vita con la magia; con le bende di [Veterinary](/wiki/skill-veterinary) solo se il mondo ha acceso la regola (**deciso da Aruto, 27/12/2026**).

**D: Posso resuscitarmi da solo?**
R: Sì, dopo il minuto da fantasma: torni in vita al punto di spawn del mondo con 10 punti vita, e il tuo corpo resta dove sei morto. In un mondo hardcore no: resti spettatore.

---

*Vedi anche: [Full loot](/wiki/full-loot) | [Player killer e redenzione](/wiki/player-killer-e-redenzione) | [Classe Chierico](/wiki/classe-chierico)*
