# classification-churn

Projeto de análise e classificação para prever quais linhas têm maior probabilidade de churn no mês seguinte, apoiando a priorização de ações de retenção de clientes.

## Definição de churn

Churn é a saída de uma linha por cancelamento ou portabilidade.

A taxa mensal é calculada como:

Taxa de churn (%) = (linhas perdidas no período / total de linhas elegíveis no início do período) × 100

A unidade de análise é a linha, pois um cliente pode possuir mais de uma.

## Janela de observação

O modelo será executado uma vez por mês, utilizando apenas informações disponíveis até a `data_corte` para prever churn no mês seguinte.

Exemplo: a base de 31/10 será utilizada para prever as saídas de novembro.

## Variável target

Target variable: `churn_vol_30d`:

- `0`: a linha não saiu no mês seguinte.
- `1`: a linha saiu por cancelamento ou portabilidade no mês seguinte.

Apesar do nome `30d`, a definição da target considera o mês seguinte.

## Etapas

### 1. Carga e entendimento inicial dos dados

- O dataset foi carregado de `data/raw/base_churn_pos_50k.csv`.
- Foi criado um diagnóstico inicial contendo quantidade de linhas e colunas, linhas duplicadas, tipos das variáveis, valores nulos e percentuais de nulidade.
- Foi utilizada como variável alvo `churn_vol_30d`, com os valores `0` para permanência e `1` para saída por cancelamento ou portabilidade no mês seguinte.
- A distribuição da target mostrou classes desbalanceadas: há poucos casos de churn em comparação com retenção.
- Foi calculada a taxa mensal de churn por `data_corte`, considerando o total de linhas elegíveis e a quantidade de linhas que saíram.
- A unidade de análise adotada é a linha, pois um mesmo cliente pode possuir mais de uma linha.

### 2. Remoção de duplicidades

- Foram removidas as linhas duplicadas do dataset original.
- Foram criados os dois conjuntos `df` e `df_without_duplicates`; a análise posterior passou a considerar o conjunto sem duplicidades.

### 3. Padronização de tipos

- O dicionário `data/raw/base_churn_pos_50k_dicionario.csv` foi usado para montar o mapeamento de tipos por coluna.
- Foram considerados tipos `string`, `Int64`, `Float64` e os tipos apropriados para datas.
- A variável `data_corte` foi convertida para datetime usando o formato ISO 8601.
- A variável `data_churn` foi tratada como datetime por meio de conversão ISO 8601 no notebook.
- A variável `data_ativacao` também foi incluída na conversão de datas.
- Colunas definidas como tipo numérico receberam o tipo nullable adequado apenas quando a conversão foi realizada no fluxo de limpeza. `astype` não foi atribuído de volta ao DataFrame no trecho atual de conversão, portanto essa etapa de tipos pode precisar ser corrigida antes da modelagem.

### 4. Tratamento de valores nulos

- Foi criada a versão limpa `df_clean`, com duplicidades removidas e tipos/datas tratados.
- Para `dias_ate_resolucao_ultima_ordem`, foi criada a flag `teve_ordem_reparo`, preenchida com `1` quando o cliente nunca teve ordem de reparo, e `0` quando cliente já teve ordem de reparo. Além disso, os valores nulos foram substituídos por `0`
- Para `meses_ate_fim_fidelidade`, os nulos foram preenchidos com `0`, interpretados como ausência de plano de fidelidade, e foi criada flag `teve_fidelidade`, para distinguir usuários que tiveram fidelidade dos que nunca tiveram
- Para `meses_desde_fim_fidelidade`, os nulos foram preenchidos com `0` e `teve_fidelidade` indica histórico de fidelidade
- Para `meses_desde_fim_desconto`, foi criada a flag `teve_desconto` e os nulos foram preenchidos com `0`, indicando ausência de desconto registrado.
- Para `csat_ultimo_contato`, foi criada a flag `_missing` e os nulos foram preenchidos com `0`.
- Para `nps`, foi criada a flag `_missing` e os nulos foram preenchidos com `0`.
- Para `pct_reajuste_ultimo`, foi criada a flag `teve_reajuste` e os nulos foram preenchidos com `0`.
- Para `dados_gb_wifi_offload`, foi criada a flag `_missing` e os nulos foram preenchidos com `0`.
- Para `distancia_ao_segmento`, foi criada a flag `_missing` e os nulos foram preenchidos com `0`.
- Para `variacao_logins_app`, foi criada a flag `_missing` e os nulos foram preenchidos com `0`.
- Para `tempo_resolucao_medio`, foi criada a flag `_missing` e os nulos foram preenchidos com `0`.
- Ao todo, as flags indicam que a ausência do valor original foi preservada como informação para o modelo.

### 5. Separação entre treinamento e teste

- O DataFrame foi dividido em `X` e `y`, removendo `churn_vol_30d` de `X`.
- Os dados foram separados em 80% para treino e 20% para teste.
- Foi utilizada a divisão estratificada para manter a proporção das classes nos dois conjuntos.
- A semente aleatória `random=42` foi definida para garantir reprodutibilidade.
- Todas as próximas correções de valores inválidos foram aplicadas separadamente aos conjuntos de treino e teste.

### 6. Tratamento de valores negativos ou fora de domínio

- Na variável `idade`, os valores `0` e `150` foram considerados inválidos e substituídos pela mediana calculada no conjunto de treino.
- Em `tenure_meses`, havia valores negativos. Eles foram transformados em nulos.
- Em `desconto_promocional`, havia valores negativos. Eles foram transformados em nulos.
- Em `dados_gb_mes`, havia valores negativos. Eles foram transformados em nulos.
- Em `minutos_voz_total`, havia valores negativos. Eles foram transformados em nulos.
- Em `minutos_on_net`, havia valores negativos. Eles foram transformados em nulos.
- Em `minutos_fixo`, havia valores negativos. Eles foram transformados em nulos.
- Em `duracao_media_chamada`, havia valores negativos. Eles foram transformados em nulos.
- Em `voz_media_3m` e `voz_media_6m`, havia valores negativos. Eles foram transformados em nulos..
- Em `tempo_resolucao_medio`, havia valores negativos. Eles foram transformados em nulos.

### 7. Análise exploratória e de variância

- Foram identificadas as variáveis numéricas excluindo identificadores, código de lote, DDD e chaves auxiliares.
- Foram analisadas distribuições de idade, tempo de permanência e consumo/duração em algumas variáveis.
- Foi calculada a distribuição da target em quantidade e percentual no conjunto de treino.
- As flags binárias foram analisadas em relação à target por meio de:
  - percentual e quantidade de observações com valor `1`;
  - taxa de churn para os valores `0` e `1`;
  - lift entre as taxas;
  - diferença absoluta em pontos percentuais.
- Flags com pouca diferenciação univariada foram identificadas como candidatas à remoção quando a diferença absoluta era menor ou igual a `0,10 ponto percentual` e o lift estava entre `0,90` e `1,10`.
- Essas features foram somente sinalizadas como candidatas; ainda não houve remoção efetiva no fluxo atual.

## Ferramentas

- Python 3.12
- pandas
- Jupyter Notebook
- Visual Studio Code
