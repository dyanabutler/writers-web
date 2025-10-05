# writers web - 3-hour launch plan

> ship a nostalgic story management platform in under 3 hours

## executive summary

**goal**: launch a functional story manager with subscription capability in 3 hours
**aesthetic**: lowercase, brutalist, nostalgic (straw.page vibes)
**hierarchy**: books → chapters → locations → time periods → characters
**monetization**: lemon squeezy (subscriptions + donations)

---

## tech stack decisions

### keep (already configured)
- ✅ next.js 15 app router
- ✅ trpc for api
- ✅ drizzle orm + postgres
- ✅ mantine ui (already installed)
- ✅ typescript (strict mode)
- ✅ pnpm

### add (minimal setup)
- 🔐 simple auth (bcrypt + iron-session)
- 💰 lemon squeezy (checkout links only)
- 🎨 monospace fonts (ibm plex mono / jetbrains mono)

### sacrifice (phase 2)
- ❌ clerk auth (too complex for 3hr)
- ❌ google docs integration
- ❌ obsidian integration
- ❌ rich text editor (use textarea)
- ❌ complex relationship ui
- ❌ file uploads

---

## database schema

### users table
```typescript
export const users = createTable("user", (d) => ({
  id: d.integer().primaryKey().generatedByDefaultAsIdentity(),
  username: d.varchar({ length: 50 }).unique().notNull(),
  passwordHash: d.varchar({ length: 255 }).notNull(),
  email: d.varchar({ length: 255 }).unique(),
  subscriptionTier: d.varchar({ length: 20 }).default('free').notNull(), // free, pro, unlimited
  subscriptionId: d.varchar({ length: 255 }), // lemon squeezy subscription id
  createdAt: d.timestamp({ withTimezone: true }).defaultNow().notNull(),
  updatedAt: d.timestamp({ withTimezone: true }).$onUpdate(() => new Date()),
}));
```

### books table
```typescript
export const books = createTable("book", (d) => ({
  id: d.integer().primaryKey().generatedByDefaultAsIdentity(),
  userId: d.integer("user_id").references(() => users.id, { onDelete: 'cascade' }).notNull(),
  title: d.varchar({ length: 255 }).notNull(),
  description: d.text(),
  createdAt: d.timestamp({ withTimezone: true }).defaultNow().notNull(),
  updatedAt: d.timestamp({ withTimezone: true }).$onUpdate(() => new Date()),
}), (t) => [
  index("book_user_idx").on(t.userId),
]);
```

### chapters table
```typescript
export const chapters = createTable("chapter", (d) => ({
  id: d.integer().primaryKey().generatedByDefaultAsIdentity(),
  bookId: d.integer("book_id").references(() => books.id, { onDelete: 'cascade' }).notNull(),
  title: d.varchar({ length: 255 }).notNull(),
  content: d.text(),
  orderIndex: d.integer("order_index").notNull().default(0),
  createdAt: d.timestamp({ withTimezone: true }).defaultNow().notNull(),
  updatedAt: d.timestamp({ withTimezone: true }).$onUpdate(() => new Date()),
}), (t) => [
  index("chapter_book_idx").on(t.bookId),
  index("chapter_order_idx").on(t.bookId, t.orderIndex),
]);
```

### locations table
```typescript
export const locations = createTable("location", (d) => ({
  id: d.integer().primaryKey().generatedByDefaultAsIdentity(),
  bookId: d.integer("book_id").references(() => books.id, { onDelete: 'cascade' }).notNull(),
  name: d.varchar({ length: 255 }).notNull(),
  description: d.text(),
  createdAt: d.timestamp({ withTimezone: true }).defaultNow().notNull(),
  updatedAt: d.timestamp({ withTimezone: true }).$onUpdate(() => new Date()),
}), (t) => [
  index("location_book_idx").on(t.bookId),
]);
```

### time_periods table
```typescript
export const timePeriods = createTable("time_period", (d) => ({
  id: d.integer().primaryKey().generatedByDefaultAsIdentity(),
  bookId: d.integer("book_id").references(() => books.id, { onDelete: 'cascade' }).notNull(),
  name: d.varchar({ length: 255 }).notNull(),
  description: d.text(),
  startDate: d.varchar({ length: 100 }), // flexible format (e.g., "summer 1923", "dawn")
  endDate: d.varchar({ length: 100 }),
  createdAt: d.timestamp({ withTimezone: true }).defaultNow().notNull(),
  updatedAt: d.timestamp({ withTimezone: true }).$onUpdate(() => new Date()),
}), (t) => [
  index("time_period_book_idx").on(t.bookId),
]);
```

### characters table
```typescript
export const characters = createTable("character", (d) => ({
  id: d.integer().primaryKey().generatedByDefaultAsIdentity(),
  bookId: d.integer("book_id").references(() => books.id, { onDelete: 'cascade' }).notNull(),
  name: d.varchar({ length: 255 }).notNull(),
  description: d.text(),
  notes: d.text(), // internal notes about the character
  createdAt: d.timestamp({ withTimezone: true }).defaultNow().notNull(),
  updatedAt: d.timestamp({ withTimezone: true }).$onUpdate(() => new Date()),
}), (t) => [
  index("character_book_idx").on(t.bookId),
]);
```

---

## authentication strategy

### simple session-based auth (no clerk)

**packages needed**:
```bash
pnpm add bcryptjs iron-session
pnpm add -D @types/bcryptjs
```

**key files**:
- `src/lib/auth.ts` - session config + helpers
- `src/lib/password.ts` - bcrypt helpers
- `src/server/api/routers/auth.ts` - login/signup/logout procedures

**session structure**:
```typescript
interface SessionData {
  userId: number;
  username: string;
  isLoggedIn: boolean;
}
```

**security**:
- httpOnly cookies
- secure in production
- sameSite: 'lax'
- bcrypt rounds: 10

---

## ui/ux aesthetic (straw.page vibes)

### design principles
- all lowercase text
- monospace fonts everywhere
- minimal colors (black, white, one accent)
- brutalist boxes and borders
- no rounded corners
- simple list-based layouts
- nostalgic 90s/y2k feel

### color palette
```css
--bg: #ffffff;
--fg: #000000;
--accent: #ff00ff; /* or #00ff00 for matrix vibes */
--border: #000000;
--muted: #808080;
```

### typography
```typescript
// in layout.tsx, replace Geist with:
import { JetBrains_Mono } from 'next/font/google';

const mono = JetBrains_Mono({
  subsets: ['latin'],
  variable: '--font-mono',
});
```

### mantine theme config
```typescript
// src/lib/theme.ts
import { createTheme } from '@mantine/core';

export const theme = createTheme({
  fontFamily: 'var(--font-mono), monospace',
  fontFamilyMonospace: 'var(--font-mono), monospace',
  headings: { fontFamily: 'var(--font-mono), monospace' },
  primaryColor: 'dark',
  defaultRadius: 0,
  components: {
    Button: {
      defaultProps: { radius: 0 },
      styles: { root: { textTransform: 'lowercase' } },
    },
    TextInput: {
      defaultProps: { radius: 0 },
      styles: { input: { border: '2px solid black' } },
    },
    Textarea: {
      defaultProps: { radius: 0 },
      styles: { input: { border: '2px solid black' } },
    },
  },
});
```

### example component style
```tsx
// brutalist card component
<Box
  style={{
    border: '3px solid black',
    padding: '1rem',
    backgroundColor: 'white',
    textTransform: 'lowercase',
  }}
>
  <Title order={3} style={{ fontFamily: 'monospace' }}>
    my book title
  </Title>
</Box>
```

---

## payment integration (lemon squeezy)

### why lemon squeezy over stripe?
- faster setup (no webhooks required for mvp)
- handles tax compliance automatically
- merchant of record (less liability)
- simple checkout links
- built-in customer portal

### setup steps (10 minutes)

1. **create lemon squeezy account** (test mode)
2. **create products**:
   - pro tier: $5/month
   - unlimited tier: $12/month
   - one-time donation: $10

3. **install package**:
```bash
pnpm add @lemonsqueezy/lemonsqueezy.js
```

4. **environment variables**:
```bash
# .env
LEMONSQUEEZY_API_KEY=your_test_key
LEMONSQUEEZY_STORE_ID=your_store_id
NEXT_PUBLIC_LEMONSQUEEZY_PRO_VARIANT_ID=variant_id
NEXT_PUBLIC_LEMONSQUEEZY_UNLIMITED_VARIANT_ID=variant_id
```

5. **create checkout link helper**:
```typescript
// src/lib/lemonsqueezy.ts
import { lemonSqueezySetup } from '@lemonsqueezy/lemonsqueezy.js';

export function getCheckoutUrl(variantId: string, userEmail?: string) {
  return `https://your-store.lemonsqueezy.com/checkout/buy/${variantId}${
    userEmail ? `?checkout[email]=${userEmail}` : ''
  }`;
}
```

6. **simple button**:
```tsx
<Button
  component="a"
  href={getCheckoutUrl(process.env.NEXT_PUBLIC_LEMONSQUEEZY_PRO_VARIANT_ID!)}
  target="_blank"
>
  upgrade to pro
</Button>
```

### mvp limitations (phase 1)
- ⚠️ no automatic subscription sync (manual for mvp)
- ⚠️ no webhooks (phase 2)
- ⚠️ users manually report subscription
- ✅ still collects payment
- ✅ ready to scale with webhooks later

---

## 3-hour timeline breakdown

### hour 1: foundation (0:00 - 1:00)

**0:00 - 0:15**: database schema
- replace existing schema.ts with all 6 tables
- run `pnpm migrate:gen`
- run `pnpm migrate:push`
- verify with `pnpm db:studio`

**0:15 - 0:30**: authentication
- install bcryptjs + iron-session
- create auth utilities (hash, verify, session)
- create auth router (signup, login, logout, getSession)

**0:30 - 0:45**: mantine setup
- install mantine postcss plugins if needed
- create theme.ts with brutalist config
- update layout.tsx with MantineProvider
- swap font to JetBrains Mono

**0:45 - 1:00**: basic pages structure
- `/login` - login/signup form
- `/dashboard` - authenticated home
- middleware for auth protection

### hour 2: core features (1:00 - 2:00)

**1:00 - 1:20**: books crud
- create books router (create, list, update, delete)
- create books ui (list view, create modal)

**1:20 - 1:35**: chapters crud
- create chapters router
- create chapters ui (within book view)

**1:35 - 1:50**: locations, times, characters (rapid fire)
- create routers for each (copy/paste pattern)
- create simple list uis

**1:50 - 2:00**: navigation & layout
- create sidebar/nav with book selector
- wire up all pages

### hour 3: polish & deploy (2:00 - 3:00)

**2:00 - 2:15**: lemon squeezy integration
- add checkout links to settings page
- create pricing page (simple)

**2:15 - 2:30**: styling polish
- apply brutalist styles consistently
- all lowercase
- add accent color
- nostalgic touches

**2:30 - 2:50**: deployment prep
- add to fly.io (or vercel for speed)
- configure environment variables
- deploy database
- deploy app

**2:50 - 3:00**: final testing & launch
- test signup flow
- test book creation
- test payment link
- share link 🚀

---

## what to sacrifice (be ruthless)

### ❌ absolutely cut for mvp
- rich text editors (use `<Textarea>` for now)
- file uploads / images
- complex character relationships
- timeline visualization
- search functionality
- google docs integration
- obsidian integration
- email verification
- password reset
- user profiles/avatars
- real-time collaboration
- export functionality
- tagging system

### ✅ keep it simple
- plain textareas for content
- simple lists for everything
- manual subscription management
- basic username/password auth
- one color scheme (no themes)
- desktop-first (mobile can wait)

---

## phase 2 roadmap (post-launch)

### week 1-2: core improvements
- [ ] lemon squeezy webhooks (auto-sync subscriptions)
- [ ] password reset flow
- [ ] email verification
- [ ] better error handling
- [ ] loading states

### week 3-4: editor upgrades
- [ ] markdown editor with preview
- [ ] auto-save functionality
- [ ] version history (simple)

### month 2: integrations
- [ ] google docs import/export via api
- [ ] obsidian vault sync (markdown files)
- [ ] export to pdf/epub

### month 3: advanced features
- [ ] character relationship graph
- [ ] timeline visualization
- [ ] full-text search
- [ ] tagging & filtering
- [ ] collaborative editing

---

## deployment options

### option 1: fly.io (recommended)
**pros**: postgres included, simple, cheap
**cons**: requires docker knowledge

```bash
# quick deploy
flyctl launch
flyctl postgres create
flyctl secrets set DATABASE_URL=...
flyctl deploy
```

### option 2: vercel + neon (fastest)
**pros**: zero config, instant
**cons**: serverless db (slight latency)

```bash
# .env
DATABASE_URL=your_neon_connection_string

# deploy
vercel --prod
```

---

## success metrics (day 1)

- [ ] user can sign up/login
- [ ] user can create a book
- [ ] user can add chapters/locations/times/characters
- [ ] user can edit and delete everything
- [ ] payment links work (can click through)
- [ ] app is deployed and accessible
- [ ] lowercase brutalist aesthetic is intact

---

## final checklist

### pre-launch
- [ ] all 6 tables in database
- [ ] auth working (signup/login/logout)
- [ ] crud for all entities
- [ ] mantine ui configured
- [ ] monospace font applied
- [ ] lowercase everywhere
- [ ] lemon squeezy links added
- [ ] deployed to production

### post-launch
- [ ] share on twitter/x
- [ ] post in indie hackers
- [ ] post in hacker news (show hn)
- [ ] add to product hunt (optional)
- [ ] collect feedback
- [ ] plan phase 2

---

## key commands reference

```bash
# development
pnpm dev                    # start dev server
pnpm typecheck             # check types
pnpm format:fix            # format code
pnpm check                 # lint + typecheck

# database
pnpm migrate:gen           # generate migration
pnpm migrate:push          # apply migration
pnpm db:studio             # open drizzle studio

# deployment
flyctl deploy              # deploy to fly.io
vercel --prod              # deploy to vercel
```

---

## emergency contact info

if stuck:
- mantine docs: https://mantine.dev
- drizzle docs: https://orm.drizzle.team
- lemon squeezy docs: https://docs.lemonsqueezy.com
- iron-session docs: https://github.com/vvo/iron-session

---

**remember**: ship > perfect. get it live, then iterate. 3 hours. let's go. 🚀
