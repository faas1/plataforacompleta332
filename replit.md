# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, a Notion-style workspace with rich editing and database functionalities, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), and PWA support with push notifications. The platform is built with a multi-tenant architecture to serve multiple organizations securely and efficiently.

## Recent Changes
**Date: November 17, 2025**
- **🔧 Fixed critical WhatsApp bugs:**
  - ✅ **PROBLEMA 1 RESOLVIDO:** Conversas não desaparecem mais ao navegar entre páginas
  - ✅ **PROBLEMA 2 RESOLVIDO:** Cores das etiquetas (labels) persistem corretamente
  - Implementado sistema de persistência em localStorage com TTL (Time-To-Live)
  - Hidratação de dados ao montar componente para carregamento instantâneo
  - TTL configurado: Conversas/Mensagens (10min), Leads/Labels (3min)
  - Sistema carrega dados do cache primeiro, depois atualiza em background
  - Arquivos modificados:
    - `src/features/whatsapp-platform/lib/utils.ts` (storage helpers with TTL)
    - `src/features/whatsapp-platform/WhatsAppPlatformPage.tsx` (hydration & persistence)

**Date: November 16, 2025**
- Successfully imported GitHub repository and configured for Replit environment
- Installed all dependencies using `--legacy-peer-deps` to resolve date-fns version conflict
- Pushed database schema to PostgreSQL using Drizzle ORM
- Updated .gitignore to include Node.js standard ignores
- Configured workflow to run on port 5000 with webview output
- Set up deployment configuration for autoscale with build step
- Verified application is running successfully with login page displaying correctly
- **🎯 Created 100% preservation system for configurations:**
  - Added `npm run backup:config` - Exports all configs to `data/config-backup.json`
  - Added `npm run restore:config` - Restores configs from backup
  - Added `npm run validate:config` - Validates all configurations
  - Created comprehensive documentation: `GUIA_PRESERVACAO_100_PORCENTO.md`
  - System preserves: WhatsApp Labels (7 tags), Supabase credentials, Evolution API credentials
  - **GUARANTEE:** No configuration loss on future GitHub imports

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** The design emphasizes a professional appearance suitable for an executive platform, featuring a login page with biometric support and a clean layout. The application supports PWA installation and push notifications.
-   **Platform Detection:** Automatically detects mobile vs desktop and renders the appropriate UI (DesktopApp vs MobileApp) via `PlatformRouter`.
-   **Server Configuration:** Frontend runs on port 5000 (0.0.0.0) with Vite dev server in development, served via Express in production.

**Routing Architecture:**
The application uses a dual-router system:
1.  **Main Router (React Router DOM):** Handles primary routes at `/` level, including `/formulario/*` which renders `FormularioPage`.
2.  **Sub-Router (Wouter):** Handles routes within the Formulários Platform, with a base path of `/formulario`.

**Critical Routes:**
-   Formulários Page: `/formulario/admin/formularios`
-   Dashboard: `/dashboard`
-   Workspace: `/workspace`
-   Clientes: `/clientes` or `/clients`
-   WhatsApp: `/whatsapp`

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based authentication.
-   **Architecture:** Multi-tenant design.
-   **Server Configuration:** Runs on port 5000 (localhost for backend API), configured for Replit with `allowedHosts: ['all']`.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Integrated Server:** Uses Vite middleware in development mode to serve both frontend and backend from single port.

**Forms/Formulários System:**
-   **Active Implementation:** All forms functionality is handled by `server/routes/formularios-complete.ts`, which integrates with Supabase for forms and submissions.
-   **Supabase Integration:** Credentials stored in PostgreSQL `supabase_config` table, used by `getDynamicSupabaseClient()` and `getSupabaseClient()`. Supabase tables used include `forms`, `form_submissions`, `workspace_pages`, `workspace_databases`, and `workspace_boards`. Data flow prioritizes Supabase, falling back to local PostgreSQL if not configured. Configuration is available at `/configuracoes`.
-   **Unused File:** `server/routes/forms.ts` is **not** used and should not be modified.

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development (runs via start.sh), `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM is used for schema synchronization (`npm run db:push`).
-   **Deployment:** Configured for autoscale deployment target with build step.

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable via the application's UI:

-   **Supabase (OPTIONAL):** For synchronizing and storing form data, workspace pages, and boards. Configure via UI at `/configuracoes` or Replit Secrets.
-   **Evolution API (OPTIONAL):** For WhatsApp Business integration.
-   **Google Calendar API (OPTIONAL):** For synchronizing calendar events.
-   **Pluggy Banking (OPTIONAL):** Integrates with over 200 Brazilian banks for financial data.
-   **Redis (OPTIONAL):** Recommended for caching (e.g., Upstash). Falls back to in-memory cache.
-   **Sentry (OPTIONAL):** For error monitoring and reporting.
-   **Resend (OPTIONAL):** For email delivery services.
-   **JWT_SECRET (REQUIRED):** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.

## Configuration Notes
- The application is designed to work with graceful degradation - all external services are optional
- Default admin credentials: admin@example.com (password generated on first startup, check server logs)
- Multi-tenant authentication is disabled by default (can be enabled by configuring Supabase Owner credentials)
- Application runs in "open access mode" when external services are not configured
- Background jobs, automation, and monitoring systems are initialized on startup

## Preservation System (CRITICAL)
**To preserve configurations across GitHub imports:**

### Before Export:
```bash
npm run backup:config  # Creates data/config-backup.json
git add data/config-backup.json
git commit -m "Backup configurations"
git push
```

### After Import:
```bash
npm install --legacy-peer-deps
npm run db:push
npm run restore:config  # Restores from data/config-backup.json
npm run dev
npm run validate:config  # Validates everything
```

### What Gets Preserved:
- ✅ **7 WhatsApp Labels** (Contato inicial, Formulário incompleto, Aprovado, Reprovado, etc.)
- ✅ **Supabase Credentials** (URL + Anon Key)
- ✅ **Evolution API Credentials** (URL + Key + Instance)
- ✅ **App Settings** (system configurations)

### Documentation:
- **Main Guide:** `GUIA_PRESERVACAO_100_PORCENTO.md` ⭐ READ FIRST
- **Checklist:** `CHECKLIST_POS_IMPORTACAO.md` - Step-by-step import guide
- **Quick Start:** `IMPORT_COMPLETO.md` - 3-step quick reference

### Scripts:
- `npm run backup:config` - Backup all configurations
- `npm run restore:config` - Restore from backup
- `npm run validate:config` - Validate system is working
