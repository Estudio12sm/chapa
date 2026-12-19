# Página pública de la chapa con QR

Es la página que se abre cuando alguien escanea la chapa de un perro. Es **un solo archivo** (`index.html`) que no guarda nada:
los datos (nombre, mensaje, teléfonos) van dentro del propio QR, detrás de `#`, y el navegador no los manda a ningún servidor.

## Publicarla (una vez)

1. En GitHub, crea un repositorio **público** llamado `chapa` (con «Add a README file»).
2. Sube este `index.html` a la raíz del repositorio.
3. En el repositorio: **Settings → Pages → Branch: `main` / `(root)` → Save**.
4. Al cabo de 1-2 minutos estará en `https://estudio12sm.github.io/chapa/`.

Esa dirección está en `motor/core.js` (`CHAPA_WEB`). Si algún día se cambia (por ejemplo, a un dominio propio), hay que cambiarla
allí y en `tools/construir.sh`, y los QR ya impresos seguirán apuntando a la dirección antigua: **no borres nunca el repositorio `chapa`**.
