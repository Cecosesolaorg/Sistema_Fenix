# Sistema Fénix

Sistema de inventario para pasillos y depósitos, con conteo por código de barras,
registro de responsables, cierre de pasillos y exportación de reportes a Excel.

## Requisitos

- Node.js 18 o superior (funciona con Node portable de Windows).
- No usa dependencias npm: solo módulos nativos (`http`, `https`, `fs`, `path`, `os`).
- `openssl` solo si querés servir por HTTPS (viene instalado en Linux; en Windows
  se puede usar Git Bash).

## Cómo ejecutarlo

```bash
node server.js
```

Queda escuchando en el puerto **8000**:

```text
http://localhost:8000
http://<IP-de-la-máquina>:8000
```

En Windows hay dos accesos directos:

| Archivo | Qué hace |
|---|---|
| `iniciar_servidor.bat` | levanta el servidor en la red local, en la misma ventana |
| `iniciar_con_internet.bat` | levanta el servidor minimizado y abre el túnel SSH en la ventana principal |
| `donde-esta-node.bat` | diagnóstico: muestra qué Node se detecta y desde dónde |

Ambos scripts buscan Node.js automáticamente, en este orden:

1. `tools\node_portable\node.exe`
2. `node_portable\node.exe`
3. `node.exe` junto al `.bat`
4. cualquier `node.exe` dentro de `tools`
5. `node` en el `PATH` de Windows

Si no encuentran ninguno, ofrecen instalar Node portable automáticamente
(ver más abajo).

> `tools/node_portable/` **no está en el repositorio**: contiene binarios y está en
> `.gitignore`. Al copiar el proyecto a otra PC hay que copiar esa carpeta o
> instalar Node.js LTS desde <https://nodejs.org>.

Si los teléfonos no pueden conectarse, permití Node.js en el Firewall de Windows
para redes privadas (Windows lo pregunta la primera vez). El puerto se puede
cambiar con `set PORT=8443` antes de ejecutar el `.bat`.

### Primer arranque sin Node.js

Si la PC no tiene Node, el `.bat` ofrece instalarlo automáticamente:

1. Si existe `tools\node_portable.zip`, lo extrae (sirve sin Internet).
2. Si no, descarga la última versión **LTS** desde `nodejs.org`.
3. Verifica el **SHA-256** contra `SHASUMS256.txt` antes de usarla.
4. Extrae en `tools\node_portable` y continúa.

No pide administrador ni modifica Windows: es un Node portable dentro del
proyecto. Para instalaciones sin Internet, llevá el ZIP oficial en `tools\`
(opcionalmente con su archivo `.sha256` al lado para verificar la integridad).

> El túnel publica la aplicación en Internet **sin autenticación**. No usarlo en
> producción.

### HTTPS opcional

El servidor puede servir por HTTPS sin instalar nada extra:

```bash
bash tools/generar-certificado.sh   # crea la CA local y el certificado (una vez)
FENIX_HTTPS=1 node server.js        # arranca en https://<IP>:8443
```

`PORT` permite cambiar el puerto (`PORT=443`). Los certificados quedan en
`certificados/` (ignorada por git) con permisos `600`.

Cada teléfono o PC debe confiar **una sola vez** en `certificados/fenix-ca.crt`:

- **Android:** Ajustes → Seguridad → Cifrado y credenciales → Instalar
  certificado → Certificado de CA.
- **iPhone:** enviar el `.crt`, instalarlo en Ajustes → General → VPN y
  dispositivo, y activar la confianza en Ajustes → General → Información →
  Confianza en certificados.
- **Windows/Linux:** importar el `.crt` como autoridad de confianza.

El certificado incluye `localhost`, el nombre del equipo y las IP de la red
local. Si cambia la IP, volvé a ejecutar `tools/generar-certificado.sh` (la CA se
reutiliza, así que no hay que reinstalarla en los teléfonos).

Bajo HTTPS la cookie de sesión se marca `Secure` y se envía
`Strict-Transport-Security` (HSTS).

## Estructura

```text
server.js          Servidor HTTP y API (sin dependencias)
index.html/js      Ingreso y registro de usuarios
pasillo.html       Conteo por pasillo
sistema.html/js    Panel de administración
app.js             Lógica del panel
styles.css         Estilos
src/               Estado, productos, sesión, exportación a Excel
src/vendor/        Font Awesome, Inter, Chart.js, ExcelJS y FileSaver locales
tools/             Utilidades (certificados HTTPS, Node portable, crear admin)
certificados/      CA y certificado TLS (datos locales, fuera de git)
registros/         Usuarios y avatares (datos locales, fuera de git)
inventarios base de datos/   Reportes generados (datos locales, fuera de git)
```

## Datos

`registros/`, `inventarios base de datos/` y `reportes_enviados/` contienen datos
personales y credenciales. Están en `.gitignore` y **no deben subirse al
repositorio**.

### Usuarios y primer administrador

Los usuarios **no están en el código**: cada cuenta es un `.json` dentro de
`registros/`. Por eso, al copiar el proyecto desde GitHub o un ZIP, la carpeta
`registros/` llega vacía y no hay cuentas para iniciar sesión.

Opciones para resolverlo:

1. **Copiar los usuarios existentes**: pasar los `.json` de usuarios de la PC
   anterior a `registros/` en la PC nueva. Las contraseñas siguen funcionando
   porque el hash scrypt viaja dentro del archivo.
2. **Crear un administrador nuevo**:

   ```bat
   crear-admin.bat
   ```

   o desde la terminal:

   ```bat
   node tools\crear-admin.js
   node tools\crear-admin.js --cedula 12345678 --nombre "Ana Perez" --clave "Secreta1"
   ```

3. **Ver qué usuarios hay** en una instalación:

   ```bat
   node tools\crear-admin.js --listar
   ```

El registro público de `index.html` crea siempre usuarios con rol `user`; los
roles se cambian desde el panel con una cuenta `admin`. `crear-admin.js` escribe
el archivo con permisos `600` y, si la cédula ya existe, actualiza la clave y el
rol sin duplicar la cuenta. No hace falta reiniciar el servidor: cada login lee
la carpeta `registros/` de nuevo.

### Productos agregados durante el inventario

Cualquier persona con sesión puede agregar al pasillo un producto que no esté
en la lista. El producto se guarda en `registros/pasillos_config.json` y el
resto de los teléfonos del mismo pasillo lo ve **en unos segundos**, sin
recargar la página.

- Los nombres se comparan sin distinguir mayúsculas, acentos, guiones ni
  espacios: `COCA COLA 1.5` y `COCA-COLA 1,5` cuentan como el mismo producto.
- Renombrar o eliminar un producto agregado también se comparte entre los
  teléfonos.
- Si un teléfono está sin conexión, el producto se agrega solo ahí y se avisa
  en pantalla.
- Los conteos siguen siendo de cada teléfono: cada persona envía su reporte.
- Los productos que el admin agrega al catálogo desde el panel aparecen al
  recargar el pasillo.

### Próximo inventario: sólo los productos del último

Al enviar el reporte, el teléfono manda también la lista de productos que se
trabajaron: los que tienen cantidad y los que se tocaron aunque hayan quedado
en 0 (producto agotado). El servidor la guarda en
`registros/pasillos_config.json` dentro de `ultimoInventario`.

La próxima vez que se abra ese pasillo, la lista arranca sólo con esos
productos. Arriba aparece un aviso con el botón **Ver todos (23)**, que muestra
el catálogo completo sin borrar nada.

- La lista se comparte entre los teléfonos del pasillo y se arma con la unión
  de los reportes enviados en la misma ronda.
- El admin marca el fin de una ronda con **Cerrar e Inicializar a 0**; a partir
  de ahí los reportes nuevos arman una lista nueva.
- Los productos agregados manualmente se muestran siempre, aunque no estén en
  la lista del último inventario.
- Si la lista guardada no coincide con el catálogo actual, se muestra el
  pasillo completo para no dejarlo vacío.

### Reportes y comparación

- Los reportes se guardan en `MES AÑO/DÍA/PASILLO/`. Por ejemplo:
  `NOVIEMBRE 2026/DOMINGO 15 DE NOVIEMBRE/PASILLO PASTA/`.
- La vista **Reportes** muestra la misma jerarquía: mes → día → pasillo.
- Al iniciar, el servidor mueve las carpetas de día sueltas a su carpeta de
  mes correspondiente, sin borrar archivos.
- El `.xlsx` que se descarga o se envía al sistema muestra **FECHA**,
  **COMPAÑERO** y **PRODUCTOS CONTADOS**. Ya no repite el responsable.
- En **Reportes**, al marcar dos archivos se abre la comparación entre los dos
  conteos, producto por producto, con la cantidad de cada persona y la
  diferencia. Sirve cuando dos personas cuentan el mismo pasillo para
  descartar errores individuales.
- **Imprimir / PDF** arma una hoja A4 vertical con tres bloques uno debajo
  del otro: el conteo de cada persona completo y la comparación con la
  diferencia. Cada bloque se titula con el nombre de la persona, la fecha y
  el pasillo. Todo junto en el mismo documento, listo para imprimir o guardar
  como PDF.
- En la hoja impresa el historial largo se parte en varias líneas dentro de su
  columna y no invade la columna **Total**.
- **Exportar Comparación** sigue generando el `.xlsx` de la comparación.

### Entregas del día

- La vista **Entregas** muestra qué pasillos faltan por entregar en un día.
  Cada pasillo queda **LISTO** cuando entregan sus **2 conteos**; con uno queda
  **EN CURSO** y sin ninguno **PENDIENTE**.
- Arriba se ve el resumen: pasillos listos, en curso, pendientes y cuántos
  conteos faltan en total, con una barra de avance.
- Cuenta **personas distintas**: si la misma persona envía dos veces, cuenta
  una sola. Sirven tanto los reportes `.json` como los `.xlsx`.
- Abre en el día actual y tiene un selector para revisar cualquier otro día.
- Sólo el admin puede **Omitir** un pasillo en un día puntual (por ejemplo, si
  ese día no se contó). El pasillo pasa a **OMITIDO** y deja de sumar
  faltantes; se puede **Reactivar** cuando haga falta.

### Iconos de los pasillos

- Cada pasillo muestra un icono en el inicio, en el panel y en la pantalla de
  conteo. El icono se elige solo según el nombre: pasta, café, pan, lácteos,
  carnes, frutas, limpieza, perfumería, etc.
- En **Pasillos**, el botón **Icono** abre un selector para cambiarlo a mano.
  La elección se guarda en `registros/pasillos_config.json` y se comparte con
  todos los equipos. **Automático** vuelve a elegirlo por el nombre.

### Ajustes de pasillos compartidos

Los ajustes viven en `registros/pasillos_config.json` y **manda el servidor**:

- El inicio y el panel leen ese archivo al abrirse. Si un equipo tiene datos
  viejos guardados, se corrigen solos con lo que hay en el servidor.
- Al habilitar, renombrar o cambiar el icono de un pasillo se envía **sólo ese
  pasillo**. Así un equipo atrasado no deshace lo hecho desde un teléfono.
- Un pasillo deshabilitado no aparece en el inicio (sí en el panel, en gris).
- Al eliminar un pasillo se borran su catálogo y su ajuste, para que no vuelva
  a aparecer al sincronizar.
- Si una clave quedó guardada con otro formato (`"PARED 1 "` con espacio, por
  ejemplo), el servidor la alinea con el catálogo al arrancar.

## Seguridad

Estado actual del proyecto:

| Área | Estado |
|---|---|
| Rutas de archivos estáticos y descargas | ✅ restringidas al proyecto (`SEC-03`) |
| Nombres de archivo al escribir (avatares, reportes) | ✅ saneados (`SEC-05`) |
| Tamaño de las peticiones POST | ✅ límite de 5 MB (`SEC-10`) |
| Cabeceras de seguridad | ✅ `nosniff`, `DENY`, `no-referrer` y CSP (`SEC-12`) |
| Autenticación y autorización en el servidor | ✅ sesión + roles (`SEC-01`, `SEC-02`, `SEC-07`, `SEC-08`) |
| Contraseñas | ✅ scrypt en reposo; nunca se envían al cliente (`SEC-06`) |
| Migración de claves viejas | ✅ a hash al arrancar y al primer login |
| Permisos de los datos | ✅ carpetas `700`, archivos `600` |
| Cambio de contraseña | ✅ desde el perfil, con la clave actual |
| Cifrado en tránsito | ✅ HTTPS opcional con CA local (`FENIX_HTTPS=1`) |
| Productos en código ejecutable | ✅ datos en JSON, nunca se evalúan (`SEC-04`) |
| XSS en el panel | ✅ escape en cliente y validación en servidor (`SEC-09`) |
| Evaluación de expresiones | ✅ evaluador propio, sin `eval` ni `new Function` (`SEC-11`) |
| Recursos de terceros | ✅ Font Awesome, Inter, Chart.js, ExcelJS y FileSaver locales (`src/vendor/`) |

### Cómo funciona el acceso

- `POST /api/login` valida cédula y contraseña en el servidor y devuelve una
  cookie `HttpOnly`, `SameSite=Lax`, válida 12 horas.
- Las sesiones se guardan en `registros/sesiones.json` (solo hashes, permisos
  `600`). Reiniciar el servidor o desplegar una actualización ya **no** obliga a
  todos a volver a iniciar sesión.
- Si una cookie venció, el pasillo avisa «Tu sesión expiró» y vuelve al login
  en vez de fallar recién al enviar el reporte.
- La contraseña nunca llega al navegador ni se guarda en `localStorage`.
- `GET /api/users` exige sesión y devuelve solo nombre, cédula y rol.
- Las acciones de administración (roles, expulsiones, pasillos, historial)
  exigen rol `admin` en el servidor.
- El catálogo de productos vive en `src/products.json`. `src/products.js` es
  una plantilla: el servidor inyecta los datos serializados como JSON, así que
  un nombre de producto nunca se ejecuta como código.
- Todo texto que viene de usuarios, reportes o configuración se escapa antes
  de insertarse en el HTML (`src/seguridad.js`). El servidor además rechaza
  nombres con etiquetas HTML, avatares que no sean imágenes y pasillos con
  caracteres reservados.
- El panel tiene **Preferencias de inventario** (solo admin): modo de la
  calculadora y si se pide opinión al exportar. Se guardan en
  `registros/settings.json` y se aplican a todos los teléfonos.
- Los comentarios que dejan los trabajadores se guardan en
  `registros/feedback.json` y se leen en **Comentarios** (solo admin).
- Hay límite de 5 intentos fallidos por cédula y IP cada 5 minutos.
- Las contraseñas en texto plano de versiones anteriores se convierten a hash
  (`scrypt`) automáticamente al arrancar el servidor y también la primera vez
  que cada usuario inicia sesión.
- Cada usuario puede cambiar su contraseña desde **Mi Perfil → Cambiar
  contraseña**; el servidor pide la clave actual y cierra las demás sesiones.
- `registros/`, `inventarios base de datos/` y `reportes_enviados/` quedan con
  permisos `700` (carpetas) y `600` (archivos): solo el usuario que corre el
  servidor puede leerlos. Los archivos nuevos nacen con esos permisos.

Todos los recursos (tipografías, íconos y librerías de Excel y gráficos) se
sirven desde el propio servidor en `src/vendor/`: la aplicación funciona sin
Internet y no depende de CDNs. La política de seguridad de contenido (CSP) solo
permite recursos propios (`'self'`).

La calculadora y las sumas de reportes usan un evaluador aritmético propio
(`window.evaluarAritmetica` en `src/seguridad.js`), sin `eval` ni `new Function`.

**No exponer la aplicación a Internet por HTTP plano.** Para uso en red local,
activá HTTPS o limitá el acceso a una VLAN o SSID de confianza.

Ver `REVISION-SEGURIDAD.md` para el detalle y el plan de corrección.

## Licencia

Sin licencia definida.
