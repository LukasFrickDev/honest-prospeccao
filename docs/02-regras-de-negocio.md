# Regras de negócio

## 1. Configurações iniciais

| Parâmetro | Valor inicial | Natureza |
|---|---:|---|
| Unidades residenciais mínimas | 100 | Hipótese operacional |
| Colaboradores comerciais mínimos | Mais de 100 | Guia de Prospecção |
| Área mínima | 4 m² | Material comercial |
| Ponto de energia | Obrigatório na visita técnica | Material comercial |
| Visitas recomendadas | 2 a 4 | Guia de Prospecção |

Nenhum desses valores deve ficar fixo no código.

## 2. Elegibilidade

Valores:

- `eligible`;
- `ineligible`;
- `undetermined`.

Regras iniciais:

- residencial com unidades confirmadas ou estimadas acima do parâmetro: elegível pelo porte;
- comercial com colaboradores acima do parâmetro: elegível pelo porte;
- dado de porte ausente: indeterminado;
- espaço e energia desconhecidos antes da visita não tornam a oportunidade inelegível;
- regra final precisa guardar explicação.

## 3. Prioridade

Prioridade é uma pontuação ordenadora e não substitui a decisão comercial.

Fatores residenciais:

- unidades;
- ocupação;
- mercado existente;
- sinal de troca;
- contato;
- administradora;
- distância;
- espaço;
- confiança.

Fatores comerciais:

- colaboradores;
- turnos;
- permanência;
- carência de conveniência;
- contato com RH, Benefícios ou Facilities;
- distância;
- espaço;
- confiança.

Os pesos serão configuráveis e só serão recalibrados após resultados reais.

## 4. Confiança

Valores:

- `low`;
- `medium`;
- `high`.

Orientação:

- alta: documento oficial, dado primário ou confirmação presencial identificada;
- média: fonte institucional indireta ou cruzamento consistente;
- baixa: estimativa, fonte antiga ou sinal isolado.

## 5. Mercado existente

Valores:

- `not_researched`;
- `no_evidence`;
- `probably_absent`;
- `confirmed_absent`;
- `probably_present`;
- `confirmed_present`;
- `possibly_inactive`;
- `replacement_signal`.

Regras:

- `no_evidence` não equivale a `confirmed_absent`;
- toda alteração precisa de evidência, nota ou responsável;
- sinal de troca exige descrição do problema ou insatisfação;
- evidência antiga pode expirar e gerar tarefa de reverificação.

## 6. Tipos de contato

- `direct`;
- `institutional`;
- `administrator`;
- `local`;
- `indirect`.

O contato deve guardar origem, finalidade profissional, data de verificação e status de uso.

## 7. Pipeline

1. `discovered`;
2. `incomplete_data`;
3. `qualified`;
4. `contact_identified`;
5. `first_contact`;
6. `visit_scheduled`;
7. `presentation_completed`;
8. `technical_visit`;
9. `proposal`;
10. `negotiation`;
11. `won`;
12. `lost`;
13. `nurture`.

Oportunidade ativa deve ter responsável, próximo passo e data.

## 8. Datas do imóvel

Guardar separadamente:

- ano de construção;
- entrega prevista;
- conclusão efetiva;
- início de ocupação;
- ocupação estimada.

Prédio novo não recebe prioridade máxima automaticamente.

