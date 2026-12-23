---
title: Descrizione degli oggetti
slug: descrizione-oggetti
category: Meccaniche
visibility: Pubblica
---
# 🔎 Descrizione degli oggetti

*Fermati un attimo col puntatore sopra un oggetto e il gioco ti dice cos'è, quanto pesa e quanto ne resta*

---

## 📋 Indice

- [Panoramica](#panoramica)
- [Quando compare la descrizione](#quando-compare-la-descrizione)
- [Le righe della descrizione](#le-righe-della-descrizione)
- [La barra sull'icona](#la-barra-sullicona)
- [La rarità e il colore del nome](#la-rarita-e-il-colore-del-nome)
- [Cosa arriva dopo](#cosa-arriva-dopo)
- [FAQ](#faq)

---

## 📜 Panoramica

**Deciso da Aruto (29/11/2026):** ogni oggetto dell'interfaccia ha una **descrizione** (in inglese *tooltip*) come in Ultima Online: un foglietto con il nome dell'oggetto e, sotto, una riga per ogni informazione che lo riguarda, solo quando serve. Sull'**icona** dell'oggetto c'è poi una piccola **barra**, come in Minecraft, che mostra a colpo d'occhio quanto liquido o quanta durabilità resta; il numero preciso si legge nella descrizione.

Oggi la descrizione mostra il **nome**, la **quantità**, il **peso** e i **sorsi** di una borraccia, e la barra blu dei sorsi compare sulla [borraccia](/wiki/fame-sete-e-aria#bere-e-la-borraccia). Le righe del materiale, della durabilità e di chi ha fabbricato l'oggetto arrivano con l'equipaggiamento e l'artigianato (vedi [Cosa arriva dopo](#cosa-arriva-dopo)).

---

## ⏱️ Quando compare la descrizione

| Domanda | Risposta |
|---------|----------|
| **Dove** | Sugli oggetti dentro lo zaino, i forzieri, i barili, le casse e il [corpo](/wiki/morte-e-fantasmi) di un personaggio morto; sulle caselle della barra rapida e degli slot rapidi; sulle voci del catalogo creativo |
| **Dopo quanto** | Quando il puntatore resta fermo sullo stesso oggetto per **0,4 secondi** (valore di partenza). Muovendoti dentro lo stesso oggetto l'attesa non riparte; passando a un altro oggetto sì; uscendo, la descrizione sparisce subito |
| **Con quale visuale** | Solo quando il puntatore del mouse si vede: sempre in visuale isometrica; in prima e terza persona in modalità cursore (il tasto `Alt` di partenza, o aprendo un contenitore). Quando il mouse gira la visuale non compare nessuna descrizione |
| **Quando mai** | Mai mentre tieni premuto un tasto del mouse (cioè mentre trascini un oggetto, una pila, una casella o una finestra) e mai mentre un oggetto segue il puntatore o è aperta la finestra della quantità |
| **Dove non c'è** | Sugli oggetti a terra nel mondo: lì restano il contorno e il nome dell'oggetto mirato (vedi [Oggetti a terra](/wiki/modalita-di-gioco#oggetti-a-terra)) |

- **Cambiare l'attesa.** Nel menu **Options**, schermata **Video**, la riga *Tooltip delay* (sotto la scala dell'interfaccia) va da **0 a 2 secondi**, a passi di 0,1 secondi con le frecce sinistra e destra. A 0 (*Tooltip delay: none*) la descrizione compare appena il puntatore arriva. Il valore si salva tra le opzioni del gioco sul tuo computer e vale subito.
- **Un'attesa sola per tutto**: le descrizioni delle barre di vita, stamina e bisogni e quelle degli slot vuoti seguono la stessa regola e la stessa opzione.
- **L'attesa conta il tempo vero**: la pausa del gioco da solo non la ferma.
- **Si aggiorna da sola.** Se l'oggetto cambia mentre leggi (per esempio bevi un sorso dalla borraccia), le righe cambiano al loro posto, senza un'altra attesa.
- **Dove si disegna.** Sopra l'oggetto, larga al massimo 200 punti dell'interfaccia, e sotto quando sopra non c'è spazio; resta sempre tutta dentro la finestra del gioco. Sta sopra la barra rapida, il catalogo e le finestre dei contenitori, sotto l'oggetto che stai trascinando.
- **L'aspetto è un'immagine.** **Deciso da Aruto (29/11/2026):** il foglietto è disegnato da un'immagine dell'interfaccia (`tooltip`), come in Minecraft, che un pacchetto di risorse può sostituire. Un pacchetto fatto prima che esistesse `tooltip`, che cambia il foglietto delle note (`paper_note`), cambia anche le descrizioni.

---

## 📝 Le righe della descrizione

Le righe compaiono dall'alto in basso in quest'ordine, ciascuna **solo quando vale per quell'oggetto**. Il gioco oggi è in inglese, quindi le righe sono scritte in inglese.

| # | Riga | Esempio | Quando c'è | C'è oggi? |
|---|------|---------|------------|-----------|
| 1 | **Nome** | `Waterskin` | Sempre | Sì |
| 2 | **Quantità** | `Amount: 12` | Per una pila di 2 o più in un contenitore | Sì |
| 3 | **Peso** | `Weight: 1 stone` | Quando l'oggetto pesa qualcosa: il peso della pila intera in un contenitore, di un solo pezzo sulla barra rapida e nel catalogo; con un decimale quando serve (`0.5 stones`) | Sì |
| 4 | **Materiale** | `Material: …` | Quando l'oggetto ha un materiale | Con l'equipaggiamento |
| 5 | **Durabilità** | `Durability: … / …` | Quando l'oggetto si consuma (attrezzi, armi, armature) | Con l'equipaggiamento |
| 6 | **Sorsi** | `Drinks: 3 / 4` | Su una borraccia: i sorsi rimasti e quelli che tiene da piena | Sì |
| 7 | **Chi l'ha fabbricato** | `Crafted by …` | Quando l'oggetto porta il nome di chi l'ha fabbricato | Con l'artigianato |
| 8 | **Proprietà magiche** | | Quando esisteranno gli oggetti magici | Più avanti |
| 9 | **Suggerimento del posto** | `Double-click it, or drag it into the backpack` | Nel catalogo creativo, sulle voci che sono oggetti senza un blocco | Sì |

- **Niente riga della qualità.** **Deciso da Aruto (29/11/2026):** la qualità degli oggetti non esiste (vedi [Qualità eccezionale](/wiki/qualita-eccezionale)); il materiale e il nome di chi ha fabbricato l'oggetto bastano a dire da dove viene. Il nome resta una firma e non cambia nessun numero.
- **Barra rapida e slot rapidi.** Una casella tiene un *tipo* di oggetto, non un oggetto preciso, quindi la sua descrizione mostra il nome e il peso di un pezzo. Sulla casella di una borraccia mostra anche i sorsi della borraccia che il tasto userebbe (vedi [La barra sull'icona](#la-barra-sullicona)); senza borracce nello zaino non c'è la riga dei sorsi.
- **Catalogo creativo.** Nome, peso di un pezzo e, per gli oggetti senza un blocco, il suggerimento per metterli nello zaino; mai la riga dei sorsi.
- **Un oggetto che il gioco non conosce** mostra una sola riga, `an unknown item`.

---

## 📊 La barra sull'icona

Una barra sottile sul fondo dell'icona dice quanto resta senza aprire la descrizione. Un oggetto ha al massimo **una** barra.

| Barra | Su cosa | Colore | Nascosta quando |
|-------|---------|--------|-----------------|
| **Riempimento** | Borraccia (ogni oggetto che tiene sorsi) | **Blu** | La borraccia è piena |
| **Usura** | Attrezzi, armi e armature, quando avranno la durabilità | Dal **verde** (nuovo) al **giallo** (a metà) al **rosso** (quasi rotto) | L'oggetto è nuovo |

- **Una borraccia vuota mostra la barra**, senza parte piena: così una borraccia vuota e una piena non si confondono. Una borraccia piena non ha barra.
- **La barra sulla barra rapida.** **Deciso da Aruto (29/11/2026):** la casella di una borraccia, sulla barra rapida e sugli slot rapidi, mostra la barra della borraccia che il tasto userebbe per bere: la prima dello zaino che ha ancora sorsi, altrimenti la prima. Mirando l'acqua il tasto riempie la prima non piena, ma la barra non cambia mentre guardi l'acqua. Il numero sulla casella resta quello delle borracce che hai, e la descrizione della casella dice i sorsi di quella stessa borraccia. Senza borracce nello zaino la casella non ha barra.
- **Dove non c'è.** Mai sulle voci del catalogo creativo, sull'oggetto che stai trascinando o sugli oggetti a terra.
- **L'usura oggi non si vede ancora**: nessun oggetto del gioco ha durabilità finché non arrivano attrezzi, armi e armature. La regola e i colori sono già pronti, come quelli della barra di Minecraft.
- **Le barre sono immagini.** **Deciso da Aruto (29/11/2026):** il fondo nero, la parte blu e la parte dell'usura sono tre immagini dell'interfaccia (`item_bar_track`, `item_bar_fill`, `item_bar_wear`), che un pacchetto di risorse può sostituire; l'immagine dell'usura prende il colore verde, giallo o rosso secondo quanto resta.

---

## 💎 La rarità e il colore del nome

**Deciso da Aruto (29/11/2026 e 23/12/2026):** la rarità di un oggetto ha **cinque gradi**: comune, raro, epico, leggendario, mitico (l'ultimo potrebbe chiamarsi ancestrale: il nome si sceglie insieme all'aspetto). Il grado è **solo un aspetto** e **non cambia nessun numero**: né danno, né durabilità, né bottino, né prezzo (vedi [Regole deterministiche](/wiki/regole-deterministiche#rarita-degli-oggetti)).

- Il grado si decide **per tipo di oggetto** nel pacchetto dati del gioco; senza un grado un oggetto è comune.
- Un oggetto **fabbricato** prende il grado più alto tra quello del suo tipo e quello del suo materiale.
- **Per ora tutto è comune**, quindi ogni nome è scritto nello stesso colore.
- **Più avanti** il grado si vedrà in tre modi: il colore del nome, una cornice della descrizione diversa per ogni grado e un luccichio sugli oggetti mitici.

---

## 🔜 Cosa arriva dopo

Senza date, nell'ordine in cui servono:

- **Materiale, durabilità e chi l'ha fabbricato**: le righe 4, 5 e 7 e la barra dell'usura su un oggetto vero, quando gli oggetti avranno materiale, usura e firma dell'artigiano.
- **Il paperdoll, le mani, la banca e le borse annidate**: anche lì gli oggetti avranno descrizione e barra, quando arriveranno quelle finestre.
- **L'aspetto della rarità**: il colore del nome, la cornice della descrizione e il luccichio degli oggetti mitici. Fino ad allora tutto è comune.
- **Le proprietà magiche**: quando esisteranno gli oggetti magici.

---

## ❓ FAQ

**D: Perché non vedo la descrizione mentre giro con il mouse?**
R: In prima e terza persona il mouse gira la visuale e il puntatore non c'è. Premi il tasto della modalità cursore (`Alt` di partenza), o apri lo zaino, e il puntatore torna.

**D: Posso farla comparire subito?**
R: Sì: in **Options → Video** porta *Tooltip delay* a 0.

**D: La mia borraccia non ha la barra. È rotta?**
R: No: è piena. La barra blu compare appena bevi il primo sorso.

**D: Un oggetto leggendario è più forte di uno comune?**
R: No. La rarità cambia solo l'aspetto, e per ora tutto è comune; i numeri dipendono dal tipo di oggetto e dal suo materiale.

---

## 🔗 Vedi anche

- [Fame, sete e aria](/wiki/fame-sete-e-aria) — bere e riempire la borraccia
- [Modalità di gioco](/wiki/modalita-di-gioco) — zaino, contenitori, barra rapida e slot rapidi
- [Qualità eccezionale](/wiki/qualita-eccezionale) — perché non c'è una riga della qualità
- [Regole deterministiche](/wiki/regole-deterministiche) — la rarità cambia solo l'aspetto
- [Attrezzi](/wiki/attrezzi) — gli usi di un attrezzo, la sua durabilità
- [Morte e fantasmi](/wiki/morte-e-fantasmi) — il corpo e cosa si può prendere
