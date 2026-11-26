# 4º Entregável - Modelagem de Machine Learning

**Curso:** Tecnologia em Inteligência Artificial  
**Disciplina:** Machine Learning & Modelling  
**Projeto:** Classificação de risco IoT e contexto da solução AgriShield - desafio SOMPO  
**Data:** 26 de novembro de 2026

| Integrante | RM |
|---|---|
| Matheus Guerra dos Santos | 572694 |
| Luiz Henrique de Paiva Alves Pinto | 572177 |
| Victor Hugo Mielle Bernardes da Silva | 571138 |
| Thomas Ribeiro de Holanda | 570446 |
| Matheus Rodrigue de Carvalho Pedro | 571106 |

## 1. Problema e solução proposta

### 1.1 Problema e objetivo

Dispositivos IoT podem apresentar sinais de instabilidade operacional ou de vulnerabilidade, como perda de pacotes, falhas de autenticação e ausência de criptografia. Analisar cada sinal isoladamente dificulta identificar quais observações merecem acompanhamento. O estudo da Sprint 3 aborda esse problema por meio de uma classificação binária: distinguir observações de risco normal, representadas por `0`, de observações de alto risco, representadas por `1`. [1-3]

Nosso objetivo foi construir e comparar dois classificadores, Regressão Logística e Random Forest, utilizando atributos operacionais e de segurança. O fluxo desenvolvido inclui preparação de dados numéricos e categóricos, treinamento, seleção de hiperparâmetros, avaliação em uma amostra reservada e interpretação das variáveis. Nesta Sprint 4, consolidamos a metodologia e os resultados já preservados, sem novos treinamentos ou experimentos.

Para a SOMPO, uma classificação desse tipo poderia apoiar a priorização de situações que exigem análise técnica em ambientes conectados. Essa contribuição é potencial: o estudo usa dados sintéticos e não mede redução de sinistros, economia financeira ou melhoria de precificação. A classe `risco_alto` representa o cenário simulado, não a ocorrência comprovada de um sinistro segurado.

### 1.2 Relação com o AgriShield

O AgriShield apresenta uma proposta mais ampla de apoio à análise de propriedades e maquinário agrícola. A aplicação reúne cadastro, clima, contexto territorial e inventário, calcula indicadores de exposição e oferece interpretações em linguagem natural. Seu núcleo numérico utiliza regras e índices determinísticos; os briefings usam uma LLM pré-treinada por inferência. [7-9]

| Componente | Pergunta que procura responder | Abordagem documentada |
|---|---|---|
| Estudo IoT da Sprint 3 | Uma observação apresenta alto risco na simulação? | Classificação supervisionada com alvo binário |
| Indicadores do AgriShield | Quais condições operacionais e agroclimáticas merecem atenção? | Regras, parâmetros e índices de exposição |
| Insights do AgriShield | Como explicar o contexto disponível ao analista? | Interpretação por LLM com contexto estruturado |

Os projetos compartilham o interesse em organizar informações para apoiar a análise de risco, mas trabalham com dados e objetivos diferentes. Não há evidência documental de integração dos classificadores IoT ao AgriShield. Assim, os resultados preditivos apresentados neste relatório pertencem ao estudo da Sprint 3; as informações da aplicação complementam o contexto do desafio.

### 1.3 Alcance do protótipo

O protótipo permite discutir decisões de modelagem e o custo de diferentes erros de classificação. Seu uso acadêmico não equivale a uma solução validada para decisão operacional ou atuarial. O relatório apresenta o que os resultados permitem concluir dentro da simulação e as condições necessárias para uma avaliação futura com dados reais.

<!-- pagebreak -->

## 2. Preparação dos dados e modelagem

### 2.1 Dataset utilizado

O arquivo `data/dados_iot_ml.csv`, na revisão `9e5bfbd` do repositório da Sprint 3, contém **1.400 observações sintéticas**, 12 variáveis explicativas e o alvo binário `risco_alto`. São oito entradas numéricas e quatro categóricas. As contagens do CSV coincidem com as saídas de inspeção salvas no notebook. [2, 4]

| Grupo | Variáveis e significado |
|---|---|
| Ambiente operacional | `temperatura_c` (°C) e `umidade_pct` (%) |
| Comunicação | `perda_pacotes_pct` (%), `latencia_ms` (ms) e `trafego_saida_kbps` (kbps) |
| Segurança e processamento | `tentativas_login_falhas` (contagem), `idade_firmware_dias` (dias) e `consumo_cpu_pct` (%) |
| Categorias | `criptografia_ativa` (sim/não), `protocolo` (MQTT/CoAP/HTTP), `rede` (corporativa/iot_isolada/visitantes) e `tipo_equipamento` (sensor/camera/gateway/atuador) |
| Alvo | `risco_alto`: 0 = normal; 1 = alto risco |

| Classe | Observações | Percentual |
|---|---:|---:|
| Normal (0) | 815 | 58,21% |
| Alto risco (1) | 585 | 41,79% |
| Total | 1.400 | 100,00% |

A inspeção registrada no notebook examinou dimensões, primeiras linhas, tipos, quantidade de valores únicos e ausências por coluna. Não foram encontrados valores ausentes nas 13 colunas. Por isso, o pipeline utilizado não inclui imputação. A distribuição das classes foi observada antes da divisão dos dados, permitindo verificar sua preservação aproximada no treino e no teste.

### 2.2 Origem sintética e construção do alvo

Os registros foram gerados por `src/gerar_dados.py`, com distribuições probabilísticas para simular atributos de dispositivos e semente 42. Não são medições de equipamentos em operação nem registros de sinistros reais. [5]

O gerador combina as variáveis em um valor intermediário, com contribuições de temperatura elevada, umidade baixa, perda de pacotes, latência, falhas de login, idade do firmware, uso de CPU, tráfego e categorias. A ausência de criptografia e determinadas categorias também acrescentam contribuição. Em seguida, adiciona ruído normal com desvio padrão 0,55, aplica a função logística e sorteia o alvo por uma distribuição de Bernoulli com a probabilidade calculada.

Esse processo faz com que observações semelhantes possam receber classes diferentes. Portanto, o alvo não é uma regra determinística aplicada diretamente a um limiar fixo. Ainda assim, suas relações foram definidas pelo próprio gerador: o desempenho avalia a aprendizagem desse cenário artificial, sem comprovar representatividade do comportamento de dispositivos reais.

<!-- pagebreak -->

### 2.3 Preparação e prevenção de vazamento

Separamos `X`, com as 12 entradas, de `y`, com o alvo. A coluna `risco_alto` foi excluída das variáveis explicativas. O CSV não contém um score pronto de risco entre as entradas; o valor intermediário usado no gerador também não é fornecido aos classificadores. Isso evita entregar diretamente a resposta que o modelo deveria aprender. [2, 6]

Nas oito variáveis numéricas, o `StandardScaler` centraliza e ajusta a escala dos valores. Essa transformação é especialmente útil à Regressão Logística, pois temperatura, tráfego e contagens possuem unidades e amplitudes distintas. As quatro variáveis categóricas recebem `OneHotEncoder`, que cria indicadores binários sem estabelecer uma ordem artificial entre categorias. A opção `handle_unknown="ignore"` permite tratar categorias não vistas durante o ajuste sem interromper a transformação.

O `ColumnTransformer` aplica cada transformação ao grupo correto. O pré-processamento e o estimador ficam dentro de um `Pipeline`: as transformações são ajustadas nos dados de treinamento e reaplicadas ao teste. Na busca com validação cruzada, esse ajuste ocorre dentro de cada fold de treinamento. Assim, estatísticas do teste e dos folds de validação não são usadas para ajustar o pré-processamento.

### 2.4 Modelos, treinamento e validação

A Regressão Logística foi o modelo de referência, com `max_iter=2000` e `random_state=42`. Ela permite avaliar quanto uma fronteira linear no espaço transformado consegue separar as classes. A Random Forest combina árvores de decisão, capturando relações não lineares e interações. Foi configurada com `class_weight="balanced"`, que ajusta o peso das classes durante o treinamento, e a mesma semente 42. A padronização foi mantida nos dois pipelines para organizar o mesmo fluxo de preparação, embora as árvores não dependam de escalas comparáveis da mesma forma que o modelo linear.

O holdout estratificado reservou **1.120 registros para treino (80%)** e **280 para teste (20%)**, com `random_state=42` e `stratify=y`. As proporções de alto risco ficaram em 41,79% nos dois subconjuntos. O teste permaneceu fora da seleção de hiperparâmetros. [2]

| Parâmetro da Random Forest | Valores da grade | Melhor configuração no notebook |
|---|---|---|
| `n_estimators` | 150 e 300 árvores | 300 |
| `max_depth` | 4, 7 e `None` | `None` |
| `min_samples_leaf` | 1, 3 e 6 registros | 6 |

O `GridSearchCV` comparou as 18 combinações com **cinco folds somente no treino**, usando F1 como critério de seleção. Esse critério combina precision e recall, em vez de privilegiar apenas o total de acertos. O melhor F1 médio da validação cruzada foi **0,5931**. Após a seleção, o melhor pipeline foi ajustado no conjunto de treinamento e avaliado no holdout. Seu F1 no teste foi **0,6293**; são medidas obtidas em etapas e amostras diferentes, não resultados intercambiáveis.

### 2.5 Interpretação e dados da aplicação

A interpretação utiliza Permutation Importance na Random Forest ajustada: cada variável original é embaralhada no holdout, com 15 repetições, `random_state=42` e métrica ROC-AUC. A queda média de AUC indica quanto o modelo depende daquela informação. Como essa análise usa o teste, seus resultados descrevem esse recorte e não devem orientar ajustes posteriores avaliados na mesma amostra.

As tabelas agroclimáticas e cadastrais do AgriShield pertencem a outro fluxo. O recorte de 25/11/2026 registra 12 tabelas, 17 propriedades e 504 observações climáticas em 14 propriedades. Elas não compõem o CSV sintético utilizado no treinamento IoT. O anexo de contexto descreve essa persistência separadamente. [8, 9]

<!-- pagebreak -->

## 3. Resultados e avaliação

### 3.1 Comparação no holdout

Adotamos como referência as saídas salvas do notebook na revisão fixa da Sprint 3, acompanhadas das figuras incorporadas ao próprio arquivo. A classe positiva é alto risco (`1`). A tabela apresenta os valores com quatro casas decimais, como no notebook. [2, 3]

| Modelo | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0,7107 | 0,6875 | 0,5641 | 0,6197 | 0,7558 |
| Random Forest ajustada | 0,6929 | 0,6348 | 0,6239 | 0,6293 | 0,7319 |

Fonte: notebook `modelagem_machine_learning.ipynb`, célula 19, revisão `9e5bfbd`; tabela transcrita em `evidencias/metricas_notebook.csv`.

Accuracy mede a proporção total de acertos. Precision indica quantas previsões de alto risco estavam corretas. Recall indica quantos casos positivos foram identificados. F1 é a média harmônica de precision e recall. ROC-AUC avalia a discriminação ao variar o limiar, a partir dos escores produzidos pelo modelo; não mede calibração probabilística.

![Figura 1. Comparação das métricas no holdout. Fonte: saída gráfica da célula 20 do notebook, revisão 9e5bfbd.](evidencias/figuras_notebook/comparacao_metricas.png)

A Regressão Logística apresentou maior accuracy, precision e ROC-AUC. A Random Forest teve maior recall e F1, com vantagem de aproximadamente 5,98 pontos percentuais no recall e 0,0096 no F1. Isso indica um compromisso entre identificar mais positivos e aumentar os alertas incorretos, detalhado nas matrizes de confusão. As diferenças observadas não demonstram superioridade geral ou significância estatística.

<!-- pagebreak -->

### 3.2 Matrizes de confusão e custo dos erros

As matrizes abaixo usam classe real nas linhas e previsão nas colunas. A classe 0 é normal e a classe 1 é alto risco. Os valores foram lidos das figuras preservadas no notebook, sem novas predições. [2]

![Figura 2. Matriz de confusão da Regressão Logística. Fonte: célula 22 do notebook, revisão 9e5bfbd.](evidencias/figuras_notebook/matriz_confusao_logistica.png)
![Figura 3. Matriz de confusão da Random Forest ajustada. Fonte: célula 23 do notebook, revisão 9e5bfbd.](evidencias/figuras_notebook/matriz_confusao_random_forest.png)

| Resultado no teste | Regressão Logística | Random Forest |
|---|---:|---:|
| Normal identificado corretamente (VN) | 133 | 121 |
| Normal classificado como alto risco (FP) | 30 | 42 |
| Alto risco classificado como normal (FN) | 51 | 44 |
| Alto risco identificado corretamente (VP) | 66 | 73 |
| Total | 280 | 280 |

O teste contém 163 casos normais e 117 de alto risco. A Regressão Logística acertou 199 observações; a Random Forest acertou 194. A primeira identificou 66 dos 117 positivos, enquanto a segunda identificou 73. Em contrapartida, os falsos positivos passaram de 30 para 42.

Assim, a Random Forest deixou de perder sete casos de alto risco nesse holdout, ao custo de 12 alertas incorretos adicionais em relação à Regressão Logística. Se perder um caso relevante tiver custo maior, o recall pode receber mais peso. Se a capacidade de investigar alertas for limitada, precision e quantidade de falsos positivos também precisam orientar a escolha. O estudo não dispõe de custos financeiros observados para definir essa preferência pela SOMPO.

### 3.3 Coerência dos indicadores

As contagens explicam o F1 e o recall apresentados: na Random Forest, por exemplo, o recall é 73/117 = 0,6239 e a precision é 73/115 = 0,6348. Essa correspondência permite relacionar os indicadores aos tipos de erro, evitando decidir apenas pelo maior número em uma coluna.

<!-- pagebreak -->

### 3.4 Curvas ROC

A ROC relaciona a taxa de verdadeiros positivos com a taxa de falsos positivos ao variar o limiar de classificação. A diagonal representa a referência de ordenação aleatória. Os dois modelos apresentam AUC acima de 0,5 neste teste sintético. A Regressão Logística alcança 0,7558, contra 0,7319 da Random Forest. [2]

![Figura 4. Curvas ROC no conjunto de teste. A legenda original arredonda a AUC para duas casas decimais. Fonte: célula 25 do notebook, revisão 9e5bfbd.](evidencias/figuras_notebook/curvas_roc.png)

O resultado favorece a Regressão Logística na discriminação global do recorte. Isso é compatível com a Random Forest ter recall maior no ponto de operação usado para as matrizes: a curva resume vários limiares, enquanto recall e precision da tabela correspondem às classes retornadas por `predict` na configuração preservada.

Uma AUC maior não demonstra que as probabilidades estejam calibradas nem define o melhor limiar para uma operação real. Essas questões exigiriam uma avaliação específica e uma definição dos custos de falso positivo e falso negativo.

### 3.5 Divergência entre os artefatos

Os arquivos auxiliares registram outro conjunto para a Random Forest: `metricas_modelos.csv` apresenta precision, recall e F1 próximos de 0,6325 e ROC-AUC de 0,7487; `melhores_hiperparametros.json` registra `max_depth=4`. O CSV de importância coloca criptografia na primeira posição, enquanto o notebook coloca perda de pacotes. [10]

O notebook registra `max_depth=None`, 300 árvores e mínimo de seis registros por folha, com as métricas desta seção. Seu resumo textual e as figuras preservadas corroboram esse conjunto. Notebook, CSVs, JSON e PNGs já aparecem juntos no commit `cccdd7b`, de 30/08/2026; o histórico disponível não esclarece a ordem ou o ambiente das execuções que originaram os dois conjuntos. A revisão fixa posterior não resolve essa diferença. [11]

Tratamos a divergência como uma limitação de versionamento. As métricas, os hiperparâmetros, o ranking e as figuras usados na análise vêm do notebook. Os arquivos auxiliares foram mantidos integralmente como fontes históricas, sem combinar seus valores com o conjunto principal ou selecionar os resultados mais favoráveis.

<!-- pagebreak -->

### 3.6 Importância das variáveis

A figura apresenta as dez primeiras variáveis por Permutation Importance na Random Forest do notebook. Os valores medem a queda média da ROC-AUC após embaralhamento no holdout. [2]

![Figura 5. Importância das variáveis na Random Forest ajustada, em queda média de AUC. Fonte: célula 28 do notebook, revisão 9e5bfbd.](evidencias/figuras_notebook/importancia_variaveis.png)

| Variável | Queda média de AUC | Desvio padrão entre repetições |
|---|---:|---:|
| Perda de pacotes | 0,0430 | 0,0148 |
| Tentativas de login falhas | 0,0400 | 0,0089 |
| Temperatura | 0,0379 | 0,0116 |
| Criptografia ativa | 0,0372 | 0,0082 |
| Umidade | 0,0315 | 0,0081 |

Fonte: tabela salva na célula 27; transcrição completa em `evidencias/importancia_notebook.csv`.

O modelo depende principalmente de informações de comunicação, autenticação e condições operacionais nesse cenário. A perda de pacotes e as tentativas de login falhas aparecem nas primeiras posições, mas a variação entre repetições recomenda cautela ao tratar pequenas diferenças como uma ordem estável. Esses desvios não são intervalos de confiança.

A tabela completa também contém importâncias próximas de zero ou negativas para algumas variáveis. Isso pode ocorrer quando embaralhar uma informação não reduz o desempenho naquele recorte; não demonstra um efeito protetor. A importância é específica do modelo e da amostra, não prova causalidade e tampouco valida a utilidade das mesmas variáveis em dispositivos reais.

<!-- pagebreak -->

## 4. Evolução desde a Sprint 3

### 4.1 Base já implementada

A referência da Sprint 3 é o repositório [ThatsTom/sprint3-mlm](https://github.com/ThatsTom/sprint3-mlm), na revisão permanente [9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897). O [notebook principal](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/modelagem_machine_learning.ipynb) já contém inspeção dos dados, pipelines, dois classificadores, holdout estratificado, busca de hiperparâmetros com cinco folds, métricas e interpretação por permutação. [1, 2]

| Aspecto | Implementado na Sprint 3 | Consolidação na Sprint 4 |
|---|---|---|
| Dados e alvo | Base sintética, 12 entradas e alvo probabilístico | Descrição da origem, das contagens e dos limites de representatividade |
| Preparação | Scaling, encoding e pipelines | Explicação da finalidade e da prevenção de vazamento |
| Modelos e validação | Regressão Logística, Random Forest e avaliação reservada | Comparação do compromisso entre os erros e distinção entre F1 de CV e teste |
| Interpretação | Permutation Importance e gráficos | Leitura das variáveis com cautela sobre estabilidade e causalidade |
| Resultados preservados | Notebook e arquivos auxiliares com divergências | Identificação de um conjunto coerente e registro da limitação de versionamento |

### 4.2 Decisões mantidas e relação com a aplicação

Mantivemos as decisões metodológicas documentadas na Sprint 3. A Regressão Logística continua sendo uma referência útil pela simplicidade e pelo desempenho de discriminação observado. A Random Forest permite examinar relações não lineares, e sua seleção por F1 permanece separada do teste final. Não houve alteração dos modelos nem novos experimentos de ML nesta Sprint 4.

O AgriShield, documentado separadamente na revisão `a88d792`, ampliou o contexto da solução com persistência, exposição agroclimática e interpretação por LLM. Seu histórico registra essas funcionalidades, mas elas não são evidência de melhoria preditiva dos classificadores IoT. A existência de código de aplicação também não demonstra que aqueles modelos tenham sido incorporados ao seu fluxo. [7-9]

### 4.3 Aprendizados consolidados

O principal aprendizado da comparação é que um único indicador não resume a escolha do modelo: maior taxa total de acertos pode coexistir com menor identificação de casos positivos. Também ficou clara a necessidade de separar o desempenho durante a seleção de hiperparâmetros do desempenho na amostra final.

A leitura conjunta dos projetos reforça outras duas distinções: um índice definido por regras não é uma probabilidade aprendida, e um texto produzido por LLM não valida o cálculo que explica. Por fim, a divergência entre notebook e arquivos auxiliares mostra por que dados, parâmetros, métricas e figuras precisam estar associados à mesma execução para permitir comparação e reprodução confiáveis.

<!-- pagebreak -->

## 5. Conclusão e melhorias futuras

### 5.1 Conclusões

O estudo demonstrou um fluxo de classificação supervisionada de risco IoT com dados sintéticos: preparação adequada aos tipos de variáveis, comparação de dois algoritmos, seleção de hiperparâmetros restrita ao treino e avaliação no holdout. A documentação da Sprint 4 reúne esses elementos e os relaciona à proposta mais ampla do desafio SOMPO.

No conjunto de resultados do notebook, a Regressão Logística obteve maior accuracy (0,7107), precision (0,6875) e ROC-AUC (0,7558). A Random Forest teve maior recall (0,6239) e F1 (0,6293). Ela identificou mais observações de alto risco, com mais falsos positivos. A escolha entre os modelos depende da prioridade operacional e do custo dos erros; os dados disponíveis não sustentam uma recomendação atuarial ou financeira.

### 5.2 Limitações

A base sintética reflete relações estabelecidas no gerador. Não houve validação com telemetria de dispositivos reais, incidentes observados ou sinistros. Os resultados mostram comportamento dentro dessa simulação e não demonstram generalização para outros equipamentos, redes, períodos ou populações.

O holdout contém 280 observações de uma única divisão aleatória. Não foram preservadas avaliações em outras divisões, validação externa, intervalos de incerteza ou análise de estabilidade. A validação cruzada serviu à seleção da Random Forest no treino, sem substituir uma avaliação externa. A importância por permutação também utiliza o holdout, limitando o uso desse mesmo teste em decisões posteriores de desenvolvimento.

A inconsistência entre os artefatos auxiliares e o notebook limita a reconstrução da execução histórica. No AgriShield, a falta de rótulos de sinistro para calibrar índices e a ausência de avaliação quantitativa dos briefings limitam conclusões sobre desempenho da aplicação. São limitações distintas das métricas disponíveis para a classificação IoT.

### 5.3 Oportunidades de evolução

| Frente | Próximo passo possível | Como avaliar o resultado |
|---|---|---|
| Dados reais | Definir o evento de interesse e reunir telemetria rotulada com contexto e período | Conferir qualidade, representatividade e critérios de rotulagem |
| Generalização | Reservar novos dispositivos, redes ou períodos para avaliação independente | Comparar métricas fora da amostra e sua estabilidade |
| Critério de decisão | Definir custos dos erros e examinar limiares em dados de validação | Medir recall, precision e volume de alertas para o objetivo acordado |
| Probabilidades | Verificar calibração, caso as saídas sejam usadas como probabilidades | Comparar probabilidades estimadas e frequências observadas |
| Rastreabilidade | Vincular dados, versões, parâmetros e resultados a uma execução identificada | Reproduzir o mesmo conjunto sem sobrescrever os registros anteriores |
| Relação com AgriShield | Avaliar se um alvo supervisionado atende a uma necessidade da aplicação | Definir dados compatíveis e comparar com referências adequadas antes de integrar |

Essas oportunidades não foram implementadas nesta entrega e não representam promessa de ganho. Cada avanço dependerá de evidências compatíveis com o uso proposto.

<!-- pagebreak -->

## Referências

[1] EQUIPE DO PROJETO. **Sprint 3 - Modelagem de Machine Learning**. README. Revisão `9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897`. [Repositório permanente](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897).

[2] EQUIPE DO PROJETO. **Modelagem de Machine Learning**. Notebook com código e saídas preservadas. Mesma revisão. Células 4-11: dados e preparação; 13-15: modelos; 19-25: avaliação; 27-28: importância. Os índices de célula começam em zero. [Notebook no GitHub](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/modelagem_machine_learning.ipynb).

[3] EQUIPE DO PROJETO. **Resumo dos resultados**. Mesma revisão. [Resumo preservado](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/RESUMO_RESULTADOS.md).

[4] EQUIPE DO PROJETO. **Dados IoT ML**. Arquivo CSV sintético com 1.400 linhas. Mesma revisão. [Dataset](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/data/dados_iot_ml.csv).

[5] EQUIPE DO PROJETO. **Gerador do dataset**. Código da simulação e do alvo probabilístico. Mesma revisão. [src/gerar_dados.py](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/src/gerar_dados.py).

[6] EQUIPE DO PROJETO. **Funções de modelagem**. Preparação, divisão, treinamento e exportação de resultados. Mesma revisão. [src/modelagem.py](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/src/modelagem.py).

[7] EQUIPE AGRISHIELD. **AgriShield - documentação e implementação**. Revisão `a88d79239f43a9f7acad8a089f18ae2b3066ec0d`. [Repositório permanente](https://github.com/ThatsTom/agrishield/tree/a88d79239f43a9f7acad8a089f18ae2b3066ec0d).

[8] EQUIPE AGRISHIELD. **Insights e LLM**. Contexto, inferência e limites. Mesma revisão. [Documentação do módulo](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/sobre_o_projeto/INSIGHTS_E_LLM.md).

[9] EQUIPE AGRISHIELD. **Snapshot agregado do Supabase**, de 25/11/2026, e anexo **Contexto da aplicação AgriShield**. Arquivos locais: `evidencias/agrishield/supabase_snapshot_2026-11-25.json` e `anexos/contexto_agrishield.md`. Retrato histórico, sem atualização nesta entrega.

[10] EQUIPE DO PROJETO. **Arquivos auxiliares de resultados**. CSV de métricas, JSON de hiperparâmetros, CSV de importância e figuras originais. Mesma revisão da Sprint 3. [Diretório resultados](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/resultados). As diferenças em relação ao notebook são descritas na seção 3.5.

[11] EQUIPE DO PROJETO. **Histórico da revisão Sprint 3**. Commit `cccdd7b`, de 30/08/2026, e revisão fixa `9e5bfbd`. [Histórico no GitHub](https://github.com/ThatsTom/sprint3-mlm/commits/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/). Transcrição local em `evidencias/historico_sprint3.txt`.

As referências on-line foram consultadas em 26/11/2026. As cópias históricas da Sprint 3 estão em `fontes/sprint3-mlm/`. As figuras deste relatório foram extraídas das saídas salvas do notebook; os índices de célula e hashes estão em `evidencias/indice_figuras.csv`. As tabelas consolidadas identificam a fonte e mantêm a precisão exibida no notebook.
