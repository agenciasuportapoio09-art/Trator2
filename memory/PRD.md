# TratorShop - PRD (Product Requirements Document)

## Visão Geral
Marketplace de máquinas agrícolas focado no Mato Grosso do Sul (MS), Brasil.

## Stack Técnica
- **Frontend:** React 19, TailwindCSS, Shadcn/UI, React Router v7
- **Backend:** FastAPI (Python), Motor (MongoDB async)
- **Database:** MongoDB
- **Storage:** Emergent Object Storage
- **Auth:** Google OAuth (Emergent) + Email/Password

## Repositório
- **GitHub:** https://github.com/agenciasuportapoio09-art/Trator2.git
- **Branch:** main

---

## User Personas

### 1. Vendedor Individual
- Limite: 3 anúncios ativos
- Pode criar conta via Google ou Email/Senha
- Gerencia anúncios pelo Dashboard

### 2. Dealer/Lojista
- Limite: 10-20 anúncios (configurável pelo admin)
- Página de loja pública (`/loja/:slug`)
- Perfil de loja personalizável

### 3. Administrador
- Acesso via `/admin-login`
- Aprovar/Rejeitar anúncios
- Gerenciar usuários e dealers
- Configurar limites de anúncios

---

## Core Requirements (Static)

### Autenticação
- [x] Login via Google OAuth
- [x] Login via Email/Senha
- [x] Cadastro de novos usuários
- [x] Sistema de sessões (cookies httpOnly)
- [x] Logout

### Anúncios
- [x] Criar anúncio (com imagens)
- [x] Workflow: Pending → Approved → Published
- [x] Editar anúncio próprio
- [x] Deletar anúncio próprio
- [x] Expiração automática (90 dias)
- [x] Sistema de destaque (featured)

### Admin
- [x] Aprovar/Rejeitar anúncios
- [x] Gerenciar usuários
- [x] Promover usuário a Dealer
- [x] Ajustar limites de anúncios
- [x] Estatísticas do sistema

### Upload de Imagens
- [x] Upload para Emergent Object Storage
- [x] Múltiplas imagens por anúncio
- [x] Visualização de imagens

---

## O Que Foi Implementado

### 2026-03-22 - Sessão 1
- [x] Clonado repositório do GitHub
- [x] Configurado ambiente (.env files)
- [x] Configurado EMERGENT_LLM_KEY para uploads
- [x] Testado upload de imagens - FUNCIONANDO

### 2026-03-22 - Sessão 2 (Correções de UX)
- [x] **Botão "ENTRAR" corrigido:** Agora redireciona para `/login` (não direto para Google)
- [x] **Link Admin no Footer:** Adicionado "Área Administrativa" no footer
- [x] **Menu Mobile:** Adicionado botão "Entrar / Cadastrar" no menu mobile
- [x] Todos os testes passaram (100% frontend)

---

## Prioritized Backlog

### P0 - Crítico (Bloqueadores)
- Nenhum no momento

### P1 - Alta Prioridade
- [ ] Onboarding: Mostrar modal de seleção de tipo de conta APÓS cadastro
- [ ] Email: Notificações para aprovação/rejeição de anúncios

### P2 - Média Prioridade
- [ ] Dashboard Admin: Gráficos e métricas avançadas
- [ ] Busca avançada: Filtros por ano, horas de uso
- [ ] Sistema de favoritos para usuários

### P3 - Baixa Prioridade
- [ ] App mobile (React Native)
- [ ] Integração com WhatsApp Business API
- [ ] Sistema de avaliações

---

## Credenciais de Teste

### Usuário Teste
- Email: test@example.com
- Senha: test123456

### Admin
- Email: admin@tratorshop.com
- Senha: Admin@123 (deve ser alterada no primeiro acesso)

---

## Próximas Tarefas

1. Garantir que modal de onboarding apareça após registro de novo usuário
2. Implementar notificações por email
3. Melhorar dashboard com métricas

---

*Última atualização: 2026-03-22*
