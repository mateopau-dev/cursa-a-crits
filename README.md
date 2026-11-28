# Cursa a Crits 🏁🗣️

Joc de curses en 3D per a **2–4 jugadors amb un sol mòbil**. Cada jugador es fa una foto (la cara acaba al cap d'un corredor estrany) i corre **cridant la seva paraula**.

▶️ **Juga-hi:** `https://mateopau-dev.github.io/cursa-a-crits/` (obre-ho amb Chrome a Android)

## Com es juga

1. **Nova cursa** → tria 2, 3 o 4 jugadors i la llargada (Curta / Normal / Marató).
2. Cada jugador toca el cercle 📷, es fa una **foto** i l'ajusta (zoom, bombolla, estirada, aixafada).
3. Tria un **cos** (Gominola, Espagueti, Ou, Cub) i un **complement** (antenes, barret, banyes, hèlix).
4. Escriu una **paraula** per córrer i prova-la.
5. **Comença la cursa!** — 3, 2, 1… i a cridar. Cada cop que el joc reconeix la teva paraula, el teu corredor fa una gambada.

## Tres maneres de controlar

| Mode | Com funciona | Necessita |
|---|---|---|
| 🗣️ **Paraula** | El reconeixement de veu de Chrome (`webkitSpeechRecognition`, català per defecte) escolta i compta cada vegada que surt la paraula de cada jugador. | Chrome + internet |
| 🎙️ **Veu gravada** | Cada jugador grava la paraula 3 cops. El joc llegeix el micro, talla cada crit, en calcula els coeficients MFCC i el compara (DTW) amb les gravacions. Com més fort crides, més impuls. | Només el micro (funciona sense internet) |
| 👆 **Tocs** | Un botó gran per jugador. | Res |

## Problemes

- **Micro bloquejat:** toca el cadenat 🔒 de la barra d'adreces → Permisos → Micròfon → Permetre.
- **No et reconeix:** a la pantalla d'inici hi ha **🔧 Diagnòstic de veu**: prova el reconeixement, mostra el nivell del micro i et deixa copiar el registre per enviar-lo.
- **Veu gravada confon jugadors:** grava amb el mòbil on jugareu i tria paraules amb sons molt diferents (PATATA / BOOM / XIXI / TROMPETA).

## Tècnic

- Un sol fitxer: [`index.html`](index.html). Sense build ni dependències locals.
- 3D: [three.js 0.149](https://threejs.org) des de jsDelivr.
- Càmera: `getUserMedia` (frontal per defecte), retall de 256×256 com a textura del disc de la cara.
- Pista: corba (`CatmullRomCurve3`) amb carrils, públic i arbres al voltant. Càmera aèria que s'eleva per enquadrar sempre tots els corredors (i els fa més grans quan s'allunya).
- Física: cada encert = impuls que decau exponencialment; distància per encert = pista / encerts necessaris (12 / 20 / 32).
- Desat: noms, paraules, cares i gravacions (només els coeficients, mai l'àudio) es guarden al `localStorage` del navegador.
- Requereix **https** (GitHub Pages ja ho és) per accedir al micro i a la càmera.

## Idees per a la v2

- Un mòbil per jugador (multijugador en xarxa).
- Obstacles i power-ups (p. ex. dir la paraula 3 cops seguits = turbo).
- Gravar la veu i reproduir-la al podi.
