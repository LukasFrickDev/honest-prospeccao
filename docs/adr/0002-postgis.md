# ADR 0002 — PostgreSQL com PostGIS

**Status:** aprovado

## Decisão

Usar PostgreSQL com PostGIS desde o ambiente local.

## Motivo

Busca por raio, distância, região e proximidade são capacidades centrais do produto. Adicionar PostGIS somente depois exigiria migração de campos e consultas.

## Consequência

O backend utilizará GeoDjango e o banco local deverá ser compatível com PostGIS.

