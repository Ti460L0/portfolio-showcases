# Portfolio — Case Studies

Dois sistemas que coloquei em produção com responsabilidade técnica integral. O iSeek foi encerrado em 2026 por falta de investimento; o LongHeApp segue em uso na minha escola, com manutenção pontual.

---

## 🔍 [iSeek](./iseek/README.md) — Marketplace de Serviços

Plataforma que conecta clientes a prestadores de serviço (agendamentos, orçamentos, pagamentos, plano PRO), com 4 frontends Next.js na borda da Cloudflare e backend NestJS + PostgreSQL em VPS Docker. **Full ownership técnico** (sócio atua só no comercial); destaques: billing financeiro de dois trilhos com idempotência, auth multi-escopo e ferramenta própria de deploy.

`NestJS` `Next.js 16` `PostgreSQL` `TypeORM` `Docker` `Cloudflare` `Asaas` · ⚪ encerrado em 2026
📐 [Arquitetura detalhada](./iseek/ARCHITECTURE.md)

---

## 🥋 [LongheApp](./longheapp/README.md) — Sistema de Gestão de Dojo

Sistema solo para gestão de escola de artes marciais (alunos, mensalidades, check-in, exames, currículo), Supabase-first com dois frontends React/Vite isolados em Cloudflare Pages. **100% meu**, para a minha própria escola; destaques: modelo de acesso aluno/guardião para menores de idade e reconciliação financeira defensiva contra cobrança duplicada.

`Supabase` `Edge Functions (Deno)` `React + Vite` `PostgreSQL + RLS` `Zustand` `Asaas` · 🟢 em uso, manutenção pontual
📐 [Arquitetura detalhada](./longheapp/ARCHITECTURE.md)
