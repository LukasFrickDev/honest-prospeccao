# Arquitetura

## 1. Visão

```mermaid
flowchart TD
    A["Fontes e arquivos"] --> B["Ingestão"]
    B --> C["Normalização e deduplicação"]
    C --> D["PostgreSQL + PostGIS"]
    D --> E["Regras de domínio"]
    E --> F["Django Admin e API"]
    F --> G["Frontend React"]
    D --> H["Serviço de IA"]
    H --> F
```

## 2. Monorepo

- `backend`: domínio, API, admin e ingestão;
- `frontend`: experiência do usuário;
- `docs`: decisões oficiais;
- `data`: dados locais não versionados e pequenas fixtures permitidas;
- `infra`: arquivos de deploy e operação;
- `scripts`: automações auxiliares.

## 3. Backend

- Django;
- Django REST Framework;
- GeoDjango;
- PostgreSQL/PostGIS;
- pytest;
- Ruff;
- configuração por ambiente;
- Django Admin na Fase 0.

Aplicações planejadas:

| App | Responsabilidade |
|---|---|
| `accounts` | usuários e equipes |
| `organizations` | condomínios, empresas, prédios e administradoras |
| `opportunities` | qualificação, estágio e pontuação |
| `evidence` | fatos, fontes e documentos |
| `crm` | contatos, atividades, visitas e tarefas |
| `ingestion` | fontes, execuções, importação e deduplicação |

## 4. Frontend

- React;
- TypeScript;
- Vite;
- Styled Components;
- React Router;
- Redux Toolkit somente quando necessário;
- MapLibre;
- Vitest e Testing Library.

O padrão detalhado está em `AGENTS.md`.

## 5. Banco geográfico

PostGIS permitirá:

- busca por raio;
- ordenação por distância;
- filtros por área;
- associação futura com bairros e regiões;
- deduplicação auxiliada por proximidade.

## 6. Tarefas

Fase 0:

- comandos de gerenciamento Django executados manualmente;
- nenhum worker permanente.

Evolução:

- agendamento do provedor de deploy;
- Celery/Redis somente após existir volume, concorrência ou necessidade de reprocessamento assíncrono.

## 7. Inteligência artificial

O domínio chama uma interface interna:

```text
AIProvider
├── summarize_opportunity
├── classify_competitor_signal
├── suggest_missing_questions
├── suggest_next_step
└── draft_outreach
```

Implementações futuras podem usar xAI, OpenAI ou outro provedor. A aplicação deve funcionar com `AI_ENABLED=false`.

## 8. Ambientes

### Local

- Docker Compose;
- PostgreSQL/PostGIS;
- Django em `localhost:8000`;
- Vite em `localhost:5173`.

### Validação

- Vercel: frontend;
- Render: API Django;
- Supabase: PostgreSQL/PostGIS;
- Cloudinary ou Supabase Storage: arquivos.

## 9. Segurança

- variáveis em `.env`;
- autenticação do Django;
- permissões por workspace na evolução;
- CORS restrito;
- HTTPS em produção;
- logs sem segredos;
- backup do banco;
- validação e limite de uploads.

## 10. Observabilidade

- logs estruturados;
- relatório de importações;
- Sentry após deploy;
- registro de provedor/modelo/custo para IA;
- métricas de cobertura e correção dos dados.

