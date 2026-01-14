# Arquitetura do Site DUO Natural

## Sumário
1. [Visão Geral](#1-visão-geral)
2. [Estrutura de Pastas](#2-estrutura-de-pastas)
3. [Integrações Externas](#3-integrações-externas)
4. [Rotas de Backend (API)](#4-rotas-de-backend-api)
5. [Hooks Customizados](#5-hooks-customizados)
6. [Integração com LLM](#6-integração-com-llm)
7. [Variáveis de Ambiente](#7-variáveis-de-ambiente)
8. [Gestão de Dados (Frontend ↔ Backend)](#8-gestão-de-dados-frontend--backend)
9. [Segurança](#9-segurança)

---

## 1. Visão Geral

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| **Next.js** | 16.0.10 | Framework React (App Router) |
| **TypeScript** | 5.9.3 | Tipagem estática |
| **React** | 19 | UI Library |
| **PostgreSQL** | Neon (Serverless) | Banco de dados |
| **Drizzle ORM** | - | ORM para queries |
| **Tailwind CSS** | 4.1.9 | Estilização |
| **Radix UI** | - | Componentes acessíveis |
| **Zustand** | 5.0.8 | State management |

---

## 2. Estrutura de Pastas

```
/duo
├── /app                          # Next.js 13+ App Directory
│   ├── /api                      # Rotas de Backend (API Routes)
│   │   ├── /admin                # APIs administrativas
│   │   ├── /asaas                # Integração pagamentos
│   │   ├── /auth                 # Autenticação
│   │   ├── /chat                 # Chat IA
│   │   ├── /coupons              # Cupons
│   │   ├── /leads                # Captura de leads
│   │   ├── /orders               # Pedidos
│   │   └── /webhooks             # Webhooks externos
│   ├── /admin                    # Páginas do painel admin
│   ├── /checkout                 # Páginas de checkout
│   ├── layout.tsx                # Layout raiz (analytics, fonts)
│   └── page.tsx                  # Homepage
│
├── /components                   # Componentes React
│   ├── /admin                    # Componentes do admin
│   ├── /chat                     # Chat com IA
│   ├── /checkout                 # Formulários de checkout
│   └── /ui                       # Componentes base (Radix)
│
├── /hooks                        # Hooks customizados
│   ├── use-checkout-session.ts   # Timeout de sessão
│   ├── use-storage-sync.ts       # Sincronização entre abas
│   ├── use-in-view.ts            # Intersection Observer
│   └── use-reduced-motion.ts     # Acessibilidade
│
├── /lib                          # Lógica de negócio
│   ├── /auth                     # JWT e sessões
│   ├── /config                   # Configurações (produtos)
│   ├── /db                       # Schema e conexão DB
│   ├── /services                 # Serviços externos
│   ├── /stores                   # Zustand stores
│   ├── /types                    # TypeScript types
│   └── /utils                    # Utilitários
│
├── /llm                          # Integração LLM
│   ├── /prompts                  # System prompts
│   └── /knowledge                # Base de conhecimento (RAG)
│
├── /drizzle                      # Migrations do banco
├── /public                       # Assets estáticos
└── /styles                       # CSS global
```

---

## 3. Integrações Externas

### 3.1 Serviços de Pagamento

| Serviço | Propósito | Arquivos |
|---------|-----------|----------|
| **Asaas** | Processamento de pagamentos (PIX, Boleto, Cartão) | `/app/api/asaas/*` |

**Métodos de Pagamento:**
- **PIX**: Geração de QR Code via API Asaas
- **Boleto**: Retorna PDF do boleto bancário
- **Cartão de Crédito**: Tokenização e processamento imediato

### 3.2 Serviços de IA/LLM

| Serviço | Propósito | Arquivos |
|---------|-----------|----------|
| **OpenRouter** | Gateway para LLMs (GPT-4o-mini) | `/app/api/chat/route.ts` |
| **OpenAI Embeddings** | Vetorização de texto para RAG | `/lib/services/vector-search.ts` |
| **pgvector** | Armazenamento de embeddings no PostgreSQL | `/lib/db/schema.ts` |

### 3.3 Analytics e Tracking

| Serviço | Propósito | Implementação |
|---------|-----------|---------------|
| **Facebook Pixel** | Conversões e remarketing | `/app/layout.tsx:152-166` |
| **Microsoft Clarity** | Gravação de sessões | `/app/layout.tsx:135-145` |
| **Vercel Analytics** | Performance e uso | Package automático |

### 3.4 Banco de Dados

| Serviço | Propósito | Arquivos |
|---------|-----------|----------|
| **Neon PostgreSQL** | Banco serverless | `/lib/db/index.ts` |
| **Drizzle ORM** | Query builder type-safe | `/lib/db/schema.ts` |

---

## 4. Rotas de Backend (API)

### 4.1 Autenticação

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/auth/login` | Login admin (email/password) | `/app/api/auth/login/route.ts` |
| POST | `/api/auth/logout` | Invalidar sessão | `/app/api/auth/logout/route.ts` |

### 4.2 Pedidos e Pagamentos

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/orders` | Criar pedido com pagamento | `/app/api/orders/route.ts` |
| GET/POST | `/api/admin/orders` | Gerenciar pedidos (admin) | `/app/api/admin/orders/route.ts` |
| GET | `/api/admin/orders/[id]` | Detalhes do pedido | `/app/api/admin/orders/[id]/route.ts` |

### 4.3 Integração Asaas

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/asaas/create-payment` | Criar pagamento no Asaas | `/app/api/asaas/create-payment/route.ts` |
| POST | `/api/asaas/create-customer` | Registrar cliente | `/app/api/asaas/create-customer/route.ts` |
| POST | `/api/asaas/create-subscription` | Criar assinatura | `/app/api/asaas/create-subscription/route.ts` |
| GET | `/api/asaas/pix-key` | Obter chave PIX ativa | `/app/api/asaas/pix-key/route.ts` |

### 4.4 Leads e Newsletter

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/leads` | Capturar lead (newsletter/checkout) | `/app/api/leads/route.ts` |
| GET | `/api/leads` | Listar leads (paginado) | `/app/api/leads/route.ts` |
| GET/PUT/DELETE | `/api/admin/leads/[id]` | Gerenciar lead | `/app/api/admin/leads/[id]/route.ts` |
| POST | `/api/admin/leads/export` | Exportar CSV | `/app/api/admin/leads/export/route.ts` |

### 4.5 Cupons

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/coupons/validate` | Validar cupom | `/app/api/coupons/validate/route.ts` |
| GET/POST | `/api/admin/coupons` | Gerenciar cupons | `/app/api/admin/coupons/route.ts` |
| GET/PUT/DELETE | `/api/admin/coupons/[id]` | Editar cupom | `/app/api/admin/coupons/[id]/route.ts` |

### 4.6 Chat/IA

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/chat` | Stream de respostas com RAG | `/app/api/chat/route.ts` |

### 4.7 Webhooks

| Método | Rota | Propósito | Arquivo |
|--------|------|-----------|---------|
| POST | `/api/webhooks/asaas` | Status de pagamento Asaas | `/app/api/webhooks/asaas/route.ts` |

**Eventos processados:**
- `PAYMENT_RECEIVED` - Pagamento recebido
- `PAYMENT_CONFIRMED` - Pagamento confirmado
- `PAYMENT_OVERDUE` - Pagamento atrasado
- `PAYMENT_REFUNDED` - Pagamento estornado

### 4.8 Admin Dashboard

| Método | Rota | Propósito |
|--------|------|-----------|
| GET | `/api/admin/dashboard` | Métricas e analytics |
| POST | `/api/admin/commissions/process-existing` | Calcular comissões |
| GET | `/api/admin/commissions/report` | Relatório de comissões |
| GET | `/api/admin/inventory` | Gestão de estoque |
| GET | `/api/admin/sales/by-entity` | Vendas por representante |
| GET/POST | `/api/admin/payouts` | Gestão de pagamentos |
| GET | `/api/admin/prescribers` | Gestão de prescritores |
| GET | `/api/admin/representatives` | Gestão de representantes |

---

## 5. Hooks Customizados

### 5.1 `useCheckoutSession`
**Arquivo:** `/hooks/use-checkout-session.ts` (165 linhas)

**Propósito:** Gerenciar timeout de sessão no checkout

```typescript
const { showWarning, minutesRemaining, resetTimer, dismissWarning } = useCheckoutSession({
  onSessionExpired: () => router.push('/'),
  isActive: isCheckoutOpen
});
```

**Comportamento:**
- Timeout de 30 minutos
- Aviso aos 25 minutos (5 min antes)
- Monitora atividade do usuário (mouse, teclado, touch, scroll)
- Auto-reset em atividade

**Usado em:** Modal de checkout

### 5.2 `useStorageSync`
**Arquivo:** `/hooks/use-storage-sync.ts` (101 linhas)

**Propósito:** Sincronizar estado do carrinho entre abas do navegador

```typescript
useStorageSync();  // Detecta mudanças no localStorage de outras abas
useVisibilitySync({ onVisible: () => refetchData() });  // Refresh ao voltar à aba
```

**Implementação:** Usa evento `storage` para comunicação cross-tab

**Usado em:** `cart-store.ts`

### 5.3 `useInView`
**Arquivo:** `/hooks/use-in-view.ts` (69 linhas)

**Propósito:** Detectar quando elemento fica visível (Intersection Observer)

```typescript
const ref = useRef(null);
const isVisible = useInView(ref, { threshold: 0.2, triggerOnce: true });
```

**Usado em:**
- `/components/ui/testimonials-with-marquee.tsx` - Animações de entrada

### 5.4 `useReducedMotion`
**Arquivo:** `/hooks/use-reduced-motion.ts` (50 linhas)

**Propósito:** Respeitar preferências de acessibilidade do usuário

```typescript
const prefersReducedMotion = useReducedMotion();
// Desabilita animações se true
```

---

## 6. Integração com LLM

### 6.1 Arquitetura

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Frontend      │────▶│  /api/chat       │────▶│   OpenRouter    │
│   (Chat UI)     │     │  (Route Handler) │     │   (GPT-4o-mini) │
└─────────────────┘     └────────┬─────────┘     └─────────────────┘
                                 │
                                 ▼
                        ┌──────────────────┐
                        │   PostgreSQL     │
                        │   (pgvector)     │
                        │   RAG Search     │
                        └──────────────────┘
```

### 6.2 Fluxo de Execução

**Arquivo principal:** `/app/api/chat/route.ts`

```typescript
// 1. Configuração do cliente OpenAI via OpenRouter
const openai = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY,
  defaultHeaders: {
    "HTTP-Referer": process.env.NEXT_PUBLIC_SITE_URL,
    "X-Title": "Duo Natural Chat",
  },
});

// 2. Busca RAG - encontra chunks relevantes
const relevantChunks = await searchSimilarChunks(lastUserMessage, 7);
const ragContext = formatContextForPrompt(relevantChunks);

// 3. Carrega system prompt e injeta contexto RAG
const enhancedSystemPrompt = `${promptContent}\n\n${ragContext}`;

// 4. Chama LLM com streaming
const completion = await openai.chat.completions.create({
  model: process.env.CHAT_SALES_LLM_MODEL || "openai/gpt-4o-mini",
  messages: [{ role: "system", content: enhancedSystemPrompt }, ...messages],
  stream: true,
  temperature: 0.7,
});
```

### 6.3 Sistema RAG (Retrieval-Augmented Generation)

**Arquivo:** `/lib/services/vector-search.ts`

**Funções principais:**

| Função | Propósito |
|--------|-----------|
| `searchSimilarChunks(query, limit)` | Busca chunks similares via distância de cosseno |
| `formatContextForPrompt(chunks)` | Formata chunks para injeção no prompt |

**Processo:**
1. Gera embedding da mensagem do usuário via OpenRouter
2. Busca no PostgreSQL usando operador `<=>` (pgvector)
3. Retorna 7 chunks mais similares com % de similaridade
4. Injeta no system prompt como contexto

### 6.4 System Prompt

**Arquivo:** `/llm/prompts/system-prompt-sales.md` (358 linhas)

**Identidade do Agente:**
- Nome: Consultor DUO
- Papel: Consultor de vendas de suplementos naturais
- Tom: Empático, consultivo, sofisticado

**Diretrizes principais:**
- Dor primeiro, solução depois
- Vender transformação, não produto
- Abordagem consultiva (convidar, não empurrar)
- Máximo 2 botões de ação por conversa
- Sempre recomendar Kit Completo quando possível

### 6.5 Base de Conhecimento

**Pasta:** `/llm/knowledge/`

| Arquivo | Conteúdo |
|---------|----------|
| `knowledge-sales.md` | Táticas de vendas e objeções |
| `knowledge-ultimate-sales-guide.md` | Framework completo de vendas |

---

## 7. Variáveis de Ambiente

### 7.1 Variáveis Obrigatórias (Server-side)

| Variável | Propósito | Exemplo |
|----------|-----------|---------|
| `DATABASE_URL` | Conexão PostgreSQL (Neon) | `postgres://user:pass@host/db?sslmode=require` |
| `AUTH_SECRET` | Chave de assinatura JWT | String aleatória gerada |
| `OPENROUTER_API_KEY` | API key para LLM e embeddings | `sk-or-...` |
| `ASAAS_API_KEY` | API key do processador de pagamentos | `aac_...` |

### 7.2 Variáveis Opcionais (Server-side)

| Variável | Propósito | Default |
|----------|-----------|---------|
| `ASAAS_ENVIRONMENT` | Ambiente Asaas | `production` |
| `ASAAS_API_URL` | URL base da API Asaas | `https://api.asaas.com/v3` |
| `SESSION_DURATION` | Duração da sessão JWT (ms) | `604800000` (7 dias) |
| `CHAT_SALES_LLM_MODEL` | Modelo LLM para chat | `openai/gpt-4o-mini` |
| `NODE_ENV` | Ambiente de execução | `development` |

### 7.3 Variáveis Públicas (NEXT_PUBLIC_)

| Variável | Propósito | Default |
|----------|-----------|---------|
| `NEXT_PUBLIC_SITE_URL` | URL canônica do site | `https://duo-natural.com` |
| `NEXT_PUBLIC_PRICE_DUO_DIA` | Preço DUO DIA | `179.99` |
| `NEXT_PUBLIC_PRICE_DUO_NOITE` | Preço DUO NOITE | `179.99` |
| `NEXT_PUBLIC_PRICE_DUO_ENERGY` | Preço DUO ENERGY | `249.99` |
| `NEXT_PUBLIC_PRICE_DUO_COMPLETO` | Preço Kit Completo | `524.99` |
| `NEXT_PUBLIC_CLARITY_ID` | ID Microsoft Clarity | - |
| `NEXT_PUBLIC_FB_PIXEL_ID` | ID Facebook Pixel | - |
| `NEXT_PUBLIC_WHATSAPP_DISCOUNT_CODE` | Cupom do WhatsApp | `WHATSAPP05` |
| `NEXT_PUBLIC_ELEVENLABS_AGENT_ID` | ID agente de voz | - |

### 7.4 Seeds do Banco (Desenvolvimento)

| Variável | Propósito | Default |
|----------|-----------|---------|
| `ADMIN_EMAIL` | Email do admin inicial | `admin@duo.com` |
| `ADMIN_PASSWORD` | Senha do admin inicial | `Admin123!@#` |
| `ADMIN_NAME` | Nome do admin inicial | `Administrador DUO` |

---

## 8. Gestão de Dados (Frontend ↔ Backend)

### 8.1 State Management (Zustand)

**Arquivo:** `/lib/stores/cart-store.ts` (514 linhas)

**Estrutura do Estado:**

```typescript
interface CartState {
  // Itens do carrinho
  items: CartItem[];              // [{product, quantity}, ...]
  coupon: Coupon | null;          // {code, discountType, discount, isRecurring}
  isOpen: boolean;                // Sidebar aberto/fechado

  // Dados do cliente
  customer: CustomerFormData | null;
  whatsapp: string | null;
  leadId: string | null;          // UUID do /api/leads

  // Estado do pagamento
  payment: PaymentState;          // {loading, billingType, customerId, orderId, ...}
}
```

**Cálculos:**

| Método | Propósito |
|--------|-----------|
| `getSubtotal()` | Soma de todos os itens |
| `getDiscount()` | Aplica lógica do cupom (% ou fixo) |
| `getShipping()` | Frete fixo R$ 25,00 |
| `getTotal()` | Subtotal - desconto + frete |

**Persistência:**
- Armazenado em `localStorage` como `duo-cart-storage`
- Filtra dados sensíveis (QR codes, erros)
- Sincroniza entre abas via `useStorageSync`

### 8.2 Fluxo Completo de Checkout

```
┌─────────────────────────────────────────────────────────────────────┐
│                          FLUXO DE CHECKOUT                          │
└─────────────────────────────────────────────────────────────────────┘

1. ADICIONAR AO CARRINHO
   User → "Adicionar" → useCartStore.addItem()
                              ↓
                        Zustand State
                              ↓
                        localStorage

2. APLICAR CUPOM
   User → Digita código → POST /api/coupons/validate
                              ↓
                        Valida no DB
                              ↓
                        useCartStore.applyCoupon()

3. CAPTURA DE LEAD
   User → Preenche form → POST /api/leads
                              ↓
                        Cria registro Lead
                              ↓
                        useCartStore.setLeadId()

4. CRIAR PEDIDO + PAGAMENTO
   User → Seleciona método → POST /api/orders
                                  │
                                  ├─► Recalcula preço (server-side)
                                  ├─► Valida cupom
                                  ├─► Cria cliente Asaas
                                  ├─► Cria pagamento Asaas
                                  │     ├─ PIX: QR Code
                                  │     ├─ Boleto: PDF URL
                                  │     └─ Cartão: Processa
                                  ├─► Insere Order no DB
                                  └─► Insere Payment no DB

                                  ↓
                        useCartStore.setPaymentData()

5. CONFIRMAÇÃO (WEBHOOK)
   Asaas → POST /api/webhooks/asaas
                    │
                    ├─► Atualiza Order.status → 'PAID'
                    ├─► Atualiza Payment.status
                    ├─► Lead.convertedToSale = true
                    └─► Calcula comissões

6. FINALIZAÇÃO
   User → Ver confirmação → useCartStore.finalizeCheckout()
                                  ↓
                            Limpa carrinho
```

### 8.3 Fluxo do Chat com IA

```
┌─────────────────────────────────────────────────────────────────────┐
│                          FLUXO DO CHAT                              │
└─────────────────────────────────────────────────────────────────────┘

User digita mensagem
        ↓
Frontend armazena: [{role: 'user', content: '...'}, ...]
        ↓
POST /api/chat { messages }
        ↓
┌───────────────────────────────────────┐
│           BACKEND                     │
│                                       │
│  1. Extrai última mensagem           │
│  2. Gera embedding (OpenRouter)      │
│  3. Busca chunks similares (pgvector)│
│  4. Carrega system prompt            │
│  5. Injeta contexto RAG              │
│  6. Chama LLM com streaming          │
└───────────────────────────────────────┘
        ↓
Stream response (text/event-stream)
        ↓
Frontend exibe caractere por caractere
        ↓
Armazena: [{...prev}, {role: 'assistant', content: '...'}]
```

### 8.4 Relacionamentos do Banco de Dados

```
users (1) ──────┬──► (N) sessions
                └──► (N) orders (como admin)

orders (1) ─────┬──► (1) payments
                ├──► (1) leads
                ├──► (1) coupons
                └──► (N) order_items

coupons (1) ────┬──► (N) orders
                ├──► (1) prescribers
                └──► (1) representatives

leads (1) ──────┬──► (N) orders
                └──► (1) coupons

prescribers (1) ┬──► (1) representatives
                ├──► (N) coupons
                └──► (N) commissions

representatives (1) ┬──► (N) prescribers
                    └──► (N) commissions

commissions (1) ┬──► (1) orders
                ├──► (1) prescribers
                └──► (1) representatives

knowledge_chunks (N) → vector index (RAG)
```

---

## 9. Segurança

### 9.1 Medidas Implementadas

| Área | Implementação |
|------|---------------|
| **Preços** | Recalculados server-side (nunca confia no frontend) |
| **Sessões JWT** | Cookies httpOnly, Secure, SameSite=Strict |
| **Cartão de Crédito** | Tokenizado, não armazenado localmente |
| **localStorage** | Dados sensíveis filtrados antes de persistir |
| **Validação** | Schemas Zod em todos os inputs |
| **Admin APIs** | Protegidas por verificação de sessão JWT |
| **Webhooks** | Eventos de pagamento logados para auditoria |

### 9.2 Autenticação Admin

**Arquivo:** `/lib/auth/session.ts`

- Usa `AUTH_SECRET` para assinar JWT com HMAC-SHA256
- Cookies httpOnly com expiração de 7 dias
- Verificação de sessão em todas as rotas `/api/admin/*`

---

## Referências de Arquivos

| Descrição | Caminho |
|-----------|---------|
| Schema do banco | `/lib/db/schema.ts` |
| API de Chat | `/app/api/chat/route.ts` |
| Store do carrinho | `/lib/stores/cart-store.ts` |
| System prompt | `/llm/prompts/system-prompt-sales.md` |
| Busca vetorial | `/lib/services/vector-search.ts` |
| API de pedidos | `/app/api/orders/route.ts` |
| Webhook Asaas | `/app/api/webhooks/asaas/route.ts` |
| Sessão/Auth | `/lib/auth/session.ts` |
