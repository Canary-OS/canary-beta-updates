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
- `HUELLA-PAQUETE-0.1.0-beta.24.txt` y `HUELLA-ISO-0.1.0-beta.24.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.24.

## Beta actual: 0.1.0-beta.24

- Menú Inicio NO ocupa la barra fuera ni en Todos los
  programas (Sergio fotos 586/587 probando beta.23):
  causa medida en X virtual, el scroll con política
  NEVER inflaba la ventana a 760 de alto; ahora mide
  692 y acaba 8 px encima de la barra.
- El botón Inicio propio ya no tapa las apps de la
  barra (foto 588): reserva de 116 px exactos.
- Fuera el error «No se ha podido reiniciar el panel»
  (foto 586): solo se reinicia si el panel vive.
- Login: menú de Apagar visible sin pasar el ratón
  (fotos 0fe/03d) y Apagar solo botón exacto 138x38
  sin ocupar los dos lados.
- Incluye beta.23, beta.22 y beta.21 (botón Inicio
  verde XP con imagen separada y texto «Inicio»,
  franja bajada foto encima sin mover).
- Probado en seco (Beta 60/60, tienda 0 fallos,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta que Sergio apruebe
  la foto previa y su prueba real en VM. Sin publicar
  en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
