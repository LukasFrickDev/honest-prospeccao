# Fontes e qualidade dos dados

## 1. Princípio

O ativo do produto não é apenas o registro final. É a combinação de:

- dado original;
- dado normalizado;
- fonte;
- método de coleta;
- data;
- confiança;
- histórico de alterações.

## 2. Fontes iniciais

### Receita Federal — CNPJ

Uso esperado:

- empresas;
- administradoras;
- situação cadastral;
- CNAE;
- endereço;
- telefone e e-mail declarados.

Referências:

- https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/dados-abertos/cadastros
- https://www.gov.br/receitafederal/dados/cnpj-metadados.pdf

### IBGE/CONCLA

Uso esperado:

- identificação de atividades relacionadas a condomínios e administração imobiliária.

Referências:

- https://concla.ibge.gov.br/busca-online-cnae.html?subclasse=8112500&tipo=cnae&versao=8&view=subclasse
- https://concla.ibge.gov.br/busca-online-cnae.html?subclasse=6822600&view=subclasse

### Dados municipais e GeoSampa

Uso esperado:

- lote;
- ano de construção;
- características do imóvel;
- coordenadas;
- apoio à estimativa de porte.

Referência:

- https://metadados.geosampa.prefeitura.sp.gov.br/geonetwork/srv/api/records/62c1113c-36a4-43d1-b763-81ec63b58116

### Fontes públicas de descoberta

- sites institucionais;
- administradoras;
- empreendimentos;
- mecanismos de busca;
- mapas, conforme termos de uso;
- redes profissionais;
- observação de campo.

### Dados próprios

- planilhas;
- visitas;
- fotos;
- contatos;
- notas;
- indicações.

## 3. Estratégia de ingestão

1. registrar a execução;
2. armazenar o identificador externo;
3. preservar o payload bruto permitido;
4. normalizar campos;
5. procurar duplicidade;
6. criar ou atualizar;
7. gerar fatos e evidências;
8. produzir relatório.

## 4. Deduplicação

Ordem sugerida:

1. identificador oficial, como CNPJ;
2. identificador da fonte;
3. endereço normalizado e nome;
4. proximidade geográfica e similaridade;
5. revisão manual quando houver ambiguidade.

Nunca fundir automaticamente dois registros apenas porque os nomes são parecidos.

## 5. Atualidade

Cada tipo de fato terá prazo de revisão. Exemplos:

- situação cadastral: atualização periódica;
- telefone: reverificação após falha;
- administradora: reverificação periódica;
- mercado existente: validade curta;
- entrega prevista: verificar ao se aproximar da data;
- confirmação presencial: guardar data e responsável.

## 6. Restrições

- não raspar páginas protegidas ou contrariar termos;
- não contornar autenticação;
- não armazenar conteúdo além do permitido;
- não coletar dado pessoal sem necessidade;
- não assumir que resultado de busca é confirmação;
- não usar IA como origem factual.

## 7. Fase 0

A primeira fonte deverá ser escolhida pelo menor risco e maior capacidade de testar:

- importação;
- normalização;
- deduplicação;
- evidência;
- atualização.

Recomendação: começar com uma amostra controlada de CNPJ para administradoras e empresas, antes do processamento da base nacional completa.

