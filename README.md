# Tarea 5 — Instancing y Animación de Vértices: VAT / boneVAT

P

## Ejecutar

```bash
npm install
npm run dev
```

## Modos incluidos

### A — Three.js Instancing

Archivo: `src/threeInstancing.js`

- Renderiza 500 instancias usando `THREE.InstancedMesh`.
- Cada instancia tiene posición, rotación y escala independientes.
- Las matrices de instancia se actualizan en cada frame.
- Muestra FPS y draw calls.

### B — Three.js VAT

Archivo: `src/threeVAT.js`

- Usa una Vertex Animation Texture generada proceduralmente.
- La animación de cola del pez está horneada en una `DataTexture`.
- El vertex shader lee la textura VAT.
- Cada instancia tiene `instanceTimeOffset` e `instanceSpeed` distintos.
- No aumenta el número de draw calls al agregar instancias.

Nota: se implementa VAT, no boneVAT. La consigna permite VAT o boneVAT.

### C — Babylon.js Thin Instances

Archivo: `src/babylonThinInstances.js`

- Equivalente en Babylon.js usando Thin Instances.
- Renderiza 500 agentes.
- Cada agente tiene posición, rotación y escala independientes.
- Actualiza matrices de instancia cada frame.
- Muestra FPS.

## Estructura

```text
tarea5-instancing-vat/
├── index.html
├── package.json
├── README.md
└── src/
    ├── FpsCounter.js
    ├── babylonThinInstances.js
    ├── fishGeometry.js
    ├── main.js
    ├── styles.css
    ├── threeInstancing.js
    └── threeVAT.js
```
