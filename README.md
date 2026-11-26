# Bolsillo · ingresos y gastos

Registra el dinero que recibes y, dentro de cada ingreso, los movimientos en los que lo gastaste (fecha, establecimiento, monto y comprobante). Funciona en PC y celular, y sin internet. Se sincroniza cifrada a un repositorio privado de GitHub.

## Puesta en marcha (unos 10 minutos)

Es el mismo esquema de la app de finanzas: un repo **público** para la página y uno **privado** para los datos.

### 1. Repo de la app (público)
1. En GitHub crea un repositorio **público** llamado, por ejemplo, `gastos-app`.
2. Sube estos archivos a la raíz: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` (y este README si quieres).
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, rama **main**, carpeta **/(root)** → *Save*.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/gastos-app/`.

### 2. Repo de los datos (privado)
1. Crea un repositorio **privado** llamado `gastos-datos` y marca **Add a README file** (que no quede vacío).

### 3. Token
1. *Settings (de tu cuenta) → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
2. **Repository access**: *Only select repositories* → `gastos-datos`.
3. **Permissions → Repository permissions → Contents**: **Read and write**.
4. Genera y copia el token (`github_pat_…`).

> Otra opción: editar el token que ya usas para `finanzas-datos` y agregarle `gastos-datos` en "Repository access".

### 4. Conectar
En la app: ⚙ **Ajustes → Sincronización con GitHub** → usuario, `gastos-datos`, token y una **contraseña de cifrado** (mínimo 8 caracteres). Repite en el celular con **la misma contraseña**. Si la olvidas, los datos no se pueden recuperar.

En Android, desde Chrome: menú ⋮ → **Agregar a pantalla principal**, y queda como una app.

## Cómo se usa
- **+ Ingreso**: fecha, monto, de dónde viene y comprobante si lo tienes. Aparece como encabezado con la fecha y lo que te queda.
- Toca un ingreso para ver sus **movimientos**. Con **+ Movimiento** anotas fecha, establecimiento, monto y comprobante.
- Cada movimiento muestra **Ver comprobante** o **Sin comprobante** (al tocarlo puedes subir uno).
- Desde el visor del comprobante puedes **Reemplazar** (si subiste la foto que no era), **Eliminar** o **Descargar**.

## Espacio y limpieza
- Las fotos se reducen y comprimen antes de guardarse (una captura de una transferencia queda en unos 100–250 KB).
- **Limpieza automática** (Ajustes): bórrala sola con más de 1, 2, **3**, 6 o 12 meses. Elige entre:
  - *Solo los comprobantes*: se conservan ingresos y movimientos.
  - *Ingresos y movimientos completos*: se borra cada ingreso cuando él y todos sus movimientos superan esa antigüedad.
- **Eliminar datos** (Ajustes): borra a mano comprobantes o registros anteriores a una fecha, o todo.
- **Compactar historial**: git guarda en su historial hasta lo que borras, así que la app reemplaza ese historial por una sola versión con lo vigente. Lo hace sola una vez al mes si hubo borrados, y también hay un botón para hacerlo cuando quieras. GitHub puede tardar unas horas en mostrar el tamaño nuevo.

## Archivos en el repo de datos
- `bolsillo.json`: datos para verificar la contraseña (no contiene información tuya).
- `datos.bin`: ingresos y movimientos, comprimidos y cifrados (AES-256-GCM).
- `comprobantes/*.bin`: cada foto, cifrada.
