# Índice das evidências

O conjunto principal de resultados é formado pelas saídas salvas de `modelagem_machine_learning.ipynb`, na revisão `9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897` do repositório [ThatsTom/sprint3-mlm](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897). A cópia histórica está em `../fontes/sprint3-mlm/`. Os arquivos deste diretório permitem localizar dados, números, figuras e limites de procedência apresentados no relatório.

## Resultados do notebook

| Arquivo | Conteúdo e origem |
|---|---|
| [metricas_notebook.csv](metricas_notebook.csv) | Transcrição das métricas de teste dos dois classificadores, exibidas na célula 19 |
| [parametros_notebook.json](parametros_notebook.json) | Configuração e seleção de hiperparâmetros preservadas no notebook, com distinção entre F1 de validação cruzada e F1 do holdout |
| [importancia_notebook.csv](importancia_notebook.csv) | Transcrição da tabela de Permutation Importance da célula 27 |
| [inventario_dataset.json](inventario_dataset.json) | Dimensões do CSV, contagens de classes e valores ausentes por coluna |
| [indice_figuras.csv](indice_figuras.csv) | Relação entre cada imagem extraída, índice da célula de origem e hash SHA-256 |
| `figuras_notebook/` | PNGs das saídas gráficas incorporadas ao notebook, sem reexecução das células |
| [divergencias_artefatos.md](divergencias_artefatos.md) | Comparação documental entre notebook e arquivos auxiliares, critério de adoção do conjunto principal e limitações do histórico |
| [historico_sprint3.txt](historico_sprint3.txt) | Registro dos commits pertinentes à revisão fixa e à presença histórica dos artefatos |
| [manifesto_sha256.csv](manifesto_sha256.csv) | Inventário de integridade dos arquivos do pacote final, com caminhos e hashes SHA-256 |

Os índices de célula começam em zero. As figuras do relatório correspondem à comparação das métricas (célula 20), matrizes de confusão (22 e 23), curvas ROC (25) e importância das variáveis (28). A figura de tuning preservada na célula 17 também está disponível para consulta. Os valores transcritos mantêm a precisão exibida nas saídas históricas.

Os PNGs originais de `../fontes/sprint3-mlm/resultados/` foram preservados e conferidos. Para assegurar a ligação direta entre texto, números e gráficos, as figuras do relatório foram extraídas das saídas do próprio notebook. A preservação dos CSVs e do JSON históricos não significa que seus valores tenham sido adotados na análise principal: esses arquivos registram divergências na Random Forest, descritas no documento correspondente.

## Contexto AgriShield

Os arquivos abaixo se referem exclusivamente à aplicação AgriShield, revisão `a88d79239f43a9f7acad8a089f18ae2b3066ec0d`. Eles não descrevem o dataset de treinamento IoT. O conteúdo agregado permanece referente a **25/11/2026**.

| Arquivo | Conteúdo |
|---|---|
| [agrishield/supabase_snapshot_2026-11-25.json](agrishield/supabase_snapshot_2026-11-25.json) | Metadados, contagens, parâmetros e estatísticas agregadas do recorte histórico |
| [agrishield/contagens_tabelas.csv](agrishield/contagens_tabelas.csv) | Contagens das 12 tabelas da aplicação |
| [agrishield/historico_git.txt](agrishield/historico_git.txt) | Histórico e identificação da revisão da aplicação |
| [agrishield/manifesto_fontes.csv](agrishield/manifesto_fontes.csv) | Manifesto histórico das fontes AgriShield, com caminhos do repositório, hashes e URLs permanentes |

O manifesto AgriShield foi mantido integralmente e também aponta para arquivos do repositório que não estão incluídos neste pacote. Ele documenta a procedência histórica da aplicação; o inventário dos arquivos efetivamente incluídos na entrega é `manifesto_sha256.csv`. A descrição dos índices e da interpretação por LLM está em [../anexos/contexto_agrishield.md](../anexos/contexto_agrishield.md).

O manifesto SHA-256 lista os demais arquivos do pacote; ele não inclui o próprio arquivo.

As cópias históricas e as transcrições permitem consultar as evidências sem treinar modelos, gerar novas predições ou atualizar o banco da aplicação. As verificações de contagem e integridade são documentais e não constituem novos experimentos de Machine Learning.
