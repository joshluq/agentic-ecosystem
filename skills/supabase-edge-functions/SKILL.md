---
name: supabase-edge-functions
description: Scaffolds, tests, and validates serverless Supabase Edge Functions on Deno 2 / Hono v4 with native Deno.serve, JSR imports, JWT tenant auth, and domain service delegation.
---

# Supabase Edge Functions (Deno & Hono v4)

Standards for engineering secure, low-latency **Supabase Edge Functions** on the modern **Deno** runtime (`Deno.serve` + `jsr:` imports), maintaining strict route parity with `src/index.ts`.

---

## 1. Architecture & Runtime Invariants

- **Native Entrypoint**: Always use built-in `Deno.serve(...)` and `jsr:@supabase/supabase-js@2` (never legacy `deno.land/std/http/server.ts` or unpinned `esm.sh` URLs).
- **Hono v4 Router Parity**: Expose versioned API routes (`/v1/...`) in `supabase/functions/api/index.ts` mirroring `src/index.ts`.
- **Thin Handlers, Isolated Services**: Never embed business formulas or raw multi-step SQL mutations inside HTTP handlers; delegate to typed domain services (`src/services/*Service.ts`).
- **Tenant-Scoped Auth**: Forward the caller's `Authorization` bearer JWT into `createClient` so PostgreSQL Row Level Security (`auth.uid() = user_id`) enforces tenant isolation automatically.

---

## 2. Canonical Edge Function Router (`supabase/functions/api/index.ts`)

```typescript
import { Hono } from "jsr:@hono/hono@^4";
import { cors } from "jsr:@hono/hono@^4/cors";
import { createClient } from "jsr:@supabase/supabase-js@2";

const app = new Hono().basePath("/api");

app.use(
  "*",
  cors({
    origin: "*",
    allowHeaders: ["authorization", "x-client-info", "apikey", "content-type"],
    allowMethods: ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
  }),
);

app.post("/v1/contracts/:id/penalty-preview", async (c) => {
  const authHeader = c.req.header("Authorization");
  if (!authHeader) {
    return c.json({ error: "UNAUTHORIZED", message: "Missing Authorization header" }, 401);
  }

  const supabase = createClient(
    Deno.env.get("SUPABASE_URL") ?? "",
    Deno.env.get("SUPABASE_ANON_KEY") ?? "",
    { global: { headers: { Authorization: authHeader } } },
  );

  const { data: { user }, error: authError } = await supabase.auth.getUser();
  if (authError || !user) {
    return c.json({ error: "UNAUTHORIZED", message: "Invalid or expired JWT" }, 401);
  }

  const contractId = c.req.param("id");
  const { currentKm } = await c.req.json<{ currentKm: number }>();

  // RLS guarantees tenant isolation (auth.uid() = user_id)
  const { data: contract, error: dbError } = await supabase
    .from("vehicle_contracts")
    .select("id, max_kilometers, penalty_per_km_eur")
    .eq("id", contractId)
    .eq("user_id", user.id)
    .maybeSingle();

  if (dbError || !contract) {
    return c.json({ error: "NOT_FOUND", message: "Contract not found" }, 404);
  }

  const excessKilometers = Math.max(0, currentKm - contract.max_kilometers);
  const penaltyAmount = Number((excessKilometers * contract.penalty_per_km_eur).toFixed(2));

  return c.json({ excessKilometers, penaltyAmount, currency: "EUR" }, 200);
});

Deno.serve(app.fetch);
```

---

## 3. Local Verification & Deployment

```bash
# Type-check Edge Function with Deno and serve locally
deno check supabase/functions/api/index.ts
npx supabase functions serve api --no-verify-jwt

# Deploy via automated release specialist (preferred) or Supabase CLI
python scripts/supabase_deployer.py --env development --audit-only
npx supabase functions deploy api --no-verify-jwt
```
