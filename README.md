# CanaryOS Beta 0.1.0-beta.41 RECONSTRUIDA — lista para publicar

Sergio aprobó el arreglo Reparar de la tienda y publicar, y
antes las previas de cuarentena y logo del antivirus.
Falta: publicación en GitHub/web (agente principal) y su
prueba real en VM. Lite no se toca. Sin beta.42 duplicada:
todo va en esta misma beta.41 reconstruida.

## Qué trae

- Menú Inicio sin bloque blanco al bajar en ningún lado:
  lista izquierda (principal y «Todos los programas»)
  limitada a su final real también al cambiar el valor del
  scroll, sin flecha de overscroll; columna derecha cristal
  con los 9 enlaces llenando hasta Apagar, sin hueco vacío
  entre Ayuda y Apagar (foto menú de Sergio: «bloque blanco
  aparece en los dos lados»).
- Tienda buscando «antiv»: UNA sola fila Canary Antivirus
  con su logo nuevo (fuera las filas ClamAV motor y ClamTK
  con el mismo icono genérico; el motor va por dentro,
  como Speedtest ventana+motor). Botón Reparar si el
  registro dice una versión pero el contenido instalado no
  coincide con las huellas o faltan archivos nuevos de la
  versión (foto Sergio: «versión 0.9.6 disponible» con
  Instalar y pie «están al día»). Las huellas mandan, texto
  «Quedó a medias», pie coherente que cuenta todo lo
  pendiente y registro solo tras verificar lo instalado.
  Sergio no toca terminal: pulsa Reparar en la tienda.
- Antivirus 0.9.6 completo dentro del sistema: cuarentena
  entre Historial y Ajustes, logo único canario en escudo
  (34 título, 96 lateral, sin canarios sueltos), iconos en
  tienda-iconos, pixmaps e hicolor (16–256), .desktop con
  Icon absoluto, catálogo local y registro semilla 0.9.6
  coherentes. Actualizar a beta.41 ya trae 0.9.6 de verdad.
- Incluye beta.40 (barra de progreso real en la tienda y
  desinstalar Speedtest arreglado). Tienda: 140 apps
  actualizables (129 apt + 11 Canary) + 6 sistema.

## Pruebas (sin inventar)

- Seco 75/75, incluida simulación exacta foto «antiv»
  (registro 0.9.6 + binario viejo + faltan archivos nuevos
  → Reparar, una fila con logo, pie coherente), simulación
  caso Sergio con paquete real y menú ambos lados;
  cuarentena 18/18.
- Capturas previas reales X virtual 1600x900, barra de
  abajo completa (no fotos de su VM):
  `../progreso/beta41-reconstruida-tienda-antiv-previa.jpg`
  (simulación etiquetada), 
  `../progreso/beta41-reconstruida-antivirus-cuarentena-previa.jpg`
  (EICAR de prueba etiquetado),
  `../progreso/beta41-reconstruida-menu-previa.jpg` y
  `../progreso/beta41-reconstruida-menu-todos-previa.jpg`
  (principal y Todos bajados al final, sin bloque en
  ningún lado; menú principal upper 600 page 554 value 46,
  Todos upper 850 page 554 value 296).
- Cartel: `../progreso/beta41-reconstruida-todo-en-una.jpg`.
- ISO verificada por dentro: beta.41, volid
  CANARYOS_BETA_410, MBR 55aa, 14 setuid, 476 rutas overlay
  legibles, tienda/antivirus/menú en squashfs idénticos al
  árbol, sin binario speedtest/Chrome ni caché apt.
  Unión de 4 partes verificada contra el SHA de la ISO.

## Archivos

- Paquete: `canaryos-beta-0.1.0-beta.41.tar.gz`,
  16.602.588 bytes, SHA-256
  `80fd79f156ba2d6f8fb267089ebe0d772d570c2f7e9492d22501341c4d6cd7b7`.
- Manifiesto: `manifiesto.json` (0.1.0-beta.41).
- ISO: 1.215.168.512 bytes, SHA-256
  `a8433b26245fbb12ebcd09d8e54882889c626869c62b5812357b55fdb6d19010`,
  en 4 partes + `UNIR-ISO-BETA41.bat`.
