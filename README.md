# Robocall Platform - Backend API

Backend API para la plataforma de robocalls con IA.

## Despliegue en Render

### 1. Crear Web Service en Render

1. Ve a [Render Dashboard](https://dashboard.render.com/)
2. Click en "New +" → "Web Service"
3. Conecta tu repositorio de GitHub: `dell62612-ux/robocall-backend`
4. Configuración:
   - **Name**: `robocall-backend`
   - **Environment**: `Node`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
   - **Instance Type**: Free o Starter

### 2. Variables de Entorno

Agrega las siguientes variables de entorno en Render:

```
NODE_ENV=production
PORT=3000

# Database
DATABASE_URL=mysql://usuario:password@host:puerto/database

# Retell AI
RETELL_API_KEY=tu_api_key_de_retell
RETELL_AGENT_ID=agent_04af1c685bf82fcc94d0ec7306

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# OAuth (Manus)
JWT_SECRET=...
OAUTH_SERVER_URL=https://api.manus.im
VITE_APP_ID=...
OWNER_OPEN_ID=...
OWNER_NAME=...

# Built-in APIs (Manus)
BUILT_IN_FORGE_API_URL=...
BUILT_IN_FORGE_API_KEY=...
```

### 3. Configurar Webhooks

Una vez desplegado, configura los webhooks:

**Stripe Webhook:**
- URL: `https://tu-backend.onrender.com/api/webhooks/stripe`
- Eventos: `checkout.session.completed`, `payment_intent.succeeded`, `payment_intent.payment_failed`, `payment_intent.canceled`

**Retell Webhook:**
- URL: `https://tu-backend.onrender.com/api/internal/webhook/calls`
- Eventos: Todos los eventos de llamadas

### 4. Endpoints Disponibles

- `POST /api/trpc/*` - tRPC API endpoints
- `POST /api/webhooks/stripe` - Webhook de Stripe
- `POST /api/internal/webhook/calls` - Webhook de Retell
- `GET /api/oauth/callback` - OAuth callback

### 5. CORS

Si el frontend está en un dominio diferente, necesitarás configurar CORS en el backend.

## Desarrollo Local

```bash
# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env

# Ejecutar migraciones
npm run db:push

# Iniciar servidor de desarrollo
npm run dev
```

## Producción

```bash
# Build
npm run build

# Iniciar
npm start
```

## Notas Importantes

- El backend está diseñado para funcionar de forma independiente
- Asegúrate de configurar todas las variables de entorno antes de desplegar
- Los webhooks deben configurarse después del despliegue con la URL real
- La base de datos debe ser accesible desde Render

