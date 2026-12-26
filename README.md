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
- `HUELLA-PAQUETE-0.1.0-beta.15.txt` y `HUELLA-ISO-0.1.0-beta.15.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.15.

## Beta actual: 0.1.0-beta.15

- Botón Apagar login a la izquierda de Iniciar sesión,
  donde marca la flecha de Sergio (foto 582_46): caja
  real medida 402x196 centrada 50%/55%, sin esquina.
- Menú Inicio fiel a la referencia (380x650+300x650,
  izquierda blanca pura, 11 apps enteras iconos 44,
  derecha cristal sin iconos, foto centrada
  sobresaliendo, Apagar cristal azul con flecha).
- Apps instaladas desde la Tienda con icono en
  Escritorio y Desktop e Inicio; Speedtest con ventana
  de servidores para elegir y medir.
- Diagnóstico login solo en Beta, no pasa a Lite.
- Antivirus y navegador confirmados por Sergio en beta.11.
- Probado en seco (Beta 60/60, tienda 36,
  antivirus-en-tienda 14/14) e ISO verificada por dentro;
  falta prueba real de Sergio y foto menú/login/tienda.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
