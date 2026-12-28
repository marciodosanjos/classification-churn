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

- A separação entre treinamento e teste foi realizada de forma **temporal**, utilizando a variável `data_corte`.
- Não foi utilizado split aleatório, pois os registros possuem caráter histórico e o objetivo é simular o cenário real de previsão de churn em um período futuro.
- O mês mais recente disponível em `data_corte` foi reservado integralmente como conjunto de teste.
- O conjunto de treinamento utiliza aproximadamente os oito meses anteriores ao mês de teste.
- Após a separação foram construídos `X_train`, `X_test`, `y_train` e `y_test`.
- `churn_vol_30d` foi usada como target e removida das features.
- `data_churn` e `tipo_saida` foram excluídas das features por serem variáveis auxiliares com risco de leakage.
- Operações que aprendem parâmetros dos dados, como imputação estatística, escalonamento, thresholds estatísticos e seleção de features, devem ser ajustadas somente no conjunto de treino e depois aplicadas ao teste.
- Sempre que `df_clean` for alterado, o split deve ser reexecutado para que os conjuntos de treino e teste reflitam a versão mais recente dos dados.

### 6. Tratamento de valores inválidos, sentinelas e inconsistências

Foram aplicadas regras determinísticas de domínio e consistência antes da modelagem.

#### Valores negativos ou fora de domínio

- `idade`: o código atual mantém valores entre `0` e `120`; valores acima de `120` são transformados em nulos. Não há imputação por mediana nessa etapa.
- `tenure_meses`: valores negativos foram transformados em nulos.
- `desconto_promocional`: valores negativos foram transformados em nulos.
- `minutos_voz_total`, `minutos_on_net`, `minutos_off_net` e `minutos_fixo`: valores negativos foram transformados em nulos.
- `duracao_media_chamada`: valores negativos foram transformados em nulos.
- `tempo_resolucao_medio`: valores negativos foram transformados em nulos.
- `voz_media_3m` e `voz_media_6m`: valores negativos foram transformados em nulos.
- `dados_gb_mes`, `dados_gb_4g` e `dados_gb_5g`: valores negativos foram transformados em nulos.

#### Valores sentinela

- `dias_ate_resolucao_ultima_ordem = 9999` foi identificado como valor sentinela e transformado em `NaN`.
- `nps = 99` foi identificado como sentinela fora da escala válida de NPS e transformado em `NaN`.
- A flag `nps_missing` foi criada durante a investigação, mas posteriormente removida por baixa frequência e pouca evidência preditiva isolada.

#### Validação e reconstrução de features derivadas

Foram encontradas inconsistências em variáveis derivadas de médias móveis de três meses.

- `voz_razao_mes_vs_media_3m` foi reconstruída como `minutos_voz_total / voz_media_3m`.
  - Como a média de três meses inclui o mês atual, foi validada a condição `voz_media_3m >= minutos_voz_total / 3`.
  - Médias matematicamente impossíveis foram transformadas em `NaN`.
  - Divisões por médias menores ou iguais a zero foram mantidas como `NaN`.

- `dados_razao_mes_vs_media_3m` foi reconstruída como `dados_gb_mes / dados_media_3m`.
  - Foi validada a condição `dados_media_3m >= dados_gb_mes / 3`.
  - Médias inconsistentes foram transformadas em `NaN`.
  - Divisões por médias menores ou iguais a zero foram mantidas como `NaN`.

- `dias_uso_razao_mes_vs_media_3m` foi reconstruída como `dias_com_uso_dados / dias_uso_media_3m`.
  - Foi validada a condição `dias_uso_media_3m >= dias_com_uso_dados / 3`.
  - Médias inconsistentes foram transformadas em `NaN`.
  - Casos com média igual a zero permanecem sem razão definida (`NaN`).

#### Consistência entre consumo total e componentes

- Foram investigados registros em que `dados_gb_4g > dados_gb_mes`.
- Após o tratamento dos valores negativos, as diferenças residuais observadas foram pequenas, com máximo de aproximadamente 3% nos casos analisados.
- Essas diferenças foram consideradas compatíveis com pequenas diferenças de agregação, arredondamento ou janela de contabilização e não receberam correção adicional.

#### Padronização e regras semânticas adicionais

- `nome_plano` foi normalizado com remoção de espaços externos, conversão para maiúsculas e padronização de espaços/underscores.
- Para `pct_ilimitado_apps_consumido`, foi criada a flag `teve_apps_ilimitados`; os nulos foram preenchidos com `0` quando associados à ausência do benefício.
- `origem_portabilidade` recebeu a categoria `"desconhecida"` nos valores ausentes.
- `motivo_ultimo_contato` recebeu a categoria `"desconhecido"` nos valores ausentes.

> **Atenção:** no código atual, `teve_reajuste` é criada com `pct_reajuste_ultimo.isna()`. Portanto, valor `1` representa ausência do valor original, e não literalmente “teve reajuste”. O nome ou a lógica dessa flag deve ser revisado para evitar interpretação invertida.

### 7. Análise exploratória, variabilidade e outliers

A análise exploratória foi ampliada para avaliar distribuição, relação com o target, baixa variabilidade, variáveis categóricas, nulos e outliers.

#### Distribuição da target

- Foi calculada a distribuição de `churn_vol_30d` em quantidade e percentual.
- O conjunto é fortemente desbalanceado, com churn próximo de 1% e aproximadamente 90 clientes sem churn para cada cliente com churn no treino.
- As taxas de churn de treino e teste foram comparadas para verificar a estabilidade temporal entre os períodos.

#### Distribuição das variáveis numéricas e valores extremos

- Identificadores e colunas auxiliares foram excluídos da análise numérica.
- Variáveis binárias foram separadas das demais numéricas.
- Para as numéricas não binárias foram calculados:
  - média;
  - mediana;
  - desvio-padrão;
  - skewness;
  - skewness absoluta;
  - percentual de zeros.
- A assimetria foi classificada de forma exploratória e usada apenas como prioridade de investigação, não como regra automática de remoção.
- A concentração de zeros foi analisada porque várias distribuições fortemente assimétricas são explicadas por muitos registros iguais a zero.
- Valores extremos foram avaliados por quantis e comparados com variáveis relacionadas para verificar coerência interna.

Foram investigadas e consideradas coerentes, sem remoção apenas por skewness/extremos, variáveis como:

- `dados_gb_mes`;
- `dados_gb_4g`;
- `dados_gb_5g`;
- `media_gb_dia_ativo`;
- `pico_gb_dia`;
- `gb_excedente`;
- `custo_por_gb_efetivo`;
- `dados_media_3m`;
- `pct_franquia_usada`;
- `razao_uso_vs_franquia_3m`;
- `qtd_quedas_chamada_30d`.

#### Relação das variáveis numéricas com churn

Para variáveis numéricas não binárias:

- foram comparadas as medianas entre churn e não churn;
- a diferença entre medianas foi normalizada pelo IQR (`difference_iqr`) para facilitar a comparação entre escalas diferentes.

Entre as variáveis que apresentaram diferenças relevantes nessa análise estão:

- `qtd_linhas_titular`;
- `contatos_call_center_90d`;
- `dados_meses_consec_queda`;
- `voz_meses_consec_queda`;
- `razao_contatos_vs_media_base`;
- `dias_sem_uso_consecutivos`.

Para variáveis binárias foram calculados:

- taxa de churn com valor `0`;
- taxa de churn com valor `1`;
- diferença em pontos percentuais;
- lift.

Destaques observados:

- `flag_contato_cancelamento_30d`: lift de aproximadamente `18,8x`;
- `flag_consulta_portabilidade`: aproximadamente `8,1x`;
- `flag_oferta_recusada_recente`: aproximadamente `6,6x`;
- `flag_outras_linhas_ja_sairam`: aproximadamente `3,8x`.

#### Análise de baixa variabilidade

Foi criado um mapa de variabilidade contendo:

- variância;
- desvio-padrão;
- número de valores únicos;
- Q5, Q25, Q75 e Q95;
- IQR;
- amplitude central de 90%;
- percentual do valor dominante (`dominant_pct`);
- percentual de zeros;
- percentil da variância.

Como as variáveis possuem escalas diferentes, a variância bruta foi utilizada apenas como diagnóstico e ranking, não como threshold automático de exclusão.

Também foram identificadas:

- variáveis constantes (`n_unique <= 1`);
- variáveis quase constantes (`dominant_pct >= 99%`).

As variáveis quase constantes foram avaliadas em relação ao target antes de qualquer remoção.

- `flag_contato_cancelamento_30d` foi mantida apesar da baixa variância, pois apresenta forte associação com churn.
- `nps_missing` foi removida após apresentar apenas 197 registros positivos e pouca evidência preditiva isolada.

#### Análise de variáveis categóricas

Foram avaliados:

- número de valores únicos (`nunique`);
- frequências (`value_counts`);
- percentual de nulos;
- alta cardinalidade;
- categorias raras com frequência inferior a 1%;
- possíveis inconsistências de texto por espaços e capitalização;
- taxa de churn por categoria;
- lift em relação à taxa média de churn.

Principais observações:

- `municipio` apresentou alta cardinalidade, com 2.115 categorias e grande concentração de categorias raras;
- também foram identificadas categorias raras em `uf`, `canal_aquisicao`, `marca_aparelho`, `nome_plano` e `tipo_pessoa`;
- a comparação entre valores originais e valores normalizados indicou possíveis inconsistências em `uf`, `marca_aparelho`, `canal_aquisicao` e `tipo_pessoa`;
- `pais` possui apenas uma categoria (`BR`) e é constante;
- `motivo_ultimo_contato = cancelamento` apresentou churn de aproximadamente `7,19%`, com lift de aproximadamente `6,6x`;
- `cobertura_no_cep = 3G_ou_menos` também apresentou churn acima da taxa média com volume relevante;
- rankings de categorias utilizaram um mínimo exploratório de 100 registros para reduzir resultados instáveis em categorias muito pequenas.

#### Análise de nulos

- Foi criado um ranking por quantidade e percentual de valores ausentes.
- `origem_portabilidade` e `motivo_ultimo_contato` foram analisadas individualmente por apresentarem percentuais de ausência mais relevantes.
- A ausência de `origem_portabilidade` apresentou taxa de churn muito próxima à dos registros preenchidos, não justificando uma flag específica de missing.
- As demais variáveis com percentuais menores de ausência foram mantidas para tratamento posterior no pipeline, especialmente as numéricas que dependerão de imputação ajustada apenas no treino.
- MCAR, MAR e MNAR foram considerados conceitualmente, mas não foi realizada classificação formal dos mecanismos de ausência nesta etapa.

#### Análise de outliers

- Foi realizada uma triagem pelo método do IQR somente para variáveis numéricas não binárias.
- O IQR foi calculado como `Q3 - Q1`, com limites `Q1 - 1,5 × IQR` e `Q3 + 1,5 × IQR`.
- Variáveis com `IQR = 0` foram excluídas dessa triagem, pois o método classificaria qualquer valor diferente da concentração central como outlier.
- Foram calculados `outlier_count` e `outlier_pct` para produzir um ranking de investigação.
- Valores identificados pelo IQR são tratados como candidatos à investigação, e não como erros automáticos.
- A próxima etapa é comparar a taxa de churn entre outliers e não outliers antes de decidir por manutenção, transformação, cap/winsorization ou remoção.

## Ferramentas

- Python 3.12
- pandas
- Jupyter Notebook
- Visual Studio Code
