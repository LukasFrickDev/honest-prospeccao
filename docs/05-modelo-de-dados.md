# Modelo de dados inicial

Este é um modelo conceitual. A implementação da Fase 0 deve começar pelo menor subconjunto necessário.

## 1. Entidades

### Workspace

- `name`;
- `settings`;
- timestamps.

Inicialmente haverá um workspace, mas a referência prepara a futura separação entre franqueados.

### Organization

Representa condomínio, empresa, prédio comercial ou administradora.

- `organization_type`;
- `legal_name`;
- `trade_name`;
- `tax_id`;
- `external_ids`;
- `status`;
- timestamps.

### Location

- `organization`;
- endereço original;
- endereço normalizado;
- CEP;
- cidade;
- estado;
- bairro;
- coordenada PostGIS;
- confiança da geocodificação.

### OrganizationRelationship

- organização de origem;
- organização de destino;
- tipo de relacionamento;
- período de validade;
- evidência.

Exemplos: administradora–condomínio e empresa–prédio.

### Opportunity

- `workspace`;
- `organization`;
- `location`;
- `segment`;
- `stage`;
- `eligibility_status`;
- `eligibility_reason`;
- `priority_score`;
- `assigned_to`;
- `next_step`;
- `next_step_due_at`;
- timestamps.

### Fact

- entidade relacionada;
- `field_name`;
- valor tipado;
- `source`;
- `confidence`;
- `observed_at`;
- `valid_until`;
- `is_current`.

### Evidence

- `evidence_type`;
- URL ou referência;
- nota;
- arquivo;
- trecho permitido;
- coletado por;
- data.

### CompetitorSignal

- oportunidade;
- marca;
- status;
- satisfação/sinal de troca;
- evidência;
- confiança;
- data de verificação.

### Contact

- organização;
- nome;
- cargo;
- tipo;
- telefone;
- e-mail;
- URL profissional;
- origem;
- verificado em;
- restrição de contato.

### Interaction

- oportunidade;
- contato;
- canal;
- resultado;
- notas;
- realizado por;
- data.

### Visit

- oportunidade;
- data;
- participantes;
- medições;
- espaço disponível;
- energia;
- fotos;
- resultado.

### Task

- oportunidade ou organização;
- título;
- responsável;
- prazo;
- status;
- prioridade.

### ImportRun

- fonte;
- parâmetros;
- início/fim;
- estado;
- contadores;
- erros;
- versão do importador.

### SourceRecord

- execução;
- identificador externo;
- hash;
- payload bruto permitido;
- organização vinculada;
- estado de processamento.

### ScoreSnapshot

- oportunidade;
- pontuação;
- fatores e pesos;
- versão da regra;
- data.

### AIRun

- finalidade;
- provedor;
- modelo;
- evidências usadas;
- saída;
- confiança;
- custo;
- data.

## 2. Relações principais

```mermaid
erDiagram
    ORGANIZATION ||--o{ LOCATION : has
    ORGANIZATION ||--o{ OPPORTUNITY : generates
    ORGANIZATION ||--o{ CONTACT : has
    OPPORTUNITY ||--o{ FACT : qualifies
    FACT ||--o{ EVIDENCE : supported_by
    OPPORTUNITY ||--o{ INTERACTION : records
    OPPORTUNITY ||--o{ VISIT : receives
    OPPORTUNITY ||--o{ TASK : creates
```

## 3. Subconjunto da primeira migration

Criar primeiro:

1. `Organization`;
2. `Location`;
3. `Opportunity`;
4. `DataSource`;
5. `ImportRun`;
6. `SourceRecord`;
7. `Fact`;
8. `Evidence`.

CRM, concorrência, pontuação e IA entram depois que a primeira importação estiver estável.

