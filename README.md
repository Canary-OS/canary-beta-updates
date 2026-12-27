# CanaryOS Beta 0.2.0-beta.2 — sin publicar

Construida localmente el 2026-12-27 sobre beta.1 (ya probada en VM
por Sergio y publicada). **No publicar en GitHub hasta que Sergio
pruebe beta.2 en su VM y dé su OK.** Beta separada de Lite; Lite no
se toca. Diagnóstico Login sigue solo en Beta.

## Qué trae

- **Firmas automáticas**: `canaryos-firmas.timer` (diario, retraso
  aleatorio 2 h, nice/ionice idle, CPU 50 %) actualiza las firmas
  de ClamAV sin pulsar el botón y deja el resultado en
  `/var/lib/canaryos/firmas-estado.json`.
- **Antivirus sin cambio de estética**: Sergio pidió el 2026-12-27
  no cambiar cómo se ve Canary Antivirus. Su interfaz queda
  exactamente como beta.1; solo queda la parte invisible de firmas
  automáticas y registro de estado en segundo plano. La maqueta de
  aviso nuevo quedó rechazada, no se usa y no va en el paquete.
- **Sandbox del navegador**: el lanzador intenta arrancar con
  sandbox de Electron; solo si muere al arrancar reintenta
  degradado con `--no-sandbox` sin GPU y lo deja en
  `~/canary-navegador.log`. Falta probarlo en VM 1-2 GB: hasta
  entonces no se da por arreglado.
- **Canary Chat**: aviso al abrir reforzado — broker MQTT público,
  no privado ni cifrado, no mandar datos sensibles.
- Versión visible 0.2.0-beta.2, canal beta.

## Pendiente (bloqueos honestos)

- **Canary Navegador Linux 1.0.9**: no localizado en el workspace
  (lo último es `dist-nav-linux-108`, 1.0.8, que sigue dentro).
  Hueco exacto: `arbol/opt/canary-navegador/resources/app.asar` +
  `arbol/var/lib/canaryos/apps/canary-navegador.json` (version).
- **Firma Ed25519**: sin firmar. La clave privada se genera y se
  queda en el PC de Sergio; ver `CLAVE-ED25519-PROCEDIMIENTO.md`.
  Hueco de la pública: `/etc/canaryos/clave-publica-actualizaciones.pem`
  (el verificador ya existe en `canaryos-apply-update`).
- **ISO y web**: después de probar y publicar beta.2, no antes.

## Archivos

- Paquete 16741118 bytes, SHA-256
  6b11780e5ec73d5985ea45d2e66c0ccef0e9556de4b7ae356505b50d816feaa1.
- Sintaxis verificada: `sh -n` lanzador y firmas-auto;
  `py_compile` antivirus, chat y postinst.

## Publicar (solo con OK de Sergio tras probar en VM)

Repo `Canary-OS/canary-beta-updates`, pre-release tag exacto
`v0.2.0-beta.2`, título `CanaryOS Beta 0.2.0-beta.2`, asset suelto
`canaryos-beta-0.2.0-beta.2.tar.gz`; solo después
manifiesto/README/huella a `main`, y luego ISO + web.


Ajuste 2026-12-27 (captura de Sergio): quitados solo los dos escudos de arriba a la izquierda y el texto «Motor ClamAV» de abajo a la izquierda; resto de la estética igual. Paquete local: 16741104 bytes, SHA-256 7d7456bff2ce07cd3d554e4438e383052a3236bcc943fc0d53c682334a9080d2.


Navegador 1.0.9 (2026-12-27): construido desde el app.asar de la Beta (1.0.8 con ajustes de equipo bajo) portando arreglos de Windows 1.5.7/1.5.8 aplicables a Linux: ventana que no se ensena hasta pintar (ready-to-show + red de seguridad 3 s) y guarda contra doble instalacion de actualizacion. Version interna 1.0.9 verificada en arranque X virtual (ultima-version.json=1.0.9, proceso vivo hasta timeout) y node --check en todos los JS. Artefacto en ~/workspace/canaryos/dist-nav-linux-109/ (app.asar y CanaryNavegador-Linux-1.0.9.tar.gz). Metido en beta.2: arbol/opt/canary-navegador/resources/app.asar, canary-navegador.json 1.0.9 y catalogo Tienda 1.0.9. Paquete beta.2 local: 16741369 bytes, SHA-256 f2a476c1df15638b5767d274c0c5ffb8ccce623b09f72e4490a23b35a0aaa15a. Falta prueba de Sergio en VM: abrir, video/YouTube, Jellyfin http://, log sandbox y RAM 1-2 GB.

## Ajuste 2026-12-27 noche: Canary Chat cifrado

Canary Chat 0.9.9 cifra de extremo a extremo los mensajes entre
contactos en el cliente (caja sellada libsodium; el broker MQTT
público solo ve texto cifrado; clave privada solo en cada equipo,
pública firmada en el directorio). La Sala general sigue pública
y sin cifrar, y la app lo dice. Probado en seco con broker local;
falta prueba en VM entre dos equipos y OK de Sergio (previa
visual en `chat-cifrado/`, es maqueta sin aprobar). Paquete
reconstruido solo en local; ver `HUELLA-PAQUETE-0.2.0-beta.2.txt`.


Navegador 1.1.0 (2026-12-27): Sergio decidio llamar 1.1.0 al navegador recien construido porque ya existe una release v1.0.9 distinta publicada en GitHub. Reconstruido desde dist-nav-linux-109 con version interna 1.1.0 en main.js y package.json, node --check OK y arranque X virtual vivo hasta timeout registrando ultima-version.json=1.1.0. Asset local ~/workspace/canaryos/dist-nav-linux-110/CanaryNavegador-Linux-1.1.0.tar.gz (204255 bytes, SHA-256 dd7e4ce4bb0448feb48672abc025702c28fb8541f8a22a504fe24e05e59262b6), app.asar SHA-256 b404c77eb95b01f8aecc7cb7a7c63e1392c0520b0d7346b0cc80e26c719c78ca. Metido en beta.2: app.asar, canary-navegador.json 1.1.0 y catalogo Tienda 1.1.0. Paquete beta.2 local reconstruido: 16745263 bytes, SHA-256 6474ccb2425056c15fa5d47cf906dc253a5a69246441a08907c3c46aa112f4ba. Sin publicar; falta prueba de Sergio en VM.


Clave publica Ed25519 de Sergio horneada el 2026-12-27; paquete reconstruido: 16745286 bytes, SHA-256 0264be923ef83332e2832944b25cbe86acef23c8a91c9bc274a21c6462dc5b10. Pendiente: Sergio firma el manifiesto final en su PC.
