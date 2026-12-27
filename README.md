# CanaryOS Beta 0.1.0-beta.39 — SIN PUBLICAR

Falta: aprobación previa de Sergio y su prueba real en VM.
No subir a GitHub ni a la web hasta su OK. Lite no se toca.

## Qué trae

- Speedtest con la animación de las fotos 117/118 de Sergio:
  «Conectando...» con arco que gira y velocímetro con aguja
  blanca, arco amarillo Canary, escala
  0-2-5-10-20-50-150-300-500, PING/BAJADA/SUBIDA y número
  grande en vivo solo con progreso real del programa oficial;
  con el de Debian la aguja anima sin inventar cifras.
- Un solo Speedtest en la tienda: una única fila Speedtest
  con ventana y motor juntos (instalar, actualizar y
  desinstalar la app completa), sin fila «Speedtest
  (oficial)» aparte. El pie de la tienda cuenta el motor de
  Speedtest pendiente como actualización, para no decir
  «al día» con un Actualizar delante.
- Todas las apps actualizables desde Canary Tienda sin
  actualizar el SO. Recuento real del catálogo beta.39:
  **148 filas = 131 de terceros (apt, con botón Actualizar
  cuando apt tenga versión más nueva) + 11 propietarias de
  Canary (paquete con huella: Speedtest, Chat, Antivirus,
  Navegador, Película, Reproductor, Liberar memoria, Este
  equipo, Administrador de tareas, Opciones de energía y
  Acerca de) + 6 piezas del sistema marcadas «Viene con
  CanaryOS»** (menú/barra, login, bandeja, Update, tienda e
  instalador: se actualizan con Canary Update por seguridad).
  Actualizables desde la tienda: **142**.
- Esta beta es el puente una sola vez: deja la fila de cada
  app, el catálogo local con los 11 paquetes y cairo de
  Debian 13 (la base no lo traía y el velocímetro no podía
  dibujar). Desde beta.39, las apps se actualizan solo por
  tienda: paquete nuevo + entrada en `catalogo-apps.json`
  de GitHub (canal propio, sin mezclar con el manifiesto
  del SO ni con Lite).

## Archivos

- Paquete: `canaryos-beta-0.1.0-beta.39.tar.gz`,
  16.083.930 bytes, SHA-256
  `005f073455d7cd17bfbc3c78f522a353680fe203dfbf3b25803965a58f718ce8`.
- Manifiesto: `manifiesto.json` (version 0.1.0-beta.39).
- ISO: 1.215.168.512 bytes, SHA-256
  `6a4c8cf4be5941fbd8fc02ea47f041b36e15f93276b327db18424bc7b8645d10`,
  en 4 partes de 303.792.128 bytes + `UNIR-ISO-BETA39.bat`
  (unión verificada: la huella coincide).
- Seco 68/68. ISO verificada por dentro al empaquetar
  (versión beta.39, volid CANARYOS_BETA_390, MBR 55aa,
  14 setuid, 460 rutas legibles, tienda corregida en el
  squashfs, sin binario speedtest ni Chrome de captura).
