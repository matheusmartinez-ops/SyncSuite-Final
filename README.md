# SyncSuite-Final
Entrega Final del Challenge Técnico – SyncSuite

Parte 1: Infraestructura – N8N self-hosted en Google Cloud
✅ Entrega esperada
•	IP pública o dominio funcional:
o	VM creada en Google Cloud con N8N.
o	Dirección pública asignada: http:// 34.45.183.144 
o	Dominio configurado con No-IP: syncsuite-n8n.zapto.org.
•	Captura de pantalla de N8N activo: carpeta demo/
 
•	Script de instalación y configuración:
# Actualización de paquetes
sudo apt update && sudo apt upgrade -y
# Instalación de dependencias
sudo apt install -y docker.io docker-compose certbot
# Clonar carpeta de despliegue
mkdir ~/n8n && cd ~/n8n
# Crear archivo docker-compose.yml
nano docker-compose.yml
Ejemplo de docker-compose.yml usado:
version: "3.1"
services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    volumes:
      - ./n8n_data:/home/node/.n8n
Resultado: N8N desplegado en Google Cloud, accesible vía IP pública y dominio.
Errores econtrados: Customización de N8N (logo y colores ATOM)
Intentamos modificar el branding del servicio (logo y colores) siguiendo la configuración en docker-compose y branding.json. Sin embargo, no fue posible concluir la personalización debido a bloqueos en los permisos internos de la imagen y restricciones de acceso a ciertos directorios.


Parte 2: Automatización – Flujo en N8N
✅ Entrega esperada
•	Captura del flujo en N8N: carpeta demo/
 
•	JSON del flujo exportado:
→ Ver archivo adjunto `workflow-n8n.json`  
•	Explicación del manejo de errores:
o	Se agregó validación al crear tablas en Airtable.
o	Si la tabla ya existe, el flujo omite la creación y continúa con la inserción de datos.
o	Esto evita errores por duplicación y asegura la ejecución continua del workflow.

Parte 3: Visualización – Appsmith conectado a Google Sheets
✅ Entrega esperada
•	URL pública del frontend:
o	Se intentó desplegar Appsmith self-hosted en la VM de Google Cloud con dominio appsmithsyncsuitechallengen8n.zapto.org.
o	El contenedor quedó en estado health: starting por conflictos en la configuración SSL.
o	Workaround aplicado: acceso mediante Appsmith Cloud (sign in manual).
•	Captura de pantalla de Appsmith con datos cargados: carpeta demo/
 
•	Código de configuración del datasource (Google Sheets)
{
  "pluginId": "google-sheets-plugin",
  "datasourceConfiguration": {
    "authentication": {
      "authenticationType": "oAuth2",
      "clientId": "xxxxxxxx.apps.googleusercontent.com",
      "clientSecret": "xxxxxxx",
      "grantType": "authorization_code"
    },
    "connection": {
      "spreadsheetUrl": "https://docs.google.com/spreadsheets/d/VEHICULOS_TEST"
    }
  },
  "name": "Vehiculos",
  "isValid": true
}
Resultado: Appsmith muestra correctamente los datos del Google Sheet “Vehículos TEST”, validando que la integración de frontend funciona.
Errores econtrados: Appsmith en VM con HTTPS:
Se intentó levantar Appsmith en la VM con certificado SSL y dominio No-IP. Aunque logramos configurar parcialmente, el servicio quedaba en estado starting y no se pudo acceder por HTTP/HTTPS directamente. Se solucionó accediendo manualmente a Appsmith en la nube para continuar con la prueba.

Parte 4: Creación API – Webhook en N8N
✅ Entrega esperada:
URL del webhook:
https://syncsuitechallengen8n.zapto.org/webhook/vehiculos?tipo=SUV&marca=Toyota
Ejemplo de request (cURL):
curl -X GET "https://syncsuitechallengen8n.zapto.org/webhook/vehiculos?tipo=SUV&marca=Toyota"
JSON de salida (ejemplo real):
 
[
  {
    "row_number": 89,
    "Tipo": "SUV",
    "Marca": "Toyota",
    "Modelo": "C-HR",
    "Año": 2018,
    "Información General": "SUV Toyota C-HR semi nuevo con techo panorámico, pantalla táctil, sensores de estacionamiento.",
    "Precio (USD)": 22003,
    "Estado": "Regular",
    "Último Mantenimiento": "2023-12-24"
  }
]

Parte 5: Experiencia conversacional – Atom + Webhook
✅ Entrega esperada:
Capturas del flujo conversacional y Evidencia de interacción
carpeta demo/
