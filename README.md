# Trabajo práctico 15 - Reservas con permisos y formularios protegidos

Aplicación web y API REST para administrar reservas de salas. Continúa el proyecto de la Unidad 14 e incorpora **propiedad de las reservas**, **protección CSRF**, **límite de intentos de ingreso** y **cabeceras de seguridad con Helmet**.

Las consultas siguen siendo públicas. Las cuentas, las sesiones y todas las operaciones de escritura quedan protegidas.

## 1. Tecnologías utilizadas

- Node.js `20.19.0` o superior.
- Express 5 para el servidor web y la API.
- EJS y `express-ejs-layouts` para las vistas.
- MongoDB Atlas y Mongoose para la persistencia.
- `bcryptjs` para el hash de contraseñas.
- `express-session` y `connect-mongo` para sesiones persistidas en MongoDB.
- `helmet` para cabeceras de seguridad.
- `express-rate-limit` para limitar los intentos de ingreso.
- `morgan` para el registro de solicitudes.
- ESLint y Prettier para las comprobaciones de código.

## 2. Funcionalidades

### Reservas

- Listar reservas y consultar el detalle de una reserva.
- Buscar por fragmento del nombre del estudiante.
- Filtrar por sala, ordenar por estudiante o cantidad de personas y paginar resultados.
- Crear, editar, cambiar parcialmente el estado y eliminar reservas.
- Validar fechas, cantidades, salas, turnos y estados.

Valores admitidos:

- Salas: `Sala Norte`, `Sala Sur`, `Sala Multimedia`.
- Turnos: `Mañana`, `Tarde`, `Noche`.
- Estados: `Pendiente`, `Confirmada`, `Rechazada`.
- Cantidad de personas: número entero entre 1 y 6.

Al crear una reserva, el servidor asigna el estado inicial `Pendiente`.

### Cuentas y sesiones

- Registro de cuentas con email único.
- Normalización del email: se eliminan espacios externos y se convierte a minúsculas.
- Contraseña de al menos 12 caracteres y un máximo de 72 bytes.
- La contraseña se guarda como hash con `bcryptjs`; nunca en texto plano.
- Inicio y cierre de sesión.
- La respuesta pública del usuario contiene solamente `id` y `email`.
- El registro no inicia sesión automáticamente.

### Permisos y privacidad

- Toda reserva tiene un `propietario` obligatorio que referencia a `Usuario`.
- El propietario se toma de la sesión al crear; nunca de un campo enviado por el cliente.
- Solo la cuenta creadora puede reemplazar, modificar parcialmente o eliminar su reserva.
- Las acciones de escritura solo se muestran en las reservas propias.
- Existe una lectura privada de la cuenta creadora mediante `populate`, con selección únicamente del email.
- El listado de reservas no publica el email de la cuenta ni el hash de la contraseña.

### Protección de formularios y cabeceras

- Token CSRF ligado a la sesión en todas las escrituras, incluidos registro, login y logout.
- En la web se envía en el campo oculto `_csrf`.
- En la API se envía en la cabecera `X-CSRF-Token`.
- El token se obtiene con `GET /api/auth/csrf`.
- Límite compartido entre el login web y el login de la API: cinco fallos en quince minutos por IP y respuesta `429` a partir del sexto intento.
- Helmet configurado sin romper CSS, JavaScript local ni formularios.

## 3. Requisitos previos

Antes de ejecutar el proyecto, instalar:

1. Node.js `20.19.0` o superior y npm.
2. Una cuenta de MongoDB Atlas con un clúster disponible.
3. Acceso de red configurado en Atlas para la dirección IP desde la que se ejecuta el proyecto.

## 4. Instalación

Desde la carpeta del proyecto:

```bash
npm ci
```

El comando instala las dependencias declaradas en `package-lock.json`.

## 5. Configuración del entorno

Crear un archivo `.env` en la raíz tomando como referencia `.env.example`:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u15?retryWrites=true&w=majority
SESSION_SECRET=CAMBIAR_POR_UN_SECRETO_ALEATORIO_DE_32_CARACTERES_O_MAS
```

Variables:

| Variable         | Uso                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------ |
| `PORT`           | Puerto local del servidor. Por defecto `3000`.                                       |
| `NODE_ENV`       | `development` para las pruebas locales con HTTP.                                     |
| `MONGODB_URI`    | Cadena de conexión de MongoDB Atlas. La base de esta unidad es `reservas_salas_u15`. |
| `SESSION_SECRET` | Secreto aleatorio de al menos 32 caracteres, estable entre reinicios.                |

### Base de datos

La base de esta unidad es **`reservas_salas_u15`** en Atlas Free. No se debe reutilizar ni borrar la base de la unidad anterior. `.env.example` ya referencia el nombre correcto.

Si el archivo `.env` local todavía apunta a `reservas_salas_u14`, cambiá el nombre de la base a `reservas_salas_u15` y cargá los datos de prueba en la base nueva.

### Generar `SESSION_SECRET`

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copiar el resultado en `.env`. No compartir ni subir este archivo al repositorio.

## 6. Ejecución local

```bash
npm start
```

Si la conexión con MongoDB es correcta, la terminal informa:

```text
Conexión con MongoDB establecida.
Aplicación disponible en http://localhost:3000
```

También se puede comprobar la conexión sin iniciar el servidor:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

Para detener el servidor, presionar `Ctrl + C`.

## 7. Estructura del proyecto

```text
tp-15-salas-permisos-mongodb/
├── datos/
│   └── reservas.json
├── public/
│   ├── css/
│   │   └── estilos.css
│   ├── img/
│   └── js/
│       └── app.js
├── scripts/
│   ├── comprobar-conexion.js
│   ├── crear-reserva.js
│   ├── listar-reservas.js
│   └── validar-reserva.js
├── src/
│   ├── config/
│   │   ├── base-datos.js
│   │   ├── entorno.js
│   │   └── sesion.js
│   ├── controladores/
│   │   ├── auth.js
│   │   └── reservas.js
│   ├── middleware/
│   │   ├── autenticacion.js
│   │   ├── cambios-reservas.js
│   │   ├── csrf.js
│   │   ├── errores.js
│   │   ├── limite-ingreso.js
│   │   ├── reservas.js
│   │   └── solicitudes.js
│   ├── modelos/
│   │   ├── reserva.js
│   │   └── usuario.js
│   ├── rutas/
│   │   ├── auth.js
│   │   ├── reservas-api.js
│   │   └── reservas.js
│   ├── servicios/
│   │   ├── criterios-reservas.js
│   │   ├── reservas-mongo.js
│   │   ├── reservas.js
│   │   └── usuarios.js
│   ├── app.js
│   ├── archivos.js
│   └── index.js
├── views/
│   ├── auth/
│   ├── layouts/
│   ├── partials/
│   └── reservas/
├── .env.example
├── eslint.config.js
├── package.json
├── package-lock.json
└── README.md
```

## 8. Regla de propiedad

La propiedad se resolvió de la siguiente manera:

1. El modelo `Reserva` tiene un campo `propietario` obligatorio, inmutable y con referencia al modelo `Usuario`.
2. La creación usa `req.session.usuario.id`. El campo `propietario` que pudiera enviar el cliente se ignora.
3. La comprobación común está en `src/servicios/reservas-mongo.js`, en `comprobarPropiedad(id, usuarioId)`.
4. Esa comprobación valida el identificador, la sesión, la existencia del registro y que el usuario sea el dueño.
5. Las escrituras filtran siempre por identificador **y** propietario:
   - `PUT`: reemplaza los campos editables y conserva el propietario de la sesión.
   - `PATCH`: solo admite `personas` y `estado`; no permite cambiar el propietario.
   - `DELETE`: elimina únicamente si coinciden identificador y propietario.
6. La API distingue:
   - `401` cuando falta la sesión.
   - `403` cuando la sesión existe pero la cuenta no es dueña.
   - `400` para entrada inválida.
   - `404` para un registro inexistente.
7. La web redirige al login con `303` cuando falta la sesión y muestra una página de error `403` cuando la cuenta no tiene permiso.
8. Las vistas de listado y detalle muestran las acciones de edición, cambio de estado y eliminación únicamente en las reservas propias.

### Lectura privada de la cuenta creadora

La ruta del autor usa `populate("propietario", "email")` y devuelve solamente:

```json
{
  "autor": {
    "id": "identificador-de-la-cuenta",
    "email": "cuenta@example.com"
  }
}
```

La página EJS equivalente está disponible solo para el propietario. Si la cuenta relacionada ya no existe, la vista muestra un mensaje comprensible y no un error de plantilla.

### Reservas heredadas sin propietario

Una reserva creada antes de incorporar el campo `propietario` puede seguir existiendo en la base. En ese caso:

- Sigue siendo consultable en el listado y en el detalle.
- No se asigna automáticamente a la cuenta que esté activa.
- No muestra acciones de escritura.
- Las rutas de edición, cambio de estado y eliminación responden `403`.

Si se decide conservarlas, la migración debe ser una operación explícita y fuera de la aplicación. En esta base, las reservas heredadas que se conservaron se migraron manualmente a una cuenta de prueba. La aplicación no implementa ninguna asignación automática.

## 9. Sesiones, cookies y CSRF

### Cookies y sesiones

- Cookie de sesión: `reservas.sid`.
- `HttpOnly: true`.
- `SameSite: Lax`.
- `Secure` se activa cuando `NODE_ENV=production`.
- Duración: una hora.
- Las sesiones se guardan en la colección `sesiones` de MongoDB mediante `connect-mongo`.

### Secuencia del token CSRF

1. El cliente hace `GET /api/auth/csrf` y conserva la cookie de sesión.
2. El servidor devuelve un token de 64 caracteres hexadecimales ligado a esa sesión.
3. El cliente envía el token:
   - En la web, en el campo oculto `_csrf` de cada formulario `POST`.
   - En la API, en la cabecera `X-CSRF-Token`.
4. El middleware compara el token recibido con el de la sesión usando `timingSafeEqual`.
5. Si el token falta o no coincide, responde `403` y no ejecuta la escritura.
6. Antes de los validadores del recurso, el campo `_csrf` se elimina del cuerpo.
7. El login regenera la sesión. Por eso el cliente debe volver a pedir el token con `GET /api/auth/csrf` después de ingresar.
8. El logout destruye la sesión; el token anterior deja de ser válido.

La protección se aplica a todas las escrituras, incluidos registro, login y logout.

### Límite de intentos

El límite se aplica a `/auth/login` y `/api/auth/login` con una misma instancia de `express-rate-limit`:

- Ventana: 15 minutos.
- Máximo: 5 fallos por IP.
- A partir del sexto intento fallido: `429`.
- Los ingresos exitosos no se cuentan.
- El contador se guarda en memoria del proceso. No es el almacenamiento de sesiones y se reinicia al reiniciar el servidor.
- Varias personas pueden compartir una misma IP; en ese caso comparten el contador.

### Helmet

Se aplican las cabeceras de seguridad de Helmet, incluida una política CSP compatible con los CSS, el JavaScript local y los formularios del proyecto. En desarrollo no se fuerza HTTPS. La configuración de HTTPS y proxy de producción queda para la Unidad 17.

## 10. Rutas web

| Método | Ruta                     | Acceso             | Función                            |
| ------ | ------------------------ | ------------------ | ---------------------------------- |
| GET    | `/`                      | Público            | Página de inicio.                  |
| GET    | `/estado`                | Público            | Estado del servicio.               |
| GET    | `/auth/registro`         | Público            | Formulario de registro.            |
| POST   | `/auth/registro`         | Público + CSRF     | Crear una cuenta.                  |
| GET    | `/auth/login`            | Público            | Formulario de ingreso.             |
| POST   | `/auth/login`            | Público + CSRF     | Iniciar sesión.                    |
| POST   | `/auth/salir`            | Autenticado + CSRF | Cerrar la sesión.                  |
| GET    | `/reservas`              | Público            | Listar, buscar, filtrar y paginar. |
| GET    | `/reservas/:id`          | Público            | Ver el detalle.                    |
| GET    | `/reservas/nueva`        | Autenticado        | Mostrar el formulario de alta.     |
| POST   | `/reservas`              | Autenticado + CSRF | Crear una reserva.                 |
| GET    | `/reservas/:id/editar`   | Dueño              | Mostrar el formulario de edición.  |
| POST   | `/reservas/:id/editar`   | Dueño + CSRF       | Guardar la edición.                |
| GET    | `/reservas/:id/estado`   | Dueño              | Mostrar el cambio de estado.       |
| POST   | `/reservas/:id/estado`   | Dueño + CSRF       | Actualizar el estado.              |
| GET    | `/reservas/:id/eliminar` | Dueño              | Mostrar la confirmación.           |
| POST   | `/reservas/:id/eliminar` | Dueño + CSRF       | Eliminar la reserva.               |
| GET    | `/reservas/:id/autor`    | Dueño              | Ver la cuenta creadora.            |

Si falta la sesión en una ruta web protegida, la respuesta es `303` hacia `/auth/login`. Si la sesión existe pero la cuenta no es dueña, se muestra una página `403`.

## 11. Rutas de la API

Todas las rutas usan el prefijo `/api`.

### Autenticación

| Método | Ruta             | Acceso            | Respuesta                                      |
| ------ | ---------------- | ----------------- | ---------------------------------------------- |
| GET    | `/auth/csrf`     | Público           | Token CSRF de la sesión actual.                |
| POST   | `/auth/registro` | Público + CSRF    | `201` con `id` y `email`.                      |
| POST   | `/auth/login`    | Público + CSRF    | `200` con `id` y `email`; establece la cookie. |
| GET    | `/auth/sesion`   | Con sesión        | `200` con el usuario; `401` sin sesión.        |
| POST   | `/auth/salir`    | Con sesión + CSRF | `204`; elimina la cookie.                      |

### Reservas

| Método | Ruta                  | Acceso            | Función                                |
| ------ | --------------------- | ----------------- | -------------------------------------- |
| GET    | `/reservas`           | Público           | Listar; admite `sala` y `orden`.       |
| GET    | `/reservas/consultar` | Público           | Buscar, filtrar, ordenar y paginar.    |
| GET    | `/reservas/:id`       | Público           | Consultar una reserva.                 |
| GET    | `/reservas/:id/autor` | Dueño             | Leer la cuenta creadora sin hash.      |
| POST   | `/reservas`           | Con sesión + CSRF | Crear una reserva.                     |
| PUT    | `/reservas/:id`       | Dueño + CSRF      | Reemplazar los siete campos editables. |
| PATCH  | `/reservas/:id`       | Dueño + CSRF      | Actualizar `personas` o `estado`.      |
| DELETE | `/reservas/:id`       | Dueño + CSRF      | Eliminar una reserva.                  |

Códigos esperados:

- `401`: falta la sesión.
- `403`: la sesión existe pero la cuenta no es dueña, o falta/venció el token CSRF.
- `400`: entrada inválida.
- `404`: registro inexistente.
- `429`: límite de intentos de login superado.

Para `PATCH`, enviar únicamente el campo que se desea modificar:

```json
{
  "estado": "Confirmada"
}
```

Para `PUT`, enviar exactamente los siete campos editables:

```json
{
  "estudiante": "Ana Pérez",
  "email": "ana@example.com",
  "sala": "Sala Norte",
  "fecha": "2026-12-15",
  "turno": "Mañana",
  "personas": 3,
  "estado": "Pendiente"
}
```

No se debe enviar `propietario`: lo asigna el servidor desde la sesión.

## 12. Secuencia de pruebas con Postman

Crear un entorno con `baseUrl`, `csrfToken` e `idReserva`. Habilitar el administrador de cookies y no incluir valores privados en una colección exportada.

1. `GET {{baseUrl}}/api/auth/csrf`: guardar el token y conservar la cookie.
2. `POST {{baseUrl}}/api/auth/registro`: enviar una cuenta ficticia en JSON y `X-CSRF-Token`.
3. `POST {{baseUrl}}/api/auth/login`: ingresar con las mismas credenciales y el token. Esperar `200`.
4. `GET {{baseUrl}}/api/auth/csrf`: guardar el token de la sesión nueva.
5. `POST {{baseUrl}}/api/reservas`: enviar los campos válidos sin `propietario`. Esperar `201` y guardar `idReserva`.
6. `PUT /api/reservas/{{idReserva}}` con los siete campos; `PATCH` con una modificación permitida; `DELETE` sobre una reserva descartable. Usar el token y comprobar `200`, `200` y `204`.
7. Cerrar sesión con token. Obtener un token anónimo, ingresar con la otra cuenta y obtener un token nuevo. Repetir `PUT`, `PATCH` y `DELETE` sobre una reserva de la primera cuenta: esperar `403` y comprobar que los datos no cambiaron.
8. Quitar el token en una escritura: esperar `403`. Para demostrar `401` anónimo, usar el token de una sesión anónima y no iniciar sesión.
9. Repetir las altas y las operaciones desde el navegador usando los formularios web.

La API conserva sus verbos. La web usa los `POST` equivalentes de las unidades anteriores; no se introdujo `method-override`.

## 13. Matriz de resultados

Las pruebas se ejecutaron con dos cuentas ficticias, una reserva descartable y datos de ejemplo. No se usaron contraseñas reales.

| Evidencia                        | Método o formulario                                                                         | Cuenta   | Esperado                 | Obtenido             | Verificación                                |
| -------------------------------- | ------------------------------------------------------------------------------------------- | -------- | ------------------------ | -------------------- | ------------------------------------------- |
| Consulta web sin login           | `GET /reservas?q=Alumno&sala=Sala Norte&orden=personas-asc&limite=5&pagina=1`               | Anónima  | `200` con resultados     | `200`                | Texto, filtro, orden y paginación visibles  |
| Consulta API sin login           | `GET /api/reservas/consultar?q=Alumno&sala=Sala Norte&orden=personas-asc&pagina=1&limite=5` | Anónima  | `200` con datos          | `200`                | JSON con datos y total                      |
| Alta API                         | `POST /api/reservas`                                                                        | Cuenta A | `201` y dueño A          | `201` y dueño A      | Propietario asignado desde la sesión        |
| Alta web                         | `POST /reservas`                                                                            | Cuenta A | `302` y dueño A          | `302` y dueño A      | Propietario asignado desde la sesión        |
| `PUT` propio                     | `PUT /api/reservas/:id`                                                                     | Cuenta A | `200`                    | `200`                | Datos actualizados y propietario conservado |
| `PATCH` propio                   | `PATCH /api/reservas/:id`                                                                   | Cuenta A | `200` y estado nuevo     | `200` y `Confirmada` | Estado actualizado                          |
| `DELETE` propio                  | `DELETE /api/reservas/:id`                                                                  | Cuenta A | `204`                    | `204`                | Reserva descartable eliminada               |
| `PUT` ajeno                      | `PUT /api/reservas/:id`                                                                     | Cuenta B | `403`                    | `403`                | Datos sin cambios                           |
| `PATCH` ajeno                    | `PATCH /api/reservas/:id`                                                                   | Cuenta B | `403`                    | `403`                | Estado sin cambios                          |
| `DELETE` ajeno                   | `DELETE /api/reservas/:id`                                                                  | Cuenta B | `403`                    | `403`                | Reserva conservada                          |
| URL directa de edición ajena     | `GET /reservas/:id/editar`                                                                  | Cuenta B | `403`                    | `403`                | Página “Acción no disponible”               |
| Token ausente                    | `POST /api/reservas` sin `X-CSRF-Token`                                                     | Cuenta A | `403`                    | `403`                | No se crea la reserva                       |
| Token anterior al login          | `POST /api/reservas` con token anónimo                                                      | Cuenta B | `403`                    | `403`                | El token viejo no sirve                     |
| Anónimo con token                | `PATCH /api/reservas/:id`                                                                   | Anónima  | `401`                    | `401`                | Falta la sesión                             |
| Web sin sesión                   | `GET /reservas/:id/editar`                                                                  | Anónima  | `303` a `/auth/login`    | `303`                | Redirección correcta                        |
| Autor en API                     | `GET /api/reservas/:id/autor`                                                               | Cuenta A | `200` con `id` y `email` | `200`                | Sin `claveHash`                             |
| Autor en EJS                     | `GET /reservas/:id/autor`                                                                   | Cuenta A | `200` con email          | `200`                | Email visible solo para el dueño            |
| Autor ajeno en API               | `GET /api/reservas/:id/autor`                                                               | Cuenta B | `403`                    | `403`                | Lectura privada protegida                   |
| Autor ajeno en EJS               | `GET /reservas/:id/autor`                                                                   | Cuenta B | `403`                    | `403`                | Lectura privada protegida                   |
| Reserva heredada consultable     | `GET /reservas/:id`                                                                         | Anónima  | `200`                    | `200`                | Visible en el detalle                       |
| Reserva heredada no editable     | `GET /reservas/:id/editar`                                                                  | Cuenta A | `403`                    | `403`                | Sin propietario no hay escritura            |
| Reserva heredada no autoasignada | Consulta directa a MongoDB                                                                  | —        | `propietario` vacío      | Vacío                | La aplicación no la asigna sola             |
| Entrada inválida                 | `GET /api/reservas?orden=invalido`                                                          | Anónima  | `400`                    | `400`                | JSON de error                               |
| Identificador inexistente        | `GET /api/reservas/:id`                                                                     | Anónima  | `404`                    | `404`                | JSON de error                               |
| Cinco fallos y sexto intento     | `POST /auth/login` y `/api/auth/login`                                                      | Anónima  | `401` × 5 y luego `429`  | `401` × 5 y `429`    | Contador compartido entre web y API         |
| Cabeceras de seguridad           | `GET /`                                                                                     | Anónima  | CSP y `nosniff`          | Presentes            | Helmet activo                               |
| CSS y JS locales                 | `GET /css/estilos.css` y `GET /js/app.js`                                                   | Anónima  | `200`                    | `200`                | Recursos disponibles                        |
| Auditoría de dependencias        | `npm audit --audit-level=low`                                                               | —        | Sin avisos relevantes    | `0 vulnerabilities`  | Sin acciones incompatibles                  |

### Observaciones de las pruebas

- El `PUT` conserva el propietario de la sesión y no permite cambiarlo desde el cuerpo.
- El `PATCH` solo acepta `personas` y `estado`; cualquier otro campo devuelve `400`.
- Las operaciones ajenas devuelven `403` sin modificar los datos.
- El token CSRF se renueva al iniciar sesión; reutilizar el token anterior devuelve `403`.
- El límite de intentos es compartido por el login web y el de la API. Al reiniciar el servidor se reinicia el contador en memoria.

## 14. Comprobaciones de código

```bash
npm run check
```

Ejecuta la comprobación de formato con Prettier y el análisis estático con ESLint.

También se pueden ejecutar por separado:

```bash
npm run format:check
npm run lint
npm audit --audit-level=low
```

Para aplicar el formato automáticamente:

```bash
npm run format
```

## 15. Entregables y seguridad

- Entregar la URL del repositorio de GitHub.
- Incluir código, vistas, archivos estáticos, `package.json`, `package-lock.json`, `.env.example` y este README.
- Excluir `node_modules`, `.env`, secretos, cookies, tokens y URI privadas.
- Usar datos ficticios en las pruebas y en las evidencias.
- No se requiere despliegue.

## 16. Alcance

Este trabajo implementa la regla de propiedad, la lectura privada del autor, la protección CSRF, el límite de intentos y las cabeceras de Helmet. No se implementan roles, administración de usuarios, recuperación de contraseñas, JWT, nuevas entidades ni integraciones externas.

La configuración de HTTPS y proxy para producción corresponde a la Unidad 14.