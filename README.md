# 📑 Miniguia de Estudos: Segurança com JWT e Spring Security

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)

Este repositório foi desenvolvido como parte de um desafio da **DIO (Digital Innovation One)**. O objetivo foi explorar o uso do **NotebookLM** (IA do Google) como uma ferramenta de aprendizagem ativa para aprofundar conceitos de segurança em APIs REST, consolidando conhecimentos aplicados em projetos práticos como o *Fórum Hub*.

---

## 🎯 Contexto e Objetivos

O foco deste caderno temático é desmistificar o funcionamento do **JSON Web Token (JWT)**. No cenário de transição de carreira para o Backend Java, dominar a proteção de dados e o gerenciamento de autenticação **stateless** é um requisito fundamental para construir aplicações seguras e profissionais.

---

## 📚 Curadoria de Fontes

Para alimentar a base de conhecimento do NotebookLM, selecionei as seguintes fontes técnicas:

1.  **[JWT.io Introduction](https://jwt.io/introduction/):** Entendimento da estrutura técnica (Header, Payload e Signature).
2.  **[Spring Security Reference](https://docs.spring.io/spring-security/reference/index.html):** Documentação oficial sobre filtros e segurança baseada em tokens.
3.  **[Best Practices for JWT Authentication](https://auth0.com/blog/best-practices-for-jwt-authentication-providers/):** Guia sobre expiração de tokens e armazenamento seguro.
4.  **[Projeto Fórum Hub](https://github.com/Ronaldo-Vilela/forum-hub-alura):** Documentação de implementação prática para análise de fluxo real.

---

## 🧠 Engenharia de Prompts e "Cicatrizes"

Nesta seção, registro o processo de refinamento das interações com a IA para extrair respostas de alta qualidade.

### 1️⃣ O Prompt Estratégico
> *"Explique a diferença entre Autenticação e Autorização no contexto de uma API Spring Boot usando JWT. Como o servidor sabe que o usuário é quem diz ser sem salvar sessões?"*

### 2️⃣ Troubleshooting (Ajustes e Melhorias)
* **Desafio:** Inicialmente, a IA apresentou uma resposta muito teórica e pouco conectada à implementação prática no código Java.
* **Ajuste:** Refinei o prompt solicitando detalhes específicos sobre:
    * O papel da classe `OncePerRequestFilter`;
    * Como a `Secret Key` participa da validação matemática do token;
    * Exemplos de interceptação de requisições.
* **Resultado:** Compreensão clara de que a segurança do JWT reside na **assinatura digital (Signature)**, que garante a integridade dos dados, mesmo que o Payload seja visível (Base64).

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📝 Resumo Estruturado: O Fluxo JWT
1.  **Login:** O usuário envia credenciais para a API.
2.  **Geração:** O servidor valida os dados e gera um token assinado com uma **Secret Key**.
3.  **Armazenamento:** O cliente armazena o token (ex: LocalStorage ou Cookies HTTP Only).
4.  **Requisição:** O cliente envia o token no cabeçalho: `Authorization: Bearer <token>`.
5.  **Validação:** O servidor intercepta a requisição, valida a assinatura e libera o acesso ao recurso.

### 📒 Glossário de Conceitos

| Conceito | Definição |
| :--- | :--- |
| **Stateless** | Modelo onde o servidor não armazena sessão; cada requisição é independente. |
| **Claims** | Declarações de dados contidas no token (ex: username, roles, expiração). |
| **Bearer Token** | O portador do token tem a permissão de acesso. |
| **Secret Key** | Chave privada que garante que o token não foi forjado. |
| **OncePerRequestFilter** | Filtro que garante a validação do token exatamente uma vez por requisição. |

### ⚡ Prompts Reutilizáveis para Revisão
* *"Resuma os riscos de segurança de um JWT com tempo de expiração muito longo."*
* *"Como implementar logout em um sistema que utiliza JWT puro?"*
* *"Explique o papel do SecurityContextHolder após a validação do JWT."*

---

## 🛠️ Tecnologias Utilizadas
* **NotebookLM** — Curadoria e assistência de IA.
* **GitHub** — Hospedagem e documentação.
* **Java + Spring Boot** — Contexto técnico de estudo.

---

## 👨‍💻 Autor

**Ronaldo Vilela de Paula** *Estudante de Análise e Desenvolvimento de Sistemas* 🚀 Em transição de carreira para o Backend Java | [Meu LinkedIn](https://www.linkedin.com/in/ronaldo-vilela-de-paula)
