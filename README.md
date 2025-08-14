# 📦 Estoque GPT

O **Estoque GPT** é uma aplicação desenvolvida em **Python** com **Streamlit** e **LangChain**, integrada à API da **OpenAI** e a um banco de dados **SQLite**.  
Seu objetivo é atuar como um assistente virtual capaz de responder perguntas sobre estoque de produtos, preços e reposições de forma inteligente e em **português brasileiro**.

---

## 🔍 Como funciona
O usuário digita uma pergunta no aplicativo (ex: *"Quais produtos precisam de reposição?"*).  
O sistema utiliza o **LangChain** para interpretar a pergunta, consultar o banco de dados e retornar uma resposta estruturada e amigável.

---

## 🛠 Ferramentas e Tecnologias
- **Python** → Linguagem principal do projeto.
- **Streamlit** → Framework para criar a interface web interativa.
- **LangChain** → Orquestra a comunicação entre o modelo de linguagem e o banco de dados.
- **LangChain Community** → Ferramentas adicionais para trabalhar com bancos de dados.
- **OpenAI GPT** → Modelo de linguagem para processar e interpretar perguntas.
- **SQLite** → Banco de dados que armazena informações do estoque.
- **Python Decouple** → Gerenciamento seguro das variáveis de ambiente (API Key).
- **SQLAlchemy** → Abstração para consultas ao banco de dados.

---

## 🎯 Objetivo do Projeto
Demonstrar a integração entre **IA generativa** e **bancos de dados** para criar um agente conversacional capaz de:
- Interpretar perguntas em linguagem natural.
- Executar consultas SQL automaticamente.
- Retornar respostas contextualizadas para gestão de estoque.

---
