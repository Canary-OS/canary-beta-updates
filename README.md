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
- `HUELLA-PAQUETE-0.1.0-beta.36.txt` y `HUELLA-ISO-0.1.0-beta.36.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.36.

## Beta actual: 0.1.0-beta.36

- Lanzadores de la tienda en el Escritorio seguros,
  sin cartel de no confiable: Speedtest y todas las
  apps instaladas desde la tienda.
- Speedtest: servidores en JSON oficial, lista oscura
  con estrellas y millas como la foto de Sergio,
  error real visible y proveedor real al medir.
- Incluye beta.35.
- Seco 60/60, captura real en X virtual e ISO
  verificada por dentro; falta aprobacion de Sergio
  y su prueba real en VM.
  Sin publicar en GitHub ni web hasta su aprobacion.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
