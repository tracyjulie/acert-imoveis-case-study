# Acert Imóveis: Estudo de Caso

**Portal administrativo imobiliário em produção:** https://acertimoveis.com/

> O código-fonte é privado (projeto comercial). Este repositório é um estudo de caso técnico que documenta o problema, a solução, a arquitetura e os aprendizados do projeto.

## Contexto

A Acert Imóveis precisava de um portal administrativo para a equipe interna operar as rotinas do negócio imobiliário, com acesso controlado por nível de permissão e processos de aprovação para as operações de cadastro e alteração.

## O que foi construído

- **Portal administrativo:** interface web de uso interno (não é um portal para clientes), com autenticação.
- **Controle de permissões em 4 níveis:** cada usuário acessa apenas o que o seu nível permite.
- **CRUDs com fluxo de solicitação e aprovação:** as operações passam por solicitação e aprovação de acordo com o nível de permissão do usuário.
- **Back-end:** Supabase com PostgreSQL, Auth, Storage e Edge Functions.

## Stack

- **Front-end:** React, TypeScript, Tailwind CSS, Vite
- **Back-end / BaaS:** Supabase (PostgreSQL, Auth, Storage, Edge Functions)
- **Deploy:** Hostinger + Cloudflare

## Arquitetura (visão geral)

```text
Navegador (equipe interna)
   │
   ▼
React SPA (Vite + TypeScript + Tailwind CSS)
   │
   ├── Supabase Auth ............ autenticação e controle de permissões (4 níveis)
   ├── PostgreSQL ............... dados do portal
   ├── Storage .................. arquivos e imagens
   └── Edge Functions ........... regras de servidor
```

## Meu papel

Projeto conduzido de ponta a ponta por mim, de forma autônoma (freelance/PJ): levantamento de requisitos, modelagem dos dados, desenvolvimento do front-end e do back-end, configuração do deploy e publicação em produção.

## Aprendizados

- Modelar controle de permissões em 4 níveis e refletir isso na interface e nas regras de acesso.
- Implementar CRUDs com fluxo de solicitação e aprovação condicionado ao nível de permissão.
- Levar um produto do requisito ao deploy, cuidando de interface, dados e publicação em produção.

## Resultado

- Portal administrativo **no ar** em domínio próprio: https://acertimoveis.com/

## Sobre

**Tracy Calabrez** - Desenvolvedora Full Stack (React · TypeScript · Node.js)  
[LinkedIn](https://www.linkedin.com/in/tracy-julie-calabrez-8911bb22b/) · [GitHub](https://github.com/tracyjulie) · [E-mail](mailto:tracyjuliecalabrez@gmail.com)
