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
- `HUELLA-PAQUETE-0.1.0-beta.18.txt` y `HUELLA-ISO-0.1.0-beta.18.txt` —
  tamaño y huella SHA-256 del paquete y de la ISO de la beta.18.

## Beta actual: 0.1.0-beta.18

- Foto del menú como estaba, sin mover, con borde
  pequeño (foto Sergio cf8e): al adelgazar la franja
  azul en beta.16/17 las columnas subieron 24 px y la
  foto se veía movida; vuelve la geometría de antes
  (margin_top 36, marco 92, foto 80, margin_end 104,
  borde 1 px, foto superpuesta por encima).
- Botón Inicio XP verde con el logo de antes
  (`canaryos-inicio-xp.png`), no circular: fuera el
  orbe Win7 de beta.17; lanzador del panel y skel con
  icono XP, y el postinst devuelve el icono XP en
  hogares ya instalados.
- Incluye beta.17 (barra XP Luna abajo del todo como
  beta.1) y beta.16 (menú sin textos, Apagar login a
  la par sin barra negra, navegador VM H.264/VAAPI).
- Probado en seco (Beta 60/60, tienda 36 OK,
  antivirus-en-tienda 14/14, tiempo real 0 fallos) e
  ISO verificada por dentro; falta prueba real de
  Sergio con foto del menú y de la barra.

La ISO se descarga desde la página web de actualizaciones:
https://canary-os.github.io/canary-actualizaciones/
