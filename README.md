# ✦ Eventora — Universal Event Planning SaaS

> Plan any event. Control every rupee.

A production-ready SaaS MVP for planning Weddings, Corporate Events, Birthdays, Conferences, and more — with budget calculators, smart checklists, and a Razorpay-ready payment flow.

---

## 🚀 Deploy in 5 Minutes

### Option A — Deploy to Vercel (Recommended, Free)

1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project → Import your repo
3. Framework: **Vite** (auto-detected)
4. Click **Deploy** ✅

### Option B — Run Locally

```bash
npm install
npm run dev
```
Open http://localhost:5173

### Option C — Build for any static host

```bash
npm install
npm run build
# Upload the /dist folder to Netlify, GitHub Pages, Firebase Hosting, etc.
```

---

## 📁 Project Structure

```
eventora/
├── index.html          # HTML entry point
├── vite.config.js      # Vite config
├── vercel.json         # Vercel routing config
├── package.json
└── src/
    ├── main.jsx        # React root
    └── App.jsx         # Full app (all components)
```

---

## ✅ Features (Phase 1 — MVP)

- 🔐 Auth (simulated via localStorage — no backend needed)
- 📊 Dashboard with multi-project management
- 🎯 8 Event Types with dynamic budget categories
- 💰 Budget calculator with live pie chart
- ✅ Smart checklists per event type with progress tracking
- 🖨 Printable checklists
- 💾 Auto-save, export/import JSON
- 💳 Pricing page with mock Razorpay payment flow
- 📱 Mobile responsive

---

## 🔧 Phase 2 — Supabase Integration (Future)

Replace the two abstraction services in `App.jsx`:

### `authService` → Supabase Auth
```js
import { createClient } from '@supabase/supabase-js'
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)

// Replace authService.login with:
const { data, error } = await supabase.auth.signInWithPassword({ email, password })

// Replace authService.signup with:
const { data, error } = await supabase.auth.signUp({ email, password })
```

### `storageService` → Supabase Database
```js
// Replace localStorage with Supabase table queries:
const { data } = await supabase.from('projects').select('*').eq('user_id', uid)
const { error } = await supabase.from('projects').upsert({ ...project, user_id: uid })
```

**Suggested Supabase schema:**
```sql
create table projects (
  id text primary key,
  user_id uuid references auth.users,
  event_type text,
  name text,
  city text,
  date text,
  guests int,
  duration int,
  target_budget numeric,
  budget_items jsonb,
  checklist jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
-- Enable RLS
alter table projects enable row level security;
create policy "Users see own projects" on projects for all using (auth.uid() = user_id);
```

---

## 💳 Phase 3 — Razorpay Integration (Future)

Find `handleUpgrade` in `App.jsx` and replace the mock with:

```js
const handleUpgrade = async () => {
  // 1. Create order on your backend
  const res = await fetch('/api/create-order', { method: 'POST', body: JSON.stringify({ amount: 49900 }) })
  const order = await res.json()

  // 2. Open Razorpay checkout
  const rzp = new Razorpay({
    key: 'rzp_live_XXXXXXXXXXXXXXXX',
    amount: order.amount,
    currency: 'INR',
    name: 'Eventora',
    order_id: order.id,
    handler: async (response) => {
      // 3. Verify on backend, then upgrade user
      await verifyPayment(response)
      setUser(authService.upgradeToPremium(user.id))
    }
  })
  rzp.open()
}
```

Add Razorpay script to `index.html`:
```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

---

## 📦 Tech Stack

| Layer | Tech |
|-------|------|
| Framework | React 18 |
| Build tool | Vite 5 |
| Charts | Recharts |
| Auth (now) | localStorage simulation |
| Auth (later) | Supabase Auth |
| DB (now) | localStorage / JSON |
| DB (later) | Supabase PostgreSQL |
| Payments (now) | Mock flow |
| Payments (later) | Razorpay |
| Hosting | Vercel / Netlify |

---

Built with ✦ by Eventora
