# ADR 0001 — Monorepo

**Status:** aprovado

## Decisão

Manter frontend, backend, documentação e infraestrutura no mesmo repositório.

## Motivo

- produto desenvolvido por uma equipe pequena;
- mudanças de contrato podem ser revisadas em conjunto;
- documentação fica próxima do código;
- simplifica uso do Codex e automação de testes.

## Consequência

O CI deverá executar verificações por diretório e o repositório deve preservar limites claros entre frontend e backend.

