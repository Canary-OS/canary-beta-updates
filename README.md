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
- `HUELLA-PAQUETE-0.1.0-beta.20.txt` y `HUELLA-ISO-0.1.0-beta.20.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.20.

## Beta actual: 0.1.0-beta.20

- Menú Inicio como la referencia Windows 7 de Sergio
  (foto 585, flecha azul): franja azul superior bajada
  36 px hasta casi a ras de las columnas, con la foto
  por encima SIN mover. Geometría beta.18 intacta
  (margin_top 36, marco 92, foto 80, margin_end 104,
  borde pequeño) y recorte XShape de la parte alta de
  la ventana salvo el rectángulo de la foto, sin
  compositor ni transparencia. Si XShape fallara, el
  menú queda como beta.18.
- Sin barra blanca de desplazamiento en el menú
  (política NEVER + CSS); la rueda del ratón sigue
  bajando la lista.
- Incluye beta.19, beta.18 (foto como estaba, botón
  Inicio XP verde logo anterior), beta.17 (barra XP
  Luna abajo del todo) y beta.16 (menú sin textos,
  Apagar login a la par sin barra negra, navegador VM
  H.264/VAAPI).
- Probado en seco (Beta 60/60, tienda 36 OK,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta que Sergio apruebe
  la foto previa y su prueba real en VM. Sin publicar
  en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
