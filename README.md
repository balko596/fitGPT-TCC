# FitGPT

Aplicação web que gera planos de treino personalizados com inteligência artificial, a partir do nível, objetivo, tempo disponível e equipamentos de cada pessoa. Projeto de TCC.

## Funcionalidades

- Cadastro e login de usuários (Supabase Auth)
- Geração de treinos com IA (OpenAI), com fallback para templates locais
- Catálogo de treinos com filtros, busca e página de detalhes
- Favoritos, agenda semanal de treinos e histórico de progresso
- Perfil do usuário (idade, peso, altura, nível e objetivos), usado no prompt da IA
- Busca de academias próximas com Google Maps
- Modo offline com dados de exemplo, para rodar sem nenhuma chave

## Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | React 18, TypeScript, Vite, Tailwind CSS, React Router, Framer Motion |
| Back-end local | Node.js, Express, SDK da OpenAI |
| Back-end em produção | Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions em Deno) |
| APIs externas | OpenAI, Google Maps JavaScript API |

## Arquitetura

```
Navegador (React + Vite)
   │
   ├── Supabase (Auth + PostgreSQL com RLS)
   │
   └── Geração de treino com IA
         ├── desenvolvimento: server/index.js (Express)  ──> OpenAI
         └── produção: supabase/functions/generate-workout ──> OpenAI
```

Em desenvolvimento o front chama `VITE_API_URL/api/generate-workout`. Em produção chama a Edge Function `generate-workout` do Supabase. Nos dois casos a chave da OpenAI fica só no servidor e nunca vai para o navegador.

## Como rodar

Pré-requisitos: Node.js 18+ e npm.

```bash
git clone https://github.com/balko596/fitGPT-TCC.git
cd fitGPT-TCC
npm install
cp .env.example .env   # depois troque os placeholders pelas suas chaves
npm run dev:all        # front (Vite) + servidor da IA (Express)
```

Outros scripts:

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Só o front-end, em http://localhost:5173 |
| `npm run server` | Só o servidor Express da IA, em http://localhost:5000 |
| `npm run build` | Build de produção em `dist/` |
| `npm run lint` | ESLint |

Sem o arquivo `.env` a aplicação abre em modo offline, com dados de exemplo e o login de teste `teste@fitgpt.com` / `123456` (só funciona nesse modo).

## Variáveis de ambiente

Todas as chaves ficam fora do código. Use `.env.example` como modelo; o `.env` está no `.gitignore`.

| Variável | Onde é usada | Serviço | Obrigatória |
| --- | --- | --- | --- |
| `VITE_SUPABASE_URL` | `src/lib/supabase.ts` | Supabase | Para modo online |
| `VITE_SUPABASE_ANON_KEY` | `src/lib/supabase.ts`, `src/services/workoutService.ts` | Supabase | Para modo online |
| `OPENAI_API_KEY` | `server/index.js` (via `.env`) e `supabase/functions/generate-workout` (via segredo do Supabase) | OpenAI | Para IA |
| `VITE_API_URL` | `src/services/workoutService.ts` | Servidor local | Não (padrão `http://localhost:5000`) |
| `PORT` | `server/index.js` | Servidor local | Não (padrão `5000`) |
| `VITE_GOOGLE_MAPS_API_KEY` | `src/pages/GymFinderPage.tsx` | Google Maps | Para busca de academias |

Variáveis com prefixo `VITE_` vão para o bundle do navegador, então só coloque nelas chaves públicas (a anon key do Supabase e uma chave do Google Maps restrita por domínio). A chave da OpenAI nunca deve ter prefixo `VITE_`.

## Banco de dados (Supabase)

1. Crie um projeto em [supabase.com](https://supabase.com) e copie a URL e a anon key para o `.env`.
2. No SQL Editor, rode as migrações de `supabase/migrations/` em ordem de nome:
   1. `20250616060350_curly_field.sql` (tabelas `profiles`, `workouts`, `user_favorites`, `user_workout_history`)
   2. `20250616060847_wild_plain.sql`
   3. `20250618005613_noisy_sky.sql` (agenda `user_workout_schedule`)
   4. `20250618010200_raspy_gate.sql` (progresso `user_progress_stats`)
   5. `20250618015255_heavy_gate.sql`
   6. `20250618015631_muddy_tree.sql`
   7. `20251126194203_add_profile_creation_trigger.sql` (cria o perfil ao registrar)

   Ou, com a [Supabase CLI](https://supabase.com/docs/guides/cli): `supabase db push`.

### Edge Function da IA

```bash
supabase functions deploy generate-workout
supabase secrets set OPENAI_API_KEY=SUA_CHAVE_DA_OPENAI_AQUI
```

## Estrutura do projeto

```
src/
├── components/   # Componentes reutilizáveis (cards, filtros, gerador de treino)
├── contexts/     # Estado global (AuthContext, WorkoutContext)
├── pages/        # Páginas e rotas
├── services/     # Regras de negócio e chamadas (treinos, agenda, progresso, prompt da IA)
├── lib/          # Cliente do Supabase e tipos do banco
└── types/        # Tipos TypeScript
server/
└── index.js      # API Express que chama a OpenAI (desenvolvimento)
supabase/
├── functions/generate-workout/   # Edge Function que chama a OpenAI (produção)
└── migrations/                   # Esquema do banco e políticas RLS
```

## Deploy

O front é estático (`npm run build` gera `dist/`) e pode ir para Netlify ou Vercel; `public/_redirects` já trata as rotas do React Router no Netlify. Configure `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` e `VITE_GOOGLE_MAPS_API_KEY` no painel da hospedagem, e a `OPENAI_API_KEY` como segredo do Supabase.

## Segurança

- Row Level Security habilitado nas tabelas do Supabase
- Chave da OpenAI só no servidor (Express ou Edge Function), nunca no front
- Nenhuma chave versionada: `.env` ignorado e `.env.example` só com placeholders

## Licença

Este repositório ainda não tem um arquivo de licença.
