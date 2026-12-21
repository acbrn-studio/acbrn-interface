# Icono de A.CBRN! Interface

Dibujo propio de A.CBRN! Creative Studio. No queda nada del icono de la obra original:
su licencia de marca obliga a retirarlo en toda versión modificada, y en el
caso de A.CBRN! Anything además no era código abierto.

**El dibujo.** Un azulejo de 512 a sangre con esquinas redondeadas (112 de
radio), degradado de `#A855F7` a `#7C3AED` en diagonal, y encima el motivo en
blanco: 3 trazo(s) y 2 nodo(s) cuadrados.
Dice de un vistazo qué hace el programa.

**Cómo se generan.** `tools/iconos.mjs` de la suite, que rasteriza con el
motor de A.CBRN! Media: el mismo barrido de líneas que usa el texto de área,
así que el icono es literalmente lo que A.CBRN! Media dibujaría. De ahí salen:

| Archivo | Para qué |
|---|---|
| `acbrn-interface.svg` | La pieza canónica, 512 a sangre |
| `acbrn-interface-small.svg` | La misma, para tamaños pequeños |
| `hicolor/<n>x<n>/apps/com.acbrn.interface.png` | Tema de iconos de Linux |
| `acbrn-interface-1024.png`, `-512`, `-256`, `-64` | Los que el código incrusta por nombre |
| `acbrn-interface-macos-512.png` | Icono de ventana y Dock en macOS |
| `acbrn-interface.icns` | Paquete de macOS |
| `acbrn-interface.ico` | Ejecutable e instalador de Windows |

Si cambia el dibujo, se regenera todo de una vez. No se editan a mano: el
código los incrusta por nombre con `include_bytes!` y un archivo que falte
no es un aviso, es un error de compilación.

**Licencia.** Los dibujos son propiedad de A.CBRN! Creative Studio. `LICENSE.txt` es el
de la obra original y se conserva por lo que cubre de ella.
