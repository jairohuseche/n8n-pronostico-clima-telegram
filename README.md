# 🌤️ Automatización de Pronóstico del Clima en Bogotá (n8n + Telegram)

Flujo automatizado en **n8n** que consulta diariamente el pronóstico meteorológico para el día siguiente en Bogotá, Colombia, utilizando la API pública de **Open-Meteo**, formatea las temperaturas máximas, mínimas y el detalle por franjas horarias, y envía el reporte a través de **Telegram**. Incluye un flujo independiente de monitoreo y alertas de errores.

---

## 🏗️ Arquitectura del Proyecto

El proyecto está compuesto por dos workflows incluidos en la carpeta `/workflows`:

### Flujo Principal (`Pronostico Tiempo Bogota`)
![Flujo Principal Pronóstico Bogotá](images/workflow-principal.png)

### Flujo Vigilante (`Alerta de Errores`)
![Flujo Vigilante Alerta de Errores](images/workflow-errores.png)

### 1. `pronostico-tiempo-bogota.json` (Flujo Principal)
* **Disparador Automático (`Schedule Trigger`):** Ejecuta el flujo todos los días a las **6:00 a. m.** (`America/Bogota`).
* **Datos Meteorológicos (`HTTP Request`):** Consulta la API de [Open-Meteo](https://open-meteo.com) con coordenadas de Bogotá (`4.7110`, `-74.0721`), pronóstico a 2 días (`forecast_days=2`) y reintentos automáticos en caso de fallo (`3` intentos cada `5` segundos).
* **Formateo Horas (`Code` en JavaScript):** Extrae los datos correspondientes al día siguiente y resume las franjas clave (`06:00`, `09:00`, `12:00`, `15:00`, `18:00` y `21:00`) asignando iconos dinámicos según la probabilidad de lluvia.
* **Envío Pronóstico Tiempo (`Telegram`):** Envía el reporte limpio (sin firma de atribución de n8n) al chat configurado.

### 2. `alerta-de-errores.json` (Flujo Vigilante)
* **Error Trigger:** Se activa automáticamente si ocurre cualquier falla crítica en el flujo principal.
* **Send a text message (`Telegram`):** Notifica de inmediato el nombre del workflow, el nodo exacto que falló y el detalle del error.

---

## 📱 Ejemplo del Mensaje Recibido

```text
🌤️ Pronóstico para Bogotá mañana (2026-11-28):

🌡️ Máxima: 19.2 °C
❄️ Mínima: 9.8 °C
☔ Lluvia máx.: 75 %

🕒 Detalle por horas:
⛅ 06:00 — 11.4°C (☔ 30%)
☀️ 09:00 — 15.8°C (☔ 15%)
⛅ 12:00 — 18.9°C (☔ 40%)
🌧️ 15:00 — 17.5°C (☔ 75%)
🌧️ 18:00 — 14.1°C (☔ 60%)
⛅ 21:00 — 12.3°C (☔ 25%)
```

---

## 🚀 Cómo importar y usar estos workflows

1. Descarga los archivos `.json` de la carpeta `workflows/`.
2. En tu instancia de **n8n**, crea un nuevo workflow, haz clic en los tres puntos (`...`) arriba a la derecha y selecciona **Import from File...** para cada archivo.
3. Configura tus credenciales de **Telegram Bot API** (obtenidas mediante `@BotFather`) y reemplaza el campo **Chat ID** en ambos nodos de Telegram.
4. En **Settings** de `Pronostico Tiempo Bogota`:
   * Verifica que la zona horaria sea `America/Bogota` (o la de tu ciudad).
   * Vincula `Alerta de Errores` en el campo **Error Workflow**.
5. Publica ambos flujos (**Publish**).

---

## 🛠️ Tecnologías Utilizadas
* [n8n](https://n8n.io) (Self-hosted en PikaPods)
* [Open-Meteo Weather Forecast API](https://open-meteo.comen/docs)
* [Telegram Bot API](https://telegram.org)
