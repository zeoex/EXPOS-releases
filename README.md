# EXPOS Desktop — instaladores y actualizaciones

Acá vive **solamente el instalador de Windows**. Cada release trae el `EXPOS-Setup-X.Y.Z.exe`,
su `.blockmap` y el `latest.yml` que lee **electron-updater** para el auto-update.

## Un repo por producto

| Producto | Repo | Qué publica |
|---|---|---|
| **EXPOS Desktop** (Windows) | **este repo** | `EXPOS-Setup-X.Y.Z.exe` + `.blockmap` + `latest.yml` |
| Maul EvoPOS **Móvil** (Android) | [`zeoex/EXPOS-movil-releases`](https://github.com/zeoex/EXPOS-movil-releases) | `MaulEvoPOS-movil-X.Y.apk` |

Antes convivían acá y se mezclaban: el badge **Latest** terminaba apuntando a un APK aunque la
última versión de escritorio fuera otra, y quien entraba a bajar "lo último" se llevaba el
archivo del producto equivocado. **No volver a publicar APKs en este repo**: el auto-update del
escritorio resuelve la versión leyendo la release más nueva, así que una release de otro
producto en el medio es un problema esperando pasar.

El código fuente es privado.
