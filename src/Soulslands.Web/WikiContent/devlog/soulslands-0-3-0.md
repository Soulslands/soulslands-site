---
title: Soulslands 0.3.0, magia, archi e caccia
slug: soulslands-0-3-0
date: 2026-12-29
summary: Cinquantadue incantesimi, archi e balestre, la caccia, la cucina e il libro delle ricette. Ecco cosa c'è di nuovo, cosa manca ancora e come aggiornare.
author: Il team di Soulslands
---
# Soulslands 0.3.0, magia, archi e caccia

Nella 0.2.0 il tuo personaggio partiva a mani nude e arrivava al ferro. Con la 0.3.0 può diventare mago, arciere o cacciatore.

## Cosa c'è di nuovo

- **La magia.** Ci sono 52 dei 64 incantesimi di Magery: dardi, cure, *Teleport*, muri, tempeste e creature evocate. I libri vuoti e le prime pergamene stanno nelle casse di miniere, accampamenti, cripte e torri. Trascina una pergamena sul libro e l'incantesimo è tuo; poi ne scrivi altre a uno scrittoio. Con il libro in mano il tasto destro lo apre, il sinistro lancia, e tenendo premuto `G` miri a te stesso. I cerchi alti chiedono un'abilità alta, e un mago non lancia in armatura.
- **Le rune.** *Mark* scrive su una runa il posto dove sei, e tu le dai un nome. *Recall* ti ci riporta. Prima lanci, poi fai clic sulla runa.
- **Necromante e chierico.** Per ora hanno due incantesimi ciascuno. I loro libri sono nell'ultima stanza delle miniere e dei tumuli.
- **Archi e balestre.** Tieni premuto il tasto sinistro per tendere l'arco e lascialo per tirare; il destro mira. La freccia vola finché non cade. Una balestra si carica una volta e resta carica.
- **La caccia.** Un animale morto lascia il suo corpo. Con un coltello in mano e il tasto destro ne prendi carne, pelli, ossa e piume. Con le pelli fai armature di cuoio, con le ossa armature d'osso, e la carne si arrostisce.
- **Le bende.** Cotone e lino diventano filo, stoffa e bende, per te e per i tuoi amici.
- **Le piante.** Erbe, cotone, lino e bacche si colgono con il tasto destro e ricrescono.
- **Il fuoco.** Brucia legno, foglie ed erba, e si propaga. Fuoco da campo e forgia si accendono e si alimentano con legna o carbone, e una lanterna brucia sego. La fornace fa vetro, mattoni e coppi.
- **Il libro delle ricette.** Una ricetta compare quando hai avuto almeno una volta tutto quello che chiede. Fai clic su una delle tue cose e vedi cosa ci puoi fare. Le ricette del gioco sono 323; erano 113.
- **Gli animali.** Ci sono marmotte, lontre, saiga, cervi rossi, uccelli e corvi. Cinghiali, tori e cervi caricano: spostati di lato. Chi è messo all'angolo combatte. Tutti temono il fuoco, e un fuoco da campo tiene lontani i lupi.
- **Da fantasma.** Lontano dal tuo corpo la nebbia si chiude, e alla fine torni in vita allo spawn. Un santuario ti rialza dove sei. Quando crei un mondo, quattro opzioni cambiano queste regole.
- **Finestre e opzioni.** Ogni clic conta una volta, dove l'hai fatto. Ogni opzione con un valore è un cursore, e c'è la luminosità. Un doppio clic nello zaino ti mette una cosa addosso o in mano.
- **Le abilità non hanno più un limite sulla somma.** Ognuna arriva sempre a 100.

## Cosa non c'è ancora

- **Suoni e musica.** Si sentono solo le pagine del libro delle ricette.
- **I corpi degli animali.** Sono ancora scatole colorate.
- **I mostri, i mercanti, le pozioni e l'orto.**
- **Dodici incantesimi di Magery**, tra cui *Gate Travel* e *Invisibility*.
- **Gli ordini alle creature evocate.** Ti seguono e combattono chi combatti tu.

## Come si aggiorna

1. Scarica il launcher nuovo, lo 0.2.2, dalla [pagina Download](https://account.mahoroba.studio/download/soulslands): il launcher non si aggiorna da solo.
2. Nel launcher scegli la tua istanza, premi **Edit**, in **Game version** scegli **Newest release (0.3.0)** e premi **Save**. Senza questo passo l'istanza continua ad avviare la 0.2.0. Impostazioni, tasti ed elenco dei server restano.
3. Comincia un mondo nuovo: niente converte quello che c'è in un mondo vecchio. Il gioco apre un mondo della 0.2.0 solo se dici di sì, e prima ne fa una copia: la terra già esplorata resta com'era, e qualcosa dentro può non funzionare.

La versione deve essere la stessa per tutti: con la 0.2.0 non si entra in un server della 0.3.0, e viceversa.

## Se ospiti un server

- Comincia con una cartella del mondo nuova. Il `server.toml` della 0.2.0 può restare: le impostazioni che non ha prendono il valore di partenza.
- Il limite sulla somma delle abilità ora è spento. Per riaverlo scrivi `skill_cap_total = true` nella sezione `[rules]`.
- Nella stessa sezione sono nuove `fire_spread`, che spegne gli incendi, e le quattro regole dei fantasmi: `ghost_mist`, `ghost_countdown`, `ghost_wait` e `ghost_respawn`.

Il resto è in [Ospitare un server](/wiki/ospitare-un-server) e in [Installare il launcher](/wiki/installare-il-launcher).

È una pre-alpha: mondi e chiavi di questa versione non saranno conservati oltre l'alpha chiusa.
