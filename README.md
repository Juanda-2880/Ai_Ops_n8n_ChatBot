# 🤖🦉 AiOps n8n ChatBot: Vigia

![n8n](https://img.shields.io/badge/n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![iTop](https://img.shields.io/badge/iTop-005571?style=for-the-badge&logo=itop&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## 📖 Descripción del Proyecto

**Vigia** es un Asistente Virtual Inteligente diseñado para optimizar y automatizar el soporte técnico de Nivel 1 (L1) en sistemas de seguridad. Impulsado por flujos de trabajo avanzados de **n8n**, inteligencia artificial de **Google Gemini** y el sistema de gestión de servicios **iTop**, Vigia interactúa con los usuarios a través de **Telegram** para diagnosticar, solucionar y escalar incidentes de manera autónoma y conversacional.

## 🚀 ¿Por qué es una Excelente Adición de Valor?

La implementación de este sistema de **AiOps (Inteligencia Artificial para Operaciones de TI)** transforma radicalmente la gestión de incidentes y el soporte operativo corporativo:

- **Atención Inmediata 24/7:** Los usuarios no enfrentan tiempos de espera. El bot responde instantáneamente con pasos técnicos de solución de problemas (Troubleshooting) basados en el contexto específico de su reporte.
- **Reducción de Carga Operativa (Deflexión L1):** Gran parte de los incidentes menores se resuelven con las sugerencias de la IA, filtrando los casos y evitando que saturen a los técnicos humanos.
- **Creación Inteligente de Tickets:** Si el problema persiste, el sistema no requiere que el usuario llene formularios tediosos. La IA analiza el historial del chat, extrae la información clave, define el nivel de criticidad (Impacto) y crea automáticamente un ticket estructurado en la plataforma ITSM (iTop).
- **Consistencia y Calidad:** Se estandariza la recolección de información. Los técnicos humanos reciben tickets con descripciones técnicas precisas, categorización y urgencia ya definidas por la IA.
- **Arquitectura Ágil y Escalable:** Gracias a la orquestación con n8n y la contenerización con Docker, es sumamente sencillo integrar nuevos canales (como Slack o WhatsApp), otras plataformas de ITSM o actualizar los modelos de IA en el futuro.

## 📐 Arquitectura y Diagramas

A continuación se presenta el diseño arquitectónico y el flujo lógico del sistema.

_(Reemplaza las rutas de las imágenes con las generadas para el proyecto)_

<!-- ESPACIO PARA IMAGEN DEL DIAGRAMA 1 -->
<div align="center">
  <img src="ruta/a/tu/diagrama_arquitectura.png" alt="Diagrama de Arquitectura AiOps" width="800"/>
  <br/>
  <em>Diagrama 1: Arquitectura General del Sistema AiOps</em>
</div>

<br/>

<!-- ESPACIO PARA IMAGEN DEL DIAGRAMA 2 -->
<div align="center">
  <img src="ruta/a/tu/diagrama_flujo.png" alt="Diagrama de Flujo de n8n" width="800"/>
  <br/>
  <em>Diagrama 2: Flujo de Trabajo y Orquestación de Agentes en n8n</em>
</div>

## ⚙️ ¿Cómo Funciona el Ecosistema?

El proyecto sigue un flujo orquestado de principio a fin, combinando automatización e IA:

1. **Interacción Inicial (Telegram):** El usuario contacta a Vigia. El bot presenta un menú interactivo con categorías de soporte, por ejemplo:
   - 📹 Falla de Cámara
   - 📱 Problemas App Móvil
   - ⚙️ Soporte Operativo
   - 🧠 Consulta a IA

2. **Diagnóstico con IA:** Basado en la categoría y la descripción del usuario, n8n invoca agentes de IA (Google Gemini vía Langchain) que interpretan el problema y proveen pasos técnicos estructurados y amigables para solucionarlo localmente.

3. **Validación Conversacional:** El bot pregunta si la solución fue efectiva:
   - Si se resuelve ✅: El flujo se cierra de forma exitosa.
   - Si el error persiste ❌: El bot solicita datos básicos de contacto (Nombre, Cédula, Teléfono).

4. **Análisis, Extracción y Resumen (IA Analítica):** Un agente especializado de IA lee todo el historial del chat. Evalúa la criticidad del incidente original, genera una justificación técnica y construye un resumen estructurado (JSON) que consolida toda la información.

5. **Integración con iTop (ITSM):** Mediante peticiones REST automatizadas en n8n:
   - Se crea el registro del contacto (Person) en la base de datos de iTop.
   - Se genera el ticket de soporte técnico (UserRequest) asignado a la organización y con la urgencia calculada por la IA.
   - El bot responde al usuario en Telegram entregándole el número de referencia oficial del ticket.

## 🛠️ Tecnologías y Componentes

- **n8n:** Motor de automatización visual basado en nodos y orquestador del flujo.
- **Telegram Bot API:** Interfaz frontend conversacional.
- **Google Gemini (AI):** Modelos de lenguaje gemini-2.5-flash-lite y gemini-3.1-flash-lite utilizados para análisis cognitivo, extracción de datos y generación de respuestas estructuradas.
- **iTop (ITSM):** Plataforma ITIL de código abierto para la gestión de servicios (Service Desk) y base de datos de configuración (CMDB).
- **MariaDB:** Base de datos relacional que almacena toda la información de iTop.
- **Docker & Docker Compose:** Infraestructura contenerizada que permite un despliegue unificado y predecible de los servicios.

## 💻 Instalación y Despliegue

El proyecto está diseñado para ser desplegado fácilmente utilizando Docker Compose.

1. **Preparar el Repositorio:**
   Asegúrate de estar en el directorio raíz del proyecto donde se ubica el archivo docker-compose.yml.

2. **Levantar los Contenedores:**
   Ejecuta el siguiente comando para iniciar la infraestructura:

   ```bash
   docker-compose up -d
   ```

   _Este comando iniciará la base de datos MariaDB (cargando automáticamente el backup inicial BackupItop_20-05-2026.sql), el servidor web de iTop (puerto 8080) y el orquestador n8n (puerto 5678)._

3. **Configuración de n8n:**
   - Ingresa a la interfaz de n8n en http://localhost:5678.
   - Dirígete a la sección de configuración de flujos e **Importa** el archivo Project/AiOps Final Project.json.
   - (Opcional) Si utilizas webhooks externos, asegúrate de configurar tu túnel (ej. Ngrok) en las variables de entorno o configuración de n8n.

4. **Credenciales:**
   Dentro de n8n, deberás autenticar y configurar los nodos con tus credenciales:
   - **Telegram API:** Token del bot de Telegram.
   - **Google PaLM/Gemini API:** Llave de API para acceder a los modelos de inteligencia artificial.
   - **iTop HTTP Basic Auth:** Credenciales (Usuario/Contraseña) para interactuar con la API REST de iTop.

5. **Activación:**
   ¡Activa el flujo en n8n y tu asistente Vigia estará listo para operar y automatizar tus operaciones de TI!

---

_Desarrollado como Proyecto Final - Sistema de AiOps Integrado_
