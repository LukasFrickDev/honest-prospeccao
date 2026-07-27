# Documento Mestre

## 1. Visão

Criar uma aplicação interna que reduza o esforço de prospecção de locais para mercados autônomos e transforme uma rotina dispersa em um processo orientado por dados, evidências e próximas ações.

O produto começa atendendo o próprio franqueado. Depois de validado com oportunidades e contatos reais, poderá ser testado com outros franqueados e evoluir para um SaaS.

## 2. Problema

Hoje, encontrar condomínios e empresas adequados exige:

- procurar locais em várias fontes;
- estimar porte;
- identificar administradora ou decisor;
- descobrir se já existe mercado;
- avaliar eventual oportunidade de troca;
- registrar visitas e contatos;
- decidir onde concentrar o tempo.

As informações ficam dispersas, desatualizadas ou sem origem clara. Isso gera prospecção lenta, repetida e pouco mensurável.

## 3. Promessa do produto

> Encontrar, qualificar e priorizar locais potenciais, apresentando caminhos de contato, evidências e o próximo passo comercial.

O produto não promete:

- encontrar telefone direto de todo síndico;
- confirmar automaticamente todo mercado existente;
- garantir reunião ou fechamento;
- substituir a visita e a qualificação humana.

## 4. Usuário inicial

- franqueado responsável por prospecção;
- eventualmente um membro da equipe comercial.

## 5. Segmentos do MVP

1. condomínios residenciais;
2. empresas e prédios comerciais;
3. administradoras de condomínios como canal estratégico.

Academias, hospitais e outros segmentos ficam fora da primeira validação.

## 6. Região-piloto

Configuração inicial recomendada:

- município: São Paulo;
- região-base: Santo Amaro;
- raio: 10 km.

Esses valores são parâmetros e podem mudar sem alteração de código.

## 7. Critérios iniciais

- residencial: 100 unidades como hipótese operacional configurável;
- comercial: mais de 100 colaboradores, conforme Guia de Prospecção;
- instalação: registrar disponibilidade de pelo menos 4 m² e ponto de energia;
- mercado existente: pesquisar presença e satisfação;
- visita: permitir de duas a quatro tentativas recomendadas quando houver potencial.

O mínimo residencial não foi formalizado nos arquivos analisados. Por isso, não pode ser apresentado como regra oficial da franqueadora.

## 8. Hipótese central

Se o sistema reunir dados de múltiplas fontes, preservar sua procedência e ordenar oportunidades de forma explicável, o franqueado conseguirá dedicar mais tempo a contatos e visitas e menos tempo à montagem manual de listas.

## 9. Indicadores de validação

- tempo para gerar uma lista qualificada;
- cobertura de endereço, porte, contato, administradora e concorrência;
- oportunidades realmente abordáveis;
- contatos realizados;
- conversas úteis;
- reuniões;
- visitas técnicas;
- propostas;
- motivos de descarte;
- falsos positivos.

## 10. Decisões já tomadas

- monorepo;
- React/TypeScript/Vite/Styled Components;
- Django/DRF;
- PostgreSQL/PostGIS;
- Docker local;
- frontend futuro na Vercel;
- backend futuro no Render;
- banco futuro no Supabase;
- MapLibre;
- Django Admin como primeira interface;
- IA desacoplada e posterior à prova determinística;
- documentação do repositório como fonte técnica oficial;
- Notion como gestão, e não como substituto da documentação técnica.

