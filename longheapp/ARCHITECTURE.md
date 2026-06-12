# LongheApp — Arquitetura Detalhada

> Documento técnico de apoio ao [README.md](./README.md). Foco nos dois pontos que considero os mais interessantes do sistema: o **modelo de acesso aluno/guardião** e a **reconciliação financeira defensiva**.

---

## 1. Identidade ≠ papel ≠ login

O erro mais comum num sistema de escola seria assumir que "usuário = aluno" e "aluno = quem loga". O LongheApp quebra essas três coisas em conceitos independentes:

- **Login (autenticação)** — quem tem conta no Supabase Auth (`auth.users`). Pode ser um adulto, ou um responsável.
- **Capacidade administrativa** — `profiles.role` (`admin` / `instructor`). Define o que a pessoa pode operar.
- **Condição de aluno** — existência de um registro em `students`. Independe de a pessoa ter login.

Isso permite os três cenários reais de um dojo:

```mermaid
graph TB
    subgraph C1["Aluno adulto"]
        U1["auth.users"] --> P1["profiles"]
        P1 --> S1["students<br/>(profile_id = auth.uid)"]
    end

    subgraph C2["Instrutor que também treina"]
        U2["auth.users"] --> P2["profiles<br/>role = instructor"]
        P2 --> S2["students<br/>(mesma pessoa, dupla condição)"]
    end

    subgraph C3["Aluno menor + responsável"]
        U3["auth.users<br/>(responsável)"] --> P3["profiles<br/>(responsável)"]
        S3["students<br/>(menor, SEM auth.users)"]
        SG["student_guardians"]
        P3 --> SG
        SG --> S3
    end
```

### Resolução de acesso

Como "o aluno atual" pode ser tanto o próprio usuário logado quanto um filho vinculado, toda leitura passa por uma função no banco que resolve os dois caminhos:

```mermaid
flowchart TB
    Start["Usuário autenticado<br/>(auth.uid)"] --> RPC["resolve_current_student_access()"]
    RPC --> Direct{"Existe student<br/>com profile_id = auth.uid?"}
    Direct -->|sim| AccessDirect["✅ Acesso direto<br/>(aluno adulto)"]
    Direct -->|não| Guardian{"Existe vínculo em<br/>student_guardians<br/>com guardian = auth.uid?"}
    Guardian -->|sim| AccessGuardian["✅ Acesso via guardião<br/>(responsável → filho)"]
    Guardian -->|não| Deny["❌ Sem acesso de aluno"]
```

> **Por que isso importa:** é uma decisão de **modelagem de domínio**, não de UI. Resolver acesso indireto no banco (e via RLS) significa que nenhuma tela precisa reimplementar a regra — ela mora num lugar só. Um responsável com três filhos navega entre eles sem que o código de cada tela saiba dessa complexidade.

A experiência (admin vs aluno) é decidida pelo **domínio acessado** — o subdomínio administrativo restrito resolve experiência administrativa, `app.longhedao.com` resolve experiência de aluno — e não por um redirect cruzado automático. A mesma pessoa, com dupla condição, escolhe o contexto pela porta de entrada.

---

## 2. Reconciliação financeira defensiva

O sistema tem **dois meios de pagamento** que não podem coexistir para a mesma competência: **avulso** (pagamento único da mensalidade) e **assinatura recorrente** (Preapproval do Mercado Pago). O risco número um é **cobrar o aluno duas vezes**.

### Bloqueio mútuo

```mermaid
flowchart TB
    Pay["Aluno tenta pagar avulso"] --> Check{"Tem assinatura ativa?<br/>(status active ou authorized)"}
    Check -->|sim| Block["❌ 409 SUBSCRIPTION_ACTIVE<br/>UI esconde avulso + mostra aviso"]
    Check -->|não| Allow["✅ Permite pagamento avulso inline<br/>(PaymentBrick)"]
```

### Lifecycle da assinatura (via webhook)

O estado da assinatura é dirigido pelos webhooks do Mercado Pago, com um cuidado específico: **não rebaixar** um estado já conquistado.

```mermaid
sequenceDiagram
    participant App as aluno-app
    participant Fn as Edge Function
    participant MP as Mercado Pago
    App->>Fn: create-subscription (card token)
    Fn->>MP: cria Preapproval
    Fn-->>App: status = authorized
    MP-->>Fn: webhook subscription_preapproval
    Note over Fn: preserva "authorized"<br/>(não rebaixa p/ pending)
    MP-->>Fn: webhook subscription_authorized_payment
    Fn->>Fn: promove p/ active + define current_period_end
```

### Cross-check: nunca confiar num único campo

A parte de que mais me orgulho. Existe uma janela onde o status da mensalidade (`monthly_fees.status`) e o pagamento real (`payments`) podem divergir — por exemplo, entre um estorno no MP e a atualização da fee. Em vez de confiar no campo `status`, **toda tela financeira cruza os dois dados**:

```mermaid
flowchart TB
    Read["Ler situação da mensalidade"] --> S{"monthly_fees.status<br/>= 'paid'?"}
    S -->|não| ShowOpen["Mostra: em aberto"]
    S -->|sim| Verify{"Existe pagamento<br/>APROVADO em payments?"}
    Verify -->|sim| ShowPaid["✅ Mostra: pago"]
    Verify -->|não| Defensive["⚠️ Trata como 'em aberto'<br/>(protege contra timing de webhook)"]
```

Esse cross-check está replicado nas quatro telas que exibem situação financeira (mensalidade do aluno, dashboards e edição de aluno no admin). E o webhook faz o caminho de volta: quando um pagamento aprovado vira `refunded` / `charged_back` / `rejected` / `cancelled`, ele reverte a mensalidade de `paid` para `open`, limpando os campos de pagamento.

> **Princípio:** quando há dinheiro real envolvido, um único ponto de verdade não basta. Cruzar fontes antes de afirmar um estado é mais barato que estornar a confiança de um aluno.

---

## 3. Edge Functions — onde a lógica sensível mora

Tudo que não pode ficar no cliente (chaves de pagamento, reconciliação, cobrança em lote) vive em Edge Functions Deno/TypeScript. Elas usam `verify_jwt = false` no gateway de propósito — a autenticação é feita **dentro** da função via `auth.getUser()`, um check server-side mais robusto que a validação só de gateway.

| Função | Papel |
|---|---|
| `create-checkout-session` / `process-payment` | Pagamento avulso inline |
| `get-pending-payment-details` / `cancel-pending-payment` | Gestão de pagamento pendente |
| `create-subscription` / `cancel-subscription` / `admin-cancel-subscription` | Ciclo da assinatura recorrente |
| `mercadopago-webhook` | Reconciliação de status (o ponto crítico) |
| `billing-cycle` | Geração mensal de cobranças |
| `sync-subscription-payments` | Sincronização de pagamentos de assinatura |

---

## Resumo das decisões arquiteturais

| Decisão | Motivação |
|---|---|
| Supabase-first (BaaS) | Projeto solo — maximizar produto, minimizar operação de infra |
| RLS no banco | Autorização mora junto do dado, não espalhada nas telas |
| Identidade ≠ papel ≠ login | Suporta aluno menor, responsável e instrutor-que-treina sem casos especiais no código |
| `resolve_current_student_access()` no banco | Acesso direto e via guardião resolvidos num único lugar |
| Experiência decidida por domínio | Dupla condição sem redirect cruzado frágil |
| Bloqueio mútuo avulso/assinatura | Impede cobrança duplicada por desenho |
| Cross-check financeiro em toda tela | Nunca confiar num único campo de status quando há dinheiro |
| Lógica sensível em Edge Functions | Chaves e reconciliação fora do alcance do cliente |
