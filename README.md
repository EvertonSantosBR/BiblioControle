# BiblioControle — Sistema de Gestão de Bibliotecas

Sistema web para bibliotecas escolares e universitárias: acervo, leitores, empréstimos, consultas no local e frequência, com leitura de código de barras e uma área própria para o aluno.

**Demo:** [biblio-controle.vercel.app](https://biblio-controle.vercel.app) · **Status:** em produção, em evolução

## O problema

Em muitas bibliotecas o empréstimo ainda é anotado em fichas de papel ou planilhas. Fica difícil saber quais livros estão fora, quem está com atraso, quem pode ou não pegar um livro e quantas pessoas usam o espaço. O BiblioControle registra cada movimentação, mostra a disponibilidade do acervo em tempo real e agiliza o balcão com leitura de código de barras.

## Funcionalidades

- **Acervo:** cadastro individual ou em lote, busca por gênero e autor, estatísticas e consulta por código de barras
- **Leitores:** cadastro por curso e turma, busca, carteirinha com código de barras e bloqueio de usuários
- **Empréstimos e devoluções:** empréstimos ativos, histórico, devolução e indicadores
- **Consultas no local:** registro de livros usados dentro da biblioteca, com devolução e estatísticas
- **Frequência:** listas de presença com registro de entrada e saída
- **Área do aluno:** login próprio, painel com seus empréstimos e livros disponíveis
- **Perfis de acesso:** aluno, assistente e administrador; exclusões restritas ao administrador
- **Sessão:** logout automático por inatividade

## Tecnologias

| Camada | Ferramentas |
|---|---|
| Front-end | React 19, Vite, Tailwind CSS, React Router, React Hook Form, Axios, JsBarcode, Lucide |
| Back-end | Node.js 18+, Express, Sequelize (ORM), Joi e express-validator |
| Segurança | JWT, bcrypt, Helmet, express-rate-limit, CORS com lista de origens |
| Banco de dados | PostgreSQL (Supabase) |
| Deploy | Vercel (front-end e API serverless) |

## Arquitetura

```
BiblioControle/
├── client/                 # SPA em React (Vite)
│   └── src/
│       ├── pages/          # Dashboard, Books, Loans, Users, Attendance, LocalConsultations, Student*
│       ├── components/     # layout, ui e carteirinha do aluno
│       ├── context/        # autenticação e notificações (toast)
│       ├── hooks/          # leitor de código de barras e logout por inatividade
│       └── services/       # cliente HTTP, autenticação e validação
└── server/                 # API REST em Express
    ├── src/
    │   ├── routes/         # auth, users, books, loans, local-consultations, attendance, student
    │   ├── controllers/    # regras de negócio de cada módulo
    │   ├── models/         # Admin, User, Book, Loan, LocalConsultation, AttendanceList/Record, BlockedUser
    │   ├── middleware/     # autenticação JWT, perfis e validação de entrada
    │   └── config/         # conexão Sequelize + PostgreSQL
    ├── sync_db.js          # cria/atualiza as tabelas
    └── seed.js             # cria um administrador inicial
```

A API tem 44 endpoints organizados em 7 módulos, todos sob o prefixo `/api` (ex.: `GET /api/books`, `POST /api/loans`, `GET /api/health`).

## Como executar localmente

Pré-requisitos: Node.js 18+ e um banco PostgreSQL (local ou Supabase).

```bash
git clone https://github.com/EvertonSantosBR/BiblioControle.git
cd BiblioControle
```

**1. API**

```bash
cd server
npm install
```

Crie `server/src/.env`:

```env
DATABASE_URL=postgres://usuario:senha@host:5432/bibliocontrole
JWT_SECRET=gere-uma-chave-longa-e-aleatoria
CLIENT_URL=http://localhost:5173
NODE_ENV=development
PORT=5000
```

```bash
node sync_db.js   # cria as tabelas
node seed.js      # cria o administrador inicial (troque a senha depois do primeiro acesso)
npm run dev       # API em http://localhost:5000
```

**2. Front-end** (em outro terminal)

```bash
cd client
npm install
cp .env.example .env   # VITE_API_URL=http://localhost:5000
npm run dev            # http://localhost:5173
```

No Windows, `iniciar-bibliocontrole.bat` sobe a API e o front-end de uma vez.

## Demonstração

<!-- Substitua pelos prints do sistema -->
| Painel | Empréstimos | Área do aluno |
|---|---|---|
| ![Painel](docs/dashboard.png) | ![Empréstimos](docs/emprestimos.png) | ![Aluno](docs/aluno.png) |

## Histórico

A primeira versão (2024) usava EJS, MySQL e Electron. A versão atual separou front-end e API, migrou para PostgreSQL e passou a rodar na Vercel.

## Autor

**Everton Ferreira dos Santos** — [LinkedIn](https://www.linkedin.com/in/evertonferreira7/) · [GitHub](https://github.com/EvertonSantosBR)
