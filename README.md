# CanaryOS Beta — actualizaciones

Este repositorio es el canal de actualizaciones de **CanaryOS Beta**, separado
de CanaryOS Lite a propósito: los fallos de las pruebas se quedan en Beta y
solo pasa a Lite lo que ya funciona.

> **Advertencia:** Beta es una versión de pruebas, no la versión estable.
> Lite sigue siendo la versión estable para el equipo principal. Prueba Beta
> mejor en una máquina virtual o en un equipo de pruebas y haz copia de
> seguridad antes de instalar nada.

## Qué hay aquí

- `manifiesto.json` — manifiesto del canal `beta` que lee CanaryOS Update
  en los sistemas Beta. Un CanaryOS Lite **no** debe aplicar paquetes Beta,
  y un Beta no debe aplicar paquetes Lite: cada canal tiene su propio repo.
- El paquete de actualización de cada beta va en las **Releases** de este
  repo, con su tamaño y huella SHA-256 en el manifiesto para comprobar que
  es el de verdad antes de aplicarlo.
- `HUELLA-PAQUETE-0.1.0-beta.17.txt` y `HUELLA-ISO-0.1.0-beta.17.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.17.

## Beta actual: 0.1.0-beta.17

- Barra de tareas abajo del todo como en beta.1 (foto
  Sergio 8eaf: la barra XP Luna quedaba con hueco negro
  debajo): posición `p=8;x=0;y=0` bloqueada, 44 px, sin
  autoocultar, forzada en el postinst en hogares ya
  instalados y en cada inicio de sesión con xfconf en
  vivo. Barra XP Luna azul abajo, botón Inicio circular
  Win7 cristal verde que sobresale 12 px sobre la
  barra con el canario, foto del menú con borde
  pequeño por encima sin mover, sin tocar fondo ni
  iconos; bloque CSS aparte reversible.
- Incluye beta.16: menú franja azul fina con foto
  superpuesta y sin textos «Instaladas de la Tienda» ni
  «Programas recientes», Apagar login a la par de
  Iniciar sesión sin barra negra inferior, navegador
  en VM con H.264/VAAPI para vídeo 1080p.
- Probado en seco (Beta 60/60, tienda 0 fallos,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta prueba real de
  Sergio con foto de la barra abajo del todo.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
