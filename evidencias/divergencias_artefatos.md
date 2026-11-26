# Resultados preservados da Sprint 3

A referência principal é o notebook `fontes/sprint3-mlm/modelagem_machine_learning.ipynb`, na revisão `9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897`. Os índices de célula começam em zero. As tabelas `metricas_notebook.csv` e `importancia_notebook.csv` transcrevem os valores com as quatro casas decimais exibidas nas células 19 e 27. O arquivo `parametros_notebook.json` registra a configuração e o F1 médio de validação cruzada da célula 15, separando-os do resultado de teste.

| Evidência da Random Forest | Notebook e conjunto usado no relatório | Arquivos auxiliares originais |
|---|---|---|
| Accuracy | 0,6929 | 0,6929 |
| Precision | 0,6348 | 0,6325 |
| Recall | 0,6239 | 0,6325 |
| F1 do holdout | 0,6293 | 0,6325 |
| ROC-AUC | 0,7319 | 0,7487 |
| Profundidade máxima | `None` | 4 |
| Número de árvores | 300 | 300 |
| Mínimo de registros por folha | 6 | 6 |
| Primeira variável por Permutation Importance | Perda de pacotes, 0,0430 | Criptografia ativa, aproximadamente 0,0543 |

Os auxiliares comparados são `resultados/metricas_modelos.csv`, `resultados/melhores_hiperparametros.json` e `resultados/importancia_variaveis.csv`, mantidos na cópia histórica em `fontes/sprint3-mlm/`. As métricas da Regressão Logística coincidem nos dois conjuntos. O F1 médio de 0,5931 registrado no notebook corresponde à seleção por validação cruzada da Random Forest, não ao holdout.

O resumo textual e as figuras originais do repositório são coerentes com as saídas do notebook. As matrizes registram 133/30/51/66 para a Regressão Logística e 121/42/44/73 para a Random Forest, na ordem VN/FP/FN/VP. A legenda ROC da Random Forest mostra AUC 0,73 e a figura de tuning destaca `depth=None`, `leaf=6`, `n=300`. No relatório, as figuras foram extraídas diretamente das saídas salvas do notebook.

Notebook, dados, CSVs, JSON e PNGs foram adicionados juntos no commit `cccdd7b64362931342a7eeb89d11638573854cd8`, de 30/08/2026. A revisão `9e5bfbd`, de 01/09/2026, alterou somente o README. O histórico disponível não permite identificar a execução de origem de cada conjunto nem explicar a causa da diferença.

A divergência permanece como limitação de versionamento. Os arquivos históricos foram preservados integralmente. O relatório utiliza um único conjunto de métricas, parâmetros, importâncias e figuras: o das saídas salvas no notebook.

Fonte permanente: [revisão da Sprint 3](https://github.com/ThatsTom/sprint3-mlm/tree/9e5bfbd22c6e6b74a4570c39d1b61ecbaa061897). Histórico local: `historico_sprint3.txt`.
