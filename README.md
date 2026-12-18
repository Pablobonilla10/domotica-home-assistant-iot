# Sistema de Domótica Local con Home Assistant, ESP32 y MQTT (Control y Retroalimentación Real)

![Estado](https://img.shields.io/badge/Estado-En%20Operaci%C3%B3n-0D9488?style=flat-square)
![Periodo](https://img.shields.io/badge/Periodo-2026-1E3A5F?style=flat-square)
![Plataforma](https://img.shields.io/badge/Plataforma-Home%20Assistant%20%7C%20Raspberry%20Pi%204-0284C7?style=flat-square)
![Hardware](https://img.shields.io/badge/Edge-ESP32%20%7C%20MQTT%20%7C%20WiFiManager-334155?style=flat-square)

> **Nota sobre propiedad intelectual y seguridad:** Este repositorio presenta la arquitectura técnica (*Case Study*) y la evidencia visual de un sistema de automatización residencial desplegado en red local. Por privacidad y seguridad, el código fuente completo del firmware, los archivos YAML con parámetros de red, las credenciales del broker MQTT y los datos de ubicación se mantienen en entorno privado.

---

## 1. Resumen Ejecutivo

Solución de **domótica y telemetría local** basada en **Home Assistant** ejecutándose sobre una **Raspberry Pi 4**, integrada con un nodo embebido **ESP32** mediante el protocolo **MQTT** para el control de iluminación residencial, verificación del estado real de cada circuito y orquestación multimedia unificada.

* **Periodo:** 2026 (confirmar mes/año exactos si aplica).
* **Problema resuelto:** Integrar el control remoto desde plataforma web y la operación física tradicional de interruptores de pared en una misma vivienda sin depender de servicios en la nube, mostrando en el tablero el **estado real encendido/apagado** de cada luminaria.
* **Alcance técnico:** Firmware embebido propio en **C++/Arduino para ESP32** con aprovisionamiento automático Wi-Fi (`WiFiManager`), cliente MQTT con reconexión automática, algoritmo de **detección dinámica de pulsos de cruce por cero** (ventana de 100 ms) con publicación por cambio de estado (*report-by-exception*), configuración modular de **10 zonas de control y 8 sensores de estado** en Home Assistant, temas personalizados, síntesis de voz (**TTS**) e integración multimedia universal.

---

## 2. Arquitectura del Sistema

```mermaid
flowchart LR
    subgraph USER["Operación Local / Web"]
        HA_UI["Dashboard Home Assistant<br/>(Temas Personalizados + TTS)"]
        SW_FIS["Interruptores Físicos<br/>(Operación Manual)"]
    end

    subgraph RPI["Raspberry Pi 4 — Núcleo Domótico (LAN)"]
        HA["Home Assistant<br/>(10 Botones MQTT · 8 Sensores Binarios<br/>Media Player Universal · YAML Modular)"]
        BROKER["Broker MQTT Local<br/>(Puerto 1883 · Autenticado)"]
        HA <--> BROKER
    end

    subgraph NODE["Nodo Embebido ESP32 (7 Zonas Principales)"]
        FW["Firmware Arduino / C++<br/>(WiFiManager + PubSubClient)"]
        RELAYS["Etapa de Relés<br/>(7 Salidas Digitales)"]
        ZCD["Detección de Cruce por Cero<br/>(5 Entradas · Ventana 100 ms)"]
        FW --> RELAYS
        ZCD --> FW
    end

    subgraph EXT_Z["Expansión MQTT (3 Zonas Adicionales)"]
        AUX["Cuarto Junior 2 · Reflector Patio · Pérgola<br/>(Control + Sensores de Estado)"]
    end

    subgraph MEDIA["Integración Multimedia"]
        MP["Reproductor Universal<br/>(Smart Switch + Receiver)"]
    end

    HA_UI <--> HA
    BROKER <-->|"Comandos: Casa/luz/*<br/>Estados: Casa/estado/*"| FW
    BROKER <-->|"Tópicos MQTT"| AUX
    RELAYS -->|"Conmutación"| LIGHTS["Circuitos de Iluminación"]
    SW_FIS -->|"Operación simultánea"| LIGHTS
    LIGHTS -->|"Señal oscilante AC"| ZCD
    HA <--> MP
```

---

## 3. Stack Tecnológico y Componentes

### Servidor Central y Plataforma Web
| Componente | Detalle Técnico |
| :--- | :--- |
| **Hardware Servidor** | **Raspberry Pi 4** operando en red local (LAN) sin dependencia obligatoria de nube externa |
| **Plataforma Domótica** | **Home Assistant** (`default_config`) con arquitectura modular separada en `automations.yaml`, `scripts.yaml` y `scenes.yaml` |
| **Interfaz y Experiencia** | Carga dinámica de temas personalizados (`frontend` / `themes`) y **Text-to-Speech (`tts` / Google Translate)** |
| **Mensajería Local** | **Broker MQTT** autenticado sobre TCP (`1883`) para comandos y telemetría de estado |
| **Integración Multimedia** | Plataforma `media_player` tipo **`universal`** que unifica encendido mediante interruptor inteligente (`switch`) y control/selección de fuentes de un receptor AV |

### Hardware y Firmware Embebido (ESP32)
| Componente / Librería | Rol en el Sistema |
| :--- | :--- |
| **ESP32 (C++ / Arduino)** | Controlador principal para 7 zonas de iluminación y monitoreo en tiempo real |
| **`WiFi.h` + `WiFiManager.h`** | Conexión Wi-Fi y **portal cautivo automático** (timeout de conexión: 15 s; portal activo: 60 s con reinicio automático ante fallo) |
| **`PubSubClient.h`** | Cliente MQTT con autenticación, reconexión periódica (cada 5 s) y resuscripción automática a los tópicos de comando |
| **Salidas de Relé** | 7 canales digitales (`GPIO 2, 4, 5, 18, 19, 21, 22`) inicializados en estado seguro (`LOW`) |
| **Entradas de Retroalimentación** | 5 canales digitales (`GPIO 25, 26, 27, 32, 33`) dedicados a la detección de pulsos AC para confirmar el estado real de encendido |

---

## 4. Mapa de Zonas e Integración MQTT

Home Assistant administra **10 zonas de iluminación** (`payload_press: "1"`) y **8 sensores binarios de estado real** (`payload_on: "1"` / `payload_off: "0"`), estructurados bajo la jerarquía de tópicos `Casa/luz/*` y `Casa/estado/*`:

| Zona | Tópico de Comando | Tópico de Estado | Control (ESP32 Principal) | Sensor (ESP32 Principal) |
| :--- | :--- | :--- | :---: | :---: |
| **Cocina** | `Casa/luz/Cocina` | — | GPIO `2` | — *(solo comando)* |
| **Comedor** | `Casa/luz/Comedor` | — | GPIO `4` | — *(solo comando)* |
| **Sala** | `Casa/luz/Sala` | `Casa/estado/sala` | GPIO `5` | GPIO `27` |
| **Exterior (Aleros)** | `Casa/luz/Aleros` | `Casa/estado/aleros` | GPIO `18` | GPIO `26` |
| **Estudio** | `Casa/luz/Estudio` | `Casa/estado/estudio` | GPIO `19` | GPIO `33` |
| **Master** | `Casa/luz/Master` | `Casa/estado/master` | GPIO `21` | GPIO `25` |
| **Cuarto Junior** | `Casa/luz/Cuartohijo` | `Casa/estado/cuarto` | GPIO `22` | GPIO `32` |
| **Cuarto Junior 2** | `Casa/luz/cuarto2` | `Casa/estado/cuarto2` | *(Expansión MQTT)* | *(Expansión MQTT)* |
| **Reflector / Patio** | `Casa/luz/patio` | `Casa/estado/patio` | *(Expansión MQTT)* | *(Expansión MQTT)* |
| **Pérgola** | `Casa/luz/pergola` | `Casa/estado/pergola` | *(Expansión MQTT)* | *(Expansión MQTT)* |

---

## 5. Flujos de Operación y Lógica Embebida

1. **Conmutación Bidireccional (Web + Interruptor Físico):**
   Al pulsar un botón en Home Assistant se publica `"1"` en el tópico de comando correspondiente. El ESP32 invierte el estado del relé asignado, permitiendo convivir con interruptores físicos sin perder sincronía entre la interfaz web y la luminaria real.
2. **Detección Dinámica de Estado Real (Cruce por Cero):**
   En las zonas con sensor, el firmware detecta flancos de subida y bajada sobre cada entrada digital (señal oscilante proveniente del circuito de corriente alterna). Mediante una **ventana temporal deslizante de 100 ms** (`millis()`), diferencia de forma no bloqueante entre estado **encendido (oscilando)** y **apagado (estático)**.
3. **Publicación por Excepción (*Report-by-Exception*):**
   El ESP32 únicamente publica `"1"` o `"0"` hacia el broker MQTT cuando detecta una transición real en el estado filtrado, reduciendo tráfico innecesario en la red local y manteniendo actualizados los `binary_sensor` de Home Assistant.
4. **Aprovisionamiento Automático y Resiliencia:**
   Ante una pérdida de energía o cambio de red Wi-Fi, el controlador intenta reconectar durante 15 s; si no lo logra, levanta un portal cautivo durante 60 s y se reinicia de forma autónoma para reintentar el ciclo. Tras restablecer el enlace Wi-Fi, mantiene reconexión automática con el broker MQTT y resuscripción a todas las zonas.
5. **Orquestación Multimedia Universal:**
   Un controlador virtual (`media_player` plataforma `universal`) encapsula la energía de un equipo mediante un interruptor inteligente (`switch`) mientras delega la gestión de entradas (`source` / `source_list`) al receptor multimedia principal, simplificando el tablero para el usuario final.

---

## 6. Evidencia Visual

| Panel principal de Home Assistant | Montaje físico (ESP32 y etapa de relés) |
| :---: | :---: |
| ![Dashboard Home Assistant](./media/dashboard-home-assistant.png) | ![Montaje físico ESP32](./media/tablero-esp32-reles.jpg) |
