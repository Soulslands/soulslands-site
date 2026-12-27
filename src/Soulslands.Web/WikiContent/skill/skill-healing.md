---
title: Healing
slug: skill-healing
category: Skill / Combattimento
visibility: Pubblica
---
# 🩹 Healing (Guarigione)

*Una benda al momento giusto vale più di cento spade*

---

| Proprietà | Valore |
|-----------|--------|
| **Categoria** | Skill di Combattimento |
| **Skill cap** | 100.0 |
| **Stat primaria** | Destrezza (DEX) |
| **Stat secondaria** | Intelligenza (INT) |
| **Difficoltà di allenamento** | Media |
| **Skill di classe per** | [Chierico](/wiki/classe-chierico) |
| **Serve** | Bende pulite |

---

## 📜 Cosa fa

**Healing** è l'arte di curare con le **bende**. Applicare una benda richiede qualche secondo (meno se hai Healing e [Anatomy](/wiki/skill-anatomy) alte); al termine il paziente recupera punti vita.

- Le bende possono curare il **veleno**: lo può fare chiunque, da skill 0.0. Le skill non sbloccano nulla, rendono solo più veloce l'azione: con [Healing](/wiki/skill-healing) e [Anatomy](/wiki/skill-anatomy) alte la benda si applica in meno tempo.
- **Una benda non riporta in vita nessuno** (**deciso da Aruto, 27/12/2026**): per un fantasma servono la magia, un santuario o un guaritore (vedi [Come tornare in vita](/wiki/morte-e-fantasmi#come-tornare-in-vita)). Chi ha il mondo o il server può permetterlo con la regola `bandages_call_back`, spenta di partenza e non ancora nel gioco: allora basta una benda con qualsiasi skill, e chi torna è nudo, anche sopra il suo corpo.
- Le bende funzionano anche quando la magia di cura è bloccata (ad esempio sotto effetti che impediscono le cure magiche).
- Se tu o il paziente venite colpiti mentre bendi, la benda cura di meno: in combattimento conta il tempismo.

Le bende si tagliano dalla stoffa con le forbici, **2 per ogni stoffa** (vedi [Tailoring](/wiki/skill-tailoring)). Una benda usata diventa sporca, e lavandone **2 sporche ne torna 1 pulita** (**deciso da Aruto, 27/12/2026**).

### Come si usa una benda

| Cosa vuoi fare | Come |
|----------------|------|
| **Curare te stesso** | Uno **slot rapido** con le bende, o un **doppio clic** sulle bende nello zaino: la benda va sempre su di te, chiunque tu stia mirando |
| **Curare un amico** | Scegli le bende sulla barra rapida, miralo e premi il **tasto d'uso** (tasto destro). Prima del clic un segno verde agli angoli ti dice che è lui |
| **Curare te stesso con le bende scelte** | Il tasto d'uso senza nessuno sotto il mirino, oppure tenendo premuto `G` |
| **Lavare le bende sporche** | Sceglile e usale mirando l'acqua di un fiume, di un lago o del mare |

- Una **barra** sotto il mirino si riempie finché la benda ha finito. Tutti vedono chi cura chi: una striscia di lino va dall'uno all'altro.
- Se l'amico è troppo lontano non succede niente, e il gioco te lo dice. Una porta dietro di lui resta chiusa.
- Un animale sotto il mirino non conta: la benda va su di te.

### I numeri di una benda

> 🚧 **Non ancora nel gioco (versione 0.2.0):** le bende sono pronte e arrivano con la versione successiva. I numeri sono valori di partenza; le 2 bende per stoffa e il lavaggio a metà li ha decisi Aruto.

| Voce | Valore |
|------|--------|
| **Tempo su di te** | 10 secondi; 5 con Healing e Anatomy a 100.0 |
| **Tempo su un altro** | 5 secondi; 2,5 con tutte e due a 100.0 |
| **Quanto cura** | 30 punti vita, con qualsiasi skill |
| **Veleno** | Toglie un veleno di livello 1 o 2, al posto di curare |
| **Distanza** | 2 blocchi, e bisogna vedersi |
| **Colpi** | Ognuno, su di te o sul paziente, toglie un quarto di quello che resta da curare: 30, poi 22, 16, 12, 9. Un colpo fermato del tutto dalla parata non conta |

- **Non occupa le mani**: intanto cammini, colpisci, tiri, rotoli e pari.
- Una benda alla volta per chi cura e una per chi è curato; la tua prende il posto di quella di un altro.
- La benda si consuma quando comincia. Alla fine torna **sporca**.
- **Lavare**: un uso sull'acqua, dolce o di mare, lava la pila e ti rende **la metà** delle bende, pulite. Se sono dispari una resta sporca; una sola non si può lavare. Due piante di cotone fanno una stoffa, quindi due bende, che lavate curano tre volte in tutto.

## 🧱 Nel mondo a voxel

Nel mondo a voxel ogni fonte d'acqua (fiumi, laghi, pozzi, secchi pieni) serve a **lavare le bende** sporche: ogni due ne torna una pulita. Bendare richiede di essere vicini al paziente: dietro un riparo di blocchi puoi curarti al sicuro dalle frecce.

## 📈 Come sale

Healing sale **usandola**, fino a un massimo di **100.0**. Tutto quello che finisci insegna, e insegna quanto il lavoro che ti è costato; solo ciò che ha piazzato un giocatore non insegna nulla (**deciso da Aruto, 23/12/2026**). Non ci sono attese tra un guadagno e l'altro né limiti per chi si allena sempre nello stesso posto: da 0.0 a 100.0 servono circa **40 ore** di lavoro, pause escluse. La skill deve essere impostata su **Su** (freccia in alto). Di base la somma delle skill non ha un cap; sui server che lo accendono, una volta al cap una skill sale solo se ne scende un'altra impostata su **Giù**. Regole generali nella [panoramica delle skill](/wiki/skill).

| Livello | Come allenarla |
|---------|----------------|
| **0-30** | Curati dopo piccoli combattimenti o compra lezioni da un guaritore NPC. |
| **30-60** | Cura te stesso e i compagni durante la caccia. |
| **60-90** | Cura veleni e ferite in combattimenti impegnativi. |
| **90-100** | Supporta un gruppo in grotte profonde. |

> ⚠️ È una **skill di classe**: oltre 60.0 e 80.0 sale solo se anche le altre due skill della classe hanno raggiunto la stessa soglia (sistema a tier, vedi [Skill](/wiki/skill)).

## 💪 Statistiche collegate

Il lavoro fatto con Healing allena anche due statistiche, tre parti per **Destrezza (DEX)** e una per **Intelligenza (INT)**: la prima sale di 1 circa ogni 200 secondi di lavoro, la seconda circa ogni 10 minuti, sempre entro i cap della tua razza (vedi [Statistiche](/wiki/statistiche)).

- **DEX**: più stamina (Stamina = DEX), attacchi più rapidi.
- **INT**: più mana (Mana = INT) e una rigenerazione del mana migliore.

## 🤝 Skill sinergiche

| Skill | Perché |
|-------|--------|
| [Anatomy](/wiki/skill-anatomy) | Accorcia le bende quanto Healing |
| [Veterinary](/wiki/skill-veterinary) | La stessa tecnica, ma sugli animali |
| [Tailoring](/wiki/skill-tailoring) | Produce la stoffa da cui si ricavano le bende |
| [Chivalry](/wiki/skill-chivalry) | Il chierico unisce cure fisiche e sacre |
| [Spirit Speak](/wiki/skill-spirit-speak) | Un'altra fonte di guarigione per il chierico |

## 🎭 Classi che la usano

- [Chierico](/wiki/classe-chierico): **skill di classe**, insieme a [Chivalry](/wiki/skill-chivalry) e [Spirit Speak](/wiki/skill-spirit-speak).
- [Guerriero](/wiki/classe-guerriero): la sua unica fonte di cura senza magia.
- [Templare](/wiki/classe-templare): per restare in prima linea.
- [Arciere](/wiki/classe-arciere): per curarsi tra un combattimento e l'altro.

## 💡 Consigli

- Non aspettare di essere quasi morto: la benda impiega qualche secondo.
- Le pozioni di cura si sommano alle bende, ma attento alla [tossicità](/wiki/tossicita-pozioni).

---

*Vedi anche: [Skill](/wiki/skill) | [Statistiche](/wiki/statistiche) | [Classi](/wiki/classi)*
