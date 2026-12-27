# CanaryOS Beta 0.1.0-beta.40 — SIN PUBLICAR

Falta: aprobación previa de Sergio y su prueba real en VM.
No subir a GitHub ni a la web hasta su OK. Lite no se toca.

## Qué trae

- Barra de progreso REAL en Canary Tienda al instalar,
  actualizar y desinstalar (pedido de Sergio: «en la tienda
  se pueda ver una barra de progreso cuando se instala»).
  - Apps de terceros por apt: porcentaje real de descarga
    e instalación que cuenta apt por `APT::Status-Fd`
    (`dlstatus`/`pmstatus`), leído en vivo sin bloquear
    la ventana.
  - Apps de Canary: bytes descargados sobre el tamaño del
    catálogo y fases descargando → verificando la huella →
    instalando → listo.
  - Lo que no da porcentaje se enseña como espera animada
    con su fase, sin cifras inventadas. Si algo falla, la
    barra se para en rojo y el error queda visible.
- Beta mínima porque la tienda es pieza del sistema
  («Viene con CanaryOS») y no puede actualizarse a sí misma
  por el canal de apps: su destino está en la lista de
  prohibidos de `canaryos_tienda_actualizaciones.py` por
  seguridad. El resto de apps sigue actualizándose desde
  la tienda como en beta.39.
- Arreglo del fallo real beta.39 al desinstalar Speedtest
  (foto de Sergio): quitar primero el paquete y después su
  repo; si apt ya no lo localiza, `dpkg --remove`; idempotente
  si ya no está; sin pkexec (moría sin agente gráfico en
  Xfce), helper validado por sudo sin contraseña; si queda
  a medias la fila dice «Reparar», no «Instalado»; errores
  honestos en español, detalle en `~/canary-tienda.log`.
- Catálogo de apps de GitHub listo en
  `../subida-catalogo-apps/` (11 paquetes validados) para
  publicar junto a beta.40: la tienda dirá de verdad si hay
  actualizaciones.
- Incluye beta.39: un solo Speedtest (ventana+motor),
  velocímetro animado y 142 apps actualizables por tienda
  (131 de terceros + 11 de Canary).

## Archivos

- Paquete: `canaryos-beta-0.1.0-beta.40.tar.gz`,
  16.092.994 bytes, SHA-256
  `8b75c08e9159927c5624a8c0c5bf5679f0dd0f905aec4aad6161ce9635e17ede`.
- Manifiesto: `manifiesto.json` (version 0.1.0-beta.40).
- ISO: en construcción, huella en
  `HUELLA-ISO-0.1.0-beta.40.txt` al terminar.
- Seco 70/70, con simulación de instalación lenta apt
  (0/50/100 por fases), descarga Canary por bytes y error
  de huella sin instalar nada.
