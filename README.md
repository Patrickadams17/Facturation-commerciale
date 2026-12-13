# REGISTRE — SaaS de Facturation Commerciale (FCFA / TVA 18 %)

Instrument de facturation commerciale conçu sur **Next.js 14**, **Tailwind CSS**, **Supabase** et **Vercel**.

## Architecture & Flux
1. **Design System & Landing Page (`/`)** : Grille `1px` Obsidian, typographie tabulaire `JetBrains Mono`, simulateur interactif TVA 18 % FCFA en direct dans le Hero.
2. **Mode Local (`/dashboard`, `/invoices`, `/clients`, `/settings`)** : Données commerciales réalistes pré-chargées dans `localStorage`, moteur de calcul entier (`bigint` / XOF sans flottant), gabarit d'impression A4 OHADA.
3. **Base de données Supabase** : Schéma PostgreSQL (`organizations`, `organization_members`, `clients`, `invoices`, `invoice_items`, `invoice_payments`, `invoice_status_history`), RLS multi-tenant strict et RPCs transactionnelles (`create_invoice_with_items`, `record_invoice_payment`).
4. **Authentification SSR (`/login`, `/signup`, `/onboarding`)** : Cookies `@supabase/ssr` rafraîchis par `src/middleware.ts`, import en un clic des factures locales vers le workspace Cloud.

## Variables d'environnement
```bash
NEXT_PUBLIC_SUPABASE_URL=https://uwvqircqjmmpagbgrphg.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<votre_cle_publishable>
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

## Commandes
```bash
npm install
npm run test       # Tests unitaires calculateur TVA 18% FCFA
npm run typecheck  # Vérification TypeScript stricte
npm run build      # Build production Next.js 14
```

## Déploiement Vercel
1. Connecter le dépôt à Vercel (`cdg1` configuré dans `vercel.json`).
2. Renseigner `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` et `NEXT_PUBLIC_SITE_URL` (`https://<votre-domaine>.vercel.app`).
3. Dans **Supabase Dashboard → Authentication → URL Configuration**, ajouter `https://<votre-domaine>.vercel.app/**` aux Redirect URLs.
4. Dans **Authentication → Email Templates (Confirm signup)**, pointer le lien vers `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email`.
