# iSeek — Marketplace de Serviços

> **Status:** ⚪ Encerrado em 2026 por falta de investimento. O texto abaixo documenta o sistema como ele operava.
> **Meu papel:** Full ownership técnico (arquitetura, desenvolvimento, infraestrutura e deploy)

---

## Visão geral do produto

O iSeek é um **marketplace de serviços** que conecta clientes a prestadores de serviço — pense em encanador, eletricista, diarista, técnico, profissional autônomo ou pequena empresa. O cliente busca, compara, conversa, agenda ou pede orçamento; o prestador gerencia agenda, equipe, portfólio, cobranças e a própria assinatura.

O produto resolve três dores distintas para três públicos:

- **Cliente** — encontrar um prestador confiável perto de si, agendar com data/hora ou pedir orçamento, e pagar de forma segura.
- **Prestador** — ter uma operação completa (agenda, serviços, equipe, financeiro, reviews) sem precisar montar a própria infraestrutura.
- **Operação/Admin** — administrar prestadores, moderar conteúdo, controlar billing e atender compliance (LGPD) a partir de um painel central.

Por ser um marketplace transacional real, o sistema precisa lidar com dinheiro de verdade, dados pessoais sensíveis (CPF/CNPJ/RG) e a confiança de quem paga e de quem presta — o que elevou bastante a régua de arquitetura, segurança e consistência.

[SCREENSHOT: home do app cliente com busca de prestadores]
[SCREENSHOT: dashboard do prestador mostrando agenda e financeiro]

---

## Meu papel no projeto

O iSeek tem um sócio, mas a divisão é clara: **ele atua exclusivamente na parte comercial e de negócios**. **Toda a engenharia é responsabilidade minha, integral e individual** — concepção da arquitetura, modelagem de dados, backend, os quatro frontends, a camada de infraestrutura no VPS, o pipeline de deploy e a configuração de borda na Cloudflare.

Na prática, isso significa que decisões que normalmente seriam distribuídas entre times (DBA, backend, frontend, DevOps, segurança) passaram todas por mim. Foi o projeto onde mais exercitei a disciplina de **pensar a estrutura antes de escrever código** — algo que carrego da formação em Arquitetura e Urbanismo e que aprofundo agora na Engenharia de Software.

---

## Stack técnica e por que essas escolhas

| Camada | Tecnologia | Por que |
|---|---|---|
| Backend | **NestJS 11 + TypeScript** | Arquitetura modular opinativa (modules, providers, DI) que impõe organização desde cedo — essencial num sistema que cresceria para ~25 módulos de domínio. |
| Banco | **PostgreSQL 15** (schema dedicado `iseek`) | Domínio fortemente relacional e transacional (dinheiro, agendamentos, lifecycle). Tipos `ENUM`, constraints e extensões (`citext`, `pgcrypto`, `uuid-ossp`) fazem o banco trabalhar a meu favor. |
| ORM | **TypeORM** com `synchronize: false` | Entidades tipadas, mas **migrations 100% manuais em SQL** — eu controlo cada mudança estrutural, nada de auto-sync em produção. |
| Frontends | **Next.js 16 (App Router) + React 19** | SSR/streaming, roteamento por arquivo e bom encaixe com o deploy serverless na Cloudflare. |
| Auth | **JWT + Passport, cookies HttpOnly** | Sem token no `localStorage` nem `Authorization: Bearer` — superfície de ataque menor contra XSS. |
| Storage | **Cloudflare R2** (S3-compatible via AWS SDK) | Custo de egress zero e integração natural com o restante da stack Cloudflare. |
| Pagamentos | **Asaas** | Gateway de pagamentos via adapter REST; cobrança Pix e assinatura recorrente, com payout de colaborador via transferência Pix; webhooks validados pelo header `asaas-access-token`. |
| Moderação | **Google Gemini** | Moderação automática de imagens públicas, com cache por checksum para não reprocessar a mesma imagem. |
| Infra backend | **Docker + nginx + Cloudflare Tunnel** num VPS Linux | Controle total do ambiente, isolamento por container e exposição sem abrir IP público. |
| Infra frontend | **Cloudflare Workers/OpenNext** | Os 4 frontends rodam na borda, perto do usuário, com deploy independente. |

A decisão estrutural mais relevante foi separar **backend (VPS, stateful, fonte de verdade)** de **frontends (borda, stateless, descartáveis)**. Isso me dá um backend robusto e controlável, e frontends baratos, rápidos e fáceis de redeployar.

---

## Arquitetura do sistema

O iSeek é organizado como um **monorepo de coordenação** onde cada aplicação é um submódulo Git independente, com seu próprio ciclo de deploy:

- **4 frontends Next.js** (cliente, prestador, admin, landing) → Cloudflare Workers
- **1 backend NestJS** → container Docker no VPS, exposto via Cloudflare Tunnel
- **1 PostgreSQL** → container no VPS, nunca exposto publicamente
- **Serviços externos** → Asaas, R2, Gemini, SMTP

O backend é a **única fonte de verdade**: regras de domínio, contratos de API, preços de planos e estados financeiros vivem nele. Os frontends nunca hardcodam regra de negócio — eles consultam o backend até para saber o preço atual de um plano.

```mermaid
graph TB
    subgraph Borda["☁️ Cloudflare (borda)"]
        Landing["Landing<br/>Next.js"]
        Client["App Cliente<br/>Next.js"]
        Provider["App Prestador<br/>Next.js"]
        Admin["Painel Admin<br/>Next.js"]
        WAF["WAF / Bot Fight Mode<br/>Geo-rules + Rate limit"]
    end

    subgraph VPS["🖥️ VPS Linux (Docker)"]
        Tunnel["cloudflared<br/>(Tunnel)"]
        Nginx["nginx<br/>(iseek-proxy)"]
        API["iseek-api<br/>NestJS · prod + staging"]
        DB[("PostgreSQL 15<br/>schema iseek")]
    end

    subgraph Ext["🔌 Serviços externos"]
        Pay["Asaas"]
        R2["Cloudflare R2"]
        Gemini["Google Gemini"]
        SMTP["SMTP"]
    end

    Landing & Client & Provider & Admin --> WAF
    WAF -->|api.iseekapp.com.br| Tunnel
    Tunnel --> Nginx --> API
    API --> DB
    API --> Pay
    API --> R2
    API --> Gemini
    API --> SMTP
    Pay -.webhook.-> Tunnel
```

> 📐 Diagramas detalhados (topologia de deploy, billing dual-track, modelo de auth multi-escopo, idempotência de comissões) estão em **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

[SCREENSHOT: painel admin de prestadores com aba financeira]

---

## Módulos e features principais

O backend está dividido em ~25 módulos de domínio. Os mais relevantes:

- **Autenticação multi-escopo** — uma única tabela central de contas (`auth_accounts`) com um `app_scope` (CLIENT / PROVIDER / ADMIN). Três domínios de usuário, um modelo de identidade coeso, sem duplicar lógica de auth.
- **Agendamentos (bookings)** — o coração transacional. Um booking percorre um lifecycle rico (rascunho → confirmado → em andamento → concluído), com eventos auditáveis, extensões de tempo e reagendamento.
- **Orçamentos (quotes)** — fluxo paralelo ao de agendamento, para serviços que precisam de visita técnica ou preço sob consulta. Tem um lifecycle próprio com mais de 20 estados.
- **Disponibilidade** — janelas de atendimento do prestador, bloqueios de agenda e cálculo de slots livres por data.
- **Billing do prestador** — dois trilhos financeiros independentes (comissão por serviço + assinatura PRO). Detalhado abaixo e no ARCHITECTURE.
- **Files + moderação** — upload via presigned URL para o R2, com moderação automática de imagens públicas pela Gemini.
- **Chat** — conversas cliente↔prestador, com anexos.
- **Notificações multicanal** — in-app, push (Web Push/VAPID), e-mail.
- **Admin + compliance** — RBAC com MFA, impersonation auditada, allowlist de IP, audit logs e fluxo de LGPD (consentimentos e data subject requests).

[SCREENSHOT: fluxo de novo agendamento (wizard por etapas)]

---

## Desafios técnicos enfrentados

### 1. Billing financeiro com dois trilhos que não podem se misturar

O prestador é cobrado de **duas formas diferentes ao mesmo tempo**: uma **comissão por serviço concluído** (taxa acumulada por booking) e uma **mensalidade de assinatura PRO** (recorrente, via cartão). São naturezas financeiras distintas — uma é variável e pós-paga, a outra é fixa e recorrente — e tratá-las juntas levaria a erros de cobrança.

**Solução:** modelei dois pipelines separados desde o banco. A comissão é registrada em eventos de acumulação (`fee_accumulation_events`) que somam para uma fatura mensal; a assinatura vive em seu próprio ciclo via assinatura recorrente do Asaas. Regras de atraso (multa no primeiro dia, juros diários, bloqueio só após um período de inadimplência) e prorrogação de vencimento em fins de semana foram codificadas explicitamente. Detalhe completo no ARCHITECTURE.

### 2. Comissão cobrada duas vezes — o problema da idempotência

Webhooks e jobs de billing podem disparar mais de uma vez (retry, race condition). Sem proteção, o mesmo booking concluído poderia entrar duas vezes na fatura — **cobrar o prestador a mais é um bug de confiança, não só técnico**.

**Solução:** cada acumulação de comissão grava um evento idempotente que registra qual booking já foi contabilizado em qual fatura. Se o mesmo evento tentar ser processado de novo, ele é ignorado. A fatura nunca recalcula o mês inteiro pelo plano atual — ela soma snapshots imutáveis do momento de cada serviço.

### 3. Moderação de imagens sem queimar custo de IA

Toda imagem pública precisa ser moderada, mas chamar a Gemini para cada upload — inclusive re-uploads da mesma imagem — é caro e lento.

**Solução:** cada arquivo tem um checksum. Antes de chamar a IA, o sistema procura uma decisão de moderação prévia para aquele mesmo checksum. Se existe, **reaproveita**; só imagem realmente nova vai para a Gemini. Um índice parcial no banco acelera essa busca.

### 4. O proxy que respondia o ambiente errado

Um bug de infraestrutura difícil: depois de recriar os containers `production`/`staging`, o nginx às vezes continuava resolvendo os nomes Docker antigos via DNS interno — e `api.iseekapp.com.br` respondia com o backend de staging (e vice-versa), mesmo com tudo "aparentemente correto".

**Solução:** identifiquei que era cache de resolução DNS do Docker no nginx. A correção foi incluir `docker restart iseek-proxy` ao fim de cada deploy, com validação via `curl` resolvendo o host diretamente. Documentei o sintoma e o procedimento para não cair na mesma armadilha depois.

### 5. Ferramenta própria de deploy (VPSControlCenter)

Como cuido sozinho da infraestrutura, fazer deploy por SSH manual era repetitivo e propenso a erro. Construí uma **ferramenta auxiliar própria** — o VPSControlCenter — um app local em **Python/FastAPI** com GUI web que administra o VPS por SSH: dashboard de saúde (CPU/RAM/disco), deploy de 1 clique (`git pull` + `docker compose up --build`), logs em tempo real e histórico de jobs com re-run. Chave SSH e secrets ficam criptografados localmente, com allowlist de comandos. Empacotei com PyInstaller num `.exe` para Windows.

> É um detalhe que gosto de destacar: **a dor de operar sozinho virou uma ferramenta de engenharia**, não um workaround manual.

---

## Como minha formação influenciou decisões

Minha trajetória é incomum: técnico em Informática na base, depois **Arquitetura e Urbanismo** (CAU ativo) com pós em **Gestão de Projetos**, e agora **Engenharia de Software** (6º período). Isso aparece em decisões concretas do iSeek:

- **Pensar a estrutura antes de erguer.** Em arquitetura, você não levanta parede sem projeto. Apliquei o mesmo no iSeek: a modelagem de dados (entidades, enums, lifecycle de booking e quote) veio antes do código. O resultado é um schema que aguentou ~57 migrations sem precisar ser refeito do zero.
- **Separação de responsabilidades como princípio de planta.** A divisão backend-fonte-de-verdade / frontends-descartáveis, e a segregação dos trilhos de billing, são decisões de "zoneamento" — cada coisa no seu lugar, com fronteiras explícitas.
- **Gestão de projeto na prática.** A documentação canônica do projeto (regra de operação, estado consolidado, backlog) é fruto direto da pós em Gestão de Projetos — trato um projeto solo com o rigor de processo de um time.
- **Migrations manuais e auditáveis.** A recusa em automatizar migrations cegamente vem de uma mentalidade de obra: mudança estrutural é deliberada, versionada e reversível (toda migration tem `UP` e `DOWN`), nunca um "auto-sync" que você não controla.

---

## Status atual

⚪ **Encerrado em 2026 por falta de investimento.** Enquanto operou, o backend rodava em VPS com ambientes de produção e staging separados e os quatro frontends eram publicados na Cloudflare. O sistema foi preparado para pagamentos via Asaas, armazenamento criptografado de documentos sensíveis e regras de LGPD.

---

## Links de navegação

- 📐 [ARCHITECTURE.md](./ARCHITECTURE.md) — diagramas detalhados de deploy, billing, auth e idempotência
