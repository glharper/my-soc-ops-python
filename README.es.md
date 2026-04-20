<!-- l10n-sync: source-file="README.md" -->
🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### Bingo Social para encuentros presenciales — potenciado por GitHub Copilot

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-2.0-3D72D7?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Rompe el hielo. Encuentra a tu gente. ¡Consigue cinco en fila!*

</div>

---

## 🎮 ¿Qué es Soc Ops?

Soc Ops es una aplicación web de **Bingo Social** creada para eventos presenciales en vivo. Cada jugador recibe una tarjeta de bingo 5×5 aleatoria llena de preguntas divertidas — *"va al trabajo en bicicleta"*, *"habla más de 2 idiomas"*, *"sabe hacer malabares"* — y compite por encontrar personas reales que coincidan. ¡El primero en conseguir cinco en fila gana!

Pero es más que un juego: Soc Ops es el **proyecto que transformarás** durante este taller práctico. Partiendo de una aplicación funcional pero básica, usarás el **Modo Agente de VS Code** y **GitHub Copilot** para rediseñar la interfaz, crear agentes de IA personalizados y desarrollar nuevas funciones — ¡sin escribir una sola línea de código a mano!

---

## 🧠 Lo Que Aprenderás

| # | Habilidad | Descripción |
|---|-----------|-------------|
| 1 | **Context Engineering** | Enseña a la IA tu base de código con instrucciones personalizadas |
| 2 | **Primitivas Agénticas** | Sesiones CLI de Copilot, agentes en la nube y flujos personalizados |
| 3 | **Desarrollo Design-First** | Deja que la IA itere en la interfaz mientras tú guías la visión |
| 4 | **Desarrollo Orientado a Tests** | Usa agentes TDD para desarrollar funciones confiables rápidamente |

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Lenguaje | Python 3.13 |
| Framework Web | FastAPI + Jinja2 |
| Interactividad | HTMX (¡sin paso de compilación!) |
| Gestor de Paquetes | [uv](https://github.com/astral-sh/uv) |
| Entorno de Desarrollo | VS Code DevContainer |

---

## ⚡ Inicio Rápido

```bash
# 1. Instalar dependencias
uv sync

# 2. Ejecutar el servidor de desarrollo
uv run uvicorn app.main:app --reload --reload-dir app --host 0.0.0.0 --port 8000
```

Luego abre **http://localhost:8000** y comienza a jugar. 🎉

> 💡 **Consejo:** ¡Usa el **DevContainer** incluido para un entorno completamente preconfigurado — sin necesidad de instalar Python localmente!

---

## 📚 Guía del Laboratorio

| Parte | Título | Tiempo |
|-------|--------|--------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visión General y Lista de Verificación | — |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuración y Context Engineering | 15 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Desarrollo Frontend Orientado al Diseño | 15 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agente | 20 min |

> 📝 Las guías del laboratorio también están disponibles en la carpeta [`workshop/`](workshop/) para lectura sin conexión.

**Tiempo total: ~1 hora · Nivel: Intermedio**

---

## 🚀 Primeros Pasos

Dirígete a **[Parte 00: Visión General](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)** para los requisitos previos e instrucciones de configuración.

**Lista de requisitos:**
- [ ] VS Code **v1.107+**
- [ ] **GitHub Copilot** activo (Free, Pro, Business o Enterprise)
- [ ] Python 3.13 y `uv` instalados (o usa el DevContainer)

> ⚠️ **Usuarios del plan gratuito de Copilot:** Los Agentes en la Nube no están disponibles en los planes gratuitos. El taller incluye instrucciones alternativas donde se usan Agentes en la Nube.

---

## 🤝 Contribuciones

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para conocer las pautas. Este proyecto sigue el [Código de Conducta de Microsoft Open Source](https://opensource.microsoft.com/codeofconduct/).
