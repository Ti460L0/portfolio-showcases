# LongheApp — Sistema de Gestão de Dojo

> **Status:** 🟢 Em produção, com usuários reais — `longhedao.com`
> **Meu papel:** Projeto solo, 100% meu — produto, arquitetura, banco, backend e os dois frontends
> **Contexto pessoal:** Desenvolvido para a minha própria escola de artes marciais, **Lóng Hé Dào**

---

## Visão geral do produto

O LongheApp é um **sistema de gestão para dojo** (escola de artes marciais) — a operação completa de uma escola num só lugar: alunos, mensalidades, presença, exames de graduação, currículo técnico e notificações.

Nasceu de uma necessidade real: eu administro a escola **Lóng Hé Dào** e precisava de um sistema que entendesse as particularidades desse domínio — coisas que um ERP genérico não modela bem, como **graduação por faixas/exames**, **janela de check-in atrelada ao horário da aula** e **alunos menores de idade com responsável**.

O sistema atende dois públicos a partir de domínios separados:

- **Administração** (painel restrito, em subdomínio próprio) — mestre, instrutores e equipe gerenciam alunos, financeiro, exames e currículo.
- **Aluno/Responsável** (`app.longhedao.com`) — o aluno (ou o responsável, no caso de menores) acessa mensalidades, faz check-in, acompanha progressão e recebe notificações.

[SCREENSHOT: dashboard administrativo com visão geral de alunos e financeiro]
[SCREENSHOT: área do aluno mostrando mensalidade e progressão de currículo]

---

## Meu papel no projeto

**Projeto solo, do começo ao fim.** Eu defini o produto (porque sou também o dono do problema — administro a escola), modelei o banco, escrevi as Edge Functions, construí os dois frontends e cuido do deploy. Não há divisão de papéis: produto, engenharia e operação são todos meus.

Ser ao mesmo tempo o **usuário-administrador** e o **engenheiro** mudou a forma de decidir: cada regra de negócio (janela de check-in, taxa de exame, bloqueio de cobrança duplicada) eu vivi do lado de quem opera a escola antes de codar do lado de quem desenvolve.

---

## Stack técnica e por que essas escolhas

| Camada | Tecnologia | Por que |
|---|---|---|
| Backend | **Supabase (BaaS)** | Projeto solo: eu precisava do máximo de alavancagem. Supabase me dá Postgres gerenciado, Auth, Storage e funções serverless sem manter infraestrutura própria. |
| Banco | **PostgreSQL** (via Supabase) com **RLS** | Domínio relacional (alunos, mensalidades, exames). Row Level Security empurra a autorização para o banco — a regra de acesso mora junto do dado. |
| Lógica server | **Edge Functions (Deno + TypeScript)** | Para o que não pode ficar no cliente: integração com Mercado Pago e reconciliação de pagamentos. |
| Auth | **Supabase Auth** (e-mail/senha + Google OAuth) | Pronto, seguro e integrado ao RLS via `auth.uid()`. |
| Frontends | **Vite + React 18 + TypeScript** | Build rápido, SPA enxuta. Dois apps independentes. |
| Estado | **Zustand** | Store global mínima, sem o boilerplate do Redux. |
| Estilo | **Tailwind CSS** | Velocidade de UI consistente em projeto solo. |
| PWA | **vite-plugin-pwa** | Alunos usam no celular — instalável, com cara de app. |
| Pagamentos | **Mercado Pago** | Pix, cartão e assinatura recorrente; padrão no Brasil. |
| Deploy | **Cloudflare Pages** (um projeto por app) | Deploy simples por `wrangler`, CDN global, custo baixo. |

A escolha de **Supabase-first** foi deliberada: como projeto solo, manter um backend próprio (servidor, banco, deploy) seria custo de operação que rouba tempo de produto. Deixei a plataforma cuidar da infraestrutura e concentrei meu esforço no que é específico do domínio do dojo.

---

## Arquitetura do sistema

Dois frontends **fisicamente isolados** (repositórios separados, sem código compartilhado) conversam com um **backend Supabase compartilhado**. O Postgres é a fonte de verdade; a autorização vive no próprio banco via RLS; as integrações sensíveis (pagamento) passam por Edge Functions.

```mermaid
graph TB
    subgraph CF["☁️ Cloudflare Pages"]
        AdminApp["admin-app<br/>Vite + React<br/>(painel restrito)"]
        AlunoApp["aluno-app<br/>Vite + React (PWA)<br/>app.longhedao.com"]
    end

    subgraph Supabase["⚡ Supabase"]
        Auth["Auth<br/>(e-mail + Google OAuth)"]
        DB[("PostgreSQL + RLS")]
        Storage["Storage<br/>(certificados)"]
        Fns["Edge Functions<br/>(Deno + TS)"]
    end

    MP["💳 Mercado Pago"]

    AdminApp --> Auth
    AlunoApp --> Auth
    AdminApp --> DB
    AlunoApp --> DB
    AlunoApp --> Storage
    AlunoApp --> Fns
    AdminApp --> Fns
    Fns --> DB
    Fns <--> MP
    MP -.webhook.-> Fns
```

> 📐 Os dois pontos arquiteturais mais interessantes — o **modelo de acesso aluno/guardião** e a **reconciliação financeira defensiva** — estão detalhados em **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

[SCREENSHOT: tela de check-in do aluno dentro da janela da aula]

---

## Módulos e features principais

- **Gestão de alunos** — cadastro, perfil, contato, status (incluindo "ausente"), taxa de mensalidade customizada por aluno.
- **Mensalidades e pagamentos** — cobrança mensal, pagamento avulso e assinatura recorrente, ambos via Mercado Pago, com reconciliação por webhook.
- **Check-in / presença** — o aluno registra presença numa **janela de tempo atrelada ao horário da aula** (com tratamento de timezone BRT).
- **Exames de graduação** — modelo de pontuação, blocos de graduação, rank máximo, participação com taxa, exames com múltiplas datas e visibilidade de indicação.
- **Currículo técnico** — progressão do aluno pelo conteúdo, com auto-edição controlada.
- **Certificados** — emissão e armazenamento (bucket dedicado no Supabase Storage), gerados em PDF.
- **Notificações** — comunicação com os alunos.
- **Acesso multi-perfil** — um mesmo usuário pode ser admin/instrutor **e** aluno; a experiência é resolvida pelo domínio de acesso.

[SCREENSHOT: tela de exame de graduação com pontuação por critério]

---

## Desafios técnicos enfrentados

### 1. Aluno menor de idade não tem login — o responsável tem

Num dojo, muitos alunos são crianças. Elas não têm e-mail nem fazem login, mas precisam existir no sistema (frequência, graduação, mensalidade). Quem autentica é o **responsável**, e um responsável pode ter **vários filhos** na escola.

**Solução:** desacoplei "ser aluno" de "ter login". Um aluno pode existir sem conta de autenticação correspondente. Uma tabela de vínculo (`student_guardians`) liga o aluno ao responsável, e uma função no banco (`resolve_current_student_access()`) resolve o acesso seja diretamente (aluno adulto que loga) ou via guardião (responsável acessando o filho). Toda consulta de "aluno atual" suporta os dois caminhos. Detalhe no ARCHITECTURE.

### 2. Usuário que é instrutor e aluno ao mesmo tempo

Instrutores frequentemente também treinam e são avaliados — ou seja, são **admin e aluno na mesma pessoa**. Um modelo ingênuo (role único por usuário) quebraria nesse caso.

**Solução:** separei **capacidade administrativa** (`profiles.role`) da **condição de aluno** (existência de vínculo em `students`). As duas coisas coexistem no mesmo usuário sem conflito, e a experiência exibida é decidida pelo **domínio acessado** (`admin.` vs `app.`), não por um redirect forçado.

### 3. Cobrança duplicada entre avulso e assinatura

Um aluno com assinatura recorrente ativa não pode também pagar a mensalidade avulsa — seria cobrar duas vezes pelo mesmo mês.

**Solução:** o backend bloqueia explicitamente o pagamento avulso quando há assinatura ativa (responde `409 SUBSCRIPTION_ACTIVE`), e a interface esconde a opção de avulso, mostrando um aviso. Pagamento avulso só volta a ser permitido após o cancelamento da assinatura.

### 4. Inconsistência de timing entre webhook e estado da mensalidade

Há uma janela perigosa: o status da mensalidade (`paid`/`open`) e o registro real do pagamento podem ficar momentaneamente dessincronizados — por exemplo, entre um estorno no Mercado Pago e a atualização da fee. Confiar cegamente no campo `status` exibiria informação financeira errada ao aluno.

**Solução:** implementei um **cross-check defensivo** em todas as telas que mostram situação financeira: se a mensalidade diz `paid` mas **não existe** pagamento aprovado correspondente, o sistema trata como `open`. O dado nunca é confiado isoladamente — é sempre cruzado com a tabela de pagamentos. E o webhook reverte corretamente o estado quando um pagamento aprovado vira estorno/chargeback.

### 5. Janela de check-in que respeita o horário real da aula

Check-in não pode ser "a qualquer hora" — senão perde o sentido de presença. Mas também não pode ser rígido demais a ponto de o aluno pontual não conseguir registrar. E timezone no Brasil (BRT) é uma fonte clássica de bug.

**Solução:** iterei a regra em várias migrations até chegar numa janela que abre num intervalo antes da aula e **se estende até o fim da aula**, sempre calculada em BRT. Foi um caso onde ser o próprio usuário-administrador ajudou: ajustei a regra com base na operação real da escola.

---

## Como minha formação influenciou decisões

Venho de técnico em Informática, **Arquitetura e Urbanismo** (CAU ativo) com pós em **Gestão de Projetos**, e curso **Engenharia de Software** (6º período). No LongheApp isso aparece em:

- **Modelar o domínio antes de codar.** O ponto mais arquitetural do projeto — separar identidade (login) de papel (aluno/admin) e resolver acesso via guardião — foi uma decisão de **modelagem**, não de código. Desenhei as entidades e os relacionamentos antes de escrever as telas, como quem faz a planta antes da obra.
- **Pragmatismo de escopo (gestão de projetos).** Escolher Supabase-first foi uma decisão de gestão: como recurso único, eu precisava maximizar entrega e minimizar operação. Identifiquei onde meu esforço gera valor (regras do domínio do dojo) e terceirizei o resto (infra) para a plataforma.
- **Mentalidade de consistência.** O cross-check financeiro defensivo reflete uma postura de "não confie num único ponto de verdade quando há dinheiro envolvido" — cruzar dados antes de afirmar um estado, o mesmo cuidado de quem valida medidas antes de assinar um projeto.

---

## Status atual

🟢 **Em produção, com usuários reais.** O LongheApp opera a gestão da escola Lóng Hé Dào — alunos reais fazem check-in, pagam mensalidades pelo Mercado Pago e acompanham sua progressão. Os dois frontends estão publicados na Cloudflare Pages, e o backend roda no Supabase com mais de 50 migrations versionadas.

---

## Links de navegação

- 📐 [ARCHITECTURE.md](./ARCHITECTURE.md) — modelo de acesso aluno/guardião e reconciliação financeira em detalhe
