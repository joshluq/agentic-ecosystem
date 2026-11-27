---
trigger: glob
globs: "**/*.ts, **/*.sql"
---

# Hono v4, Supabase Service Layer & PostgreSQL RLS Rules (Backend)

All backend endpoints, services, Edge Functions, and database migrations in **Kilomenos Backend** enforce strict tenant isolation and route parity.

## 1. Router, Auth & Entitlements (`src/index.ts` & `supabase/functions/api/index.ts`)
- **Route Parity Invariant**: Every versioned route (`/v1/...`) exposed in `src/index.ts` (Node.js) **MUST** be mirrored in `supabase/functions/api/index.ts` (Deno Edge Runtime) prior to QA sign-off.
- **JWT Tenant Scoping & Premium Guard**:
  ```typescript
  import { Hono } from 'hono';
  import { withSupabase } from './middleware/auth';

  const app = new Hono();

  app.get('/v1/notifications', withSupabase({ auth: 'user' }), async (c) => {
    const user = c.get('user');
    const supabase = c.get('supabase');
    return c.json(await listNotifications(user.id, supabase));
  });
  ```

## 2. Isolated Domain Services (`src/services/*Service.ts`)
- Keep HTTP handlers thin; isolate business rules, idempotent upserts, and external integrations (FCM HTTP v1 with dead-token pruning, Google Play RTDN) inside typed services:
  ```typescript
  export interface SyncBatchResult {
    synced: number;
    failed: number;
  }

  export async function syncBatchNotifications(
    userId: string,
    records: NotificationRecord[],
    client: SupabaseClient
  ): Promise<SyncBatchResult> {
    const { error } = await client
      .from('user_notifications')
      .upsert(records, { onConflict: 'id' });
    if (error) throw error;
    return { synced: records.length, failed: 0 };
  }
  ```

## 3. Transactional Migrations & Mandatory RLS (`supabase/migrations/*.sql`)
- Generate migrations via `npx supabase migration new <name>` and wrap DDL in `BEGIN; ... COMMIT;`.
- Every table in `public` **MUST** enable Row Level Security (`ENABLE ROW LEVEL SECURITY`), index foreign keys (`user_id`), and scope policies to `auth.uid() = user_id`:
  ```sql
  BEGIN;

  CREATE TABLE IF NOT EXISTS public.user_notifications (
      id UUID PRIMARY KEY,
      user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
      topic VARCHAR(50) NOT NULL,
      title TEXT NOT NULL,
      body TEXT NOT NULL,
      is_read BOOLEAN NOT NULL DEFAULT FALSE,
      created_at TIMESTAMPTZ NOT NULL DEFAULT timezone('utc'::text, now())
  );

  CREATE INDEX IF NOT EXISTS idx_user_notifications_user_id ON public.user_notifications(user_id);
  ALTER TABLE public.user_notifications ENABLE ROW LEVEL SECURITY;

  CREATE POLICY "Users read own notifications"
      ON public.user_notifications FOR SELECT TO authenticated
      USING (auth.uid() = user_id);

  CREATE POLICY "Users insert own notifications"
      ON public.user_notifications FOR INSERT TO authenticated
      WITH CHECK (auth.uid() = user_id);

  COMMIT;
  ```
- **Zero Secret Leakage**: Never expose `service_role` keys to client payloads or hardcode credentials in SQL/TypeScript files.
