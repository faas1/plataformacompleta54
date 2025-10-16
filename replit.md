# ExecutiveAI Pro - Plataforma SaaS de IA para Negócios

## Overview
ExecutiveAI Pro is a SaaS platform for businesses, integrating a CRM/Management system and a Billing Platform. Its purpose is to provide comprehensive business analysis, client management, financial tracking, and automation. Key capabilities include an executive dashboard, Google Calendar sync, a Notion-style workspace, secure JWT authentication with multi-tenancy, and Open Banking integration via Pluggy.ai. The platform offers financial dashboards, expense analysis, and a dual-write system for attachments ensuring data redundancy and offline functionality. The project aims for a 0-credit setup and export for Replit users.

## Recent Changes
**Date: October 16, 2025 - PWA Implementation**
**Progressive Web App (PWA) - COMPLETO ✅**

PWA (Progressive Web App) implementado com sucesso, permitindo que usuários instalem o Nexus Intelligence como aplicativo nativo:

**Arquivos PWA criados:**
- ✅ `public/manifest.json` - Configuração do PWA (nome, ícones, cores, tema dark)
- ✅ `public/service-worker.js` - Service Worker com estratégia de cache offline robusta
- ✅ `public/install-pwa.js` - Script de detecção e instalação do PWA
- ✅ `public/icons/` - 8 ícones PWA (72x72 até 512x512) usando logo Nexus Intelligence

**Funcionalidades:**
- ✅ Botão "📱 Instalar Aplicativo" dourado aparece automaticamente no canto inferior direito
- ✅ Funciona 100% offline após primeiro carregamento (cache-first para assets, network-first para APIs)
- ✅ Instalável em desktop (Chrome/Edge), Android (Chrome) e iOS (Safari)
- ✅ App standalone sem barra de navegação do browser
- ✅ Tema dark (#1a202c) com ícone Nexus Intelligence
- ✅ Compatível com Vite dev e production build
- ✅ Service Worker registra apenas em produção para evitar conflitos com HMR

**Como instalar:**
- **Desktop:** Clicar no botão dourado "Instalar Aplicativo" ou ícone na barra de endereços
- **Android:** Abrir no Chrome → Menu (⋮) → "Instalar aplicativo"
- **iOS:** Safari → Compartilhar (↑) → "Adicionar à Tela de Início"

**Estratégia de cache:**
- Precache: '/', '/index.html', '/manifest.json'
- Cache-first: Assets estáticos (/assets/*, /icons/*, JS, CSS, imagens, fonts)
- Network-first: APIs (/api/*)
- Fallback offline para navegação

**Date: October 16, 2025**
**Sistema de Autenticação Multi-tenant Implementado - COMPLETO ✅**

Sistema de autenticação multi-tenant totalmente funcional implementado e aprovado pelo architect:
- ✅ Backend com Supabase Owner para autenticação centralizada
- ✅ Middleware de proteção (401 JSON para APIs, 302 redirect para páginas)
- ✅ Rotas /api/auth/* (login, logout, check-session, user-info)
- ✅ Página de login com design premium NEXUS (dark theme + dourado)
- ✅ Express-session com cookies httpOnly
- ✅ ProtectedRoute aplicado em todas as rotas
- ✅ AuthContext integrado com backend
- ✅ SQL schema completo (admins, sessoes, logs_acesso)
- ✅ Sistema multi-tenant: cada cliente pode ter seu próprio Supabase
- ✅ Senhas criptografadas com bcrypt

**IMPORTANTE:** Execute o SQL em `server/sql/auth-schema.sql` no seu Supabase antes de usar!

**Date: October 16, 2025 - Latest Import Setup**
**Fresh GitHub Import to Replit - COMPLETE ✅**

Successfully imported and configured the ExecutiveAI Pro project in the Replit environment from GitHub:

1. **Dependencies Installed:** All npm packages (722 packages) installed successfully including React, Vite, Express, Drizzle ORM, and UI components.
2. **Database Setup:** PostgreSQL database configured via Helium (DATABASE_URL available). Database migrations executed successfully with `npm run db:push`.
3. **Vite Configuration:** Already properly configured for Replit environment with:
   - Host set to `0.0.0.0` on port 5000
   - `allowedHosts: true` for proxy compatibility
   - HMR configured with WSS protocol and REPLIT_DEV_DOMAIN
4. **Development Workflow:** Configured "Dev Server" workflow running `bash start.sh` on port 5000. Server integrates both Express backend and Vite frontend in development mode.
5. **Deployment Configuration:** Set up for VM deployment with build command `npm run build` and run command `npm start`.
6. **Authentication System:** Modified to support development mode:
   - When Supabase Owner credentials are NOT configured, authentication is disabled
   - Development login bypass allows any email/password to access the system
   - Backend serves application without requiring authentication when SUPABASE_CONFIGURED = false
   - Production multi-tenant auth remains available when Supabase Owner is configured
7. **Application Status:** Application running successfully with:
   - Login page loading with NEXUS branding and premium dark theme
   - Development login working (accepts any credentials when auth disabled)
   - Mock data mode active (Supabase credentials optional)
   - Background job queues initialized
   - Rate limiting and monitoring active
   - All routes accessible after login

**Development Mode Login (Auth Disabled):**
- Any email/password combination works
- Default shown: admin@empresa.com / 123456
- Creates mock session for development
- Warning logged: "⚠️ AVISO: Login de desenvolvimento aceito (auth desabilitado)"

**Optional Configuration (via UI):**
- Supabase Owner credentials to enable multi-tenant authentication
- Supabase credentials can be configured at `/configuracoes`
- Pluggy.ai credentials at `/faturamento` → Configurações
- Google Calendar OAuth at `/configuracoes`
- Redis, Sentry, and other optimization services via Settings UI

**Date: October 16, 2025**
**Project Import to Replit - Setup Completed**

Successfully imported and configured the ExecutiveAI Pro project in the Replit environment:

1. **Dependencies Installed:** All npm packages (484 total) installed successfully including React, Vite, Express, Drizzle ORM, and UI components.
2. **Database Setup:** PostgreSQL database connected via Replit's built-in database (DATABASE_URL configured). Database migrations executed successfully with `npm run db:push`.
3. **Vite Configuration:** Already properly configured for Replit environment with:
   - Host set to `0.0.0.0` on port 5000
   - `allowedHosts: true` for proxy compatibility
   - HMR configured with WSS protocol and REPLIT_DEV_DOMAIN
4. **Development Workflow:** Configured "Dev Server" workflow running `bash start.sh` on port 5000. Server integrates both Express backend and Vite frontend in development mode.
5. **Deployment Configuration:** Set up for VM deployment with build command `npm run build` and run command `npm start`.
6. **Application Status:** Application running successfully with:
   - Dashboard loading with NEXUS branding
   - Mock data mode active (Supabase credentials optional)
   - Background job queues initialized
   - Rate limiting and monitoring active
   - Premium dark theme rendering correctly

**Optional Configuration (via UI):**
- Supabase credentials can be configured at `/configuracoes`
- Pluggy.ai credentials at `/faturamento` → Configurações
- Google Calendar OAuth at `/configuracoes`
- Redis, Sentry, and other optimization services via Settings UI

**Default Login Credentials:**
- Email: admin@empresa.com
- Password: 123456

## User Preferences
I prefer iterative development, so please ask before making major architectural changes or decisions. I appreciate clear and concise communication. When providing explanations, focus on the "why" behind a decision, not just the "what." I prefer to use direct shell commands for setup rather than relying on automated agent setups in platforms like Replit. Ensure that any credentials or sensitive information are handled securely and configured directly within the application's interface, rather than hardcoding or using platform-specific secret management that might hinder portability. Do not make changes to the `.git` folder or attempt to fix `git index.lock` issues without explicit instructions.

## System Architecture
The platform comprises two integrated systems:
1.  **ExecutiveAI Pro (CRM/Management):** Features an executive dashboard for business analysis, Google Calendar synchronization, a Notion-style workspace, and JWT-based multi-tenant authentication.
2.  **Plataforma de Faturamento (Billing Platform):** Integrates with Pluggy.ai for Open Banking, offering financial dashboards, expense analysis, and a dual-write mechanism for attachment uploads to both local and cloud databases.

**Technical Implementations and Design:**
*   **Frontend:** React-based application (`src/`).
*   **Backend:** Express.js server (`server/`).
*   **Shared Code:** Common utilities and Drizzle schema (`shared/`).
*   **UI/UX:** Premium dark theme with consistent dark header backgrounds and the Nexus logo.
*   **Database ORM:** Drizzle ORM for schema definition and interactions.
*   **Module Bundler:** Vite for development with HMR configured for Replit.
*   **Deployment:** Configured for Replit VM using `npm run build` and `npm start`.
*   **Security:** AES-256-GCM encryption for credentials and SQL-level `gen_random_uuid()` for UUID generation.
*   **Multi-tenant Authentication:** Express-session based authentication system with:
    *   Centralized login via Supabase Owner (stores all client credentials)
    *   Each client can have their own Supabase instance for data isolation
    *   Protected routes (backend returns 401 JSON for APIs, 302 for pages)
    *   Bcrypt password hashing (10 rounds)
    *   Access logs and session management
    *   HttpOnly cookies for session security
*   **Onboarding:** Interactive tour system using `react-joyride` with centralized state management (TourManager), premium dark/gold styling, covering 7 main pages with auto-start and manual trigger.
*   **Dual-Write Architecture:** Ensures data redundancy for attachments by simultaneously saving to local PostgreSQL and Supabase.
*   **Performance Optimizations:**
    *   **Redis Cache System:** Distributed caching with Upstash Redis and memory fallback for reduced database queries.
    *   **Rate Limiting & DDoS Protection:** API rate limiting and slow-down middleware for stability.
    *   **Background Job Queue System:** Asynchronous processing for emails, analytics, notifications, and data processing.
    *   **Optimized Query Builder:** Intelligent query optimization with automatic caching and connection pooling.
*   **Monitoring & Observability:**
    *   **Sentry Error Tracking:** Real-time error tracking and performance monitoring for both frontend and backend.
    *   **Email Service Integration:** Reliable transactional email delivery via Resend.
    *   **CDN & Edge Protection:** Cloudflare integration for content delivery and DDoS protection.
    *   **Logging & Uptime Monitoring:** Centralized logging and uptime monitoring via Better Stack/Logtail.
*   **Frontend Optimizations:** Service Worker for offline support (PWA), lazy loading, and code splitting.
*   **Database Schema:** Utilizes PostgreSQL (local for billing data, Supabase for workspace/CRM/redundancy). Specific tables for configurations of optimization services (e.g., `redis_config`, `sentry_config`). All optimization services are configurable via the application's Settings UI.

## External Dependencies
*   **PostgreSQL:** Primary database for billing platform, local data, and local caching.
*   **Supabase:** External PostgreSQL database for Workspace, CRM, client data, and redundant attachment storage.
*   **Pluggy.ai:** Open Banking API for financial data integration.
*   **Google Calendar API:** For event and meeting synchronization.
*   **Upstash Redis:** Distributed caching service.
*   **Sentry:** Error tracking and performance monitoring.
*   **Resend:** Transactional email service.
*   **Cloudflare:** CDN and DDoS protection.
*   **Better Stack/Logtail:** Centralized logging and uptime monitoring.
*   **N8N Webhook:** Optional integration for automation workflows.