# Instruções para agentes de código

Este arquivo é obrigatório para qualquer Codex, Copilot ou agente que trabalhe neste repositório.

## 1. Antes de alterar qualquer arquivo

1. Leia `README.md`.
2. Leia os documentos de `docs/` relacionados à tarefa.
3. Consulte os ADRs em `docs/adr/`.
4. Inspecione a estrutura existente antes de criar pastas ou abstrações.
5. Declare suposições relevantes e preserve tudo que estiver fora do escopo.

Não implemente uma tarefa se ela contrariar uma decisão registrada. Em caso de conflito entre documentos, a ordem de autoridade é:

1. instrução atual e explícita do usuário;
2. `AGENTS.md`;
3. ADR aprovado;
4. Documento Mestre;
5. demais documentos;
6. código existente.

## 2. Princípios do projeto

- Construir por fases pequenas, verificáveis e reversíveis.
- Não inventar integrações, campos ou regras comerciais.
- Não transformar estimativa em dado confirmado.
- Todo fato importante precisa de fonte, data de coleta e confiança.
- Manter elegibilidade, pontuação e confiança separadas.
- Evitar abstrações prematuras, microsserviços e dependências sem necessidade real.
- Não adicionar Redis, Celery, mensageria ou Kubernetes na Fase 0.
- Não adicionar IA antes de existir um fluxo determinístico funcional.
- Não coletar dados pessoais indiscriminadamente.
- Nunca incluir chaves, tokens, senhas ou arquivos de dados privados no Git.

## 3. Monorepo

```text
backend/   Django, DRF, importações e regras de domínio
frontend/  React e TypeScript
data/      amostras permitidas, documentação e saídas locais ignoradas
docs/      fonte oficial de produto e arquitetura
infra/     arquivos auxiliares de infraestrutura
scripts/   automações de desenvolvimento sem regra de domínio
```

Não criar um segundo frontend, uma segunda pasta de API ou estruturas paralelas sem decisão registrada.

## 4. Regras obrigatórias do frontend

### Stack

- React com TypeScript; não usar JavaScript/JSX.
- Vite.
- Styled Components.
- React Router.
- Redux Toolkit somente para estado realmente global.
- Não usar Tailwind, shadcn ou CSS Modules.
- Não usar `:root` para tokens.

### Estrutura

```text
frontend/src/
├── api/
│   ├── opportunities/
│   ├── organizations/
│   ├── administrators/
│   └── tasks/
├── app/
│   ├── router.tsx
│   └── store.ts
├── components/
│   └── ComponentName/
│       ├── index.tsx
│       └── styles.ts
├── features/
├── hooks/
├── pages/
│   └── PageName/
│       ├── index.tsx
│       └── styles.ts
├── styles/
│   ├── GlobalStyles.ts
│   └── theme.ts
├── utils/
└── types.ts
```

### Convenções

- Componentes e páginas usam obrigatoriamente `index.tsx` + `styles.ts`.
- Estilos devem ser importados como namespace: `import * as S from './styles'`.
- Tokens de cor, tipografia e espaçamento ficam em `theme.ts`.
- Reset e estilos globais ficam em `GlobalStyles.ts`.
- Não criar `style={{ ... }}` para layout que pertença ao componente.
- A pasta `api/` é única e organizada por domínio.
- Consumir o JSON da API em `snake_case`.
- Não criar DTOs, mappers ou camadas duplicadas apenas para converter `snake_case` em `camelCase`.
- Tipos de contrato começam centralizados em `src/types.ts`.
- Extrair tipos por domínio somente quando o arquivo central realmente ficar difícil de manter e após registrar a decisão.
- Não usar Redux para estado local de formulário, modal ou filtro isolado.
- Páginas coordenam fluxo; componentes representam partes reutilizáveis.
- Hooks concentram efeitos e estado reutilizável, não marcação visual.
- A interface é em português do Brasil; nomes de código são em inglês.
- Toda tela deve considerar carregamento, erro, vazio e responsividade.

## 5. Regras obrigatórias do backend

- Python, Django e Django REST Framework.
- PostgreSQL/PostGIS como banco oficial.
- Código, módulos e nomes de campos em inglês.
- Respostas JSON em `snake_case`.
- Regras de domínio não ficam em views ou serializers extensos.
- Importações devem ser idempotentes e rastreáveis.
- Não apagar o dado original de uma fonte ao normalizá-lo.
- Toda migration deve ser versionada.
- Não editar migrations já aplicadas; criar uma nova migration.
- Configuração por variáveis de ambiente.
- Endpoints sob `/api/v1/`.
- O Django Admin é a primeira interface operacional da prova de dados.

Estrutura inicial planejada:

```text
backend/
├── config/
├── apps/
│   ├── accounts/
│   ├── organizations/
│   ├── opportunities/
│   ├── evidence/
│   ├── crm/
│   └── ingestion/
├── tests/
├── manage.py
└── pyproject.toml
```

## 6. Dados e inteligência artificial

- IA nunca é fonte primária.
- Resultado de IA deve apontar quais evidências utilizou.
- Classificação automática guarda modelo, provedor, data, prompt/versionamento e confiança.
- O backend expõe uma interface própria; o domínio não importa diretamente SDK de Grok, OpenAI ou outro provedor.
- O projeto deve funcionar com IA desabilitada.
- Nunca tratar “não encontrado” como “não existe”.
- Respeitar termos de uso, limites de API e finalidade legítima.

## 7. Testes e validação

### Frontend

- Vitest e Testing Library.
- Testar comportamento visível e contrato das funções, não detalhes internos.
- Rodar lint, testes, formatação e build antes de concluir uma fase.

### Backend

- pytest e pytest-django.
- Testar modelos, regras de elegibilidade, deduplicação, importações e API.
- Importações precisam de testes com fixtures pequenas e determinísticas.
- Nunca depender de chamada externa real nos testes automatizados.

### Antes de entregar

1. listar arquivos alterados;
2. explicar decisões e suposições;
3. executar verificações relevantes;
4. registrar o resultado;
5. não declarar sucesso se algum teste obrigatório falhar.

## 8. Git

- Branches curtas por tarefa: `feat/`, `fix/`, `docs/`, `chore/`.
- Commits objetivos no padrão Conventional Commits.
- Não misturar refatoração ampla com funcionalidade.
- Pull Request deve explicar objetivo, alterações, validação e riscos.
- Não modificar arquivos fora do escopo para “aproveitar”.

## 9. Restrições da Fase 0

Na Fase 0, priorizar:

- fundação;
- banco;
- modelos mínimos;
- uma fonte de dados;
- normalização;
- evidência;
- deduplicação;
- Django Admin;
- testes.

Não criar:

- dashboard completo;
- login customizado;
- mapa final;
- cobrança;
- multiempresa completo;
- automação de mensagens;
- pontuação preditiva;
- integração real com múltiplos provedores de IA.

