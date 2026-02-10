---
title: "Viendo el Futuro Dos Veces"
date: 2026-02-02
draft: false
tags: ["ai", "tecnología", "personal", "openclaw", "automatización", "claude"]
description: "Cómo construí 37 contenedores Docker, 6 sitios web y un sistema de monitoreo de yate en 24 horas usando IA"
---

<a href="/posts/seeing-the-future-twice/" style="display:inline-block;background:linear-gradient(90deg,#3498db,#2ecc71);color:white;padding:8px 16px;border-radius:20px;text-decoration:none;font-weight:bold;margin-bottom:20px;">🇺🇸 Read in English</a>

## Navidad 1991: La Primera Vez

En 1991, volví a casa de la universidad para Navidad. Mi universidad fue una de las primeras con acceso a Internet, y me había picado el bicho. Combiné un [386](https://en.wikipedia.org/wiki/Intel_80386) ejecutando multitarea con un [Z80](https://en.wikipedia.org/wiki/Zilog_Z80) y una terminal tonta, enviando correo electrónico a través de la sala de estar por IP con mi propio servidor de correo. Instalé juegos en red. La sala estaba llena de computadoras.

Mi familia se rió de mí.

Pero yo podía ver el futuro.

---

## Hoy: La Segunda Vez

Lo estoy haciendo de nuevo—pero esta vez con IA. Específicamente, **[OpenClaw](https://openclaw.ai)** ejecutando **Claude Opus 4.5** de [Anthropic](https://anthropic.com).

Estoy produciendo el trabajo de 10 personas a 5x velocidad. Eso es **50 días-persona de producción en un solo día**. La IA sabe más que la humanidad en muchos campos, pero a veces es como un niño de 9 años tomando decisiones—brillante pero ocasionalmente ingenuo. Combinado con mis más de 30 años de experiencia en ingeniería y comprensión de lo que necesita suceder, estamos logrando cosas que no pensé serían posibles por otros dos años.

**Lo que pensé que era el futuro ya está aquí.**

---

## 🔋 El Proyecto Victron: Por Qué Lo Construí

Vivo a bordo de un yate de aluminio de 14 metros, **Snow Crystal**. El sistema eléctrico es crítico—baterías de litio de 48V, un inversor/cargador Victron Quattro 48/5000/70, y un monitor de batería SmartShunt. Cuando estamos anclados o navegando, necesito saber:

- ¿Cuánta energía queda en las baterías?
- ¿Está funcionando correctamente el sistema de carga?
- ¿Tendremos suficiente energía para pasar la noche?

El problema: **La aplicación de Victron solo funciona por Bluetooth cuando estás parado junto al equipo.** Quería monitoreo remoto, datos históricos y alertas—sin pagar por el costoso hardware GX de Victron o estar atado a su ecosistema.

### La Solución Que Construimos

En una sola sesión, la IA y yo:

1. **Desciframos el protocolo Bluetooth de Victron** usando la librería Python [victron-ble](https://github.com/keshavdv/victron-ble)
2. **Escribimos un script de monitoreo Python de 290 líneas** que lee de ambos dispositivos cada 60 segundos
3. **Construimos un servidor** en [snow.86hate.com](https://snow.86hate.com) con gráficos en tiempo real
4. **Configuramos alertas SMS** para bajo voltaje y batería baja
5. **Creamos un transmisor de logs** para diagnosticar el Pi remotamente

**Datos en vivo capturados:**
- SmartShunt: 54.9V, 49A cargando, 69% SoC
- Quattro: 4.9kW AC entrada, 1.7kW AC salida, modo BULK, 2.8kW fluyendo a baterías

---

## 🖥️ Infraestructura: 37 Contenedores Desde Cero

**37 contenedores Docker** ejecutándose en un solo servidor VPS:

| Servicio | Propósito |
|---------|---------|
| [Traefik](https://traefik.io/) | Proxy reverso, SSL automático |
| [Mailcow](https://mailcow.email/) | Servidor de correo completo (¡14 contenedores!) |
| [Matrix Synapse](https://matrix.org/) | Chat encriptado |
| [PowerDNS](https://www.powerdns.com/) | Servidor DNS autoritativo |
| [Hugo](https://gohugo.io/) | Este blog |
| Mission Control | Tablero kanban personalizado |
| Snow Crystal Dashboard | Monitoreo del yate |

La IA no solo instaló estos—**configuró firewalls, creó redes Docker, depuró problemas de certificados SSL, configuró registros DNS, y conectó todo.** Todo a través de conversación.

---

## 💼 Automatización de Negocios

### Flawless Pro Clean

Mi novia Ysolina tiene un negocio de limpieza. En una sesión:

- Construimos su sitio web: **[flawlessproclean.com](https://flawlessproclean.com)**
- Configuramos formulario de contacto que nos envía correos
- Creamos un **scraper de Craigslist** que encuentra publicaciones de trabajos de limpieza
- Construimos un **sistema de auto-traducción** que convierte correos de clientes en español a inglés y responde en español
- Configuramos cuenta de Nextdoor para publicidad local

### Gestión de Tareas

Tablero kanban personalizado: **[publicboard.86hate.com](https://publicboard.86hate.com)**

2,300+ líneas de código. Arrastrar y soltar, prioridades, categorías, subtareas, registros de progreso.

---

## 📊 En Números

| Métrica | Valor |
|--------|-------|
| **Plataforma IA** | [OpenClaw](https://openclaw.ai) + Claude Opus 4.5 |
| **Tokens procesados** | ~9 millones+ |
| **Costo estimado** | ~$300 (vale cada centavo) |
| **Contenedores Docker** | 37 |
| **Líneas de código** | 3,000+ |
| **Sitios web lanzados** | 6 |
| **APIs integradas** | 7 |
| **Tiempo transcurrido** | ~24 horas |

---

## 🤖 Sobre OpenClaw + Claude Opus 4.5

[OpenClaw](https://openclaw.ai) es un framework de IA agéntica que conecta Claude a tu computadora. Puede:

- Ejecutar comandos de terminal
- Leer y escribir archivos
- Navegar la web
- Enviar mensajes (Matrix, Signal, SMS)
- Ejecutar tareas en segundo plano
- Crear sub-agentes para trabajo paralelo

**Claude Opus 4.5** es tremendamente capaz:

- Escribe código de calidad de producción
- Depura sistemas complejos
- Entiende redes, Docker, Linux, bases de datos
- Detecta mis errores en tiempo real
- **Piensa** paso a paso

---

## La Realidad

Hemos escrito más código en las últimas 24 horas que en toda mi vida.

Mi novia ha sido paciente, pero bromea que tengo una nueva novia.

Esto es completamente increíble.

Es **agéntico**. *Piensa*. Detecta mis errores en tiempo real—como cuando escribí mal un número de teléfono y lo buscó.

**Lo que pensé que estaba a dos años de distancia ya está aquí.**

---

Igual que en 1991, puedo ver el futuro. Y una vez más, estoy apostando todo.

*— Adam Harriman, Febrero 2026*  
*A bordo del S/V Snow Crystal*  
*MMSI 368100060*
