# ExecutiveAI Pro - Business Management SaaS Platform

[![Replit](https://replit.com/badge/github)](https://replit.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 Sistema com Preservação 100% de Configurações

Este projeto possui um **sistema automático de backup/restore** que garante que você NUNCA perca configurações ao importar do GitHub.

---

## ⚡ INÍCIO RÁPIDO

### Primeira Importação no Replit:
```bash
npm install --legacy-peer-deps
npm run db:push
npm run dev
```
> Configure `JWT_SECRET` no Replit Secrets antes de iniciar

### Antes de Exportar (Push GitHub):
```bash
npm run backup:config
git add data/config-backup.json
git commit -m "Backup configurações"
git push
```

### Depois de Importar (Pull GitHub):
```bash
npm install --legacy-peer-deps
npm run db:push
npm run restore:config  # ⭐ Restaura TUDO
npm run dev
npm run validate:config # ✅ Valida TUDO
```

---

## 📚 DOCUMENTAÇÃO ESSENCIAL

| Documento | Descrição |
|-----------|-----------|
| **[GUIA_PRESERVACAO_100_PORCENTO.md](GUIA_PRESERVACAO_100_PORCENTO.md)** ⭐ | Guia completo de preservação - **LEIA PRIMEIRO** |
| **[IMPORT_COMPLETO.md](IMPORT_COMPLETO.md)** | Guia de 3 passos para importação |
| **[CHECKLIST_POS_IMPORTACAO.md](CHECKLIST_POS_IMPORTACAO.md)** | Checklist detalhado passo a passo |
| **[README_IMPORTACAO.md](README_IMPORTACAO.md)** | README sobre sistema de importação |
| **[replit.md](replit.md)** | Estado atual do projeto |

---

## 🎯 O Que Este Sistema Preserva

✅ **7 Etiquetas WhatsApp** (cores, nomes, configurações)  
✅ **Credenciais Supabase** (URL + Anon Key)  
✅ **Credenciais Evolution API** (URL + Key + Instance)  
✅ **Configurações do Sistema** (app settings)

---

## 🔧 Scripts Principais

```bash
# Backup & Restore
npm run backup:config       # Criar backup completo
npm run restore:config      # Restaurar do backup
npm run validate:config     # Validar sistema

# Development
npm run dev                 # Servidor desenvolvimento (porta 5000)
npm run build               # Build produção
npm start                   # Servidor produção

# Database
npm run db:push             # Sincronizar schema PostgreSQL

# WhatsApp & Supabase
npm run whatsapp:health     # Status WhatsApp
npm run supabase:sync       # Sincronizar credenciais
```

---

## 🏗️ Arquitetura

### Frontend
- **React 18** + TypeScript + Vite
- **Tailwind CSS** + Radix UI + Shadcn/ui
- **React Query** (TanStack) para data fetching
- **React Router DOM** + Wouter para routing
- PWA com Push Notifications

### Backend
- **Express.js** + TypeScript
- **PostgreSQL** (Replit built-in) + Drizzle ORM
- **JWT** + Session-based auth
- Multi-tenant architecture
- Background job queues
- Rate limiting

### Integrações (Opcionais)
- **Supabase** - Forms & Workspace sync
- **Evolution API** - WhatsApp Business
- **Google Calendar** - Calendar sync
- **Pluggy** - Brazilian banking (200+ banks)
- **Redis** - Caching (Upstash recommended)
- **Sentry** - Error monitoring
- **Resend** - Email delivery

---

## 📊 Estrutura do Projeto

```
ExecutiveAI Pro/
├── src/                          # Frontend React
│   ├── components/              # Componentes UI
│   ├── pages/                   # Páginas principais
│   ├── lib/                     # Utilities & configs
│   └── hooks/                   # React hooks
├── server/                       # Backend Express
│   ├── routes/                  # API routes
│   ├── lib/                     # Backend utilities
│   ├── middleware/              # Express middleware
│   └── services/                # Business logic
├── shared/                       # Código compartilhado
│   └── db-schema.ts             # Schema PostgreSQL
├── scripts/                      # Scripts utilitários
│   ├── backup-config.ts         # ⭐ Backup automático
│   ├── restore-config.ts        # ⭐ Restore automático
│   └── validate-config.ts       # ⭐ Validação
├── data/                         # Backups
│   └── config-backup.json       # ⭐ BACKUP PRINCIPAL
└── docs/                         # Documentação completa
```

---

## 🔐 Configuração de Secrets

### Obrigatórios:
- `JWT_SECRET` - Autenticação (gerar: `openssl rand -base64 32`)

### Auto-configurados pelo Replit:
- `SESSION_SECRET` - Sessões
- `DATABASE_URL` - PostgreSQL

### Opcionais (configurar via UI em `/configuracoes`):
- Supabase (URL + Anon Key)
- Evolution API (URL + Key + Instance)
- Redis (URL + Token)
- Sentry (DSN)
- Resend (API Key)

---

## 🎓 Como Funciona a Preservação

### Sistema de 2 Camadas:

#### 1. Seed Automático (Camada 1)
- Sempre cria as 7 labels padrão no startup
- Funciona mesmo sem backup
- Arquivo: `server/lib/databaseSeed.ts`

#### 2. Backup/Restore Manual (Camada 2)
- Preserva customizações e integrações
- Comandos: `npm run backup:config` / `restore:config`
- Arquivo: `data/config-backup.json`

**Resultado:** Dupla garantia de preservação!

---

## ✅ Validação

Após setup ou importação, valide:
```bash
npm run validate:config
```

Deve mostrar:
```
✅ VALIDAÇÃO CONCLUÍDA - Tudo OK!
📊 7 labels WhatsApp encontradas
🔐 Supabase configurado
📱 Evolution API configurada
```

---

## 🚀 Features Principais

- 📊 **Executive Dashboard** - Métricas em tempo real
- 💬 **WhatsApp Business** - Integração via Evolution API
- 📝 **Workspace** - Editor estilo Notion com databases
- 👥 **CRM** - Gestão completa de clientes
- 📋 **Formulários** - Sistema de forms com sync Supabase
- 📅 **Calendário** - Sync com Google Calendar
- 🏦 **Banking** - Integração com +200 bancos (Pluggy)
- 🔐 **Auth Biométrica** - WebAuthn / Passkeys
- 📱 **PWA** - Instalável com push notifications
- 🏷️ **Auto-tagging** - Etiquetas automáticas WhatsApp

---

## 📊 Sistema de Etiquetas WhatsApp

7 Etiquetas Automáticas:
1. **Contato inicial** (Cinza) - `not_sent`
2. **Formulário incompleto** (Amarelo) - `incomplete`
3. **Aprovado formulário** (Verde) - `approved`
4. **Reprovado formulário** (Vermelho) - `rejected`
5. **Marcação reunião pendente** (Laranja) - `meeting_pending`
6. **Marcação reunião completo** (Azul) - `meeting_completed`
7. **Consultor** (Roxo) - `consultor`

Badges coloridas aparecem automaticamente nos contatos do WhatsApp conforme status dos formulários.

---

## 🛠️ Desenvolvimento

### Requisitos:
- Node.js 20+
- PostgreSQL (fornecido pelo Replit)

### Setup Local:
```bash
# Instalar dependências
npm install --legacy-peer-deps

# Configurar .env (Replit Secrets)
JWT_SECRET=<gerar-com-openssl>

# Sincronizar banco
npm run db:push

# Iniciar dev server
npm run dev

# Build produção
npm run build
```

---

## 🚢 Deploy

### Replit Deployment:
- **Tipo:** Autoscale (stateless)
- **Build:** `npm run build`
- **Run:** `npm start`
- **Port:** 5000

Deploy automático via Replit Deploy configurado.

---

## 🆘 Troubleshooting

### Labels não aparecem?
```bash
npm run restore:config
npm run dev
```

### Supabase não conecta?
- Configure em `/configuracoes` → Supabase
- Teste: `npm run supabase:test`

### Backup não existe?
```bash
# Projeto antigo:
npm run backup:config
git push

# Projeto novo:
git pull
npm run restore:config
```

---

## 📞 Suporte

Consulte a documentação:
- **[GUIA_PRESERVACAO_100_PORCENTO.md](GUIA_PRESERVACAO_100_PORCENTO.md)** - Preservação completa
- **[CHECKLIST_POS_IMPORTACAO.md](CHECKLIST_POS_IMPORTACAO.md)** - Checklist import
- **[replit.md](replit.md)** - Estado do projeto

---

## 📄 Licença

MIT License - Veja [LICENSE](LICENSE) para detalhes

---

## 👥 Desenvolvido Por

ExecutiveAI Pro Team

---

## 🎯 Última Atualização

**Data:** 16/11/2025  
**Versão:** 2.0  
**Status:** ✅ Sistema de preservação 100% operacional

**🎉 Nunca mais perca configurações em importações do GitHub!**
