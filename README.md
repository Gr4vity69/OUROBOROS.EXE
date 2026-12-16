# DEVBOY *(repo: OUROBOROS.EXE)*

Un juego dentro de una consola que solo funciona si programas sus niveles desde fuera.

Eres el dev. En el escritorio hay una consola portátil **DEVBOY** y un monitor.
Los niveles de la consola están **inconclusos**: huecos con `null`, trampolines sin
implementar, ascensores que no existen. Entras a la consola, juegas, llegas al
terminal `▸`, **sales al IDE del monitor**, escribes el código que falta
(`suelo(x, ancho)`, `trampolin(x)`, `plataformaMovil(x)`...), compilas y vuelves
a jugar el nivel que tú mismo acabas de terminar de escribir.

## Cómo se juega

- **Escritorio 3D:** arrastra para mirar, rueda/pinch para acercar. Toca la DEVBOY para jugar, el monitor para programar.
- **Dentro del juego:** `◀ ▶` moverse · `A` saltar · `↑` conectar el terminal al IDE · `START` pausa.
- **IDE:** toca los huecos `▓▓`, elige la instrucción y ajusta sus parámetros. La vista previa del nivel se actualiza al instante. `COMPILAR` inyecta tu código en la consola.
- 3 niveles · café coleccionable · récord guardado en localStorage.

## Stack

- **Three.js** (vía CDN) para la escena 3D del escritorio: la pantalla de la consola es una `CanvasTexture` en vivo y sus botones físicos responden al raycast.
- Plataformero 2D propio en canvas con paleta DMG de 4 tonos, físicas, trampolines y plataformas móviles.
- WebAudio para chiptune (SFX + loop de fondo). Sin build, sin bundler: un `index.html`.

## Deploy

GitHub Pages: `Settings → Pages → Deploy from a branch → main / (root)`.

*Nota: el repo se llama OUROBOROS.EXE por motivos históricos; el juego es DEVBOY.*
