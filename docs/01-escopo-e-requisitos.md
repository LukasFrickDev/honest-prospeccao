# Escopo e requisitos

## 1. Objetivo da primeira validação

Gerar uma amostra de oportunidades de uma região real sem exigir cadastro manual completo, demonstrando:

- descoberta de candidatos;
- normalização;
- deduplicação;
- rastreabilidade;
- classificação de dados confirmados, estimados ou ausentes;
- consulta operacional pelo Django Admin.

## 2. Perfis

### Operador

Pesquisa, qualifica, registra evidências, contatos, visitas, tarefas e decisões.

### Administrador

Além das ações do operador, configura critérios, fontes, usuários e importações.

Na Fase 0, os grupos e permissões padrão do Django são suficientes.

## 3. Requisitos funcionais do MVP interno

### RF01 — Organizações

Cadastrar e importar condomínios, empresas, prédios comerciais e administradoras.

### RF02 — Localização

Armazenar endereço normalizado, coordenadas e informações geográficas.

### RF03 — Oportunidades

Vincular uma organização/local a uma oportunidade comercial.

### RF04 — Fatos e evidências

Guardar valor, fonte, data, confiança e evidência de cada informação relevante.

### RF05 — Elegibilidade

Classificar como elegível, inelegível ou indeterminada e explicar o motivo.

### RF06 — Prioridade

Ordenar oportunidades por pontuação configurável, sem confundir pontuação com elegibilidade.

### RF07 — Concorrência

Registrar presença, ausência, inatividade e sinais de troca.

### RF08 — Contatos

Guardar contatos diretos, institucionais, de administradora, locais e indiretos.

### RF09 — Relacionamentos

Relacionar administradora a condomínios e empresas a prédios comerciais.

### RF10 — CRM

Registrar interação, visita, tarefa, responsável, estágio e próximo passo.

### RF11 — Importação

Executar importações rastreáveis, idempotentes e com relatório de erros.

### RF12 — Pesquisa assistida por IA

Após a prova de dados, resumir evidências, sugerir lacunas e preparar abordagem.

## 4. Requisitos não funcionais

- rodar localmente com Docker;
- funcionar sem IA;
- preservar origem e histórico;
- impedir segredo no repositório;
- oferecer paginação e filtros;
- suportar coordenadas e busca por raio;
- possuir testes de regras críticas;
- interface responsiva;
- logs de importação;
- idioma da interface em português do Brasil;
- código em inglês.

## 5. Fora do escopo inicial

- mensagens automáticas em massa;
- coleta de telefones pessoais indiscriminada;
- propostas e contratos;
- cobrança e planos;
- multiempresa completo;
- cobertura nacional;
- roteirização avançada;
- modelo preditivo;
- aplicativo móvel nativo;
- múltiplas integrações simultâneas na Fase 0.

## 6. Critérios de aceite da prova de dados

- importar uma fonte real;
- reexecutar sem duplicar registros;
- guardar dado original e normalizado;
- cada campo crítico indicar origem;
- registros incompletos não serem descartados;
- consulta e edição no Django Admin;
- testes cobrirem deduplicação e elegibilidade;
- relatório apresentar importados, atualizados, ignorados e erros.

