---
title: Scudo di energia
slug: energy-shield
category: Regole di gioco
visibility: Pubblica
---

# 💠 Scudo di energia

*Una riserva di punti che si consuma prima della vita e torna da sola*

---

## 📜 Panoramica

**Deciso da Aruto (27/10/2026):** il personaggio può avere uno **scudo di energia**, una riserva di punti che si consuma **prima della vita** e **si ricarica da sola**, come l'Energy Shield di Path of Exile. Sull'HUD lo scudo è l'**anello attorno al globo del mana**, già riservato.

**Deciso da Aruto (30/11/2026):** le regole e i valori di questa pagina: cosa assorbe lo scudo, come si ricarica, chi lo dà, il tetto di 50 punti, nessuna skill, e un colpo fisico preso tutto dallo scudo interrompe comunque un incantesimo.

> ⚠️ **Stato del lavoro.** Dalla versione 0.3.0 lo scudo lo dà *[Reactive Armor](/wiki/skill-magery#i-primi-incantesimi)*. Vesti e gioielli arrivano più avanti. Senza scudo l'anello dell'HUD resta vuoto, senza numero.

Lo scudo segue le [Regole deterministiche](/wiki/regole-deterministiche):

- è un numero di **punti interi**, come la vita: niente quote del massimo, niente moltiplicatori;
- ogni fonte dà un numero fisso di punti, che si sommano;
- la ricarica ha un'**attesa fissa** e una **velocità fissa** in punti al secondo: nessun tiro decide quanto assorbe o quando torna.

---

## 🛡️ Cosa assorbe

Lo scudo prende il danno **degli attacchi**: colpi in mischia, frecce e armi da lancio, incantesimi, attacchi delle creature ed esplosioni. Il danno si calcola come sempre (danno dell'arma o dell'incantesimo meno l'armatura, minimo 1, vedi [Sistema armature](/wiki/sistema-armature)); poi, **dopo l'armatura**:

1. il danno toglie punti allo scudo finché ce ne sono;
2. quello che lo scudo non riesce a coprire toglie punti alla vita.

Lo scudo **non** prende i danni del corpo e dell'ambiente: caduta, lava, magma, annegamento e soffocamento, gas, fame e sete tolgono vita direttamente, anche a scudo pieno (vedi [Fame, sete e aria](/wiki/fame-sete-e-aria) e [Gas](/wiki/gas)). Nemmeno la vita persa parando senza stamina (il resto di una parata va sulla vita) passa dallo scudo.

Un colpo preso tutto dallo scudo resta un colpo: un colpo fisico interrompe comunque un incantesimo in lancio (vedi [Sistema di casting](/wiki/sistema-di-casting)) e conta come un attacco a tutti gli effetti, per esempio per chi diventa aggressore.

---

## 🔄 La ricarica

| Regola | Valore |
|--------|-----------------|
| ⏳ **Attesa** | La ricarica parte **4 secondi** dopo l'ultima volta che hai perso punti di scudo o di vita, per qualunque causa |
| ⚡ **Velocità** | **5 punti al secondo** (1 punto ogni 0,2 secondi), fino al massimo |
| 🔁 **Cosa la ferma** | Ogni perdita di punti di scudo o di vita, anche per una caduta o per la fame: l'attesa riparte da capo |

- La ricarica non dipende da fame e sete e non fa venire fame: lo scudo non è la vita. Torna anche con la regola del mondo **rigenerazione naturale** spenta.
- Lo scudo è uguale a ogni difficoltà.
- La vita intanto si rigenera per conto suo, con i tempi di [Fame, sete e aria](/wiki/fame-sete-e-aria#la-vita-torna-se-sei-sazio): lo scudo non la cura.

---

## ✨ Chi lo dà

Senza fonti il massimo dello scudo è **0**. Ogni fonte aggiunge un numero fisso di punti al massimo; la somma non supera **50 punti**.

| Fonte | Punti al massimo | Note |
|-------|-----------------------------|------|
| 👘 **Veste** da mago ([Vestiti](/wiki/vestiti)) | +10 | L'abito di chi usa la magia |
| 💍 **Gioielli**: anello, bracciale, collana, orecchini ([Gioielli](/wiki/gioielli)) | +5 ciascuno | Con tutti e quattro, +20 |
| 🔮 ***Reactive Armor***, primo cerchio di [Magery](/wiki/skill-magery) | +15 per 2 minuti | Si lancia su di te o su chi vuoi. Lo scudo di chi lo riceve sale subito di 15; rilanciarlo mentre è attivo rinnova solo la durata |
| 🧙 Creature | Un valore fisso nei dati di ogni creatura | 0 per quasi tutte; per esempio il [Lich](/wiki/mostro-lich) e il [Signore dei lich](/wiki/mostro-signore-dei-lich) |

- **Le armature di metallo, cuoio e osso non danno scudo**: chi lo vuole rinuncia a un po' di armatura, come in Path of Exile. Un materiale, un set o un effetto può aggiungere punti di scudo come aggiunge gli altri bonus fissi; quali lo fanno lo decide chi scrive i dati del gioco, e le mod usano lo stesso bonus.
- **Nessuna skill dà punti di scudo né lo ricarica più in fretta**: le skill non aggiungono difesa (vedi [Regole deterministiche](/wiki/regole-deterministiche)). *Reactive Armor* costa mana come ogni incantesimo, e Magery ne abbassa il costo come per gli altri.
- **Indossare non riempie**: quando metti un pezzo il massimo sale ma i punti no, arrivano con la ricarica. Quando togli un pezzo, o *Reactive Armor* finisce, il massimo scende e lo scudo scende con lui se lo supera. Così cambiare equipaggiamento in combattimento non regala punti.

---

## 🧮 Esempio

Un mago [Elfo Oscuro](/wiki/razza-elfo-oscuro) ha **100 di vita** (quanta ne ha un personaggio nuovo) e **30 di scudo** (veste +10 e quattro gioielli +5). Con i vestiti di stoffa ha **2 punti di armatura fisica**. Un orco con STR 160 lo colpisce due volte con una katana: 12 di danno dell'arma + 16 di Forza = 28, meno 2 di armatura = **26** a colpo.

| Momento | Danno | Scudo | Vita |
|---------|-------|-------|------|
| Prima | | 30 / 30 | 100 / 100 |
| Primo colpo | 26 | 30 − 26 = **4** | 100 |
| Secondo colpo | 26 | 4 − 4 = **0** | 100 − 22 = **78** |
| 4 secondi senza danni | | 0, parte la ricarica | 78 (più la sua rigenerazione) |
| 6 secondi dopo | | 0 + 6 × 5 = **30** | |

Lo scudo è di nuovo pieno 10 secondi dopo l'ultimo colpo. Se l'orco lo colpisce ancora a metà ricarica, lo scudo prende di nuovo il danno e l'attesa di 4 secondi riparte.

---

## 💀 Morte, fantasmi e creativa

- Alla morte lo scudo va a **0**; un fantasma non ne ha. Chi torna in vita riparte con lo scudo a 0, che si ricarica dopo l'attesa (vedi [Morte e fantasmi](/wiki/morte-e-fantasmi)).
- In creativa lo scudo resta com'è, come gli altri valori del personaggio.
- Lo scudo si salva con il personaggio: chi esce dal mondo lo ritrova uguale.

---

## 🖥️ Sull'HUD

- L'**anello attorno al globo del mana** si riempie in proporzione allo scudo, e accanto c'è il valore in testo, come per vita, stamina e mana (per esempio `25/30`).
- Senza fonti di scudo (massimo 0) l'anello resta vuoto e il valore non si mostra.
- Un colpo preso dallo scudo fa lampeggiare l'anello, così si capisce che la vita non è stata toccata.

---

## ❓ FAQ

**D: Perché lo scudo non para la caduta o la lava?**
R: È una protezione contro gli attacchi. Se parasse anche i danni dell'ambiente, uno scudo grande renderebbe innocue lava, cadute e fame.

**D: Conviene più lo scudo o l'armatura?**
R: Fanno cose diverse. L'armatura toglie punti fissi da **ogni** colpo e non finisce mai; lo scudo assorbe un totale di punti e poi va ricaricato, ma torna pieno da solo in pochi secondi lontano dal combattimento.

**D: Posso ricaricarlo bevendo una pozione?**
R: Per ora no: lo scudo torna solo con la ricarica e con *Reactive Armor*. Una pozione dello scudo si può aggiungere più avanti con lo stesso bonus fisso.

---

## 🔗 Vedi anche

- [Statistiche](/wiki/statistiche) — vita, stamina, mana e come tornano
- [Regole deterministiche](/wiki/regole-deterministiche) — valori fissi, nessun tiro
- [Sistema armature](/wiki/sistema-armature) — come l'armatura toglie il danno prima dello scudo
- [Fame, sete e aria](/wiki/fame-sete-e-aria) — i danni del corpo e dell'ambiente
- [Sistema di casting](/wiki/sistema-di-casting) — interruzioni degli incantesimi
- [Morte e fantasmi](/wiki/morte-e-fantasmi) — cosa succede a vita zero
