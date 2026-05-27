# supabase-skill

Claude Code skill para backend com Supabase.

## O que esta skill cobre

- **Schema e Migrations** — PostgreSQL via `supabase db diff`, triggers, foreign keys
- **Row Level Security (RLS)** — policies para todos os cenários: próprios dados, público, roles, times
- **Autenticação** — OAuth, magic link, JWT com claims customizados, middleware Next.js
- **Edge Functions (Deno)** — estrutura, CORS, variáveis de ambiente, deploy
- **Realtime** — subscriptions por tabela/filtro, quando usar
- **Storage** — buckets públicos vs privados, policies, upload/download
- **CLI** — `supabase start`, `db push`, `db diff`, `gen types`, `secrets`
- **Tipos TypeScript** — geração a partir do schema, helpers de tipo por operação
- **Next.js + @supabase/ssr** — client/server separados, middleware de sessão

## Stack

- Next.js (App Router) + pnpm
- `@supabase/ssr` (server) + `@supabase/supabase-js` (client)
- Migrations via `supabase db diff`

## Instalação

```bash
# No Claude Code
/plugin marketplace add brunofp01/supabase-skill
/plugin install supabase-skill@supabase-skill
```

## Triggers

A skill é ativada automaticamente quando você mencionar:
`banco de dados`, `RLS`, `auth`, `migration`, `Edge Function do Supabase`,
`tipos TypeScript do banco`, `storage`, `realtime`, `supabase CLI`,
`@supabase/ssr`, `@supabase/supabase-js`

## Licença

MIT
