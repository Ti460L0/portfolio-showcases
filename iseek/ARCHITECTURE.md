# iSeek — Arquitetura Detalhada

> **Projeto encerrado em 2026 por falta de investimento.** O texto abaixo documenta o sistema como ele operava.

> Documento técnico de apoio ao [README.md](./README.md). Foco em quatro pontos que considero os mais interessantes do sistema: **topologia de deploy híbrida**, **billing de dois trilhos**, **autenticação multi-escopo** e **idempotência financeira**.

---

## 1. Topologia de deploy híbrida (borda + VPS)

A decisão arquitetural central do iSeek é **separar o que é stateful e sensível (backend + banco) do que é stateless e descartável (frontends)**.

- Os **frontends** vivem na **borda da Cloudflare** (Workers/OpenNext): rápidos, próximos do usuário, com deploy independente e barato.
- O **backend** e o **banco** vivem num **VPS Linux com Docker**: ambiente controlado, isolado por container, com o PostgreSQL **nunca exposto publicamente**.
- A ponte entre os dois é um **Cloudflare Tunnel** (`cloudflared`), que expõe a API **sem abrir nenhuma porta pública de entrada** no VPS além de 80/443.

### Topologia de containers no VPS

```mermaid
graph TB
    Internet(("🌐 Internet"))

    subgraph CF["☁️ Cloudflare"]
        Edge["Workers (4 frontends)<br/>+ WAF + Rate limit"]
        TunnelEdge["Tunnel edge"]
    end

    subgraph Host["🖥️ VPS Linux — Docker network interna"]
        CFD["cloudflared"]
        Proxy["iseek-proxy<br/>(nginx)"]
        Prod["iseek-api-production<br/>NestJS"]
        Stg["iseek-api-staging<br/>NestJS"]
        PG[("Cod4ti-db<br/>PostgreSQL 15<br/>:5433 só localhost")]
    end

    Internet --> Edge
    Internet --> TunnelEdge
    TunnelEdge -. túnel seguro .-> CFD
    CFD --> Proxy
    Proxy -->|api.iseekapp.com.br| Prod
    Proxy -->|api-staging.iseekapp.com.br| Stg
    Prod --> PG
    Stg --> PG
```

### Fluxo de deploy

Dois trilhos de deploy independentes:

```mermaid
flowchart LR
    subgraph Front["Frontends (Cloudflare)"]
        F1["git push"] --> F2["npm run cf:build<br/>(OpenNext)"] --> F3["wrangler deploy"] --> F4["🟢 borda atualizada"]
    end

    subgraph Back["Backend (VPS)"]
        B1["deploy-prod / deploy-staging"] --> B2["git pull"]
        B2 --> B3["docker compose up<br/>--build --force-recreate"]
        B3 --> B4["restart container"]
        B4 --> B5["⚠️ docker restart iseek-proxy<br/>(evita DNS stale)"]
        B5 --> B6["curl /health<br/>(valida prod ≠ staging)"]
    end
```

> **O passo `B5` existe por causa de um bug real:** após recriar os containers, o nginx mantinha resolução DNS Docker antiga e passava a responder o ambiente invertido (produção respondendo como staging). Reiniciar o proxy força a re-resolução. A ferramenta **VPSControlCenter** (Python/FastAPI) automatiza todo esse fluxo de 1 clique com logs em tempo real.

---

## 2. Billing de dois trilhos

O prestador é cobrado por **duas naturezas financeiras distintas e simultâneas**. Misturá-las seria a causa mais óbvia de bug de cobrança, então elas são modeladas como pipelines separados desde o banco.

```mermaid
flowchart TB
    subgraph Trilho1["💸 Trilho 1 — Comissão por serviço (pós-pago, variável)"]
        Booking["Booking concluído"] --> Snap["Snapshot imutável:<br/>valor base · % comissão · plano · competência"]
        Snap --> Acc["fee_accumulation_events<br/>(evento idempotente)"]
        Acc --> Invoice["provider_fee_invoices<br/>fatura mensal"]
        Invoice --> PixBoleto["Pagamento via Pix ou Boleto"]
    end

    subgraph Trilho2["🔁 Trilho 2 — Assinatura PRO (recorrente, fixo)"]
        Sub["Adesão ao PRO"] --> Pre["Assinatura recorrente<br/>(Asaas)"]
        Pre --> Auth["status: authorized"]
        Auth -->|webhook| Active["status: active<br/>+ current_period_end"]
    end
```

### Regras de domínio codificadas

| Regra | Descrição |
|---|---|
| Comissão por serviço | percentual sobre o valor do booking, menor no plano PRO que no Free |
| Mensalidade PRO | valor fixo mensal, com preço promocional de adesão por tempo limitado |
| Trial PRO | período inicial em stand-by antes do primeiro débito |
| Ciclo da fatura de comissão | emissão, vencimento e suspensão em dias fixos do mês |
| Atraso | multa no primeiro dia + juros diários |
| Bloqueio de conta | apenas após um período de inadimplência |
| Vencimento em fim de semana | prorroga para o próximo dia útil |

> **Decisão importante:** os preços e percentuais são **configuração no backend** (não hardcode nos frontends). Os 4 frontends consultam o backend para saber o preço atual de um plano — uma única fonte de verdade, alterável sem redeploy de frontend.

A fatura **nunca recalcula o mês inteiro pelo plano atual** — ela soma snapshots imutáveis tirados no momento de cada serviço concluído. Se o prestador trocou de plano no meio do mês, cada serviço é cobrado pela regra vigente quando aconteceu.

---

## 3. Autenticação multi-escopo

Em vez de três sistemas de login separados (um por tipo de usuário), o iSeek usa **uma tabela central de contas** com um discriminador de escopo. Isso evita duplicar lógica de auth e mantém um modelo de identidade coeso.

```mermaid
graph TB
    AA["auth_accounts<br/>(id · email · password_hash · app_scope)"]

    AA -->|app_scope = CLIENT| CP["client_profiles"]
    AA -->|app_scope = PROVIDER| OM["org_members → provider_organizations"]
    AA -->|app_scope = ADMIN| AdminA["admin_accounts<br/>(MFA · roles · permissions)"]

    AA --> PII["account_pii<br/>(nome · telefone · nascimento)"]
    AA --> Sessions["auth_sessions<br/>(refresh token hasheado)"]
```

### Características de segurança

- **Cookies HttpOnly** — sem token no `localStorage`, sem `Authorization: Bearer`. Reduz a superfície de XSS.
- **Refresh singleton** — quando várias requisições recebem `401` ao mesmo tempo, apenas **um** refresh dispara; as demais aguardam o mesmo resultado. Evita tempestade de refresh e race conditions.
- **PII segregada** — dados pessoais ficam em tabela separada (`account_pii`), e documentos (CPF/CNPJ/RG) são guardados com hash + criptografia.
- **RBAC + MFA no admin** — roles e permissions granulares, MFA (TOTP ou OTP por e-mail), impersonation auditada e allowlist de IP.
- **Borda Cloudflare** — o painel administrativo (subdomínio restrito) é bloqueado fora do Brasil; rate limit nos endpoints de autenticação.

### Fluxo de refresh

```mermaid
sequenceDiagram
    participant F as Frontend
    participant API as iseek-api
    F->>API: GET /recurso (cookie expirado)
    API-->>F: 401
    Note over F: 1º 401 dispara refresh<br/>demais aguardam (singleton)
    F->>API: POST /auth/refresh (refresh cookie)
    API-->>F: novos cookies HttpOnly
    F->>API: retry GET /recurso
    API-->>F: 200 ✅
```

---

## 4. Idempotência financeira

O ponto onde "quase certo" não basta. Webhooks do Asaas — recebidos via um adapter REST e validados pelo header `asaas-access-token` — e jobs agendados de billing **podem disparar mais de uma vez** — por retry de rede, reentrega de webhook ou race condition. Sem proteção, o mesmo booking entraria duas vezes na fatura.

```mermaid
flowchart TB
    Trigger["Booking concluído<br/>(pode disparar N vezes)"] --> Check{"Existe evento de<br/>acumulação para<br/>este booking+fatura?"}
    Check -->|sim| Skip["⏭️ Ignora<br/>(idempotente)"]
    Check -->|não| Write["Grava fee_accumulation_event<br/>+ soma na fatura"]
    Write --> Done["✅ Contabilizado uma única vez"]
```

A mesma filosofia defensiva aparece na **reconciliação de pagamentos**: quando um pagamento antes aprovado vira `refunded` / `charged_back` / `rejected` / `cancelled`, o webhook reverte o estado financeiro correspondente de forma controlada, em vez de assumir cegamente que "pago é pago".

> Esse cuidado com consistência financeira é, na minha visão, o que separa um protótipo de marketplace de um sistema que pode tocar dinheiro real de terceiros.

---

## Resumo das decisões arquiteturais

| Decisão | Motivação |
|---|---|
| Backend stateful no VPS + frontends stateless na borda | Robustez e controle onde importa; velocidade e custo baixo onde é descartável |
| Cloudflare Tunnel em vez de IP público | Nenhuma porta de entrada exposta no VPS |
| Tabela de contas única com `app_scope` | Um modelo de identidade, três domínios — sem duplicar auth |
| Migrations SQL manuais (`synchronize: false`) | Mudança estrutural deliberada, versionada e reversível |
| Billing em dois trilhos separados | Naturezas financeiras distintas não se contaminam |
| Eventos de acumulação idempotentes | Nunca cobrar o prestador duas vezes |
| Moderação com cache por checksum | Não desperdiçar custo de IA em imagem repetida |
| Ferramenta própria de deploy (VPSControlCenter) | Operação solo confiável e repetível |
