---
title: Magery
slug: skill-magery
category: Skill / Magia
visibility: Pubblica
---
# 🔮 Magery (Magia arcana)

*Otto cerchi di potere tra le tue mani*

---

| Proprietà | Valore |
|-----------|--------|
| **Categoria** | Skill di Magia |
| **Skill cap** | 100.0 |
| **Stat primaria** | Intelligenza (INT) |
| **Stat secondaria** | Forza (STR) |
| **Difficoltà di allenamento** | Media-Alta |
| **Skill di classe per** | [Arcanista](/wiki/classe-arcanista), [Necromante](/wiki/classe-necromante), [Sciamano](/wiki/classe-sciamano) |
| **Serve** | Libro degli incantesimi e reagenti, oppure una pergamena |

---

## 📜 Cosa fa

**Magery** è la magia arcana classica: otto **cerchi** di incantesimi, scritti in un libro e lanciati consumando **mana** e **reagenti**. Più è alta, più cerchi puoi lanciare e meno mana spendi per ogni incantesimo.

Un libro degli incantesimi nuovo è **vuoto**: ogni incantesimo ci entra da una **pergamena magica** di Magery, che trascini sul libro e che si consuma. Una pergamena si può anche lanciare una volta, senza libro e senza reagenti. Tutti i dettagli in [Sistema di casting](/wiki/sistema-di-casting#libro-e-pergamene) (**deciso da Aruto, 20/12/2026**).

| Cerchio | Magery richiesta | Esempi | Costo in mana | Potenza |
|---------|------------------|--------|---------------|---------|
| 1 | 0.0 | Magic Arrow, Heal | 4 | Debole |
| 2 | 30.0 | Harm, Protection | 6 | Debole |
| 3 | 40.0 | Fireball, Bless | 9 | Debole |
| 4 | 50.0 | Lightning, Greater Heal | 11 | Medio |
| 5 | 60.0 | Paralyze | Medio | Medio |
| 6 | 70.0 | Energy Bolt, Explosion | 20 | Forte |
| 7 | 80.0 | Flamestrike, Chain Lightning | 40 | Molto forte |
| 8 | 90.0 | Resurrection, Earthquake | 50 | Devastante |

### Nessun incantesimo fallisce

Ogni cerchio dopo il primo chiede un livello di Magery, quello della tabella (**deciso da Aruto, 23/12/2026**; i gradini dopo il secondo cerchio sono una scelta del team). Sotto quel livello l'incantesimo non parte e non costa nulla, nemmeno da una pergamena. Se invece parte, con il mana, i reagenti e un bersaglio valido, riesce sempre: non c'è un tiro di fallimento. Lo fermano solo le [interruzioni](/wiki/sistema-di-casting).

Con un'**armatura** addosso, anche un pezzo solo, non si lancia nulla, né dal libro né da una pergamena (vedi [Niente magia in armatura](/wiki/sistema-di-casting#niente-magia-in-armatura)).

Magery fa due cose: **apre i cerchi** e **abbassa il mana** che un incantesimo costa. Il costo è pieno a 0.0 e scende al 70% a 100.0 (85% a 50.0). Non aggiunge danno né cura, e non rende il lancio più veloce.

- **Danno di un incantesimo** = valore dell'incantesimo + INT/10 di chi lancia, meno l'armatura del bersaglio per quel tipo di danno. Lo stesso per le cure.
- Il bonus del Grand Master (100.0 conta come 120.0) vale solo nelle sfide tra giocatori, non negli incantesimi.

Il lancio degli incantesimi segue il [Sistema di casting](/wiki/sistema-di-casting): prima scegli il bersaglio, poi il personaggio si concentra e puoi muoverti mentre lanci.

## 📖 I primi incantesimi

> 📌 **Nel gioco dalla versione 0.3.0:** i cinquantadue incantesimi della tabella, su 64. **Non ancora:** *Gate Travel*, *Invisibility*, *Reveal*, *Incognito*, *Polymorph*, *Resurrection*, *Telekinesis*, *Magic Lock*, *Unlock*, *Create Food*, *Magic Trap* e *Magic Untrap*. I numeri sono valori di partenza, da bilanciare.

Sono gli incantesimi di Ultima Online come li aveva Cursed Souls (**deciso da Aruto, 24/12/2026**). Quelli che agiscono su qualcuno si possono lanciare su un amico, un nemico, una creatura o te stesso, fino a 10 blocchi. Ogni lancio dal libro consuma uno di ogni reagente. Il mana della tabella è quello a Magery 0.0: a 100.0 ne spendi il 70%. Al danno va tolta l'armatura del bersaglio. *Teleport* ha regole sue (vedi [sotto](#teleport)), i sei segnati **ad area** prendono tutti quelli che sono lì: chi, e quanto lontano, è in [Incantesimi ad area](/wiki/sistema-di-casting#incantesimi-ad-area). I **muri** e i **campi** si lanciano su un punto, fino a 15 blocchi: quanto sono alti e quanto durano è in [Muri e campi](/wiki/sistema-di-casting#muri-e-campi).

| Incantesimo | Cerchio | Mana | Reagenti | Effetto |
|-------------|---------|------|----------|---------|
| **Clumsy** | 1 | 4 | Muschio sanguigno, belladonna | -10 DEX per 2 minuti |
| **Feeblemind** | 1 | 4 | Ginseng, belladonna | -10 INT per 2 minuti |
| **Heal** | 1 | 4 | Aglio, ginseng, seta di ragno | Cura 14 + INT/10 |
| **Magic Arrow** | 1 | 4 | Cenere sulfurea | 12 + INT/10 danni da fuoco, con un proiettile che insegue |
| **Night Sight** | 1 | 4 | Seta di ragno, cenere sulfurea | Vista al buio per 20 minuti |
| **Reactive Armor** | 1 | 4 | Aglio, seta di ragno, cenere sulfurea | +15 di [scudo di energia](/wiki/energy-shield) per 2 minuti |
| **Weaken** | 1 | 4 | Aglio, belladonna | -10 STR per 2 minuti |
| **Agility** | 2 | 6 | Muschio sanguigno, mandragora | +10 DEX per 2 minuti |
| **Cunning** | 2 | 6 | Mandragora, belladonna | +10 INT per 2 minuti |
| **Cure** | 2 | 6 | Aglio, ginseng | Toglie un veleno di livello 1 o 2 |
| **Harm** | 2 | 6 | Belladonna, seta di ragno | 20 + INT/10 danni da freddo, subito: pieno fino a 2 blocchi, metà fino a 4, un quarto oltre |
| **Protection** | 2 | 6 | Aglio, ginseng, cenere sulfurea | Per 60 secondi gli incantesimi non interrompono chi ce l'ha, ma ogni suo lancio dura mezzo secondo in più (vedi [Il ruolo di Protection](/wiki/sistema-di-casting#il-ruolo-di-protection)) |
| **Strength** | 2 | 6 | Mandragora, belladonna | +10 STR per 2 minuti |
| **Bless** | 3 | 9 | Aglio, mandragora | +10 STR, DEX e INT per 2 minuti |
| **Fireball** | 3 | 9 | Perla nera | 22 + INT/10 danni da fuoco, con un proiettile che insegue |
| **Poison** | 3 | 9 | Belladonna | Veleno: 30 danni in 30 secondi |
| **Teleport** | 3 | 9 | Muschio sanguigno, mandragora | Ti porta fino a 11 blocchi, dove guardi quando l'incantesimo parte |
| **Wall of Stone** (muro) | 3 | 9 | Muschio sanguigno, aglio | Un muro di pietra per 10 secondi: non si passa e non si rompe |
| **Arch Cure** (ad area) | 4 | 11 | Aglio, ginseng, mandragora | Toglie ogni veleno, fino al livello 4, a tutti quelli che sono lì. Si lancia in 1,5 secondi |
| **Arch Protection** (ad area) | 4 | 11 | Aglio, ginseng, mandragora, cenere sulfurea | *Protection* per 60 secondi su tutti quelli che sono lì |
| **Curse** | 4 | 11 | Aglio, belladonna, cenere sulfurea | -10 STR, DEX e INT per 2 minuti |
| **Fire Field** (campo) | 4 | 11 | Perla nera, seta di ragno, cenere sulfurea | Fuoco per 30 secondi: 30 danni a chi lo attraversa, anche a te |
| **Greater Heal** | 4 | 11 | Aglio, ginseng, mandragora, seta di ragno | Cura 38 + INT/10 |
| **Lightning** | 4 | 11 | Mandragora, cenere sulfurea | 25 + INT/10 danni da energia, subito |
| **Mana Drain** | 4 | 11 | Perla nera, mandragora, seta di ragno | Toglie 20 di mana |
| **Recall** (su una runa) | 4 | 11 | Perla nera, muschio sanguigno, mandragora | Ti porta nel posto della [runa](/wiki/sistema-di-casting#rune-recall-e-gate-travel) |
| **Blade Spirits** (evocazione) | 5 | 14 | Perla nera, mandragora, belladonna | Un turbine di lame, vedi [Creature evocate](#creature-evocate) |
| **Dispel Field** | 5 | 14 | Perla nera, aglio, seta di ragno, cenere sulfurea | Toglie un muro o un campo intero, di chiunque sia, fino a 12 blocchi |
| **Magic Reflection** | 5 | 14 | Aglio, mandragora, seta di ragno | Per 5 minuti il prossimo incantesimo dannoso torna intero a chi l'ha lanciato, una volta |
| **Mind Blast** | 5 | 14 | Perla nera, mandragora, belladonna, cenere sulfurea | 34 + INT/10 danni da freddo, un secondo dopo |
| **Paralyze** | 5 | 14 | Aglio, mandragora, seta di ragno | Ferma per 4 secondi; il primo danno libera |
| **Poison Field** (campo) | 5 | 14 | Perla nera, belladonna, seta di ragno | Per 30 secondi 6 danni a chi passa, 3 a chi è già avvelenato, e un veleno da 30 in 30 secondi |
| **Summon Creature** (evocazione) | 5 | 14 | Muschio sanguigno, mandragora, seta di ragno | Un animale della terra dove lo lanci, vedi [Creature evocate](#creature-evocate) |
| **Dispel** | 6 | 20 | Aglio, mandragora, cenere sulfurea | Toglie gli incantesimi da un corpo, vedi [sotto](#dispel-mana-drain-e-paralyze) |
| **Energy Bolt** | 6 | 20 | Perla nera, belladonna | 43 + INT/10 danni da energia, con un proiettile che insegue |
| **Explosion** | 6 | 20 | Muschio sanguigno, mandragora | 43 + INT/10 danni da fuoco, tre secondi dopo |
| **Mark** (su una runa) | 6 | 20 | Perla nera, muschio sanguigno, mandragora | Scrive sulla runa il posto dove sei |
| **Mass Curse** (ad area) | 6 | 20 | Aglio, mandragora, belladonna, cenere sulfurea | -10 STR, DEX e INT per 2 minuti |
| **Paralyze Field** (campo) | 6 | 20 | Perla nera, ginseng, seta di ragno | Per 30 secondi ferma chi passa per 3 secondi, una volta per lancio |
| **Chain Lightning** (ad area) | 7 | 40 | Perla nera, muschio sanguigno, mandragora, cenere sulfurea | 35 + INT/10 danni da energia a ognuno, subito |
| **Energy Field** (muro) | 7 | 40 | Perla nera, mandragora, seta di ragno, cenere sulfurea | Un muro di energia per 30 secondi: non si passa, ma frecce, colpi e incantesimi sì |
| **Flamestrike** | 7 | 40 | Seta di ragno, cenere sulfurea | 51 + INT/10 danni da fuoco, subito |
| **Mana Vampire** | 7 | 40 | Perla nera, muschio sanguigno, mandragora, seta di ragno | Toglie 25 di mana e li dà a te |
| **Mass Dispel** (ad area) | 7 | 40 | Perla nera, aglio, mandragora, cenere sulfurea | *Dispel* su tutti entro 8 blocchi dal punto, tranne te |
| **Meteor Swarm** (ad area) | 7 | 40 | Muschio sanguigno, mandragora, seta di ragno, cenere sulfurea | 40 + INT/10 danni da fuoco a ognuno, un secondo e mezzo dopo |
| **Earthquake** (ad area) | 8 | 50 | Muschio sanguigno, ginseng, mandragora, cenere sulfurea | 45 + INT/10 danni fisici a ognuno intorno a te. Non rompe blocchi |
| **Energy Vortex** (evocazione) | 8 | 50 | Perla nera, muschio sanguigno, mandragora, belladonna | Una colonna di energia, vedi [Creature evocate](#creature-evocate) |
| **Summon Air Elemental**, **Earth Elemental**, **Water Elemental** (evocazione) | 8 | 50 | Muschio sanguigno, mandragora, seta di ragno | Un elementale, vedi [Creature evocate](#creature-evocate) |
| **Summon Fire Elemental**, **Summon Daemon** (evocazione) | 8 | 50 | Muschio sanguigno, mandragora, seta di ragno, cenere sulfurea | Un elementale o un demone, vedi [Creature evocate](#creature-evocate) |

Dove si trovano i reagenti: [Reagenti nel mondo](/wiki/blocchi#reagenti-nel-mondo). Come si lanciano, tasto per tasto: [Sistema di casting](/wiki/sistema-di-casting#come-funziona).

### Creature evocate

Le lanci su un punto. Hai **3 posti** in tutto per le creature evocate, e ognuna ne occupa da 1 a 3.

| Incantesimo | Vita | Posti | Resta | Ti obbedisce |
|-------------|------|-------|-------|--------------|
| **Blade Spirits** | 80 | 1 | 2 minuti | No: colpisce chi è più vicino, anche te |
| **Summon Creature** | Quella dell'animale | 1 | 6 minuti | Sì |
| **Energy Vortex** | 90 | 2 | 90 secondi | No: colpisce chi è più vicino, anche te |
| **Air Elemental** | 150 | 2 | 6 minuti | Sì |
| **Fire Elemental** | 160 | 2 | 6 minuti | Sì |
| **Water Elemental** | 165 | 2 | 6 minuti | Sì |
| **Earth Elemental** | 180 | 2 | 6 minuti | Sì |
| **Daemon** | 200 | 3 | 6 minuti | Sì |

- **Chi ti obbedisce** ti segue e combatte chi combatti tu. 🚧 **Non ancora nel gioco:** gli ordini.
- ***Summon Creature*** chiama un cinghiale nelle pianure, un puma in montagna, nella giungla e nelle terre aride, un ratto gigante sottoterra, un lupo altrove.
- *Blade Spirits* si lancia in 6 secondi, *Summon Creature* in 10.
- I numeri sono valori di partenza.

### Dove trovi le prime pergamene

Nessun mercante vende ancora pergamene, e per scriverne una devi già avere l'incantesimo nel tuo libro: le prime si trovano nelle **casse delle strutture** (vedi [Strutture](/wiki/strutture)). Una cassa si riempie una volta sola, quando qualcuno la apre per la prima volta, e ogni tipo di cassa ha sempre la stessa lista. È così dalla versione 0.3.0.

| Dove | Pergamene | Libro vuoto |
|------|-----------|-------------|
| **Miniera abbandonata** | Magic Arrow, Weaken, Night Sight; Clumsy nella [cassa in fondo](/wiki/strutture#la-cassa-migliore-sta-in-fondo) | Sì |
| **Capanna della strega** | Clumsy, Feeblemind, Weaken, Cunning, Cure | Sì |
| **Accampamento orchesco** | Heal, Magic Arrow, Harm, Strength | — |
| **Accampamento di briganti** | Night Sight, Agility, Cure, Harm | — |
| **Tana dei troll** | Clumsy, Reactive Armor, Agility, Protection, Strength | — |
| **Tumulo funerario** | Feeblemind, Heal, Reactive Armor, Cunning, Harm, Protection | — |
| **Abbazia in rovina** | Bless, Greater Heal, Recall | Sì |
| **Covo dei ragni** | Fireball, Poison | — |
| **Cripta** | Bless, Poison, Teleport, Wall of Stone, Arch Cure, Arch Protection, Curse, Fire Field | — |
| **Cerchio di pietre** | Teleport, Arch Cure, Arch Protection, Greater Heal, Lightning, Recall, Blade Spirits, Summon Creature | — |
| **Campo di battaglia antico** | Fireball, Wall of Stone, Curse, Lightning, Fire Field, Mana Drain, Magic Reflection, Mind Blast, Paralyze | — |
| **Torre del mago** | Mana Drain, Magic Reflection, Mind Blast, Paralyze, Blade Spirits, Summon Creature, Dispel Field, Poison Field, Energy Bolt, Explosion, Mass Curse, Paralyze Field, Mark, Dispel, e 3 rune vuote | — |
| **Roccaforte antica**, nelle biblioteche | Dispel Field, Poison Field, Energy Bolt, Explosion, Mass Curse, Paralyze Field, Mark, Dispel, Flamestrike, Mana Vampire, Chain Lightning, Meteor Swarm, Energy Field, Mass Dispel | — |
| **Torre del lich** | Flamestrike, Mana Vampire, Chain Lightning, Meteor Swarm, Energy Field, Mass Dispel, Earthquake, Energy Vortex, i quattro elementali, Summon Daemon | — |
| **Rocca dei nani in rovina** | Earthquake | — |
| **Fortezza di ghiaccio** | Energy Vortex, i quattro elementali | — |
| **Tempio dei demoni**, nell'ultima stanza | Summon Daemon | — |

### Teleport

È la risposta del mago all'arciere (**deciso da Aruto, 25/12/2026**): per fuggire, o per arrivargli davanti. Costa 9 mana (7 a Magery 40.0, 6 a 100.0) e si lancia in un secondo e mezzo, anche camminando o correndo.

| Come lo lanci | Dove arrivi |
|---------------|-------------|
| Senza nessuno nel mirino | **Dove guardi**: sul blocco che guardi se c'è posto, altrimenti a terra sotto il punto in cui finisce il tuo sguardo, fino a 11 blocchi |
| Su qualcuno | **Davanti a lui**, dove si trova quando l'incantesimo parte. Se intanto si è allontanato, lo segui fin dove l'incantesimo arriva |
| Su te stesso (`G`) | Resti dove sei. Se stavi cadendo, la caduta ricomincia da lì |

- **Conta il momento in cui l'incantesimo parte**, non quello del clic: mentre ti concentri puoi girarti e scegliere ancora. Un segno a terra ti mostra dove arriveresti.
- **Passa tra le sbarre**: inferriate, recinzioni e la saracinesca di un castello non lo fermano; vetri, muri, foglie, tetti e porte chiuse sì (**deciso da Aruto, 25/12/2026**).
- Non arrivi mai dentro un blocco o dentro qualcuno. Se lì non c'è posto ti fermi prima.
- Se sotto non c'è terra entro 11 blocchi arrivi **in aria e cadi**; se guardi la lava, arrivi nella lava. Il segno te lo mostra prima, ma la scelta è tua.
- Una caduta finisce: chi parte prima di toccare terra non si fa male. Il fuoco e il veleno che hai addosso restano.
- **Chi porta tanto peso da non poter camminare non si teletrasporta** (**deciso da Aruto, 25/12/2026**). Nessuno viene con te, nemmeno i tuoi servitori.
- **Una freccia già in volo ti manca, un incantesimo già partito no**: ti trova anche nel posto nuovo.

### Dispel, Mana Drain e Paralyze

**Dispel toglie da un corpo tutto quello che ci hanno messo gli incantesimi, buono e cattivo** (**deciso da Aruto, 26/12/2026**): benedizioni e maledizioni, protezioni, una paralisi, anche un veleno lanciato con un incantesimo.

- **Annulla solo le magie.** Restano l'effetto di una pozione e il veleno di un morso o di una lama: contro quelli c'è la cura.
- **Non ridà il mana** che un *Mana Drain* ha tolto.
- **Contro una creatura evocata** toglie anche **80 punti vita**: una piccola sparisce subito, un demone al terzo Dispel.
- **Contro un muro o un campo** fatto da un incantesimo apre un varco: toglie **due blocchi**, quello che guardi e quello sotto. Se guardi il più basso, toglie quello e quello sopra. *Dispel Field* toglie invece il muro intero.

**Mana Drain** toglie mana e basta (**deciso da Aruto, 26/12/2026**). Non c'è una pausa prima che te ne lancino un altro: chi resta a secco fugge, o combatte senza magia. Chi ha *Magic Reflection* lo rimanda a chi l'ha lanciato, e così un Dispel.

**Paralyze** ferma chi colpisce per **4 secondi** al massimo, e il primo danno lo libera. Che cosa può fare intanto è in [Chi è paralizzato](/wiki/sistema-di-casting#chi-e-paralizzato).

### Resurrection

> 🚧 **Non ancora nel gioco.**

Riporta in vita un giocatore morto, dopo il suo minuto da fantasma: lui legge chi lo chiama e deve accettare. **Se in quel momento sta sopra il suo corpo si rialza con le sue cose addosso**, altrove torna nudo (**deciso da Aruto, 27/12/2026**). Conviene quindi lanciarla quando è tornato lì. Tutte le regole sono in [Sopra il tuo corpo](/wiki/morte-e-fantasmi#sopra-il-tuo-corpo).

## 🧱 Nel mondo a voxel

Nel mondo a voxel la magia rispetta il terreno: ogni incantesimo mirato richiede **linea di vista** sul bersaglio, e i blocchi solidi la interrompono. Alcuni incantesimi interagiscono con il mondo:
- **Teleport** ti porta dove guardi, mai dentro un blocco (vedi [Teleport](#teleport)).
- **Recall** ti porta **esattamente** nel posto che hai segnato sulla runa, e **Gate Travel** aprirà un varco attraverso cui si vede l'altro posto e si cammina (non ancora nel gioco). Se quel posto è occupato falliscono tutti e due. Le regole sono in [Rune, Recall e Gate Travel](/wiki/sistema-di-casting#rune-recall-e-gate-travel).
- I **campi** (Wall of Stone, Fire Field, Poison Field, Energy Field) si appoggiano al terreno e sono perfetti per chiudere un corridoio scavato. Li lanci sul punto che guardi, su di te o sul bersaglio (vedi [Muri, campi e aree](/wiki/sistema-di-casting#muri-campi-e-aree)).
- **Earthquake** scuote l'area attorno al mago e colpisce tutti tranne lui, amici compresi, ma **non rompe nessun blocco**.
- **Night Sight** è preziosissimo nelle [grotte e nel sottosuolo](/wiki/grotte-e-sottosuolo), dove la luce del sole non arriva.

I reagenti si raccolgono nei biomi (vedi [Biomi](/wiki/biomi)) o si comprano dai mercanti.

## 📈 Come sale

Magery sale **usandola**, fino a un massimo di **100.0**. Tutto quello che finisci insegna, e insegna quanto il lavoro che ti è costato; solo ciò che ha piazzato un giocatore non insegna nulla (**deciso da Aruto, 23/12/2026**). Non ci sono attese tra un guadagno e l'altro né limiti per chi si allena sempre nello stesso posto: da 0.0 a 100.0 servono circa **40 ore** di lavoro, pause escluse. La skill deve essere impostata su **Su** (freccia in alto). Di base la somma delle skill non ha un cap; sui server che lo accendono, una volta al cap una skill sale solo se ne scende un'altra impostata su **Giù**. Regole generali nella [panoramica delle skill](/wiki/skill).

**Aiutare un animale insegna quanto aiutare un amico** (**deciso da Aruto, 25/12/2026**): un mago da solo può allenarsi anche su una mucca.

| Livello | Come allenarla |
|---------|----------------|
| **0-30** | Lezioni da un mago NPC, poi incantesimi del 1° cerchio. |
| **30-50** | Incantesimi del 2° cerchio e, da 40.0, del 3° (ad esempio Harm, Fireball). |
| **50-70** | Incantesimi del 4° cerchio e, da 60.0, del 5° (ad esempio Lightning, Greater Heal). |
| **70-90** | Incantesimi del 6° cerchio e, da 80.0, del 7°, come Flamestrike. |
| **90-100** | Incantesimi dell'8° cerchio, come gli elementali o Earthquake. |

> ⚠️ È una **skill di classe**: oltre 60.0 e 80.0 sale solo se anche le altre due skill della classe hanno raggiunto la stessa soglia (sistema a tier, vedi [Skill](/wiki/skill)).

## 💪 Statistiche collegate

Il lavoro fatto con Magery allena anche due statistiche, tre parti per **Intelligenza (INT)** e una per **Forza (STR)**: la prima sale di 1 circa ogni 200 secondi di lavoro, la seconda circa ogni 10 minuti, sempre entro i cap della tua razza (vedi [Statistiche](/wiki/statistiche)).

- **INT**: più mana (Mana = INT) e una rigenerazione del mana migliore.
- **STR**: più punti vita (HP = 70 + STR/2), più peso trasportabile e più danno in mischia.

## 🤝 Skill sinergiche

| Skill | Perché |
|-------|--------|
| [Evaluating Intelligence](/wiki/skill-evaluating-intelligence) | Skill di studio degli incantesimi; non aggiunge danno |
| [Meditation](/wiki/skill-meditation) | Recuperi il mana più in fretta |
| [Resisting Spells](/wiki/skill-resisting-spells) | Resisti agli incantesimi nemici |
| [Inscription](/wiki/skill-inscription) | Scrivi le pergamene che riempiono il libro o si lanciano senza libro (non aggiunge danno né durata agli incantesimi) |
| [Wrestling](/wiki/skill-wrestling) | Difesa in mischia senza armi |

## 🎭 Classi che la usano

- [Arcanista](/wiki/classe-arcanista): **skill di classe**, insieme a [Evaluating Intelligence](/wiki/skill-evaluating-intelligence) e [Meditation](/wiki/skill-meditation).
- [Necromante](/wiki/classe-necromante): **skill di classe**, insieme a [Necromancy](/wiki/skill-necromancy) e [Spirit Speak](/wiki/skill-spirit-speak).
- [Sciamano](/wiki/classe-sciamano): **skill di classe**, insieme a [Spirit Speak](/wiki/skill-spirit-speak) e [Animal Taming](/wiki/skill-animal-taming).

## 💡 Consigli

- L'[Elfo Oscuro](/wiki/razza-elfo-oscuro) (INT cap 160, Faster Casting +2) e il [Demone](/wiki/razza-demone) (INT cap 140) sono le razze ideali per la magia.
- Tieni sempre una scorta di reagenti: senza reagenti il libro non serve a nulla. Qualche pergamena di emergenza (Recall, Greater Heal) si lancia anche senza.

---

*Vedi anche: [Skill](/wiki/skill) | [Statistiche](/wiki/statistiche) | [Classi](/wiki/classi)*
