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
- `HUELLA-PAQUETE-0.1.0-beta.26.txt` y `HUELLA-ISO-0.1.0-beta.26.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.26.

## Beta actual: 0.1.0-beta.26

- Menú Inicio ya NO ocupa la barra (foto 599) y la
  foto del menú va más a la derecha y más arriba,
  como marcan las flechas de Sergio.
- Login: en modo «Otros…» Apagar tapaba «Cancelar»
  (fotos 589/590); ahora sigue al botón azul
  «Iniciar sesión» y va 8 px a su izquierda en la
  misma fila en los dos modos.
- Fuera el cartel «No se ha podido reiniciar el
  panel» (foto 598): la cabecera de xfconf-query se
  contaba como un panel más y se reiniciaba siempre.
- Botón Inicio redondeado sin esquinas blancas
  (foto 26b): recorte físico, se ve la barra azul.
- Incluye beta.25, beta.24 y beta.23.
- Probado en seco (Beta 60/60, tienda 0 fallos,
  antivirus-en-tienda 14/14), medido en X virtual e
  ISO verificada por dentro; falta que Sergio
  apruebe la foto previa y su prueba real en VM.
  Sin publicar en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
