# Roadmap e backlog

## Fase 1 — Fundação

### FND-01 — Estrutura documental

**Status:** concluído nesta fundação.

- Documento Mestre;
- escopo;
- regras;
- dados;
- arquitetura;
- modelo;
- backlog;
- ADRs;
- AGENTS.

### FND-02 — Inicializar Git

**Aceite:**

- repositório privado;
- branch principal protegida quando possível;
- primeiro commit documental;
- nenhuma chave versionada.

### FND-03 — Banco local

**Aceite:**

- PostgreSQL/PostGIS sobe por Docker;
- healthcheck saudável;
- volume persistente;
- instruções reproduzíveis.

### FND-04 — Inicializar backend

**Aceite:**

- Django/DRF/GeoDjango;
- settings por ambiente;
- conexão PostGIS;
- endpoint `/api/v1/health/`;
- Ruff e pytest;
- migration inicial;
- execução local documentada.

### FND-05 — Inicializar frontend

**Aceite:**

- React/TypeScript/Vite;
- Styled Components;
- `theme.ts` e `GlobalStyles.ts`;
- Router;
- estrutura obrigatória do `AGENTS.md`;
- página mínima de estado do sistema;
- ESLint, Prettier, Vitest e build funcionando.

### FND-06 — CI

**Aceite:**

- GitHub Actions;
- lint e testes backend;
- lint, testes e build frontend;
- falha bloqueia merge.

## Fase 0 — Prova de dados

### DAT-01 — Definir amostra da fonte

- selecionar CNPJs/recorte;
- documentar licença e origem;
- criar fixture pequena sem dado sensível.

### DAT-02 — Infraestrutura de importação

- `DataSource`;
- `ImportRun`;
- `SourceRecord`;
- contadores;
- logs;
- idempotência.

### DAT-03 — Organizações e endereços

- `Organization`;
- `Location`;
- normalização;
- índices;
- admin.

### DAT-04 — Primeiro importador

- comando Django;
- modo `--dry-run`;
- filtros geográficos;
- relatório;
- testes sem rede.

### DAT-05 — Deduplicação

- CNPJ;
- identificador externo;
- endereço;
- fila de ambiguidade.

### DAT-06 — Fatos e evidências

- valor original;
- normalizado;
- fonte;
- data;
- confiança.

### DAT-07 — Elegibilidade inicial

- parâmetros configuráveis;
- residencial, comercial e indeterminado;
- explicação;
- testes.

### DAT-08 — Avaliação da amostra

- cobertura;
- duplicidade;
- correções;
- oportunidades abordáveis;
- decisão de prosseguir.

## Fase 2 — Núcleo comercial

- contatos;
- administradoras e relacionamentos;
- concorrência;
- pipeline;
- interações;
- visitas;
- tarefas;
- pontuação configurável.

## Fase 3 — Frontend interno

- painel;
- lista;
- filtros;
- mapa;
- oportunidade;
- administradoras;
- pipeline;
- configurações.

## Fase 4 — IA

- resumo;
- lacunas;
- concorrência;
- abordagem;
- próximo passo;
- auditoria de uso.

## Fase 5 — Piloto e produção

- deploy;
- segurança;
- backup;
- monitoramento;
- validação com operação real;
- piloto com outros franqueados.

## Próxima tarefa

Executar `FND-02` e `FND-03`, depois inicializar o backend em `FND-04`.

