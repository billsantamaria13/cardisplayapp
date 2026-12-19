# Integrar el panel de usuarios con el bot de CarDisplayApp

Instrucciones para la sesión de Claude Code que tiene el código del servidor de licencias y del bot de Telegram (el Worker de Cloudflare con su base de datos D1, `servidor/` y `src/registro.js`).

## Objetivo

Que el dueño administre a sus clientes desde un **panel web** que use **la misma base de datos del bot**. No se crea ninguna base nueva: lo que se active en el panel o en Telegram debe ser lo mismo.

El diseño ya está hecho como prototipo. Está en el repositorio `billsantamaria13/cardisplayapp`:

- `prototipos/panel-usuarios/index.html`: el panel completo, con datos de ejemplo guardados en el navegador.
- `prototipos/panel-usuarios/logo-mini.jpg`: el logo.

Mientras el pull request 1 no se fusione, los archivos están en la rama `claude/vigilant-hypatia-i1kr7t`. Hay que conservar su aspecto: fondo azul marino, acentos cian, logo, hoja tipo Excel y cuadritos con emojis. Lo que cambia es que los datos de ejemplo se reemplazan por la base real.

## Antes de tocar nada

1. Lee el esquema real de D1 y cómo el Worker decide hoy cada cosa:
   - el vencimiento, el estado (activa o suspendida) y la cuenta de TV asignada;
   - la clave del cliente;
   - `tvPara`, `cinePara` y el resto de lo que devuelve la respuesta de licencia.
2. Haz un respaldo de D1 (`wrangler d1 export`) antes de cualquier migración.
3. No cambies lo que reciben los clientes ni la app Android sin preguntarle antes al dueño.
4. Si algo de este documento choca con cómo funciona el sistema hoy, pregúntale al dueño antes de decidir.

## Reglas de negocio que dio el dueño

- **Ya no hay planes.** Quien paga tiene acceso a la app; lo único que cuenta es la **fecha de vencimiento** y los **días que le quedan**.
  - El bot todavía pregunta por un plan (Prueba Pro, Pro pagado). Pregúntale al dueño si lo quitas también del bot. No lo quites sin confirmar.
- **Cuadritos por cliente**, que se encienden o apagan con un clic y resaltan en cian cuando están encendidos:
  - 📺 **TV**: apagado = la TV queda cortada (sin lista M3U de TV).
  - 🎬 **Películas**: apagado = las películas quedan cortadas.
  - ▶️ **YouTube sin anuncios**: viene apagado y se enciende solo a quien lo paga. YouTube con anuncios lo tienen todos y no se toca.
  - Si no existen columnas para esto, agrégalas con una migración. Valores por defecto: TV y Películas según el comportamiento actual, YouTube sin anuncios apagado. Haz que el Worker respete TV y Películas.
  - Para que "sin anuncios" funcione dentro de la app puede hacer falta un cambio en la app Android. Si es así, avísale al dueño antes de hacerlo.
- **Renovar**: botón **+30 días** y botón **+ días** (atajos 7, 15, 30, 60, 90 o un número libre). Si el cliente ya está vencido, los días se cuentan desde hoy; si no, desde su vencimiento.
- **El "usuario M3U" es solo informativo.** En este sistema es la **cuenta de TV** asignada (por ejemplo, la lista con cupos). Se muestra al final de la fila.
- **El cliente se identifica por su número de celular** (el "usuario" del bot), no por su @ de Telegram. Cambia la columna Telegram del prototipo por el celular.

## Qué construir

### 1. El panel dentro del mismo Worker

- Sirve el panel en `/panel` desde el mismo Worker y con la misma base D1.
- Protégelo con contraseña de administrador:
  - guarda la contraseña como secreto del Worker (`PANEL_CLAVE`), nunca en el código;
  - usa una cookie de sesión firmada, `HttpOnly`, `Secure` y `SameSite=Strict`;
  - limita los intentos de inicio de sesión.
- Todas las rutas `/panel/api/*` exigen esa sesión.
- Todo valor que venga de la base se muestra como texto, escapado, nunca como HTML.

### 2. Vistas (las mismas del prototipo)

- **Resumen**:
  - cuántos clientes están activos, vencen en 7 días, están vencidos o suspendidos;
  - cuántos activos tienen TV, Películas y YouTube sin anuncios;
  - altas por mes;
  - quién vence en los próximos 14 días, con botones +30 días y + días.
- **Activos** y **Todos**: una hoja tipo Excel con estas columnas:
  - número de fila, nombre, celular, vence, días (amarillo si quedan 7 o menos, rojo si venció) y estado;
  - los cuadritos 📺 🎬 ▶️;
  - +30 días, + días y Editar;
  - al final, como dato informativo: placa, automóvil y cuenta de TV.

  Incluye búsqueda por nombre, celular, placa o cuenta, filtro por estado y botón para copiar en CSV.
- **Cupos de TV**: cada cuenta con usados/total y los libres, como lo calcula hoy el bot.
- **Editar cliente**: nombre, celular, placa, automóvil, cuenta de TV, vencimiento, estado (activa o suspendida) y notas.

### 3. Formulario "Activar"

- **Campos**:
  - nombre, celular, placa y automóvil (las mismas opciones que ofrece el bot);
  - cuenta de TV (solo las que tienen cupo, o "sin TV");
  - días de acceso (30 por defecto, con atajos 30, 60, 90, 180 y 365);
  - los cuadritos 📺 🎬 ▶️.
- **Reutiliza la misma lógica con la que el bot crea clientes.** La clave, las validaciones (por ejemplo, el formato de placa) y el mensaje de bienvenida deben salir igual que en Telegram. No dupliques esa lógica.
- **Al activar**, muestra el mensaje de bienvenida listo para reenviar, con un botón **Copiar**.

### 4. Avisos al dueño por Telegram

- Usa el mismo bot y el token que el Worker ya tiene como secreto.
- **Resumen diario** a las 8:00 a. m. hora de Bogotá, con un Cron Trigger (13:00 UTC). Incluye quién vence hoy, quién vence en 1 a 3 días y quién venció ayer. Si no hay nadie, no se envía nada.
- **Aviso inmediato** cada vez que se active, renueve o suspenda a alguien desde el panel.
- **Chat del dueño**: si el bot ya tiene guardado el ID del administrador, úsalo. Si no, obtenlo cuando el dueño le escriba `/start` al bot y guárdalo como secreto (`ADMIN_CHAT_ID`).

## Cómo terminar

1. Prueba todo en local con `wrangler dev`:
   - iniciar sesión;
   - listar clientes, encender y apagar cuadritos, renovar;
   - activar un cliente de prueba;
   - el resumen diario, ejecutando el cron a mano.

   Borra después el cliente de prueba.
2. Despliega solo cuando el dueño lo confirme.
3. Sube el código del servidor a GitHub (sin `.dev.vars` ni claves) para que el panel quede versionado.
4. Explícale al dueño, en español y con pasos sencillos:
   - la dirección del panel;
   - cómo poner su contraseña (`wrangler secret put PANEL_CLAVE`);
   - qué cambió en el bot.
