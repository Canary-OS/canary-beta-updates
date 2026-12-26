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
- `HUELLA-PAQUETE-0.1.0-beta.10.txt` y `HUELLA-ISO-0.1.0-beta.10.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.10.

## Beta actual: 0.1.0-beta.10

- Menú Inicio compacto de Sergio (izquierda 250x430) con la izquierda blanca de verdad: EventBox
  blanco, CSS con prioridad de usuario y buscador blanco.
- Diagnóstico login en el menú, buscable sin acentos
  («diagnostico») y en Desktop y Escritorio, sobrescribiendo
  el acceso anterior al actualizar.
- Canary Antivirus 0.9.4 abre.
- Canary Navegador vuelve a abrir: el postinst dejaba el
  binario Electron sin permiso de ejecución; ahora log
  visible en ~/canary-navegador.log y ventana de error.
- Honesto: el botón Apagar del login volvió a la esquina y
  aún falta junto a Iniciar sesión.
- Probado en seco (Beta 56/56, tienda 35, antivirus-en-tienda
  14/14, tiempo real 13); falta la prueba real de Sergio
  actualizando desde la beta.9 y su foto del menú, el login
  el antivirus y el navegador.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
