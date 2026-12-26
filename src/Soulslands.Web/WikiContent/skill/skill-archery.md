---
title: Archery
slug: skill-archery
category: Skill / Combattimento
visibility: Pubblica
---
# 🏹 Archery (Tiro con l'arco)

*Colpisci prima che il nemico ti raggiunga*

---

| Proprietà | Valore |
|-----------|--------|
| **Categoria** | Skill di Combattimento |
| **Skill cap** | 100.0 |
| **Stat primaria** | Destrezza (DEX) |
| **Stat secondaria** | Forza (STR) |
| **Difficoltà di allenamento** | Media |
| **Skill di classe per** | [Arciere](/wiki/classe-arciere), [Ranger](/wiki/classe-ranger) |
| **Serve** | Arco o balestra, frecce o dardi |

---

## 📜 Cosa fa

**Archery** è l'abilità di usare **archi e balestre**. Una freccia che raggiunge il bersaglio colpisce sempre; il danno viene dall'arma, dalla STR e dal materiale. Non aggiunge danno e non rende il colpo più veloce: abbassa la stamina che ogni colpo costa (costo pieno a 0.0, 70% a 100.0).

- **Archi**: danno medio, velocità media, usano **frecce**.
- **Balestre**: danno alto, velocità bassa, usano **dardi**.

Vantaggi del combattimento a distanza:
- Colpisci il nemico mantenendo la distanza di sicurezza.
- Si combina con [Hiding](/wiki/skill-hiding) e [Stealth](/wiki/skill-stealth) per attacchi furtivi.
- Le frecce sono danno **fisico**: interrompono sempre il lancio di un incantesimo (vedi [Sistema di casting](/wiki/sistema-di-casting)), anche da lontano. L'arciere è il nemico naturale dei maghi.

## 🎯 Tendere, mirare, scoccare

> 🚧 **Non ancora nel gioco (versione 0.2.0):** archi e balestre arrivano con una versione successiva. I numeri di questa sezione sono valori di partenza, da bilanciare.

**Deciso da Aruto (25/12/2026):** l'arco **si tende**, la balestra **si carica una volta e resta carica**, e una freccia **vola finché non cade**.

| Cosa hai in mano | Tasto sinistro | Tasto destro |
|------------------|----------------|--------------|
| **Arco** | Tienilo premuto per tendere la corda, lascialo per tirare | Tienilo premuto per mirare: alzi l'arco, vedi più da vicino e cammini piano |
| **Balestra scarica** | Tienilo premuto finché la corda si aggancia: è carica | Come l'arco |
| **Balestra carica** | Un clic e il dardo parte | Come l'arco |

Puoi tendere senza mirare e mirare senza tendere. Con la corda tesa cammini ma non corri; mirando vai a 2 blocchi al secondo, meno della metà del passo normale. Nella visuale dall'alto mirare sposta la vista verso il puntatore, così vedi più lontano. Quanto tempo ci vuole a tendere dipende dall'arma: i tempi sono in [Archi e balestre](/wiki/armi-archi#tabella-di-archi-e-balestre).

**Chi lascia presto tira un colpo più lento, più corto e più debole.** A corda tesa del tutto il danno è pieno, e la freccia lascia una **scia**, sempre uguale; una freccia tirata prima non la lascia mai. Un tocco brevissimo (meno di 0,15 secondi) non tira nulla e non consuma nulla.

| Un Arco (Bow) con 60 di Forza | Corda tesa a un quarto | A metà | A tre quarti | Del tutto |
|-------------------------------|------------------------|--------|--------------|-----------|
| **Danno**, prima dell'armatura | 6 | 12 | 17 | 23 |
| **Fin dove arriva in piano** | 26 blocchi | 61 | 110 | 175 |

*Calcoli nostri.* Tirare in fretta non rende: ogni freccia costa sempre la stessa attesa, quindi una freccia affrettata è solo più debole.

- **Non perdi la corda se ti colpiscono.** La perdi se alzi la guardia, rotoli, cambi arma, apri una finestra o la chat, o finisci con la testa sott'acqua: costa solo il tempo. `Esc` la lascia andare senza tirare.
- **Una balestra carica resta carica**: nello zaino, in una cassa, a terra, in un cadavere, se la scambi e quando riapri il gioco. Chi la prende in mano tira quel dardo.

## 🧱 Nel mondo a voxel

In un mondo a voxel la distanza e l'altezza contano davvero. Le frecce seguono una **traiettoria ad arco** e vengono fermate dai blocchi solidi, dai vetri e dalle foglie, non dall'erba alta: serve la strada libera. Passano invece tra sbarre e recinzioni.

Una freccia non ha una gittata massima: **vola finché non cade**. Da lontano bisogna mirare sopra il bersaglio (2 blocchi a 25 blocchi di distanza, 7 o 8 a 50; calcoli nostri) e anticipare chi si muove. Dall'alto (torri, alberi, scogliere) arriva più lontano da sola, perché ha più spazio per cadere, e dietro una feritoia in pietra sei quasi intoccabile.

Le frecce che mancano il bersaglio si conficcano nei blocchi o cadono a terra e si possono **recuperare**. Le frecce e i dardi si fabbricano con [Bowcraft/Fletching](/wiki/skill-bowcraft-fletching) usando legno e piume (vedi [Legni](/wiki/legni)). Archi e balestre sono descritti in [Archi](/wiki/armi-archi).

## 📈 Come sale

Archery sale **usandola**, fino a un massimo di **100.0**. Tutto quello che finisci insegna, e insegna quanto il lavoro che ti è costato; solo ciò che ha piazzato un giocatore non insegna nulla (**deciso da Aruto, 23/12/2026**). Non ci sono attese tra un guadagno e l'altro né limiti per chi si allena sempre nello stesso posto: da 0.0 a 100.0 servono circa **40 ore** di lavoro, pause escluse. La skill deve essere impostata su **Su** (freccia in alto). Di base la somma delle skill non ha un cap; sui server che lo accendono, una volta al cap una skill sale solo se ne scende un'altra impostata su **Giù**. Regole generali nella [panoramica delle skill](/wiki/skill).

| Livello | Come allenarla |
|---------|----------------|
| **0-30** | Caccia piccoli animali e creature molto deboli vicino ai feudi. |
| **30-60** | Caccia animali e creature deboli nei biomi aperti (pianure, foreste). |
| **60-90** | Combatti creature medie da posizioni sopraelevate o protette. |
| **90-100** | Affronta creature forti e boss in gruppo, tenendo le distanze. |

> ⚠️ È una **skill di classe**: oltre 60.0 e 80.0 sale solo se anche le altre due skill della classe hanno raggiunto la stessa soglia (sistema a tier, vedi [Skill](/wiki/skill)).

## 💪 Statistiche collegate

Il lavoro fatto con Archery allena anche due statistiche, tre parti per **Destrezza (DEX)** e una per **Forza (STR)**: la prima sale di 1 circa ogni 200 secondi di lavoro, la seconda circa ogni 10 minuti, sempre entro i cap della tua razza (vedi [Statistiche](/wiki/statistiche)).

- **DEX**: più stamina (Stamina = DEX).
- **STR**: più punti vita (HP = 70 + STR/2), più peso trasportabile e più danno in mischia.

## 🤝 Skill sinergiche

| Skill | Perché |
|-------|--------|
| [Tactics](/wiki/skill-tactics) | Abbassa insieme ad Archery la stamina dei tiri |
| [Anatomy](/wiki/skill-anatomy) | Bende più rapide |
| [Bowcraft/Fletching](/wiki/skill-bowcraft-fletching) | Ti fabbrichi archi, frecce e dardi |
| [Healing](/wiki/skill-healing) | Ti curi tra un combattimento e l'altro |
| [Hiding](/wiki/skill-hiding) | Tiri dall'ombra |
| [Animal Taming](/wiki/skill-animal-taming) | Il ranger combatte con il suo animale |

## 🎭 Classi che la usano

- [Arciere](/wiki/classe-arciere): **skill di classe**, insieme a [Tactics](/wiki/skill-tactics) e [Chivalry](/wiki/skill-chivalry).
- [Ranger](/wiki/classe-ranger): **skill di classe**, insieme a [Animal Taming](/wiki/skill-animal-taming) e [Animal Lore](/wiki/skill-animal-lore).

## 💡 Consigli

- L'[Elfo](/wiki/razza-elfo) è la razza ideale: DEX cap 140 significa molta stamina e attacchi più rapidi.
- Porta sempre una buona scorta di frecce: senza munizioni l'arco è un bastone.
- Cerca sempre un punto alto e coperto prima di aprire il fuoco.
- Mentre tendi la corda non corri: chi ti insegue guadagna terreno a ogni tiro.

---

*Vedi anche: [Skill](/wiki/skill) | [Statistiche](/wiki/statistiche) | [Classi](/wiki/classi)*
