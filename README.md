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
- `HUELLA-PAQUETE-0.1.0-beta.8.txt` y `HUELLA-ISO-0.1.0-beta.8.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.8.

## Beta actual: 0.1.0-beta.8

- Menú Inicio sin la franja negra de arriba: la foto sobresale sobre
  cristal azul como la foto de referencia, Canary Chat entero y
  buscador con texto visible. En beta.7 la zona transparente se
  pintaba negra sin compositor.
- Botón Apagar del login como servicio del sistema junto a Iniciar
  sesión, con registro por si falla. En beta.7 no salía en ningún
  lado porque se lanzaba antes que la pantalla de login.
- Probado en seco (Beta 50/50); falta la prueba real actualizando
  desde la beta.7 con CanaryOS Update y la foto del menú y del login.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
