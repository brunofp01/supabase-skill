---
name: supabase
description: Backend com Supabase. Ativar sempre que o usuário mencionar banco de dados, RLS, auth, migration, Edge Function do Supabase, tipos TypeScript do banco, storage, realtime, supabase CLI, @supabase/ssr ou @supabase/supabase-js.
license: MIT
---

# Supabase

## Stack e Dependências

```bash
# Pacotes no projeto Next.js
pnpm add @supabase/ssr @supabase/supabase-js

# CLI (instalado globalmente ou via npx)
pnpm add -D supabase
```

| Pacote | Uso |
|--------|-----|
| `@supabase/ssr` | Server Components, Server Actions, Route Handlers, middleware |
| `@supabase/supabase-js` | Client Components, scripts Node.js |

---

## Supabase CLI — Comandos Essenciais

```bash
# Inicializar projeto (cria pasta supabase/)
supabase init

# Linkar ao projeto remoto
supabase link --project-ref <project-ref>

# Subir stack local (PostgreSQL, Auth, Storage, etc.)
supabase start

# Parar stack local
supabase stop

# Gerar migration a partir das mudanças no schema local
supabase db diff -f nome_da_migration

# Aplicar migrations no banco remoto
supabase db push

# Aplicar migrations localmente (reset + replay)
supabase db reset

# Gerar tipos TypeScript a partir do schema
supabase gen types typescript --linked > src/types/supabase.ts

# Ver status das migrations
supabase migration list

# Acessar o banco local
supabase db shell
```

**Fluxo de migration:**
```
1. Alterar schema no Supabase Studio local (localhost:54323)
2. supabase db diff -f descricao_da_mudanca
   → cria supabase/migrations/<timestamp>_descricao_da_mudanca.sql
3. Revisar o arquivo SQL gerado
4. Commit do arquivo de migration
5. No CI (merge para main): supabase db push
```

---

## Schema e Migrations

### Boas práticas de nomenclatura

```sql
-- Tabelas: snake_case, plural
CREATE TABLE public.usuarios (...);
CREATE TABLE public.posts (...);
CREATE TABLE public.comentarios (...);

-- Colunas padrão em toda tabela
id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
created_at  timestamptz DEFAULT now() NOT NULL,
updated_at  timestamptz DEFAULT now() NOT NULL,
```

### Trigger para updated_at automático

```sql
-- Criar função uma vez
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Aplicar em cada tabela que precisar
CREATE TRIGGER set_updated_at
BEFORE UPDATE ON public.posts
FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### Foreign keys com cascade

```sql
CREATE TABLE public.posts (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  titulo      text NOT NULL,
  conteudo    text,
  created_at  timestamptz DEFAULT now() NOT NULL
);
```

> Sempre referenciar `auth.users(id)` (não criar tabela de usuários separada para auth).
> Usar `ON DELETE CASCADE` na maioria dos casos para evitar dados órfãos.

---

## Row Level Security (RLS)

### Regra fundamental

**Sempre habilitar RLS em toda tabela pública:**

```sql
ALTER TABLE public.posts ENABLE ROW LEVEL SECURITY;
```

Sem policies definidas, RLS bloqueará **todo** acesso — inclusive para o service role via dashboard (a menos que use a service_role key).

### Policies por cenário

#### 1. Usuário vê apenas seus próprios dados

```sql
-- Leitura
CREATE POLICY "usuarios veem seus posts"
ON public.posts FOR SELECT
USING (auth.uid() = user_id);

-- Escrita
CREATE POLICY "usuarios criam seus posts"
ON public.posts FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- Atualização
CREATE POLICY "usuarios editam seus posts"
ON public.posts FOR UPDATE
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

-- Deleção
CREATE POLICY "usuarios deletam seus posts"
ON public.posts FOR DELETE
USING (auth.uid() = user_id);
```

#### 2. Dados públicos (leitura sem auth)

```sql
CREATE POLICY "posts publicos sao visiveis"
ON public.posts FOR SELECT
USING (publicado = true);
```

#### 3. Baseado em role (ex: admin vê tudo)

```sql
-- Criar tabela de perfis com role
CREATE TABLE public.perfis (
  id    uuid REFERENCES auth.users(id) PRIMARY KEY,
  role  text DEFAULT 'user' CHECK (role IN ('user', 'admin'))
);

-- Policy usando join com perfis
CREATE POLICY "admins veem tudo"
ON public.posts FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM public.perfis
    WHERE id = auth.uid() AND role = 'admin'
  )
);
```

#### 4. Dados compartilhados (ex: membros de um time)

```sql
CREATE TABLE public.times_membros (
  time_id  uuid REFERENCES public.times(id) ON DELETE CASCADE,
  user_id  uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  PRIMARY KEY (time_id, user_id)
);

CREATE POLICY "membros veem documentos do time"
ON public.documentos FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM public.times_membros
    WHERE time_id = documentos.time_id
    AND user_id = auth.uid()
  )
);
```

### Funções auxiliares em policies

```sql
auth.uid()      -- uuid do usuário autenticado (null se anônimo)
auth.jwt()      -- JWT completo como jsonb
auth.role()     -- 'authenticated' | 'anon' | 'service_role'

-- Acessar claims customizados do JWT
(auth.jwt() ->> 'user_metadata')::jsonb ->> 'empresa_id'
```

### Testar policies

```sql
-- Simular um usuário específico no SQL Editor
SET request.jwt.claim.sub = '<user-uuid>';
SET request.jwt.claims = '{"sub": "<user-uuid>", "role": "authenticated"}';
SELECT * FROM public.posts; -- deve retornar apenas posts do usuário
```

---

## Autenticação

### Configuração no projeto Next.js

**`src/lib/supabase/server.ts`** — para Server Components e Server Actions:

```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'
import type { Database } from '@/types/supabase'

export function createClient() {
  const cookieStore = cookies()

  return createServerClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {}
        },
      },
    }
  )
}
```

**`src/lib/supabase/client.ts`** — para Client Components:

```typescript
import { createBrowserClient } from '@supabase/ssr'
import type { Database } from '@/types/supabase'

export function createClient() {
  return createBrowserClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

**`src/middleware.ts`** — para refresh automático de sessão:

```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return request.cookies.getAll() },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  await supabase.auth.getUser()
  return supabaseResponse
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
}
```

### OAuth (ex: Google)

```typescript
// Server Action ou Route Handler
const supabase = createClient()
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${process.env.NEXT_PUBLIC_SITE_URL}/auth/callback`,
    scopes: 'email profile',
  },
})
if (data.url) redirect(data.url)
```

**Route Handler de callback** — `src/app/auth/callback/route.ts`:

```typescript
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url)
  const code = searchParams.get('code')

  if (code) {
    const supabase = createClient()
    await supabase.auth.exchangeCodeForSession(code)
  }

  return NextResponse.redirect(`${origin}/dashboard`)
}
```

### Magic Link

```typescript
const { error } = await supabase.auth.signInWithOtp({
  email: 'usuario@email.com',
  options: {
    emailRedirectTo: `${process.env.NEXT_PUBLIC_SITE_URL}/auth/callback`,
  },
})
```

### JWT customizado (claims extras)

```sql
-- Adicionar claims ao JWT via hook (Dashboard → Auth → Hooks)
-- Função chamada antes de emitir o token
CREATE OR REPLACE FUNCTION add_custom_claims(event jsonb)
RETURNS jsonb AS $$
DECLARE
  perfil record;
BEGIN
  SELECT role INTO perfil
  FROM public.perfis
  WHERE id = (event->>'user_id')::uuid;

  RETURN jsonb_set(
    event,
    '{claims,user_role}',
    to_jsonb(perfil.role)
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## Edge Functions (Deno)

### Estrutura

```
supabase/
  functions/
    nome-da-funcao/
      index.ts       ← handler principal
    _shared/
      cors.ts        ← utilitários compartilhados
```

### Handler padrão

```typescript
// supabase/functions/nome-da-funcao/index.ts
import { serve } from 'https://deno.land/std@0.177.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  // Preflight CORS
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    )

    const { nome } = await req.json()

    // lógica aqui

    return new Response(
      JSON.stringify({ resultado: `Olá, ${nome}` }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### Variáveis de ambiente

```bash
# Variáveis automáticas (sempre disponíveis)
SUPABASE_URL
SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
SUPABASE_DB_URL

# Variáveis customizadas (definir no dashboard ou via CLI)
supabase secrets set MINHA_API_KEY=valor

# Ver secrets configurados
supabase secrets list
```

### Deploy e invocação

```bash
# Deploy de uma função
supabase functions deploy nome-da-funcao

# Invocar localmente (com stack local rodando)
curl -i --location --request POST \
  'http://localhost:54321/functions/v1/nome-da-funcao' \
  --header 'Authorization: Bearer <anon-key>' \
  --header 'Content-Type: application/json' \
  --data '{"nome": "Bruno"}'
```

---

## Realtime

### Quando usar

| Caso | Usar Realtime? |
|------|---------------|
| Chat, mensagens | ✅ sim |
| Notificações em tempo real | ✅ sim |
| Dashboard com métricas ao vivo | ✅ sim |
| Lista de dados que atualiza raramente | ❌ polling ou ISR |
| Dados pesados/complexos | ❌ preferir polling |

### Subscription em Client Component

```typescript
'use client'
import { useEffect, useState } from 'react'
import { createClient } from '@/lib/supabase/client'

export function useMensagens(salaId: string) {
  const [mensagens, setMensagens] = useState<Mensagem[]>([])
  const supabase = createClient()

  useEffect(() => {
    // Busca inicial
    supabase
      .from('mensagens')
      .select('*')
      .eq('sala_id', salaId)
      .order('created_at')
      .then(({ data }) => { if (data) setMensagens(data) })

    // Subscription
    const channel = supabase
      .channel(`sala:${salaId}`)
      .on(
        'postgres_changes',
        {
          event: 'INSERT',
          schema: 'public',
          table: 'mensagens',
          filter: `sala_id=eq.${salaId}`,
        },
        (payload) => {
          setMensagens((prev) => [...prev, payload.new as Mensagem])
        }
      )
      .subscribe()

    return () => { supabase.removeChannel(channel) }
  }, [salaId])

  return mensagens
}
```

### Habilitar Realtime na tabela

```sql
-- Via migration
ALTER PUBLICATION supabase_realtime ADD TABLE public.mensagens;
```

Ou: Dashboard → Database → Replication → supabase_realtime → adicionar tabela.

---

## Storage

### Criar bucket

```sql
-- Via migration
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatares', 'avatares', true);  -- público: qualquer um pode ler

INSERT INTO storage.buckets (id, name, public)
VALUES ('documentos', 'documentos', false);  -- privado: requer auth
```

### Policies de Storage

```sql
-- Bucket público: qualquer um lê, usuário autenticado faz upload do próprio arquivo
CREATE POLICY "avatares sao publicos"
ON storage.objects FOR SELECT
USING (bucket_id = 'avatares');

CREATE POLICY "usuarios fazem upload de seu avatar"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'avatares' AND
  auth.uid()::text = (storage.foldername(name))[1]
);

-- Bucket privado: usuário acessa apenas seus arquivos
CREATE POLICY "usuarios acessam seus documentos"
ON storage.objects FOR SELECT
USING (
  bucket_id = 'documentos' AND
  auth.uid()::text = (storage.foldername(name))[1]
);
```

### Upload e download no cliente

```typescript
const supabase = createClient()

// Upload
const { data, error } = await supabase.storage
  .from('avatares')
  .upload(`${userId}/avatar.png`, file, {
    cacheControl: '3600',
    upsert: true,
  })

// URL pública (bucket público)
const { data: { publicUrl } } = supabase.storage
  .from('avatares')
  .getPublicUrl(`${userId}/avatar.png`)

// URL assinada (bucket privado, válida por 60s)
const { data: { signedUrl } } = await supabase.storage
  .from('documentos')
  .createSignedUrl(`${userId}/contrato.pdf`, 60)
```

---

## Tipos TypeScript

### Gerar tipos

```bash
supabase gen types typescript --linked > src/types/supabase.ts
```

### Usar nos clients

```typescript
// src/lib/supabase/client.ts
import type { Database } from '@/types/supabase'

createBrowserClient<Database>(url, key)
```

### Helpers de tipo

```typescript
import type { Database } from '@/types/supabase'

// Tipo de uma linha de tabela
type Post = Database['public']['Tables']['posts']['Row']

// Tipo para INSERT
type NovoPost = Database['public']['Tables']['posts']['Insert']

// Tipo para UPDATE
type AtualizacaoPost = Database['public']['Tables']['posts']['Update']

// Tipo de retorno de uma função RPC
type ResultadoFn = Database['public']['Functions']['nome_funcao']['Returns']
```

### Regenerar após migrations

```bash
# Sempre rodar após supabase db push ou mudanças no schema local
supabase gen types typescript --linked > src/types/supabase.ts
git add src/types/supabase.ts
```

---

## Variáveis de Ambiente

```bash
# .env.local (desenvolvimento)
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>

# Apenas server-side (nunca expor ao client)
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
```

> `SUPABASE_SERVICE_ROLE_KEY` bypassa RLS — usar apenas em Server Actions, Route Handlers e Edge Functions. Nunca em Client Components.

---

## Diagnóstico Rápido

| Sintoma | Causa provável | Solução |
|---------|---------------|---------|
| `permission denied for table` | RLS bloqueando | Verificar policies com `SET request.jwt...` no SQL Editor |
| Dados não aparecem mas não há erro | Policy de SELECT ausente ou incorreta | Revisar USING clause da policy |
| Session perdida após refresh | Middleware não configurado | Adicionar `middleware.ts` com `getUser()` |
| `JWT expired` | Token não renovado | Confirmar que middleware está na lista de matchers |
| Edge Function retorna 401 | Header de auth ausente | Enviar `Authorization: Bearer <token>` |
| Realtime não recebe eventos | Tabela não na publicação | `ALTER PUBLICATION supabase_realtime ADD TABLE ...` |
| Tipos desatualizados | Schema mudou sem regenerar | `supabase gen types typescript --linked > src/types/supabase.ts` |
| Upload negado no Storage | Policy de INSERT ausente | Criar policy para `storage.objects` com `bucket_id = '...'` |
