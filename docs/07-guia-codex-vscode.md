# Guia para iniciar no Codex do VS Code

## 1. Preparação manual

1. Extraia ou copie a pasta `honest-prospeccao`.
2. Abra exatamente essa pasta no VS Code.
3. Inicialize o Git:

```bash
git init
git add .
git commit -m "docs: establish project foundation"
```

4. Crie um repositório privado no GitHub e conecte o remoto.
5. Abra o chat do Codex com a raiz do projeto como workspace.

O Codex deverá detectar o `AGENTS.md`. Mesmo assim, o primeiro prompt manda confirmar a leitura.

## 2. Primeiro prompt — análise da fundação

Use este prompt antes de pedir implementação:

```text
Analise a fundação deste repositório antes de modificar qualquer arquivo.

Leia integralmente:
- AGENTS.md
- README.md
- docs/00-documento-mestre.md
- docs/01-escopo-e-requisitos.md
- docs/02-regras-de-negocio.md
- docs/03-fontes-e-qualidade-dos-dados.md
- docs/04-arquitetura.md
- docs/05-modelo-de-dados.md
- docs/06-roadmap-e-backlog.md
- todos os ADRs em docs/adr/

Nesta etapa:
- não implemente código;
- não instale dependências;
- não altere arquivos;
- não crie frontend ou backend;
- não amplie o escopo.

Ao final, apresente:
1. sua compreensão do objetivo do produto;
2. as regras arquiteturais obrigatórias;
3. as restrições da Fase 0;
4. a próxima tarefa indicada no backlog;
5. eventuais contradições ou bloqueios reais encontrados.

Se não houver bloqueio, confirme que está pronto para executar FND-03 e FND-04 em etapas separadas.
```

## 3. Segundo prompt — validar o banco local

Depois de conferir a análise:

```text
Execute somente a tarefa FND-03 — Banco local.

Antes de alterar:
- releia AGENTS.md;
- confira docker-compose.yml e .env.example;
- preserve todo o restante.

Objetivos:
1. validar a sintaxe do Docker Compose;
2. criar um .env local a partir de .env.example sem versioná-lo;
3. subir somente o serviço PostgreSQL/PostGIS;
4. aguardar o healthcheck;
5. confirmar que a extensão PostGIS está disponível;
6. documentar no README os comandos exatos que realmente funcionaram, se ainda não estiverem registrados.

Não inicialize Django ou React.
Não adicione Redis, Celery ou outros serviços.
Não altere credenciais para valores reais.

Ao final:
- liste arquivos alterados;
- mostre comandos executados e resultados;
- informe qualquer problema de Docker, porta ou imagem;
- confirme se os critérios de aceite de FND-03 foram atendidos.
```

## 4. Terceiro prompt — inicializar o backend

Somente após o banco estar saudável:

```text
Execute somente a tarefa FND-04 — Inicializar backend.

Leia AGENTS.md e os documentos 04, 05 e 06 antes de editar.

Implemente a fundação mínima:
- Python e Django;
- Django REST Framework;
- GeoDjango;
- PostgreSQL/PostGIS;
- estrutura backend/config e backend/apps;
- settings separados para base, local e produção;
- configuração via variáveis de ambiente;
- endpoint GET /api/v1/health/;
- Ruff;
- pytest e pytest-django;
- teste do endpoint de health;
- migration inicial necessária;
- comandos locais documentados.

Regras:
- use pyproject.toml;
- não implemente ainda os modelos de negócio;
- não crie frontend;
- não adicione autenticação customizada;
- não adicione Celery/Redis;
- não use SQLite como banco oficial;
- não inclua segredos;
- preserve o padrão e o escopo dos documentos.

Valide:
- lint;
- testes;
- Django system check;
- migrations;
- conexão com PostGIS;
- endpoint de health.

Ao final, liste arquivos alterados, decisões tomadas, comandos executados e resultados.
```

## 5. Frontend

O frontend só será inicializado após o backend mínimo. Quando chegar à tarefa FND-05, o prompt deverá reforçar:

- React com TypeScript;
- Vite;
- Styled Components;
- componentes e páginas em `index.tsx` + `styles.ts`;
- `theme.ts` e `GlobalStyles.ts`;
- API centralizada por domínio;
- JSON em `snake_case`;
- sem DTOs/mappers desnecessários;
- sem Tailwind, shadcn ou `:root`;
- Redux somente se houver necessidade global concreta.

