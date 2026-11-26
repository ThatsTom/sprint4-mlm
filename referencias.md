# Referências documentais

As referências a seguir correspondem às fontes utilizadas no relatório. Os links de código e dados apontam para revisões fixas. Consulta das fontes on-line: 26/11/2026.

## Estudo de Machine Learning da Sprint 3

**[1] EQUIPE DO PROJETO. Sprint 3 - Modelagem de Machine Learning.** Repositório e README, revisão `9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897`. [Repositório permanente](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897) e [README](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/README.md). Cópia local: `fontes/sprint3-mlm/README.md`.

**[2] EQUIPE DO PROJETO. Modelagem de Machine Learning.** Notebook com código e saídas preservadas, na mesma revisão. [Notebook permanente](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/modelagem_machine_learning.ipynb). Cópia local: `fontes/sprint3-mlm/modelagem_machine_learning.ipynb`. Fonte principal das métricas, hiperparâmetros, importâncias e figuras do relatório. Os índices das células são contados a partir de zero.

**[3] EQUIPE DO PROJETO. Resumo dos resultados.** Resumo textual, na mesma revisão. [RESUMO_RESULTADOS.md](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/RESUMO_RESULTADOS.md). Cópia local: `fontes/sprint3-mlm/RESUMO_RESULTADOS.md`.

**[4] EQUIPE DO PROJETO. Dados IoT ML.** Dataset sintético com 1.400 observações e 13 colunas, incluindo o alvo, na mesma revisão. [data/dados_iot_ml.csv](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/data/dados_iot_ml.csv). Cópia local: `fontes/sprint3-mlm/data/dados_iot_ml.csv`.

**[5] EQUIPE DO PROJETO. Gerador do dataset.** Código de simulação das variáveis e construção probabilística do alvo, na mesma revisão. [src/gerar_dados.py](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/src/gerar_dados.py). Cópia local: `fontes/sprint3-mlm/src/gerar_dados.py`.

**[6] EQUIPE DO PROJETO. Funções de modelagem.** Código de preparação, treinamento, avaliação e exportação, na mesma revisão. [src/modelagem.py](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/src/modelagem.py). Cópia local: `fontes/sprint3-mlm/src/modelagem.py`.

## Contexto da aplicação AgriShield

**[7] EQUIPE AGRISHIELD. AgriShield - documentação e implementação.** Revisão `a88d79239f43a9f7acad8a089f18ae2b3066ec0d`. [Repositório permanente](https://github.com/ThatsTom/agrishield/tree/a88d79239f43a9f7acad8a089f18ae2b3066ec0d) e [README](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/README.md). O contexto de persistência está no [esquema SQL](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/supabase/schema.sql); os cálculos estão nos [módulos de exposição](https://github.com/ThatsTom/agrishield/tree/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/backend/exposicao), incluindo a [agregação dos perigos](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/backend/exposicao/agregacao_perigos.py) e a [política de exposição](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/backend/exposicao/politica.py).

**[8] EQUIPE AGRISHIELD. Insights e LLM.** Documentação do contexto, da inferência e dos limites dos textos gerados, na mesma revisão da aplicação. [sobre_o_projeto/INSIGHTS_E_LLM.md](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/sobre_o_projeto/INSIGHTS_E_LLM.md).

**[9] EQUIPE AGRISHIELD. Snapshot agregado do Supabase de 25/11/2026.** Retrato histórico de metadados, contagens, parâmetros e agregações. Arquivos locais: `evidencias/agrishield/supabase_snapshot_2026-11-25.json` e `evidencias/agrishield/contagens_tabelas.csv`. A interpretação do escopo está em [anexos/contexto_agrishield.md](anexos/contexto_agrishield.md). Esses dados não são fontes de treinamento dos classificadores IoT.

## Artefatos e histórico de resultados

**[10] EQUIPE DO PROJETO. Arquivos auxiliares de resultados.** Revisão fixa da Sprint 3. [Diretório resultados](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/resultados), incluindo [métricas](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/resultados/metricas_modelos.csv), [hiperparâmetros](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/resultados/melhores_hiperparametros.json) e [importância das variáveis](https://github.com/ThatsTom/sprint3-mlm/blob/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/resultados/importancia_variaveis.csv). Cópias locais em `fontes/sprint3-mlm/resultados/`. A divergência dos CSVs e do JSON em relação ao notebook está descrita em [evidencias/divergencias_artefatos.md](evidencias/divergencias_artefatos.md).

**[11] EQUIPE DO PROJETO. Histórico da revisão da Sprint 3.** [Histórico na revisão fixa](https://github.com/ThatsTom/sprint3-mlm/commits/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897/), incluindo o commit `cccdd7b`, de 30/08/2026. Registro local: `evidencias/historico_sprint3.txt`. Os artefatos já coexistiam nesse commit; o histórico disponível não determina a ordem nem o ambiente das execuções que originaram os conjuntos divergentes.

As tabelas do relatório transcrevem saídas históricas e identificam sua origem no notebook. A procedência das figuras está em `evidencias/indice_figuras.csv`; o inventário de integridade do pacote está em `evidencias/manifesto_sha256.csv`. Nenhum resultado de treinamento foi produzido nesta entrega.
