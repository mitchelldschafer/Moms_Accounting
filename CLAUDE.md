# CLAUDE.md — TaxDocs (Mom's Accounting)

AI assistant guide for the TaxDocs codebase. Read this before making any changes.

---

## Project Overview

TaxDocs is a multi-tenant SaaS application for tax document management. It has two user portals:

- **CPA Portal** — CPAs manage clients, review documents, assign tasks, and send messages
- **Client Portal** — Clients upload tax documents, track status, and communicate with their CPA

**Stack:** Next.js 13 (App Router) · TypeScript · Tailwind CSS · shadcn/ui · Supabase (PostgreSQL + Auth + Storage)

---

## Development Commands

```bash
npm run dev        # Start development server at http://localhost:3000
npm run build      # Production build
npm start          # Run production build
npm run lint       # ESLint (next lint)
npm run typecheck  # tsc --noEmit (no emit, type check only)
```

Always run `npm run typecheck` and `npm run lint` after making changes. The build intentionally skips ESLint (`ignoreDuringBuilds: true` in `next.config.js`), so linting is a manual step.

---

## Environment Variables

Create `.env.local` with:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key  # optional
```

The `NEXT_PUBLIC_` prefix is required for variables accessed in the browser. Never commit `.env.local`.

---

## Directory Structure

```
app/                          # Next.js App Router pages
├── page.tsx                  # Root — redirects based on user role
├── layout.tsx                # Root layout with AuthProvider
├── globals.css               # Global styles + Tailwind base
├── login/page.tsx            # Login page (supports demo accounts)
├── signup/page.tsx           # Signup page (supports invite tokens)
├── cpa/                      # CPA portal pages
│   ├── dashboard/page.tsx    # Stats, recent activity
│   ├── clients/page.tsx      # Client list with invite modal
│   ├── clients/[id]/page.tsx # Client detail view
│   ├── documents/page.tsx    # Document review queue
│   ├── tasks/page.tsx        # Task management
│   ├── messages/page.tsx     # Messaging
│   └── settings/page.tsx     # Firm settings
└── client/                   # Client portal pages
    ├── dashboard/page.tsx    # Overview and status
    ├── upload/page.tsx       # Document upload
    ├── documents/page.tsx    # My documents list
    ├── messages/page.tsx     # Messaging with CPA
    └── profile/page.tsx      # Profile management

components/
├── auth-provider.tsx         # React context — auth state + user profile
├── document-type-label.tsx   # Renders document type as a label
├── file-upload.tsx           # Drag-and-drop file upload component
├── invite-client-modal.tsx   # CPA invite client dialog
├── status-badge.tsx          # Document status badge
├── layouts/
│   ├── cpa-layout.tsx        # CPA sidebar + navigation
│   └── client-layout.tsx     # Client navigation
└── ui/                       # shadcn/ui components (do not edit manually)

lib/
├── supabase/
│   ├── client.ts             # Supabase browser client (singleton)
│   ├── auth.ts               # signUp, signIn, signOut, getCurrentUser
│   ├── types.ts              # TypeScript types for all DB tables
│   └── storage.ts            # File upload/download helpers
├── document-classifier.ts    # Infers document type from filename
├── field-extractor.ts        # Extracts structured fields from documents
└── utils.ts                  # `cn()` utility for Tailwind class merging

hooks/
└── use-toast.ts              # Toast notification hook

supabase/migrations/          # Applied in timestamp order — do not modify applied migrations
```

---

## Authentication & Authorization

### How it works

1. Supabase Auth handles session management (JWTs stored in cookies)
2. On signup, a row is inserted into the `users` table with a `role` of `'cpa'` or `'client'`
3. The root page (`app/page.tsx`) reads the role and redirects to `/cpa/dashboard` or `/client/dashboard`
4. `AuthProvider` (`components/auth-provider.tsx`) exposes `user`, `profile`, and `loading` via React context

### Role types

```typescript
type UserRole = 'cpa' | 'client'
```

### Accessing auth context in components

```typescript
import { useAuth } from '@/components/auth-provider'

const { user, profile, loading } = useAuth()
```

### Row Level Security (RLS)

All Supabase tables have RLS enabled. Key policies:

- **Clients** can only read/write their own rows
- **CPAs** can read rows where `assigned_cpa_id = auth.uid()`
- **CPA firm admins** can manage all clients in their firm

RLS policies live in `supabase/migrations/20260204223914_create_rls_policies.sql` and `20260205061500_fix_rls_recursion.sql`. If you add tables, add matching RLS policies.

---

## Database Schema

### Tables

| Table | Purpose |
|-------|---------|
| `cpa_firms` | Accounting firm details |
| `users` | All users (CPAs and clients) with role |
| `clients_profile` | Extended client info (SSN, filing status, dependents) |
| `documents` | Tax document metadata and status |
| `extracted_data` | Fields extracted from documents |
| `tasks` | CPA-assigned tasks for clients |
| `messages` | CPA ↔ client messaging |
| `client_invitations` | Invite tokens for client onboarding |

### Key enums

```sql
user_role:        'cpa' | 'client'
document_type:    'w2' | '1099_misc' | '1099_int' | '1099_div' | '1099_b' |
                  '1099_nec' | 'schedule_c' | 'receipt' | 'bank_statement' | 'other'
document_status:  'uploaded' | 'processing' | 'extracted' | 'reviewed' | 'complete'
task_priority:    'low' | 'medium' | 'high'
task_status:      'pending' | 'in_progress' | 'completed'
invitation_status:'pending' | 'accepted' | 'expired' | 'cancelled'
```

### TypeScript types

All DB types are in `lib/supabase/types.ts`. Use these — don't define inline types for DB entities.

### Common query patterns

```typescript
import { createClient } from '@/lib/supabase/client'
const supabase = createClient()

// Get current user's profile
const { data: profile } = await supabase
  .from('users')
  .select('*')
  .eq('id', user.id)
  .single()

// CPA: list assigned clients
const { data: clients } = await supabase
  .from('users')
  .select('*')
  .eq('assigned_cpa_id', user.id)
  .eq('role', 'client')

// Get documents for a client
const { data: documents } = await supabase
  .from('documents')
  .select('*')
  .eq('client_id', clientId)
  .order('uploaded_at', { ascending: false })
```

### Migrations

- Migrations are in `supabase/migrations/` and applied in timestamp order
- **Never modify an already-applied migration** — write a new one instead
- Name new migrations with format: `YYYYMMDDHHMMSS_description.sql`

---

## File Storage

- **Bucket:** `tax-documents` (private)
- **Path pattern:** `{firm_id}/{client_id}/{tax_year}/{document_id}-{filename}`
- **Max file size:** 50MB
- **Allowed types:** PDF, JPG, PNG, HEIC

```typescript
import { uploadDocument, getSignedUrl } from '@/lib/supabase/storage'

// Upload
const { path, error } = await uploadDocument(file, firmId, clientId, taxYear, documentId)

// Generate temporary access URL (1 hour expiry)
const { signedUrl } = await getSignedUrl(path)
```

---

## UI Conventions

### Component library

This project uses **shadcn/ui** components located in `components/ui/`. These are copied into the repo and can be modified, but prefer using them as-is. To add new shadcn components use the CLI:

```bash
npx shadcn-ui@latest add <component-name>
```

### Styling

- **Tailwind CSS** for all styling — no CSS modules, no inline styles
- Use the `cn()` utility from `lib/utils.ts` to conditionally merge classes:
  ```typescript
  import { cn } from '@/lib/utils'
  className={cn('base-classes', condition && 'conditional-class')}
  ```
- Colors use CSS variables defined in `app/globals.css` (dark mode support via `class` strategy)
- Use semantic color names (`bg-background`, `text-foreground`, `border`) rather than hardcoded colors

### Icons

Use **Lucide React** exclusively:

```typescript
import { FileText, Upload, CheckCircle } from 'lucide-react'
```

### Forms

Use **React Hook Form** with **Zod** for validation:

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import * as z from 'zod'
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '@/components/ui/form'
```

### Notifications / Toasts

Use Sonner via the `useToast` hook or import directly:

```typescript
import { toast } from 'sonner'
toast.success('Document uploaded')
toast.error('Upload failed')
```

---

## TypeScript Conventions

- **Strict mode** is enabled — no implicit `any`
- Path alias `@/` maps to the project root (e.g., `@/lib/utils`, `@/components/ui/button`)
- All DB entities have types in `lib/supabase/types.ts` — use them
- Prefer `interface` for object shapes, `type` for unions and utility types
- Use `async/await` over `.then()` chains

---

## Key Architectural Patterns

### Client Components vs Server Components

This is Next.js App Router. By default, components in `app/` are **Server Components**. Mark components as client components only when needed:

```typescript
'use client'  // Add at top of file when using hooks, browser APIs, or event handlers
```

All pages that use Supabase client-side queries, `useAuth()`, or React state need `'use client'`.

### Auth-protected pages

Pages check auth in the component body using `useAuth()`. If not authenticated, redirect:

```typescript
'use client'
import { useAuth } from '@/components/auth-provider'
import { useRouter } from 'next/navigation'

export default function ProtectedPage() {
  const { user, loading } = useAuth()
  const router = useRouter()

  useEffect(() => {
    if (!loading && !user) router.push('/login')
  }, [user, loading, router])

  if (loading) return <div>Loading...</div>
  if (!user) return null
  // render page...
}
```

### Layout wrapping

CPA pages use `<CpaLayout>`, client pages use `<ClientLayout>`. These provide navigation sidebars. Wrap page content inside the appropriate layout component.

### Document classification

`lib/document-classifier.ts` infers document type from filename using pattern matching. Use it when processing uploads rather than requiring manual selection.

---

## Deployment

### Netlify (configured)

```toml
# netlify.toml
[build]
command = "npx next build"
publish = ".next"

[[plugins]]
package = "@netlify/plugin-nextjs"
```

Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in the Netlify dashboard.

### Vercel (recommended)

Connect the GitHub repo to Vercel. It auto-detects Next.js. Add environment variables in the Vercel dashboard.

---

## Testing

There are no automated tests. Testing is manual — see `TESTING.md` for step-by-step test scenarios covering:

- CPA signup and login
- Client signup via invite link
- Document upload workflow
- CPA document review
- Messaging between CPA and client
- Role-based access verification

When making changes, manually verify the affected flows using the demo accounts described in `TESTING.md`.

---

## Common Gotchas

1. **RLS blocks unexpected queries** — If a Supabase query returns empty or errors with `42501`, check RLS policies. The user's JWT must satisfy the policy for the table being queried.

2. **`users` table is separate from `auth.users`** — Supabase Auth manages `auth.users`; the app's `users` table stores role and profile data. Always join or fetch from `users` for role/profile info, not `auth.users`.

3. **Image optimization disabled** — `next.config.js` sets `images: { unoptimized: true }` for Netlify compatibility. Don't enable optimization without testing deployment.

4. **ESLint skipped in build** — `ignoreDuringBuilds: true` means lint errors won't fail the build. Run `npm run lint` manually.

5. **File storage paths are structured** — Always use the `{firm_id}/{client_id}/{tax_year}/{document_id}-{filename}` pattern to keep storage organized and ensure RLS path policies work correctly.

6. **`client_invitations` expire** — Invitation tokens have an `expires_at` field. Check `status = 'pending'` AND `expires_at > now()` when validating invite links.

7. **Migration order matters** — Migrations run in timestamp order. If you reference a table or function in a new migration, ensure the migration that creates it has an earlier timestamp.

---

## File to Read First for Each Area

| Area | Start here |
|------|-----------|
| Auth flow | `components/auth-provider.tsx` |
| CPA features | `app/cpa/dashboard/page.tsx` |
| Client features | `app/client/dashboard/page.tsx` |
| DB types | `lib/supabase/types.ts` |
| DB schema | `supabase/migrations/20260204223800_create_tax_management_schema.sql` |
| RLS policies | `supabase/migrations/20260205061500_fix_rls_recursion.sql` |
| File storage | `lib/supabase/storage.ts` |
| Document logic | `lib/document-classifier.ts` |
| UI primitives | `components/ui/` |
