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
- `HUELLA-PAQUETE-0.1.0-beta.21.txt` y `HUELLA-ISO-0.1.0-beta.21.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.21.

## Beta actual: 0.1.0-beta.21

- Menú Inicio NO ocupa ni tapa la barra de tareas
  (Sergio fotos efe5/fd51): alto adaptado al área de
  trabajo sin la barra de 44 px, la lista de Todos los
  programas rueda dentro sin hacer crecer la ventana y
  recolocación en cada size-allocate con el alto real;
  el menú acaba encima de la barra.
- Botón Inicio con la imagen separada
  (canaryos-inicio-logo.png, solo el logo) y que diga
  Inicio en texto grande al lado (show-labels del
  lanzador + CSS), ya no texto metido en la pastilla.
- Incluye beta.20 (franja bajada foto encima sin mover,
  sin barra blanca), beta.19, beta.18, beta.17 (barra
  XP Luna abajo) y beta.16.
- Probado en seco (Beta 60/60, tienda 36 OK,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta que Sergio apruebe
  la foto previa y su prueba real en VM. Sin publicar
  en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
