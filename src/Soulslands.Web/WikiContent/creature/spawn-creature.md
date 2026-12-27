---
title: Spawn delle creature
slug: spawn-creature
category: Creature
visibility: Pubblica
---
# 🌱 Spawn delle creature

*Dove, quando e quante creature compaiono nel mondo*

---

## 📋 Indice

- [Panoramica](#panoramica)
- [Popolazione iniziale e spawn continuo](#popolazione-iniziale-e-spawn-continuo)
- [Bioma e profondità](#bioma-e-profondita)
- [Luce](#luce)
- [Giorno e notte](#giorno-e-notte)
- [Gli stessi ovunque](#gli-stessi-ovunque)
- [Limiti di densità](#limiti-di-densita)
- [Spawn rari e boss](#spawn-rari-e-boss)
- [Zone senza spawn](#zone-senza-spawn)
- [Consigli](#consigli)

---

## 📜 Panoramica

In Ultima Online i mostri comparivano da "spawner" piazzati a mano su una mappa fissa. In Soulslands il mondo è generato man mano che lo si esplora, quindi le creature seguono **regole di spawn** come in Minecraft: il server decide cosa far comparire in base a [bioma](/wiki/biomi), profondità, luce, ora del giorno, luogo e notte, rispettando un limite di creature per chunk.

**Gli animali seguono una regola diversa dai mostri** (**deciso da Aruto, 24/12/2026**): **l'ora non fa mai comparire né sparire un animale**. Un animale che esiste resta, di giorno e di notte; l'ora cambia solo **quello che fa**, per esempio se riposa o caccia. Animali nuovi arrivano soltanto al posto di quelli morti.

> 🚧 **Nel gioco oggi (versione 0.2.0)** ci sono i primi **19 animali**, che nascono insieme al terreno: orso nero, orso bruno, cinghiale, toro, mucca, gallina, puma, ratto gigante, capra, cervo, cerva, lupo grigio, lupo dei boschi, cavallo, lepre, coniglio, lama, maiale e pecora. Per ora sono scatole colorate, e quando muoiono non lasciano né carne né pelli. Pronti per la versione successiva: uccelli e corvi, un lupo solo con cinque mantelli al posto di due, carne, pelli, corna e piume dagli animali morti, gli animali che si difendono se non possono fuggire, quelli schivi e la paura del fuoco. **Non ancora:** i mostri, gli altri animali, le abitudini degli animali secondo l'ora e gli animali nuovi al posto di quelli morti.

> 📌 I numeri di spawn di questa pagina sono nostre stime e possono cambiare con il bilanciamento. Il caso decide solo quando e dove compare una creatura, mai cosa porta con sé: il bottino è fisso per creatura ([Regole deterministiche](/wiki/regole-deterministiche)).

---

## 🌍 Popolazione iniziale e spawn continuo

| Momento | Cosa succede |
|---------|-------------|
| **Generazione del chunk** | Quando un chunk viene generato per la prima volta riceve una popolazione iniziale di **animali** adatti al bioma (branchi di cervi, mandrie di cavalli, greggi) e gli **abitanti delle strutture** (orchi nelle fortezze, non-morti nelle cripte, boss nei dungeon). |
| **Spawn continuo dei mostri** | Ogni pochi secondi il server prova a far comparire nuovi mostri nei chunk vicini ai giocatori (tra **24 e 96 blocchi** di distanza), mai sotto gli occhi di un giocatore. |
| **Animali nuovi** | Prendono solo il posto di quelli **morti**, poco alla volta e mai sotto gli occhi di un giocatore, a qualsiasi ora. Più avanti ci penserà la riproduzione. |
| **Scomparsa** | Le creature ostili comuni scompaiono, per lasciare spazio a nuovi spawn, quando per alcuni minuti tutti i giocatori sono lontani (oltre 128 blocchi), e anche vicino a un giocatore quando per 5 minuti nessuno si avvicina a meno di 24 blocchi; mai sotto gli occhi di qualcuno, né mentre combattono o appena ferite. Gli animali, selvatici o domati, le creature con nome, i boss e gli abitanti delle strutture non scompaiono mai. |

**Il mantello viene da dove nasce** la creatura e non cambia più: il lupo della tundra è bianco, quello della foresta profonda è nero (non ancora nella versione 0.2.0, vedi [Animali](/wiki/animali#una-specie-molti-aspetti)).

---

## 🗺️ Bioma e profondità

Ogni bioma ha la sua **tabella di spawn**: le creature possibili e il loro peso. In superficie conta il bioma; sottoterra conta soprattutto lo **strato di profondità** (vedi [Grotte e sottosuolo](/wiki/grotte-e-sottosuolo)). Le creature di ogni bioma, divise tra giorno e notte, sono riassunte in [Creature per bioma](/wiki/creature-per-bioma).

| Strato | Livello delle creature | Esempi |
|--------|------------------------|--------|
| Superficie | ⭐ – ⭐⭐⭐ secondo il bioma | Animali, orchi, scheletri, lizardman |
| Sottosuolo superficiale | ⭐ – ⭐⭐ | Ratti giganti, melme, scheletri, zombie |
| Strato medio | ⭐⭐ – ⭐⭐⭐ | Ragni giganti, gazer, troll, elementali dei minerali |
| Sottosuolo profondo | ⭐⭐⭐ – ⭐⭐⭐⭐ | Ogre lord, lich, gargoyle selvaggi, lava lizard |
| Abisso | ⭐⭐⭐⭐ – ⭐⭐⭐⭐⭐ | Daemon, elder gazer, Lich Lord, dread spider |
| Cuore del mondo | ⭐⭐⭐⭐⭐ | Balron, Ancient Wyrm, Shadow Wyrm |
| Oceani | ⭐ – ⭐⭐⭐⭐⭐ secondo la profondità dell'acqua | Delfini, serpenti marini, kraken (vedi [Oceani](/wiki/oceani)) |

Il bioma in superficie influenza anche il sottosuolo: sotto le [terre vulcaniche](/wiki/bioma-terre-vulcaniche) compaiono più creature di fuoco, sotto la [tundra](/wiki/bioma-tundra) più creature di ghiaccio, sotto le [Terre dei Morti](/wiki/bioma-terre-dei-morti) più non-morti.

---

## 💡 Luce

La luce è la regola più importante, come in Minecraft.

| Livello di luce del blocco | Spawn ostili | Animali nuovi in superficie |
|---------------------------|--------------|------------------|
| **0 – 4** (buio) | Sì, pieni | No |
| **5 – 7** (penombra) | Sì, ridotti | Rari |
| **8 – 15** (illuminato) | **No** | Sì, se il blocco è erba o terreno naturale |

- Per gli **animali in superficie** conta la luce che il posto ha **a mezzogiorno**, cioè quanto è aperto, non quella del momento: l'ora non c'entra. Quelli delle grotte, come i ratti giganti, vengono dal buio come i mostri.
- Una **torcia** illumina un raggio di circa 7 blocchi; lanterne e fuochi di più.
- Illuminare bene casa, miniera e accampamento impedisce che i mostri compaiano dentro.
- Le creature che compaiono altrove **possono comunque camminare** nelle zone illuminate.
- Nelle [Lande d'Ombra](/wiki/bioma-lande-d-ombra) la luce del sole non conta: solo la luce artificiale blocca gli spawn, e la pietra d'ombra ne riduce il raggio.

---

## 🌗 Giorno e notte

| Fase | Superficie | Sottosuolo |
|------|-----------|-----------|
| ☀️ Giorno | Pochi mostri; i non-morti esposti al sole si indeboliscono | Invariato |
| 🌑 Notte | Spawn ostili **×2**, compaiono non-morti, mongbat, wraith, nightmare | Invariato |
| 🌑 Luna nuova | Come la notte, più la possibilità di spawn rari (vedi sotto) | Invariato |
| 🌫️ Nebbia o temporale | Spawn ostili come al crepuscolo anche di giorno | Invariato |

La tabella riguarda i mostri: gli animali sono gli stessi a ogni ora, e cambia solo quello che fanno.

Di giorno i mostri compaiono solo dove il suolo è davvero buio, a luce 7 o meno: per esempio in una grotta o sotto un tetto. Le chiome degli alberi, anche quelle fitte della [foresta profonda](/wiki/bioma-foresta-profonda), fanno ombra ma non abbastanza: lì a mezzogiorno il suolo ha luce da 9 a 13 (misurato da noi; **deciso da Aruto, 02/12/2026:** la foresta profonda resta così, solo più in ombra).

---

## 🧭 Gli stessi ovunque

Il pericolo e il bottino **non crescono** con la distanza dai feudi né dal centro del mondo (**deciso da Aruto, 02/11/2026**; vedi [ADR-0033](https://github.com/Soulslands/soulslands-game/blob/main/docs/adr/0033-walled-settlements-gate-roads.md)). In ogni punto del mondo le creature dipendono da tre cose:

| Cosa conta | Effetto |
|------------|---------|
| **Bioma** | La tabella di creature del bioma (vedi [Creature per bioma](/wiki/creature-per-bioma)) |
| **Luogo** | Dungeon, rovine e strutture hanno le loro creature e i loro boss; sottoterra conta la profondità (vedi [Bioma e profondità](#bioma-e-profondita)) |
| **Notte** | Gli spawn ostili in superficie raddoppiano (vedi [Giorno e notte](#giorno-e-notte)) |
| **Dentro la zona di guardia di un feudo** | **Nessuno spawn ostile** |

Le [città di gilda](/wiki/citta-di-gilda) riducono gli spawn ostili dentro il loro territorio, ma non li azzerano a meno di avere guardie (vedi [Guardie cittadine](/wiki/guardie-cittadine)).

---

## 📊 Limiti di densità

Per evitare che il mondo si riempia di mostri (o che un gruppo di giocatori li "accumuli"), ogni chunk ha un **limite di popolazione**.

| Categoria | Limite per chunk (16×16) | Limite per giocatore nell'area |
|-----------|-------------------------|--------------------------------|
| Mostri ostili | 6 | 40 |
| Animali | 8 | 20 |
| Creature acquatiche | 6 | 15 |
| Creature volanti | 3 | 10 |

- Se un chunk è pieno, il server prova altrove.
- Più giocatori nella stessa zona **non** moltiplicano all'infinito i mostri: il limite per area cresce in modo ridotto.
- Le creature domate, i pet e gli animali nelle stalle non contano nel limite.

---

## 👑 Spawn rari e boss

| Tipo | Come compare | Esempi |
|------|-------------|--------|
| **Variante rara** | Alcuni spawn sono una versione più forte con un nome proprio, più rara da trovare; ha un bottino fisso migliore, che lascia sempre | "Grak lo Sfregiato", orc lord con armi magiche |
| **Boss di dungeon** | Generato con il dungeon nella sua sala finale. Dopo l'uccisione torna dopo **2–6 ore reali** | Orc Lord, Lich Lord, Regina dei Solen, Balron |
| **Spawn di luna nuova** | Nelle notti di luna nuova, nei biomi corrotti | Ancient Lich, Skeletal Dragon |
| **Leggendari** | Nel Cuore del mondo e nei luoghi più rari (nidi, fosse oceaniche), rarissimi; un solo esemplare per regione | Ancient Wyrm, Drago antico, Leviatano, Fenice |
| **Elementali dei minerali** | Possono comparire quando si scava una vena del loro minerale | Elementale di Valorite |
| **Invasioni** | Eventi in cui un'orda attacca un feudo o una città di gilda | Orde di orchi, non-morti, demoni |

Un boss ucciso lascia il corpo con il bottino: i **diritti di loot** vanno prima a chi ha fatto più danno, poi il corpo diventa libero per tutti (vedi [Full loot](/wiki/full-loot)).

---

## 🚫 Zone senza spawn

- In un mondo a difficoltà **pacifica**, per i mostri: non ce n'è nessuno (vedi [Fame, sete e aria](/wiki/fame-sete-e-aria#difficolta-e-regole-del-mondo)).
- Dentro le zone di guardia dei feudi.
- Dentro le case e le costruzioni chiuse e illuminate dei giocatori.
- Sui blocchi non naturali illuminati (strade, pavimenti) per gli animali.
- Nei santuari di resurrezione.

---

## 💡 Consigli

- Prima di fare logout fuori città, illumina la zona e chiuditi: vedi [Persistenza del mondo](/wiki/persistenza-del-mondo).
- Per cacciare una creatura specifica, scegli il bioma e lo strato giusti e spegni le torce.
- I [Ranger](/wiki/classe-ranger) e gli [Esploratori](/wiki/classe-esploratore) con [Tracking](/wiki/skill-tracking) trovano le creature rare prima degli altri.

---

*Vedi anche: [Mostri](/wiki/mostri) | [Animali](/wiki/animali) | [Il Mondo](/wiki/mondo)*
