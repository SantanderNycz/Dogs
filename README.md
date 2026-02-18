# 🐶 Dogs

Um projeto **front-end em React + Vite** que serve como interface de aplicação sobre cães — com rotas, autenticação e componentes reutilizáveis.

Este repositório contém a base de um app moderno em React, com roteamento, proteção de rotas, gerenciamento de sessão de usuário e páginas para exibição de fotos e perfil de usuários.

## 🚀 Tecnologias

O projeto foi construído com as seguintes tecnologias:

- **React** — Biblioteca principal para a interface;
- **Vite** — Ferramenta de build moderna e ultrarrápida;
- **React Router DOM** — Navegação por rotas no app;
- **Prop-Types** — Verificação de tipos para componentes;
- **Victory** — Biblioteca de gráficos e visualizações;
- **ESLint** — Linters para manter o código limpo e consistente.:contentReference[oaicite:2]{index=2}

## 🧠 Estrutura do Projeto

O app segue uma arquitetura baseada em **componentes React**, com:

📁 **src/**  
Contain os componentes, rotas e lógica do app (ex.: `Home`, `Login`, `User`, `Photo`, `UserProfile`, layouts como `Header` e `Footer`, além de um contexto de usuário `UserContext`).:contentReference[oaicite:3]{index=3}

📁 **public/**  
Arquivos públicos, incluindo `index.html` (carregador do app).:contentReference[oaicite:4]{index=4}

## ⭐ Funcionalidades Principais

Embora o README original ainda não esteja preenchido, este projeto já tem:

- Roteamento entre páginas (p. ex. Home, Login, Perfil);
- Área de Login e Logout;
- Proteção de rotas (acesso apenas para usuários autenticados);
- Componentes para exibir fotos;
- Espaço dedicado a perfis de usuário;
- Layout padrão com **Header** e **Footer**.:contentReference[oaicite:5]{index=5}

> ⚠️ A descrição completa muda conforme novas features ou endpoints forem definidos.

## 📦 Scripts disponíveis

Use os comandos abaixo para rodar o projeto localmente:

```bash
# instalar dependências
npm install
```

```bash
# iniciar em modo de desenvolvimento
npm run dev
```

```bash
# gerar build para produção
npm run build
```

```bash
# pré-visualizar versão de produção
npm run preview
```

## 🛠 Pré-requisitos

Node.js (versão 14+)

```bash
npm ou yarn
```

## 🗺️ Progresso & Próximos Passos

Este projeto está em desenvolvimento e exige trabalho contínuo para adicionar:

✔ Integração com API externa (para buscar dados de cães)
✔ Página de listagem e detalhes de raças/cães
✔ Local Storage ou autenticação real via backend
✔ Estilização responsiva e UI/UX polido

Contribuições e sugestões são bem-vindas! 😊