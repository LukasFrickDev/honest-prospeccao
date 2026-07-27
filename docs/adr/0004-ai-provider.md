# ADR 0004 — Provedor de IA desacoplado

**Status:** aprovado

## Decisão

Nenhum módulo de domínio dependerá diretamente de um SDK de IA. Uma interface interna permitirá trocar o provedor.

## Motivo

Modelos, custos e disponibilidade mudam. O produto precisa funcionar sem IA e permitir substituição de Grok por outro provedor.

## Consequência

As funcionalidades de IA serão implementadas depois do fluxo determinístico e guardarão provedor, modelo, evidências e versão.

