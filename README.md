# SafeBoxTravel

Sistema de monitoreo IoT para supervisar las condiciones de paquetes en tiempo real. Un ESP32 envía telemetría por MQTT; el backend la clasifica, almacena y transmite al dashboard. Las lecturas críticas también pueden generar alertas por Telegram.

## ¿Qué hace?

- Recibe temperatura, humedad e impacto desde el ESP32.
- Clasifica las lecturas con un modelo Random Forest.
- Guarda la telemetría en SQLite.
- Actualiza el dashboard mediante WebSockets.
- Envía alertas de Telegram cuando la clasificación es crítica.
- Permite enviar comandos al dispositivo desde el dashboard.

## Componentes utilizados

### Hardware

- ESP32
- Sensor de temperatura y humedad
- Sensor MPU6050

### Software e infraestructura

- Python y FastAPI
- Mosquitto y MQTT
- Modelo Random Forest
- SQLite
- Dashboard en HTML, CSS y JavaScript
- Telegram Bot API

## Arquitectura

```mermaid
flowchart LR
    ESP32["ESP32 y sensores"] -->|"MQTT: paqueteria/telemetria"| MQTT["Mosquitto"]
    MQTT -->|"Paho MQTT"| API["FastAPI"]
    API --> RF["Clasificación Random Forest"]
    RF --> DB[("SQLite")]
    RF -->|"WebSocket: /ws/telemetria"| WEB["Dashboard: index.html"]
    RF -->|"Cuando la clase es crítica"| TG["Telegram"]

    WEB -->|"Comandos por WebSocket"| API
    API -->|"MQTT: dispositivos/esp32/control"| MQTT
    MQTT -->|"Control"| ESP32
```

## Flujo de telemetría

1. El ESP32 publica las lecturas en el tópico MQTT `paqueteria/telemetria`.
2. Mosquitto entrega los mensajes al backend FastAPI mediante Paho MQTT.
3. El backend clasifica cada lectura con el modelo Random Forest.
4. La lectura se guarda en SQLite y se transmite al dashboard por WebSocket.
5. Si la clasificación es crítica, el backend envía una alerta por Telegram, respetando el tiempo de espera configurado entre alertas.

El backend espera las mediciones dentro del campo `data`:

```json
{
  "sequence_id": 1,
  "data": {
    "temperatura_c": 24.5,
    "humedad_pct": 55.0,
    "impacto_g": 1.02
  }
}
```

## Clasificación y alertas

El modelo asigna una de estas clases:

| Clase | Resultado |
|---|---|
| `0` | Tránsito seguro |
| `1` | Manejo brusco (advertencia) |
| `2` | Daño potencial (crítico) |

Las alertas de Telegram se envían para la clase crítica. El tiempo de espera entre alertas se configura mediante `COOLDOWN_SEGUNDOS`.

## Dashboard

El dashboard está en `index.html` y se conecta al backend mediante WebSocket en `/ws/telemetria`. Es una página independiente: FastAPI expone la conexión de datos, pero no sirve directamente el archivo HTML.

El dashboard también permite enviar comandos al dispositivo. El backend los publica en el tópico MQTT `dispositivos/esp32/control`.
