# Pruebas-gaming

Mis juegos web en Three.js y Preact, y la plantilla con la que arranco cada uno.

**[Ver los juegos](https://yosoymitxel.github.io/Pruebas-gaming/)** · [Jugar Terrario de isópodos](https://yosoymitxel.github.io/Pruebas-gaming/games/terrario-isopodos/)

![Menú de Terrario de isópodos](https://raw.githubusercontent.com/yosoymitxel/yosoymitxel/main/capturas/terrario.webp)

## Crear un juego

```bash
git clone --depth 1 https://github.com/yosoymitxel/Pruebas-gaming
cd Pruebas-gaming
node scripts/new-game.mjs mi-juego "Mi juego"
cd games/mi-juego
npm install
npx vite
```

Arranca con menú, partida, pausa y guardado. `npm test` corre sus pruebas. Después reemplazás la partida de ejemplo por la tuya siguiendo [framework/README.md](framework/README.md).

## Qué hay en cada carpeta

| Ruta | Qué es |
|---|---|
| `games/` | Cada juego, con su código, arte y pruebas |
| `games/_plantilla/` | El juego mínimo del que salen los demás |
| `games/catalog.json` | Los juegos que muestra la portada |
| `framework/` | El método y las [comprobaciones](framework/QUALITY-GATES.md) antes de dar algo por terminado |
| `docs/CATALOGO.md` | Librerías y referencias por necesidad |
