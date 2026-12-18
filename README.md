# Weather Telegram Bot (n8n + Ollama)

Bot de Telegram que responde el clima de cualquier ciudad. Está construido como un workflow de **n8n** que usa un modelo de IA local (**Ollama**, `llama3.2:3b`) para validar lo que escribe el usuario y redactar la respuesta, y guarda cada consulta en **PostgreSQL** y **Google Sheets**.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-llama3.2%3A3b-000000?logo=ollama&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white)

## Qué hace

1. Lee el último mensaje que recibió el bot en Telegram.
2. Un agente de IA decide si el texto es una ciudad real; si no lo es, responde con un mensaje de error.
3. Convierte el nombre de la ciudad en coordenadas con la API de geocodificación de Open-Meteo.
4. Consulta el clima actual (temperatura, viento y código meteorológico WMO) con la API de Open-Meteo.
5. Un segundo agente de IA redacta un resumen amigable de máximo 3 líneas y el bot lo envía al usuario.
6. Guarda la consulta en PostgreSQL y en una hoja de Google Sheets.

## Diagrama del flujo

```mermaid
flowchart TD
    A[Schedule Trigger] --> B[getUpdates<br/>Telegram]
    B --> C[Extraer mensaje]
    C --> D[AI Agent: validar ciudad<br/>Ollama llama3.2:3b]
    D --> E[Validacion Ciudad<br/>Code]
    E --> F{Es una ciudad?}
    F -- No --> G[Mensaje de error<br/>Telegram]
    F -- Si --> H[Geocodificacion<br/>Open-Meteo]
    H --> I[Extraer coordenadas<br/>Code]
    I --> J[Obtener clima<br/>Open-Meteo]
    J --> K[Guardar en Google Sheets]
    J --> L[Guardar en PostgreSQL]
    J --> M[Armar prompt<br/>Code]
    M --> N[AI Agent: redactar respuesta<br/>Ollama llama3.2:3b]
    N --> O[Enviar mensaje<br/>Telegram]
```

## Tecnologías

| Pieza | Uso |
|---|---|
| n8n | Orquestación del flujo (se recomienda self-hosted) |
| Ollama + `llama3.2:3b` | Validación de la ciudad y redacción de la respuesta, ejecutado en local |
| Telegram Bot API | Recibir y enviar mensajes |
| Open-Meteo | Geocodificación y clima actual (sin API key) |
| PostgreSQL | Historial de consultas |
| Google Sheets | Registro visible y administrativo |
| Nodos Code (JavaScript) | Limpieza del JSON de la IA y armado de prompts |

## Requisitos

- n8n instalado y funcionando.
- Ollama instalado localmente con el modelo descargado: `ollama pull llama3.2:3b`.
- Un bot de Telegram creado con @BotFather y su token.
- Una base PostgreSQL con esta tabla:

  ```sql
  CREATE TABLE consultas_clima (
    ciudad      VARCHAR,
    pais        VARCHAR,
    temperatura NUMERIC,
    chat_id     BIGINT
  );
  ```

- Una hoja de Google Sheets con las columnas `Fecha`, `Ciudad`, `Pais` y `Temperatura`.

## Puesta en marcha

1. En n8n, importa el archivo [`Weather_Bot.json`](Weather_Bot.json).
2. Crea las credenciales: Telegram, Ollama (normalmente `http://localhost:11434`), Google Sheets (OAuth2) y PostgreSQL.
3. En el nodo `getUpdates`, reemplaza `<TELEGRAM_BOT_TOKEN>` por el token de tu bot.
4. En el nodo de Google Sheets, selecciona tu propio documento.
5. Activa el workflow y escríbele el nombre de una ciudad a tu bot.

## Seguridad

El archivo `Weather_Bot.json` no incluye ningún token real. El nodo `getUpdates` lleva el marcador `<TELEGRAM_BOT_TOKEN>` en la URL y debes reemplazarlo por el tuyo. Nunca subas un token real a un repositorio; si lo hiciste por error, revócalo con `/revoke` en @BotFather.

## Limitaciones conocidas

Este proyecto nació como un ejercicio y tiene límites que conviene conocer antes de usarlo en serio:

- **Polling lento:** el Schedule Trigger consulta Telegram cada 1000 segundos, así que el bot no responde al instante.
- **Un solo mensaje por ciclo:** `getUpdates` pide solo el último mensaje (`limit=1`, `offset=-1`). Si llegan varios mensajes entre dos ciclos, solo se atiende el último, y el mismo mensaje podría procesarse dos veces.
- **SQL con texto interpolado:** el `INSERT` en PostgreSQL arma la consulta con expresiones de n8n. Lo recomendable es usar consultas parametrizadas.
- **Modelo pequeño:** `llama3.2:3b` puede equivocarse al validar ciudades ambiguas o escritas con errores.

## Mejoras posibles

- Cambiar el Schedule Trigger por un **Telegram Trigger** (webhook) para responder en el momento.
- Usar consultas parametrizadas en el nodo de PostgreSQL.
- Guardar el `update_id` procesado para no repetir mensajes.
- Agregar pronóstico de varios días, no solo el clima actual.
