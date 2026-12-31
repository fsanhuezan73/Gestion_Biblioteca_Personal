# Deploy en Render + Vercel

## 1) Preparación previa

Asegúrate de tener:
- repo en GitHub
- cuenta en Render
- cuenta en Vercel
- un backend Oracle disponible con las credenciales correctas

## 2) Backend en Render

### Opción A: desplegar desde el repo raíz

Crea un Web Service en Render con:
- Nombre: `biblioteca-personal-api`
- Root directory: `backend`
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

Añade estas variables de entorno en Render:

```env
APP_ENV=production
ALLOWED_ORIGINS=https://biblioteca-personal.site
ORACLE_USER=tu_usuario
ORACLE_PASSWORD=tu_password
ORACLE_DSN=tu_dsn
ORACLE_WALLET_DIR=
ORACLE_WALLET_PASSWORD=
ORACLE_WALLET_BASE64=zip_del_wallet_en_base64
JWT_SECRET_KEY=tu_secret_largo_y_seguro
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Recomendaciones con IA (secretos: pegarlos directamente en Render):

```env
GEMINI_API_KEY=clave_de_google_ai_studio
GROQ_API_KEY=clave_de_groq
AI_PROVIDER_ORDER=gemini,groq
AI_DAILY_LIMIT=5
```

`AI_GEMINI_MODEL` (`gemini-3.5-flash-lite`) y `AI_GROQ_MODEL`
(`openai/gpt-oss-120b`) tienen valor por defecto. Sin ninguna clave, la sección
«Para ti» responde que no está configurada. La migración 009 debe estar
aplicada antes de desplegar este código.

### Importante
- `ALLOWED_ORIGINS` debe incluir exactamente el dominio público del frontend en Vercel.
- El dominio canónico de producción es `https://biblioteca-personal.site`.
- `https://www.biblioteca-personal.site` redirige al dominio canónico.
- Si tu app se sirve desde `https://<proyecto>.vercel.app`, usa ese valor.
- Render no puede leer una ruta de tu Mac. Deja `ORACLE_WALLET_DIR` vacío y define
	`ORACLE_WALLET_BASE64` con el ZIP del wallet codificado en Base64.

En macOS, genera el valor sin imprimirlo en pantalla:

```bash
cd Wallet
zip -r -q ../oracle-wallet.zip wallet
base64 < ../oracle-wallet.zip | tr -d '\n' | pbcopy
rm ../oracle-wallet.zip
```

Después pega el contenido del portapapeles en el valor secreto `ORACLE_WALLET_BASE64` de Render.

## 3) Frontend en Vercel

Importa el repo en Vercel y configura:
- Framework: Vite
- Root directory: `frontend`
- Build command: `npm run build`
- Output directory: `dist`
- Rama de producción: `main` (Settings → Environments → Production → Branch Tracking)

**Importante:** la rama de producción debe ser `main`, igual que en Render. Hasta el 23 de noviembre
de 2026 estaba configurada como `development`, así que cada merge a `development` se publicaba en
`biblioteca-personal.site` antes que la API y las migraciones. Si cambias esa rama, vuelve a
desplegar en producción el último commit de `main` y confirma que los merges a `development`
generan solo despliegues Preview.

Añade esta variable de entorno:

```env
VITE_API_URL=https://tu-backend.onrender.com/api/v1
```

## 4) Comprobar que todo funciona

1. Accede al frontend desplegado
2. Intenta registrarte o iniciar sesión
3. Prueba crear un libro
4. Verifica que las peticiones van al backend en Render
5. Comprueba que `/health` del backend responde bien

## 5) CORS y local

Tu entorno local sigue funcionando porque:
- `ALLOWED_ORIGINS` solo se usa en producción
- el frontend local usa `http://localhost:8000/api/v1` por defecto
- el backend local sigue aceptando localhost por defecto

## 6) URL pública esperada

- Frontend: `https://biblioteca-personal.site`
- Backend: `https://biblioteca-personal-api.onrender.com/docs`

## 7) Si falla algo

Revisa:
- que el backend esté escuchando en `$PORT`
- que `ALLOWED_ORIGINS` coincida exactamente con el sitio de Vercel
- que `VITE_API_URL` apunte al backend real
- que Oracle acepte conexiones desde Render
- que `JWT_SECRET_KEY` esté definido

## Keepalive de Oracle Always Free

Oracle detiene una Autonomous Database Always Free tras **7 días** sin
conexiones que ejecuten SQL (y la elimina tras 90 días detenida). El workflow
`testdb-keepalive.yml` del repositorio privado
[`fsanhuezan73/oracle-keepalive`](https://github.com/fsanhuezan73/oracle-keepalive)
llama todos los días a `GET /health/db`, que ejecuta `SELECT 1 FROM DUAL`.
Las credenciales de Oracle de esta aplicación permanecen solo en Render.

Activación (una sola vez):

1. Generar un token sin mostrarlo en pantalla:

   ```bash
   openssl rand -hex 32 | pbcopy
   ```

2. En Render → servicio `biblioteca-personal-api` → Environment, crear
   `HEALTHCHECK_TOKEN` con ese valor y redesplegar. Sin token el endpoint
   responde 404.
3. En el repositorio `oracle-keepalive` → Settings → Secrets and variables →
   Actions:
   - Secret `HEALTHCHECK_TOKEN`: el mismo valor.
   - Variable `HEALTHCHECK_URL`: `https://<tu-api>.onrender.com/health/db`.
4. En la pestaña Actions de ese repositorio, ejecutar **TESTDB keepalive** con
   *Run workflow* y verificar `HTTP 200`.

Si la base no responde, el workflow falla y GitHub envía un correo: iniciar la
base en OCI. El workflow está en un repositorio privado porque GitHub desactiva
los workflows programados de los repos públicos tras 60 días sin actividad.
Como respaldo opcional se puede configurar un
monitor externo (p. ej. cron-job.org) contra la misma URL con el header
`X-Health-Token`.
