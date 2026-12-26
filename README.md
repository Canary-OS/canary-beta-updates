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
- `HUELLA-PAQUETE-0.1.0-beta.23.txt` y `HUELLA-ISO-0.1.0-beta.23.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.23.

## Beta actual: 0.1.0-beta.23

- Menú Todos los programas NO ocupa la barra (Sergio
  foto 234 probando beta.22): alto natural capado,
  enlaces con alto calculado y 8 px de aire sobre la
  barra.
- Botón Inicio propio verde XP con imagen separada y
  texto «Inicio» visible (foto 161).
- Fuera la barra azul flotante vacía de arriba a la
  izquierda (foto 97): solo panel-1 abajo.
- Login: Apagar ya no sale antes de la caja de sesión
  (fotos cf8/363) y mide lo mismo que Iniciar sesión;
  letras de Apagar del menú visibles sin hover.
- Incluye beta.22, beta.21 y beta.20 (franja bajada
  foto encima sin mover, sin barra blanca).
- Probado en seco (Beta 60/60, tienda 0 fallos,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta que Sergio apruebe
  la foto previa y su prueba real en VM. Sin publicar
  en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
