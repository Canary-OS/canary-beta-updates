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
- `HUELLA-PAQUETE-0.1.0-beta.22.txt` y `HUELLA-ISO-0.1.0-beta.22.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.22.

## Beta actual: 0.1.0-beta.22

- Menú Inicio NO ocupa la barra de tareas de verdad
  (Sergio fotos 740/58 probando beta.21): reserva
  explícita de los 44 px de la barra desde la geometría
  del monitor, techo duro de alto y límite inferior en
  el borde superior de la barra.
- Al pulsar Todos los programas la lista rueda dentro
  sin hacer crecer la ventana ni ocupar la barra.
- Botón Inicio en dos piezas reales pegadas: imagen
  separada (plugin-1 solo icono) y texto «Inicio»
  visible (plugin-10 solo etiqueta).
- Incluye beta.21, beta.20 (franja bajada foto encima
  sin mover, sin barra blanca), beta.19, beta.18,
  beta.17 (barra XP Luna abajo) y beta.16.
- Probado en seco (Beta 60/60, tienda 36 OK,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta que Sergio apruebe
  la foto previa y su prueba real en VM. Sin publicar
  en GitHub ni web hasta su aprobación.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
