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
- `HUELLA-PAQUETE-0.1.0-beta.5.txt` y `HUELLA-ISO-0.1.0-beta.5.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.5.

## Beta actual: 0.1.0-beta.5

- Protección en tiempo real opcional en Canary Antivirus 0.9.2: apagada por
  defecto, vigila Descargas y Escritorio y avisa de amenazas. Analiza unos
  segundos después de aparecer el archivo; no lo bloquea antes de abrirlo.
- Tienda limpia con 137 apps: fuera las piezas del sistema (son del SO, no
  de la tienda) y con el icono oficial de cada app.
- Canary Navegador optimizado para equipos bajos.
- Botón Apagar arreglado y pantalla que se adapta sola en máquina virtual.
- Cartel de carga del navegador que detecta la RAM real.
- CanaryOS Update arreglado: detecta la actualización de verdad (antes
  la ventana leía mal la comprobación y siempre decía que no pudo).
- Arranca con 1 GB de RAM y cómodo con 2 GB, según las pruebas en
  máquina virtual de Sergio.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
