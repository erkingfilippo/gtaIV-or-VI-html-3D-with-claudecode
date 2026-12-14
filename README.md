[SKILL.md](https://github.com/user-attachments/files/36315123/SKILL.md)
---
name: vice-streets
description: Sviluppa e correggi Vice Streets, il gioco open world 3D low-poly in un singolo file HTML (Three.js). Usa questa skill ogni volta che l'utente vuole aggiungere, cambiare o sistemare qualcosa nel gioco (auto, armi, polizia, mappa, pedoni, missioni, grafica, comandi, prestazioni), anche se dice solo "il gioco".
---

# Vice Streets

Gioco in italiano, in un solo file HTML con CSS e JavaScript inline. Unica libreria: Three.js r128 da cdnjs.

## Prima di modificare
1. Lavora sull'ultima versione del file fornita dall'utente. Se non c'è, chiedila: non ricostruire il gioco a memoria.
2. Copia il file in una cartella di lavoro e fai modifiche mirate. Non riscrivere tutto.
3. Le righe sono molto lunghe: cerca le funzioni con `grep -n` e sostituisci solo il pezzo interessato.

## Mappa del codice
- Mondo: `P=60` (isolato), `N=7` (isolati per lato), `W=N*P`, `RW=14` (strada). Edifici in `boxes`, collisioni con `collide(o,r)`.
- Auto: `makeCar`, traffico in `updTraffic`, salita e discesa in `toggleCar`. `makeCarBox` e `makeCarOld` non sono usate.
- Persone: `human`, `anim`, `ensurePeds`, `updPeds`.
- Combattimento e polizia: `WEP`, `shoot`, `damage`, `crime`, `copCar`, `copFoot`, `mkHeli`, `updCops`, `bust`.
- Ciclo: `loop` chiama `updTraffic`, `updPeds`, `updWorld`.
- Interfaccia: HUD in HTML, `showPause`, `drawMap`, `drawMini`.

## Regole da rispettare
- Testi per il giocatore in italiano.
- Ogni comando nuovo va su tastiera e mouse, controller (`updPad`) e touch, e va scritto nell'aiuto (`#help` e `devInfo`).
- Ogni novità pesante deve rispettare le qualità Bassa, Media e Alta (`PRE`, `PED`, `COPCAP`, `FOOTCAP`). Il gioco deve girare anche su PC vecchi.
- Per oggetti ripetuti usa `InstancedMesh`; riusa geometrie e materiali (`cg`, `mat()`).
- Three.js resta r128: non usare funzioni di versioni successive.
- Grafica, nomi, personaggi e musica devono essere originali, non presi da GTA.

## Aggiungere un'arma
Aggiorna insieme: `WEP`, `ammo`, `MAG`, `RT`, i cicli che si fermano a 8 (caricatori iniziali, casse munizioni, `bust`), le liste di valori usate in quei cicli, i tasti `Digit1`-`Digit8` e il testo `[1-8]`.

## Controllo finale
- Estrai lo script e verifica la sintassi con `node --check`.
- Ripercorri il codice toccato: in auto, a piedi, in pausa, da morto o arrestato.
- Di' all'utente cosa hai cambiato e cosa deve provare nel browser. Non dire che è stato provato se non lo è.
- Consegna il file HTML completo.
