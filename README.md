# 🏋️ Gym Pro — SaaS para Gestão de Academias

**Gym Pro** é uma plataforma SaaS multi-tenant completa para gestão de academias, construída com **React + TypeScript + Vite** no front-end e **Supabase** (PostgreSQL + Auth + Edge Functions + Storage) no back-end.

> **Stack**: React 18 · TypeScript 5 · Vite 8 · Tailwind CSS 3 · Supabase · Radix UI · Framer Motion · ECharts/Recharts · MercadoPago

---

## 📑 Índice

- [Funcionalidades](#-funcionalidades)
- [Arquitetura](#-arquitetura)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Banco de Dados](#-banco-de-dados)
- [Edge Functions](#-edge-functions)
- [Storage (Buckets)](#-storage-buckets)
- [Segurança](#-segurança)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Instalação e Desenvolvimento](#-instalação-e-desenvolvimento)
- [Seeds e Dados Iniciais](#-seeds-e-dados-iniciais)
- [Deploy](#-deploy)
- [Licença](#-licença)

---

## ✨ Funcionalidades

### Gestão de Academia
| Módulo | Descrição |
|---|---|
| **Multi-Tenant** | Cada academia é um tenant isolado por `gym_id`. Owner cria a academia e recebe role `admin` automaticamente. |
| **Membros** | Cadastro, listagem, detalhes, exportação CSV/PDF, controle de membership (basic/premium/vip) e data de expiração. |
| **Staff** | Gerenciamento de trainers e admins vinculados à academia. |
| **Máquinas** | Cadastro de equipamentos com imagem, QR Code único e vinculação a exercícios. |
| **Planos de Membership** | Configuração de planos (basic/premium/vip) com preço, duração e features. |

### Treinos e Exercícios
| Módulo | Descrição |
|---|---|
| **Biblioteca de Exercícios** | +400 exercícios categorizados (strength, cardio, flexibility, balance, HIIT) com grupos musculares, imagens e vídeos. |
| **Planos de Treino** | Criação de planos semanais com dias, exercícios por fase (warmup/main/cooldown), sets, reps, descanso e notas. Drag-and-drop com `@dnd-kit`. |
| **Sessões de Treino** | Tracking em tempo real com timer de descanso, registro de sets (peso, reps, duração, distância, velocidade, calorias) e cálculo de XP. |
| **1RM & Maxes** | Registro de recordes pessoais por exercício com histórico. |

### Nutrição
| Módulo | Descrição |
|---|---|
| **Planos Nutricionais** | Editor completo de planos com refeições, macros (proteína, carboidratos, gordura), calorias e alimentos. |
| **Biblioteca de Alimentos** | Integração com API USDA para busca de alimentos e valores nutricionais. |
| **Tracking Diário** | Registro e acompanhamento de consumo diário com gráficos de aderência e anéis de macros. |
| **Gráfico de Peso** | Histórico visual de evolução de peso corporal. |

### Gamificação
| Módulo | Descrição |
|---|---|
| **Conquistas** | Sistema de achievements com 7 tipos de condição: total de sessões, streak, sessões por semana, XP total, sessões por categoria, volume total e minutos de cardio. |
| **XP & Níveis** | Acumulação de XP por treinos completados, com cálculo automático. |

### Inteligência Artificial
| Módulo | Descrição |
|---|---|
| **Chat Trainer** | IA assistente para treinadores: gera planos de treino, sugere exercícios e responde dúvidas técnicas. Usa OpenRouter com modelo configurável por academia. |
| **Chat Member** | IA assistente para membros: responde sobre treinos, nutrição e progresso pessoal com contexto do perfil do usuário. |

### Pagamentos
| Módulo | Descrição |
|---|---|
| **MercadoPago** | Integração completa: checkout de memberships, webhooks para confirmação automática de pagamento e renovação. |
| **Histórico** | Registro de payments com status (pending/approved/rejected/cancelled/refunded). |

### Check-In
| Módulo | Descrição |
|---|---|
| **QR Code** | Cada membro recebe um QR code único. Scanner integrado com `html5-qrcode`. |
| **Manual** | Check-in manual por admins/trainers. |
| **Analytics** | Vista de check-ins do dia com perfil do membro. |

### Relatórios & Analytics
| Módulo | Descrição |
|---|---|
| **Dashboard** | Métricas em tempo real: membros ativos, check-ins hoje, revenue, distribuição por plano. |
| **Churn** | Vista `member_churn_status` que classifica membros em verde/amarelo/vermelho baseado em atividade recente. |
| **Relatórios** | Gráficos interativos com ECharts e Recharts. Exportação de dados. |
| **Notificações** | Sistema de notificações com alerta de memberships expirando. |

### Configurações Globais
| Módulo | Descrição |
|---|---|
| **Registro** | Toggle para habilitar/desabilitar registro de novos usuários, com bloqueio tanto no front-end quanto via Edge Function `validate-signup`. |
| **Audit Log** | Log de alterações de configurações com registro de quem alterou, valor anterior e novo. |

---

## 🏗 Arquitetura

```
┌──────────────────────────────────────────────────┐
│                   Front-End (SPA)                │
│        React 18 + TypeScript + Vite + TailwindCSS│
│                                                  │
│  Pages ─► Components ─► Actions ─► Supabase JS   │
│                                                  │
│  Theming: next-themes (dark/light)               │
│  Routing: react-router-dom v7                    │
│  Animations: framer-motion                       │
│  Charts: echarts + recharts                      │
│  CAPTCHA: Cloudflare Turnstile                   │
│  Drag & Drop: @dnd-kit                           │
└──────────────────────────┬───────────────────────┘
                           │ HTTPS (anon key)
                           ▼
┌──────────────────────────────────────────────────┐
│                 Supabase Platform                 │
│                                                  │
│  ┌────────┐  ┌─────────────┐  ┌──────────────┐  │
│  │  Auth   │  │  PostgreSQL  │  │   Storage    │  │
│  │(signup, │  │  + RLS + fn  │  │  (buckets)   │  │
│  │ login)  │  │             │  │              │  │
│  └────────┘  └─────────────┘  └──────────────┘  │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │         Edge Functions (Deno)            │    │
│  │  validate-signup · assign-role           │    │
│  │  chat-trainer · chat-member              │    │
│  │  checkout-mp · webhook-mp                │    │
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

### Fluxo de Autenticação

1. Usuário acessa `/register` → front verifica `global_settings.allow_registration`
2. Se habilitado → preenche formulário (Owner ou Member)
3. Supabase Auth hook `validate-signup` valida dados e verifica novamente `allow_registration`
4. Trigger `on_auth_user_created` cria perfil automaticamente
5. Se Owner → `create_gym_for_owner()` cria academia e atribui role `admin`
6. Se Member → `assign-role` Edge Function atribui role e `gym_id` via invite code

---

## 📁 Estrutura do Projeto

```
gym-saas-main/
├── index.html                    # Entry point HTML
├── vite.config.ts                # Configuração Vite + alias @/
├── tailwind.config.ts            # Configuração Tailwind CSS
├── tsconfig.json                 # Configuração TypeScript
├── package.json                  # Dependências e scripts
├── .env                          # Variáveis de ambiente (NÃO commitar!)
│
├── src/
│   ├── main.tsx                  # Bootstrap React
│   ├── App.tsx                   # Router principal (28 rotas)
│   ├── index.css                 # Estilos globais + Tailwind
│   │
│   ├── pages/                    # 28 páginas
│   │   ├── LandingPage.tsx       # Landing page pública
│   │   ├── LoginPage.tsx         # Login
│   │   ├── RegisterPage.tsx      # Registro (Owner/Member)
│   │   ├── DashboardPage.tsx     # Dashboard principal
│   │   ├── AdminPage.tsx         # Painel administrativo
│   │   ├── MembersPage.tsx       # Listagem de membros
│   │   ├── MemberDetailPage.tsx  # Detalhes do membro
│   │   ├── EntrenamientoPage.tsx # Treinos
│   │   ├── ExercisesPage.tsx     # Biblioteca de exercícios
│   │   ├── NutricionPage.tsx     # Nutrição
│   │   ├── PlanesPage.tsx        # Planos de treino
│   │   ├── ProgressPage.tsx      # Progresso do membro
│   │   ├── AchievementsPage.tsx  # Conquistas
│   │   ├── CheckInPage.tsx       # Check-in QR
│   │   ├── ReportsPage.tsx       # Relatórios
│   │   ├── ProfilePage.tsx       # Perfil do usuário
│   │   ├── StaffPage.tsx         # Gestão de staff
│   │   ├── PersonasPage.tsx      # Personas
│   │   ├── OnboardingPagoPage.tsx# Onboarding de pagamento
│   │   └── Pago*.tsx             # Páginas de retorno do pagamento
│   │
│   ├── components/               # 22 pastas de componentes
│   │   ├── admin/                # GymSettingsPanel, MembershipPlansPanel, ExportPanel
│   │   ├── auth/                 # LoginForm, register/ (Owner, Member, CAPTCHA, PasswordInput)
│   │   ├── chat/                 # ChatPanel, TrainerChat, MemberChat, AISparkle
│   │   ├── check-in/             # Scanner QR e check-in manual
│   │   ├── dashboard/            # Widgets do dashboard
│   │   ├── exercises/            # Cards, grids, dialogs de exercícios
│   │   ├── landing/              # Componentes da landing page
│   │   ├── layout/               # AuthLayout, DashboardLayout
│   │   ├── machines/             # Painel de máquinas
│   │   ├── members/              # Listagem e detalhes de membros
│   │   ├── notifications/        # Sistema de notificações
│   │   ├── nutrition/            # Editor de planos, food library, macros, gráficos
│   │   ├── onboarding/           # Fluxo de onboarding
│   │   ├── payment/              # PaymentModal (MercadoPago)
│   │   ├── planes/               # Planos de treino
│   │   ├── profile/              # Configurações de perfil
│   │   ├── progress/             # Gráficos de progresso
│   │   ├── providers/            # ThemeProvider
│   │   ├── reports/              # Componentes de relatórios
│   │   └── ui/                   # 33 componentes base (button, dialog, card, input...)
│   │
│   ├── actions/                  # 16 server actions (Supabase queries)
│   │   ├── achievements.ts       # CRUD de conquistas
│   │   ├── check-in.ts           # Check-in/out
│   │   ├── create-gym.ts         # Criação de academia
│   │   ├── exercise-maxes.ts     # Recordes pessoais
│   │   ├── generate-plan.ts      # Geração de planos via IA
│   │   ├── gym-settings.ts       # Configurações globais
│   │   ├── import-exercises.ts   # Import em massa
│   │   ├── machines.ts           # CRUD de máquinas
│   │   ├── members.ts            # Gestão de membros
│   │   ├── membership-plans.ts   # Planos de membership
│   │   ├── nutrition.ts          # Planos nutricionais
│   │   ├── nutrition-tracking.ts # Tracking diário
│   │   ├── onboarding.ts         # Onboarding
│   │   ├── profile-settings.ts   # Configurações de perfil
│   │   ├── usda.ts               # API USDA (alimentos)
│   │   └── workout-sessions.ts   # Sessões de treino
│   │
│   ├── hooks/                    # Custom hooks
│   │   ├── use-screen-size.ts    # Responsive breakpoints
│   │   ├── useClientTransition.ts# Transições de estado
│   │   ├── useConsent.ts         # Consentimento de cookies (LGPD)
│   │   └── useRouter.ts         # Router helpers
│   │
│   ├── lib/                      # Utilitários e serviços
│   │   ├── supabase/client.ts    # Singleton do Supabase client
│   │   ├── achievements/types.ts # Tipos do sistema de gamificação
│   │   ├── chat/agents.ts        # Configuração de agentes IA
│   │   ├── date-ar.ts            # Formatação de datas
│   │   ├── export.ts             # Exportação CSV/PDF
│   │   ├── nutrition.ts          # Cálculos nutricionais
│   │   └── utils.ts              # cn(), helpers gerais
│   │
│   └── types/                    # Tipos TypeScript
│       ├── database.ts           # Tipos gerados do Supabase (17 tabelas + views + functions)
│       └── index.ts              # Re-exports de tipos
│
└── supabase/
    ├── config.toml               # Configuração do Supabase CLI
    ├── 1- seed.sql               # Seed principal (~210KB)
    ├── 2- seed_planos_treino.sql # Seed de planos de treino (~112KB)
    ├── 3- seed_nutrition.sql     # Seed de nutrição (~86KB)
    │
    ├── migrations/               # 15 migrations SQL
    │   ├── 20250101000000_initial_schema.sql
    │   ├── 20250601000000_checkins_fk_and_churn_view.sql
    │   ├── 20250620000000_openrouter_ai_chat.sql
    │   ├── 20250620010000_auto_admin_role.sql
    │   ├── 20250620020000_add_missing_schema_objects.sql
    │   ├── 20250620030000_notify_expiring_memberships.sql
    │   ├── 20250620040000_workout_tracking_tables.sql
    │   ├── 20250620050000_membership_plans_unique.sql
    │   ├── 20250620060000_public_read_plans.sql
    │   ├── 20250620070000_mp_credentials_and_payments.sql
    │   ├── 20250620080000_allow_signup_role.sql
    │   ├── 20250620090000_security_hardening.sql
    │   ├── 20250620100000_storage_setup.sql
    │   ├── 20250620110000_allow_registration_setting.sql
    │   └── 20250620111000_fix_logs_fk.sql
    │
    └── functions/                # 6 Edge Functions (Deno)
        ├── _shared/              # Utilitários compartilhados (CORS, etc.)
        ├── validate-signup/      # Validação de signup + bloqueio de registro
        ├── assign-role/          # Atribuição de role após registro
        ├── chat-trainer/         # IA para treinadores (OpenRouter)
        ├── chat-member/          # IA para membros (OpenRouter)
        ├── checkout-mp/          # Criação de checkout MercadoPago
        └── webhook-mp/           # Webhook de confirmação MercadoPago
```

---

## 🗄 Banco de Dados

### Tabelas Principais

| Tabela | Descrição | RLS |
|---|---|:---:|
| `gyms` | Academias (tenant) | ✅ |
| `profiles` | Perfis de usuários (extends `auth.users`) | ✅ |
| `exercises` | Biblioteca de exercícios | ✅ |
| `exercise_favorites` | Exercícios favoritos por usuário | ✅ |
| `check_ins` | Registros de check-in/check-out | ✅ |
| `workout_plans` | Planos de treino | ✅ |
| `workout_plan_days` | Dias do plano de treino (0-6) | ✅ |
| `workout_plan_exercises` | Exercícios de cada dia | ✅ |
| `workout_plan_set_configs` | Configuração detalhada de sets | ✅ |
| `workout_sessions` | Sessões de treino completadas | ✅ |
| `workout_session_sets` | Sets registrados em cada sessão | ✅ |
| `exercise_maxes` | Recordes pessoais (1RM) | ✅ |
| `achievements` | Conquistas disponíveis | ✅ |
| `user_achievements` | Conquistas desbloqueadas | ✅ |
| `machines` | Equipamentos da academia | ✅ |
| `machine_exercises` | Vinculação máquina ↔ exercício | ✅ |
| `membership_plans` | Planos de membership (preços) | ✅ |
| `payments` | Pagamentos via MercadoPago | ✅ |
| `notifications` | Notificações do sistema | ✅ |
| `client_plans` | Planos atribuídos a clientes | ✅ |
| `gym_secrets` | Chaves sensíveis (MP token, OpenRouter key) — **privada** | ✅ |
| `global_settings` | Configurações globais (ex: allow_registration) | ✅ |
| `global_settings_logs` | Audit log de alterações em configurações | ✅ |

### Views

| View | Descrição |
|---|---|
| `today_check_ins` | Check-ins de hoje com perfil do membro |
| `member_churn_status` | Classificação de churn (green/yellow/red) |

### Funções SQL

| Função | Descrição |
|---|---|
| `create_gym_for_owner()` | Cria academia + perfil admin |
| `handle_new_user()` | Trigger: cria perfil ao signup |
| `get_user_role()` / `get_user_gym_id()` | Helpers para RLS sem recursão |
| `set_gym_mp_token()` / `get_gym_mp_token()` | Gerencia token MercadoPago em `gym_secrets` |
| `set_gym_openrouter_key()` / `get_gym_openrouter_key()` | Gerencia chave OpenRouter em `gym_secrets` |
| `get_mp_token_for_checkout()` | Retorna token MP para Edge Functions |
| `notify_expiring_memberships()` | Cria notificações para memberships expirando |

---

## ⚡ Edge Functions

| Função | Método | Descrição |
|---|---|---|
| `validate-signup` | POST | Valida dados de signup, verifica `allow_registration`, bloqueia se desabilitado |
| `assign-role` | POST | Atribui role e gym_id ao novo usuário via invite code |
| `chat-trainer` | POST | Proxy para OpenRouter — assistente IA para treinadores |
| `chat-member` | POST | Proxy para OpenRouter — assistente IA para membros (com contexto do perfil) |
| `checkout-mp` | POST | Cria preferência de checkout no MercadoPago |
| `webhook-mp` | POST | Recebe webhooks do MercadoPago, atualiza status de pagamento e membership |

> **Segurança**: As Edge Functions acessam secrets via `gym_secrets` (tabela privada, sem RLS público). O `service_role` key é usado apenas server-side.

---

## 📦 Storage (Buckets)

| Bucket | Acesso | Uso |
|---|---|---|
| `exercise-images` | Público (read) / Auth (write) | Imagens de exercícios |
| `machine-images` | Público (read) / Auth (write) | Imagens de equipamentos |
| `avatar` | Público (read) / Auth (write) | Fotos de perfil dos usuários |

---

## 🔒 Segurança

- **Row Level Security (RLS)** habilitado em todas as tabelas
- **Secrets isolados** na tabela `gym_secrets` (sem acesso público via PostgREST)
- **CAPTCHA** via Cloudflare Turnstile no registro
- **Validação server-side** de signup via Edge Function
- **SECURITY DEFINER** em funções sensíveis com `SET search_path = public`
- **Consentimento de Cookies** (LGPD) com hook `useConsent`
- **Controle de registro** global: admin pode habilitar/desabilitar signup
- **Audit logging** de alterações em configurações globais

---

## 🔧 Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
# Supabase (obrigatório)
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...

# Service Role (usado apenas em Edge Functions — NÃO expor no front)
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# URL da aplicação
NEXT_PUBLIC_APP_URL=https://seu-dominio.com

# MercadoPago (webhook secret)
MP_WEBHOOK_SECRET=seu_webhook_secret
```

### Secrets do Supabase (Edge Functions)

Configure via Supabase Dashboard → Settings → Edge Functions → Secrets:

```
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

### Secrets por Academia (via painel admin)

No painel admin (`/admin` → Configurações):
- **Token MercadoPago** → armazenado em `gym_secrets`
- **Chave OpenRouter** → armazenado em `gym_secrets`
- **Modelo OpenRouter** → armazenado em `gym_secrets`

---

## 🚀 Instalação e Desenvolvimento

### Pré-requisitos

- **Node.js** ≥ 18
- **npm** ≥ 9
- Conta no **Supabase** com projeto criado
- (Opcional) **Supabase CLI** para rodar migrations localmente

### Setup

```bash

# 1. Instalar dependências
npm install

# 2. Configurar variáveis de ambiente
cp .env.example .env
# Editar .env com suas credenciais

# 3. Rodar migrations no Supabase
npx supabase db push

# 4. Deploy das Edge Functions
npx supabase functions deploy validate-signup
npx supabase functions deploy assign-role
npx supabase functions deploy chat-trainer
npx supabase functions deploy chat-member
npx supabase functions deploy checkout-mp
npx supabase functions deploy webhook-mp

# 5. Iniciar dev server
npm run dev
```

O app estará disponível em `http://localhost:3000`.

### Scripts Disponíveis

| Script | Comando | Descrição |
|---|---|---|
| `dev` | `npm run dev` | Dev server com HMR (porta 3000) |
| `build` | `npm run build` | Build de produção (tsc + vite build) |
| `preview` | `npm run preview` | Preview do build de produção |
| `lint` | `npm run lint` | ESLint |

---

## 🌱 Seeds e Dados Iniciais

O projeto inclui 3 arquivos de seed no diretório `supabase/`:

| Arquivo | Tamanho | Conteúdo |
|---|---|---|
| `1- seed.sql` | ~210 KB | Exercícios, conquistas, dados base |
| `2- seed_planos_treino.sql` | ~112 KB | Planos de treino pré-configurados |
| `3- seed_nutrition.sql` | ~86 KB | Alimentos e planos nutricionais |

Executar manualmente no Supabase SQL Editor na ordem indicada.

---

## 🌐 Deploy

### Front-End

O front-end é uma SPA estática. 

### Back-End

O back-end é 100% Supabase:

1. **Migrations**: `npx supabase db push`
2. **Edge Functions**: `npx supabase functions deploy <function-name>`
3. **Storage**: Buckets criados automaticamente via migration `20250620100000_storage_setup.sql`

---

