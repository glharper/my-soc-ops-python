<!-- l10n-sync: source-file="README.md" -->
🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### Bingo Social para encontros presenciais — desenvolvido com GitHub Copilot

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-2.0-3D72D7?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Quebre o gelo. Encontre sua galera. Consiga cinco em linha!*

</div>

---

## 🎮 O que é Soc Ops?

Soc Ops é um aplicativo web de **Bingo Social** criado para eventos presenciais ao vivo. Cada jogador recebe um cartão de bingo 5×5 aleatório cheio de perguntas divertidas — *"vai de bicicleta para o trabalho"*, *"fala mais de 2 idiomas"*, *"sabe fazer malabarismo"* — e compete para encontrar pessoas reais que correspondam. Quem conseguir cinco em linha primeiro vence!

Mas é mais do que um jogo: Soc Ops é o **projeto que você vai transformar** durante este workshop prático. Partindo de um aplicativo funcional mas simples, você usará o **Modo Agente do VS Code** e o **GitHub Copilot** para redesenhar a interface, criar agentes de IA personalizados e desenvolver novas funcionalidades — tudo sem escrever uma única linha de código à mão!

---

## 🧠 O Que Você Vai Aprender

| # | Habilidade | Descrição |
|---|------------|-----------|
| 1 | **Engenharia de Contexto** | Ensine a IA sobre sua base de código com instruções personalizadas |
| 2 | **Primitivas Agênticas** | Sessões CLI do Copilot, agentes em nuvem e fluxos personalizados |
| 3 | **Desenvolvimento Design-First** | Deixe a IA iterar na UI enquanto você guia a visão |
| 4 | **Desenvolvimento Orientado a Testes** | Use agentes TDD para desenvolver funcionalidades confiáveis rapidamente |

---

## 🛠️ Stack Tecnológico

| Camada | Tecnologia |
|--------|-----------|
| Linguagem | Python 3.13 |
| Framework Web | FastAPI + Jinja2 |
| Interatividade | HTMX (sem etapa de build!) |
| Gerenciador de Pacotes | [uv](https://github.com/astral-sh/uv) |
| Ambiente de Desenvolvimento | VS Code DevContainer |

---

## ⚡ Início Rápido

```bash
# 1. Instalar dependências
uv sync

# 2. Executar o servidor de desenvolvimento
uv run uvicorn app.main:app --reload --reload-dir app --host 0.0.0.0 --port 8000
```

Então abra **http://localhost:8000** e comece a jogar. 🎉

> 💡 **Dica:** Use o **DevContainer** incluído para um ambiente totalmente pré-configurado — sem necessidade de instalar Python localmente!

---

## 📚 Guia do Lab

| Parte | Título | Tempo |
|-------|--------|-------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visão Geral & Lista de Verificação | — |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | 15 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Frontend Design-First | 15 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agente | 20 min |

> 📝 Os guias do lab também estão disponíveis na pasta [`workshop/`](workshop/) para leitura offline.

**Tempo total: ~1 hora · Nível: Intermediário**

---

## 🚀 Primeiros Passos

Acesse **[Parte 00: Visão Geral](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)** para pré-requisitos e instruções de configuração.

**Lista de pré-requisitos:**
- [ ] VS Code **v1.107+**
- [ ] **GitHub Copilot** ativo (Free, Pro, Business ou Enterprise)
- [ ] Python 3.13 e `uv` instalados (ou use o DevContainer)

> ⚠️ **Usuários do plano gratuito do Copilot:** Os Agentes em Nuvem não estão disponíveis nos planos gratuitos. O workshop inclui instruções alternativas onde os Agentes em Nuvem são utilizados.

---

## 🤝 Contribuições

Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para diretrizes. Este projeto segue o [Código de Conduta da Microsoft Open Source](https://opensource.microsoft.com/codeofconduct/).
