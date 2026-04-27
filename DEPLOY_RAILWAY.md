# 🚀 LiNKey PRO - Despliegue en Railway.app

**Guía Completa Paso a Paso para Desplegar tu API NestJS**

---

## 📋 REQUISITOS PREVIOS

Antes de comenzar, asegúrate de tener:

- ✅ **Cuenta en railway.app** (gratuita, sin tarjeta de crédito requerida)
- ✅ **Proyecto NestJS listo**: `/home/ubuntu/linkey-api/`
- ✅ **Git instalado** en tu computadora: `git --version`
- ✅ **Cuenta en GitHub** (con acceso al repositorio o para crear uno)
- ✅ **Credenciales de Supabase**: DATABASE_URL obtenida
- ✅ **Node.js 18+** instalado localmente (para verificaciones)

**Tiempo total estimado: 15-20 minutos**

---

## ⚙️ PASO 1: Preparar el Proyecto (5 minutos)

### 1.1 Verificar que `package.json` tenga el script "start"

```bash
cd /home/ubuntu/linkey-api/
cat package.json | grep -A 5 '"scripts"'
```

**Debe contener algo como:**
```json
"scripts": {
  "start": "node dist/main.js",
  "dev": "nest start --watch",
  "build": "nest build",
  "test": "jest"
}
```

Si no existe `"start"`, agrégalo manualmente:

```bash
# Edita package.json y agrega bajo "scripts":
"start": "node dist/main.js"
```

### 1.2 Verificar que existe `Dockerfile` (IMPORTANTE)

```bash
ls -la /home/ubuntu/linkey-api/Dockerfile
```

**Si NO existe, crea uno:**

```bash
cat > /home/ubuntu/linkey-api/Dockerfile << 'EOF'
FROM node:18-alpine

WORKDIR /app

# Copiar package.json y package-lock.json
COPY package*.json ./

# Instalar dependencias
RUN npm ci

# Copiar código fuente
COPY . .

# Build
RUN npm run build

# Exponer puerto
EXPOSE 3000

# Comando de inicio
CMD ["npm", "start"]
EOF
```

### 1.3 Crear archivo `.dockerignore` (para optimizar el build)

```bash
cat > /home/ubuntu/linkey-api/.dockerignore << 'EOF'
node_modules
npm-debug.log
dist
.git
.gitignore
.env.local
.env.*.local
EOF
```

### 1.4 Crear archivo `.railway.json` (opcional, pero recomendado)

```bash
cat > /home/ubuntu/linkey-api/.railway.json << 'EOF'
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "dockerfile"
  },
  "deploy": {
    "startCommand": "npm start",
    "restartPolicyMaxRetries": 5
  }
}
EOF
```

### 1.5 Verificar que el proyecto compila localmente

```bash
cd /home/ubuntu/linkey-api/
npm install
npm run build
```

**Esperado**: `✓ Build successful` (sin errores)

---

## 📤 PASO 2: Subir el Proyecto a GitHub

### 2.1 Crear repositorio en GitHub (si no existe)

1. Ve a **https://github.com/new**
2. **Repository name**: `linkey-api`
3. **Description**: "API NestJS para LiNKey PRO"
4. **Visibility**: Public
5. Haz clic en **"Create repository"**

### 2.2 Subir tu proyecto a GitHub

```bash
cd /home/ubuntu/linkey-api/

# Inicializar git (si no está inicializado)
git init

# Agregar GitHub como remoto (reemplaza TU_USUARIO)
git remote add origin https://github.com/TU_USUARIO/linkey-api.git

# Configurar rama principal
git branch -M main

# Crear archivo .gitignore
cat > .gitignore << 'EOF'
node_modules/
dist/
.env
.env.local
*.log
.DS_Store
EOF

# Agregar todos los archivos
git add .

# Commit inicial
git commit -m "Initial commit: NestJS API for LiNKey PRO"

# Subir a GitHub
git push -u origin main
```

**Si ya tienes repositorio creado:**
```bash
cd /home/ubuntu/linkey-api/
git add .
git commit -m "Preparando para deploy en Railway"
git push origin main
```

✅ **Verifica en GitHub**: https://github.com/TU_USUARIO/linkey-api

---

## 🚀 PASO 3: Crear Proyecto en Railway (3 minutos)

### 3.1 Acceder a Railway.app

1. Ve a **https://railway.app**
2. Haz clic en **"Login"** (o crea cuenta si es primera vez)
3. Usa GitHub para autenticarte (recomendado)

### 3.2 Crear nuevo proyecto

1. Una vez dentro, haz clic en **"Create New Project"** (botón grande en el centro)
2. Selecciona **"Deploy from GitHub"** (segunda opción)

### 3.3 Autorizar GitHub

1. Serás redirigido a GitHub para autorizar Railway
2. Haz clic en **"Authorize railwayapp"**
3. Confirma tu contraseña de GitHub si es necesario

### 3.4 Seleccionar repositorio

1. De vuelta en Railway, busca `linkey-api`
2. Haz clic en tu repositorio para seleccionarlo
3. Railway automáticamente detectará que es un proyecto Node.js

**Pantalla esperada:**
```
Repository: your-username/linkey-api
Deploy from: main branch
Dockerfile: ✓ Detected
```

---

## 🔐 PASO 4: Configurar Variables de Entorno (5 minutos)

### 4.1 Acceder a Variables de Entorno

1. En el dashboard de Railway, busca la sección **"Variables"** (lado izquierdo)
2. Haz clic en **"Add Variable"**

### 4.2 Agregar cada variable

**Agrega estas variables una por una:**

| Variable | Valor | Descripción |
|----------|-------|------------|
| `NODE_ENV` | `production` | Entorno de producción |
| `PORT` | `3000` | Puerto (Railway lo asignará automáticamente) |
| `DATABASE_URL` | `postgresql://...` | URL de Supabase (ver abajo) |
| `JWT_SECRET` | `tu-clave-secreta-de-32-caracteres-o-mas` | Clave para JWT |
| `ADMIN_API_KEY` | `otra-clave-aleatoria-de-32-caracteres` | API key para admin |

### 4.3 Obtener DATABASE_URL de Supabase

1. Ve a **https://app.supabase.com**
2. Selecciona tu proyecto
3. Ve a **Settings** → **Database**
4. Busca la sección **Connection string** (IMPORTANTE: la versión `postgresql://`, NO `postgres://`)
5. Haz clic en el icono de copia
6. Pega en Railway como `DATABASE_URL`

**Formato esperado:**
```
postgresql://postgres.[RANDOM]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:6543/postgres
```

### 4.4 Generar JWT_SECRET seguro

**Opción 1: En tu terminal local**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Opción 2: Usar el siguiente comando**
```bash
openssl rand -hex 32
```

**Copia el resultado (32 caracteres hexadecimales) y pégalo como JWT_SECRET**

### 4.5 Generar ADMIN_API_KEY

Repite el proceso anterior para generar otra clave de 32 caracteres.

**Resultado en Railway:**
```
✓ NODE_ENV = production
✓ PORT = 3000
✓ DATABASE_URL = postgresql://...
✓ JWT_SECRET = abc123def456...
✓ ADMIN_API_KEY = xyz789uvw123...
```

---

## 🏗️ PASO 5: Deploy Automático (2-3 minutos)

### 5.1 Iniciar el deploy

1. Después de agregar todas las variables, Railway **automáticamente iniciará el build**
2. Dirígete a la pestaña **"Deployments"** en el dashboard
3. Verás el progreso del build en tiempo real

**Pasos que ocurren automáticamente:**

```
1. Railway detecta Dockerfile ✓
2. npm install                (30-60 segundos)
3. npm run build              (30-90 segundos)
4. npm start                  (5-10 segundos)
5. ✓ Deployment successful    (verde)
```

### 5.2 Esperando a que compile

⏳ **Tiempo de espera: 2-3 minutos**

Mientras esperas, puedes revisar los logs:

1. Haz clic en **"Logs"** en el panel superior
2. Deberías ver:

```
> node dist/main.js

[Nest] 1234  - 04/26/2024, 10:15:30 AM     LOG [NestFactory] Starting Nest application...
[Nest] 1234  - 04/26/2024, 10:15:31 AM     LOG [InstanceLoader] AppController {/}: instantiated
[Nest] 1234  - 04/26/2024, 10:15:32 AM     LOG [NestFactory] Nest application successfully started
Server running on port 3000
```

✅ **Éxito**: Si ves "Server running on port 3000", tu API está lista.

---

## 🌐 PASO 6: Obtener URL Pública (1 minuto)

### 6.1 Acceder a Settings

1. En el dashboard de Railway
2. Haz clic en **"Settings"** (engranaje en la esquina superior derecha)
3. Busca la sección **"Networking"**

### 6.2 Copiar URL Pública

Verás algo como:

```
Railway Domain: linkey-api-prod-production.up.railway.app
```

O simplemente:

```
Public URL: https://linkey-api-prod.railway.app
```

**Copia esta URL completa** (ejemplo: `https://linkey-api-prod.railway.app`)

### 6.3 Verificar que funciona

Abre en tu navegador:

```
https://tu-url-railway.app/api/health
```

**Esperado**: Deberías recibir una respuesta JSON (o un error 404 si no tienes ruta `/health`)

---

## 🖥️ PASO 7: Actualizar Frontend (3 minutos)

### 7.1 Editar archivo HTML del frontend

Abre tu archivo frontend:

```bash
nano /home/ubuntu/linkey-ilpanettiere-connected.html
```

O en un editor gráfico:

```bash
code /home/ubuntu/linkey-ilpanettiere-connected.html
```

### 7.2 Buscar y reemplazar API URL

**Busca:**
```javascript
const apiUrl = 'http://localhost:3000/api'
```

O:
```javascript
const apiUrl = 'http://192.168.1.100:3000/api'
```

**Reemplaza con tu URL de Railway:**
```javascript
const apiUrl = 'https://linkey-api-prod.railway.app/api'
```

### 7.3 Guardar cambios

```bash
# Si usaste nano:
# Presiona: Ctrl+X → Y → Enter

# Si usaste código:
# Presiona: Ctrl+S
```

### 7.4 Subir a tu servidor FTP

```bash
# Usando FTP desde línea de comandos (ejemplo con ftp)
ftp tu-servidor-ftp.com

# O usando un cliente gráfico (FileZilla, WinSCP, etc.)
# Sube /home/ubuntu/linkey-ilpanettiere-connected.html
# A: public_html/linkey-ilpanettiere-connected.html
```

---

## ✅ PASO 8: Verificación Completa (5 minutos)

### 8.1 Verificar que la API responde

**En tu navegador, abre:**
```
https://linkey-api-prod.railway.app/api
```

Deberías recibir una respuesta (puede ser 404 o JSON, depende de tus rutas)

### 8.2 Verificar logs en Railway

1. Ve al dashboard de Railway
2. Abre **"Logs"**
3. Deberías ver logs sin errores rojos

### 8.3 Probar desde el frontend

1. Abre tu sitio: `https://ilpanettiere.linkey.com.ar`
2. Intenta hacer **login** con un usuario
3. Intenta hacer una **predicción**
4. Verifica que se guardaron en Supabase

**Para verificar datos en Supabase:**

```bash
# En la consola de Supabase:
# 1. Ve a https://app.supabase.com
# 2. Selecciona tu proyecto
# 3. Ve a "SQL Editor"
# 4. Ejecuta:

SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM predictions;
```

### 8.4 Probar dashboard de admin

Si tienes un dashboard de admin:

1. Abre: `https://ilpanettiere.linkey.com.ar/admin`
2. Verifica que muestra datos en tiempo real
3. Verifica gráficos y métricas

### 8.5 Checklist de Verificación

```
✓ API responde en https://linkey-api-prod.railway.app
✓ Frontend carga correctamente
✓ Login funciona
✓ Predicciones se guardan en base de datos
✓ Admin dashboard muestra datos
✓ No hay errores en logs de Railway
✓ No hay errores en consola del navegador (F12)
```

---

## 🔧 TROUBLESHOOTING

### ❌ "Build failed" o "Compilation error"

**Causa más común**: Errores de TypeScript o dependencias faltantes

**Solución:**
```bash
# En tu computadora local:
cd /home/ubuntu/linkey-api/

# Limpiar e instalar de nuevo
rm -rf node_modules package-lock.json
npm install

# Intentar build
npm run build

# Si hay errores, revísalos y corrígelos
# Luego sube los cambios:
git add .
git commit -m "Fix build issues"
git push origin main

# Railway se dará cuenta del cambio y reintentará automáticamente
```

### ❌ "502 Bad Gateway" o "Service Unavailable"

**Causas posibles**:
1. Railway aún está iniciando (espera 2-3 minutos más)
2. Error en el código (revisar logs)
3. Falta de variables de entorno

**Solución:**
```bash
# 1. Espera 5 minutos
# 2. Ve a Railway → Logs y revisa errores
# 3. Verifica que todas las variables están configuradas:
#    - NODE_ENV
#    - PORT
#    - DATABASE_URL
#    - JWT_SECRET
#    - ADMIN_API_KEY
```

### ❌ "API no responde" o "Connection refused"

**Causa**: Problemas de conexión a la base de datos

**Solución:**

1. Verifica que `DATABASE_URL` es correcto:
```bash
# Ve a Railway → Variables
# Copia el valor completo de DATABASE_URL
# Verifica que empieza con: postgresql://
# NO debe empezar con: postgres://
```

2. Verifica credenciales en Supabase:
```bash
# Ve a https://app.supabase.com
# Settings → Database
# Copia la URL exacta (postgresql, no postgres)
```

3. Si aún no funciona, reinicia el deployment:
```
Railway Dashboard → Deployments → Click en el deploy más reciente → "Redeploy"
```

### ❌ "Database connection timeout"

**Causa**: La base de datos no está accesible desde Railway

**Solución:**
```bash
# En Supabase, ve a Settings → Database
# Verifica que tu IP esté en la lista de conexiones permitidas
# (Supabase debería permitir todas las IPs por defecto)

# Si no funciona, intenta reconectarte:
# 1. En Railway, elimina DATABASE_URL
# 2. Ve a Supabase y copia la URL nueva
# 3. Agrega DATABASE_URL nuevamente en Railway
# 4. Redeploy
```

### ❌ "404 Not Found" en rutas

**Causa**: Las rutas del API no están correctamente definidas

**Solución:**
```bash
# En tu proyecto NestJS (/home/ubuntu/linkey-api/):
# Verifica que tienes un controlador principal:

# src/app.controller.ts debe tener algo como:
@Controller('api')
export class AppController {
  @Get()
  getHello(): string {
    return 'API funcionando';
  }
}

# Luego:
git add .
git commit -m "Fix API routes"
git push origin main
```

### ❌ "Variable de entorno no definida"

**Solución:**
```bash
# En Railway Dashboard:
# 1. Ve a "Variables"
# 2. Verifica que cada variable existe:
#    - NODE_ENV
#    - PORT
#    - DATABASE_URL
#    - JWT_SECRET
#    - ADMIN_API_KEY
# 3. Haz clic en "Deploy" nuevamente
```

---

## 📊 MONITOREO CONTINUO

### Monitoreo en Railway

**Acceso a Logs en Tiempo Real:**
```
1. Railway Dashboard → Tu Proyecto
2. Pestaña "Logs"
3. Filtra por error: error
4. Busca warnings: warning
```

**Métricas de Recursos:**
```
1. Railway Dashboard → Pestaña "Metrics"
2. Revisa:
   - CPU Usage
   - Memory Usage
   - Network In/Out
```

### Monitoreo en Supabase

**Verificar datos que se guardan:**

```sql
-- Ve a Supabase → SQL Editor
-- Ejecuta estas queries:

-- Usuarios registrados
SELECT COUNT(*) as total_users FROM users;

-- Predicciones realizadas
SELECT COUNT(*) as total_predictions FROM predictions;

-- Últimas predicciones
SELECT id, user_id, created_at, result FROM predictions 
ORDER BY created_at DESC 
LIMIT 10;

-- Usuarios más activos
SELECT user_id, COUNT(*) as num_predictions 
FROM predictions 
GROUP BY user_id 
ORDER BY num_predictions DESC 
LIMIT 5;
```

### Monitoreo en Dashboard de Admin

Verifica regularmente:

```
1. Número total de usuarios
2. Número total de predicciones
3. Tasa de éxito de predicciones
4. Usuarios activos en últimas 24h
5. Tiempo promedio de respuesta de la API
```

### Alertas Recomendadas

Configura alertas en Railway:

```
1. Deployment failed
2. CPU usage > 80%
3. Memory usage > 90%
4. High error rate
```

Para configurar:
1. Railway Dashboard → Settings → Alerts
2. Haz clic en "Add Alert"
3. Selecciona condición
4. Agrega email de notificación

---

## 🎯 PASOS FINALES

### Resumen de tu despliegue:

```
✓ Proyecto preparado con Dockerfile
✓ Código en GitHub: https://github.com/TU_USUARIO/linkey-api
✓ Deploy automático en Railway
✓ Variables de entorno configuradas
✓ Base de datos conectada (Supabase)
✓ API pública en: https://linkey-api-prod.railway.app
✓ Frontend actualizado y funcionando
✓ Verificación completa exitosa
✓ Monitoreo activo
```

### Próximos pasos:

1. **Monitoreo diario**: Revisa logs al menos una vez al día
2. **Actualizaciones**: Para actualizar código, solo hace:
   ```bash
   git add .
   git commit -m "Actualización: descripción"
   git push origin main
   # Railway redeployará automáticamente
   ```
3. **Backups**: Configura backups automáticos en Supabase
4. **Logs**: Descarga logs regularmente para auditoría

---

## 📞 SOPORTE

### Si algo no funciona:

1. **Revisa los logs:**
   - Railway → Logs (errores del servidor)
   - Navegador F12 → Console (errores del cliente)
   - Supabase → Logs (errores de base de datos)

2. **Pasos comunes:**
   - Espera 5 minutos (Railway a veces tarda en iniciarse)
   - Recarga la página (Ctrl+Shift+R para limpiar caché)
   - Redeploy en Railway (Settings → Redeploy)
   - Verifica variables de entorno

3. **Reinicia completamente:**
   ```bash
   # En Railway: Deployments → Detener deployment actual
   # Espera 1 minuto
   # Haz un nuevo push a GitHub:
   git commit --allow-empty -m "Trigger redeploy"
   git push origin main
   ```

---

## 📝 NOTAS IMPORTANTES

- **Costs**: El tier gratuito de Railway incluye $5/mes de créditos gratis
- **Escala**: Si superas los créditos, Railway pausará tu proyecto (no lo eliminará)
- **HTTPS**: Railway proporciona HTTPS automáticamente
- **Dominios Custom**: Puedes usar tu propio dominio (ilpanettiere.linkey.com.ar) siguiendo las instrucciones de Railway

---

**¡Tu API está lista en producción! 🎉**

Creado: Abril 2024
Actualizado: Últimas actualizaciones de Railway y NestJS
