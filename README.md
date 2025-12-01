# Rbot - Webhook Bot

Bot webhook para recibir y procesar solicitudes de webhooks (WhatsApp, etc.)

## 🚀 Despliegue en Render

### Pasos para desplegar:

1. **Genera un token de verificación:**
   ```bash
   npm run token
   # o
   node token.js
   ```

2. **Crea un nuevo Web Service en Render:**
   - Ve a tu dashboard de Render
   - Haz clic en "New" → "Web Service"
   - Conecta tu repositorio de GitHub/GitLab

3. **Configura el servicio:**
   - **Name**: `rbot` (o el nombre que prefieras)
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free (o el plan que prefieras)

4. **Configura las variables de entorno:**
   En la sección "Environment" del servicio, agrega:
   - **Key**: `VERIFY_TOKEN`
   - **Value**: El token que generaste en el paso 1 (ej: `vibecode` o el token generado)

5. **Despliega:**
   - Render detectará automáticamente el puerto desde `process.env.PORT`
   - El servicio estará disponible en: `https://tu-servicio.onrender.com`

### Configuración del Webhook en WhatsApp:

1. Ve a la configuración de tu webhook en WhatsApp Business API
2. Configura la URL: `https://tu-servicio.onrender.com/`
3. Configura el Verify Token con el mismo valor que pusiste en `VERIFY_TOKEN`
4. Guarda los cambios

## 📝 Variables de Entorno

- `VERIFY_TOKEN`: Token de verificación para el webhook (requerido)
- `PORT`: Puerto del servidor (Render lo configura automáticamente)

## 🛠️ Desarrollo Local

```bash
# Instalar dependencias
npm install

# Generar token
npm run token

# Configurar variable de entorno
export VERIFY_TOKEN="tu_token_aqui"

# Ejecutar servidor
npm start
```

## 📦 Scripts Disponibles

- `npm start` - Inicia el servidor
- `npm run token` - Genera un nuevo token de verificación

