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
- `HUELLA-PAQUETE-0.1.0-beta.16.txt` y `HUELLA-ISO-0.1.0-beta.16.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.16.

## Beta actual: 0.1.0-beta.16

- Menú Inicio: franja azul superior fina (12 px, antes
  36), foto superpuesta por encima sin agrandar el menú
  barra de abajo como estaba (foto Sergio 583_52) y
  sin textos «Instaladas de la Tienda» ni «Programas
  recientes» (las apps siguen en la lista).
- Login: Apagar un pelín abajo (+8 px), a la par de
  Iniciar sesión (foto 48578); fuera la barra negra
  inferior, `indicators=` vacío oculta el panel del
  greeter (foto c999). Navegador en VM, video 1080p con menos CPU:
  extensión propia que pide H.264 en vez de VP9/AV1
  y VAAPI si la GPU virtual lo ofrece. Barra XP Luna azul con Inicio
  verde; bloque CSS aparte, reversible a la anterior
  si no queda igual.
- Incluye beta.15: Apagar a la izquierda de Iniciar
  sesión, menú fiel a la referencia, apps de la Tienda
  en Escritorio/Inicio, Speedtest con servidores,
  Diagnóstico login solo en Beta.
- Probado en seco (Beta 60/60, tienda 36,
  antivirus-en-tienda 14/14) e ISO verificada por dentro;
  falta prueba real de Sergio y foto menú/login.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
