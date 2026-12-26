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
- `HUELLA-PAQUETE-0.1.0-beta.28.txt` y `HUELLA-ISO-0.1.0-beta.28.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.28.

## Beta actual: 0.1.0-beta.28

- Arranque gráfico garantizado tras consola tty1
  (foto 17c): graphical + LightDM desenmascarado.
- Apagar igual que Iniciar sesión en modo sergio
  (foto 43d); solo-icono solo en «Otros…».
- Incluye beta.27 y beta.26.
- Seco 60/60, captura real en X virtual con barra
  de abajo e ISO verificada por dentro; falta
  aprobación de Sergio y su prueba real en VM.
  Sin publicar en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
