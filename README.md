# Tradutor de Artigos Técnicos com Azure AI

## 📌 Visão Geral

Este projeto foi desenvolvido como parte do desafio **Tradutor de Artigos Técnicos com Azure AI** da plataforma DIO. O objetivo é criar uma solução de tradução automática capaz de lidar com **conteúdos técnicos**, preservando contexto, termos específicos do domínio e clareza semântica.

A solução utiliza serviços de **Inteligência Artificial da Microsoft Azure**, combinando o **Azure Translator** e o **Azure OpenAI**, permitindo a tradução de textos técnicos para diferentes idiomas.

---

## 🧠 Tecnologias Utilizadas

* **Microsoft Azure**

  * Azure Translator
  * Azure OpenAI Service
  * Resource Group dedicado
* **Python**
* **Google Colab** (ambiente de desenvolvimento e testes)
* **APIs REST do Azure**

---

## 🏗️ Arquitetura da Solução

Fluxo simplificado da aplicação:

1. O usuário fornece um texto técnico
2. A aplicação envia o texto para a camada de tradução
3. O Azure Translator realiza a tradução
4. O Azure OpenAI auxilia na preservação de contexto técnico (quando aplicável)
5. O texto traduzido é retornado ao usuário

---

## ⚙️ Recursos Azure Criados

* **Grupo de Recursos**: `DIO-Translator`
  <img width="1359" height="679" alt="Screenshot 2026-01-27 20 40 05" src="https://github.com/user-attachments/assets/fc1d6bcd-376e-47ec-af6b-c72b6ca3f85a" />

* **Azure OpenAI**: `openai-dio-bootcamp-dev-eastus-wods001`
  <img width="1359" height="668" alt="Screenshot 2026-01-27 20 44 39" src="https://github.com/user-attachments/assets/cc744a37-06db-442f-99aa-b4ffa1c7b6c8" />

* **Azure Translator**: `tradutor-dio-bootcamp-dev-wods01`

  <img width="1359" height="668" alt="Screenshot 2026-01-27 20 46 44" src="https://github.com/user-attachments/assets/00397e34-49fd-424d-a240-2e21c3e424fa" />


Todos os recursos foram provisionados na região adequada para garantir desempenho e compatibilidade com o desafio.

---

## 🧪 Implementação

O projeto foi dividido em duas partes principais:

### 1️⃣ Camada de Tradução

Responsável por consumir a API do Azure Translator e realizar a tradução automática de textos técnicos.

📎 Link:
[https://colab.research.google.com/drive/12uZ9uq6SvjPnY9wL9daJj2OwBDx-LFNN](https://colab.research.google.com/drive/12uZ9uq6SvjPnY9wL9daJj2OwBDx-LFNN)

---

### 2️⃣ Aplicação de Teste

Aplicação desenvolvida para validar o funcionamento da camada de tradução, permitindo inserir textos e visualizar os resultados traduzidos.

📎 Link:
[https://colab.research.google.com/drive/1renIY9bDgXuH9XSnNz1kG1vKP9sgVi9Z](https://colab.research.google.com/drive/1renIY9bDgXuH9XSnNz1kG1vKP9sgVi9Z)

<img width="1358" height="724" alt="Screenshot 2026-01-27 20 57 51" src="https://github.com/user-attachments/assets/203c8f6e-5244-496a-9884-974f6b0259a9" />


---

## 🔐 Segurança

* As chaves de acesso do Azure **não estão expostas no código**
* Utilização de variáveis de ambiente para credenciais

---

## ✅ Conclusão

O projeto atende aos requisitos propostos pela DIO, demonstrando o uso prático de serviços de IA do Azure para resolver um problema real: tradução de artigos técnicos com preservação de contexto.

A solução pode ser expandida para suportar novos idiomas, domínios técnicos específicos e integração com aplicações web ou mobile.

---

📚 Projeto desenvolvido para fins educacionais no bootcamp Microsoft Certification Challenge – AI-102 (DIO).
