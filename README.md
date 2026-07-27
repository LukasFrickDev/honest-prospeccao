# Honest Prospecção

Aplicação interna para descobrir, qualificar, priorizar e acompanhar oportunidades de implantação de mercados autônomos em condomínios residenciais e ambientes corporativos.

## Estado atual

**Fase 1 — Fundação documental.**

O repositório contém as regras de produto, arquitetura, dados e execução que devem ser lidas antes da criação do código. A primeira implementação será uma prova de dados, não uma interface completa.

## Ordem de leitura

1. [AGENTS.md](AGENTS.md)
2. [Documento Mestre](docs/00-documento-mestre.md)
3. [Escopo e requisitos](docs/01-escopo-e-requisitos.md)
4. [Regras de negócio](docs/02-regras-de-negocio.md)
5. [Fontes e qualidade dos dados](docs/03-fontes-e-qualidade-dos-dados.md)
6. [Arquitetura](docs/04-arquitetura.md)
7. [Modelo de dados](docs/05-modelo-de-dados.md)
8. [Roadmap e backlog](docs/06-roadmap-e-backlog.md)
9. [Guia do Codex no VS Code](docs/07-guia-codex-vscode.md)

## Stack definida

- React, TypeScript, Vite e Styled Components
- Django e Django REST Framework
- PostgreSQL com PostGIS
- Docker Compose no ambiente local
- MapLibre para mapas
- Vitest/Testing Library no frontend
- pytest/pytest-django no backend
- IA desacoplada por uma interface de provedores

## Ambiente local planejado

```text
Frontend: http://localhost:5173
Backend:  http://localhost:8000
Banco:    localhost:5432
```

O `docker-compose.yml` desta fundação sobe somente o PostgreSQL/PostGIS. Os serviços de frontend e backend serão adicionados quando seus projetos forem inicializados.

## Primeira entrega funcional

Um comando de descoberta capaz de importar candidatos de uma fonte real, normalizar os registros, preservar evidências e exibir o resultado no Django Admin.

Exemplo futuro:

```bash
python manage.py discover_opportunities \
  --city sao-paulo \
  --region santo-amaro \
  --radius-km 10
```

## Regras essenciais

- A IA não cria fatos.
- Todo dado relevante guarda fonte, data e confiança.
- Elegibilidade, prioridade e confiança são conceitos separados.
- Limites comerciais ficam configuráveis.
- O código usa inglês; interface e textos do produto usam português do Brasil.
