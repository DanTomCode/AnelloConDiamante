# Anello con diamante – presentazione prodotto 3D

Progetto front-end: sito di presentazione prodotto per un solitario con diamante taglio brillante da 1 carato e pavé di 14 diamanti, in tre varianti di metallo (platino, oro giallo 18 kt, oro rosa 18 kt).

Il modello è stato realizzato in Blender e renderizzato con Cycles. Il sito racconta l'anello attraverso una sequenza di fotogrammi che si sincronizzano con lo scroll.

## Pagine

- `index.html` – presentazione a scroll con i render fotorealistici (sequenza di 234 fotogrammi WebP, versione desktop e mobile)
- `modello-3d.html` – modello 3D interattivo in tempo reale (Three.js, GLB compresso con Draco incluso nella pagina)

## Struttura

```
index.html
modello-3d.html
frames/
  d/   fotogrammi desktop (0001–0234.webp)
  m/   fotogrammi mobile  (0001–0234.webp)
```

## Tecnologie

HTML, CSS e JavaScript senza framework, Canvas 2D per la sequenza a scroll, Three.js per il modello in tempo reale, Blender e Cycles per modellazione e render.

## Pubblicazione

È un sito statico: si pubblica così com'è su GitHub Pages (Settings → Pages → branch `main`, cartella `/ (root)`) o su Netlify.
