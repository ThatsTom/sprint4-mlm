# Anexo - Contexto da aplicação AgriShield

## Escopo e fontes

O AgriShield é a aplicação mais ampla desenvolvida no desafio SOMPO para reunir informações sobre propriedades rurais, condições ambientais e maquinário. Este anexo descreve esse contexto, com base na revisão [`a88d79239f43a9f7acad8a089f18ae2b3066ec0d`](https://github.com/ThatsTom/agrishield/tree/a88d79239f43a9f7acad8a089f18ae2b3066ec0d) e no retrato de dados de **25/11/2026**. A proposta e a arquitetura estão no [README da aplicação](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/README.md).

As tabelas aqui apresentadas pertencem à aplicação agroclimática. Elas não constituem o dataset de 1.400 observações sintéticas utilizado para treinar os classificadores IoT da Sprint 3. Os dois trabalhos se relacionam pelo objetivo de apoiar a análise de risco, mas possuem dados, métodos e unidades de análise diferentes. Não há evidência de integração dos classificadores IoT ao AgriShield na revisão considerada.

## Persistência e recorte disponível

O Supabase reúne cadastros, séries climáticas, atributos territoriais, parâmetros e saídas da aplicação. A estrutura está descrita no [esquema versionado](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/supabase/schema.sql). As contagens abaixo representam registros existentes no recorte de 25/11/2026; não são exemplos rotulados de sinistro.

| Tabela no schema public | Registros | Papel na aplicação |
|---|---:|---|
| `agrishield_fazendas` | 17 | Cadastro, localização e contexto da propriedade |
| `agrishield_coordenadas_cep` | 5 | Referência auxiliar de localização por CEP |
| `agrishield_clima_observacoes` | 504 | Histórico diário e variáveis do ETL operacional |
| `agrishield_geoespacial` | 17 | Atributos e metadados territoriais |
| `agrishield_parametros_score` | 22 | Pesos e coeficientes configuráveis |
| `agrishield_dashboard` | 14 | Último resumo operacional por propriedade |
| `agrishield_jobs_climaticos` | 4 | Último estado do processamento climático |
| `agrishield_maquinarios` | 10 | Inventário e contexto cadastral de seguros |
| `agrishield_inmet` | 0 | Resultados de consultas explícitas ao INMET |
| `agrishield_mapbiomas` | 0 | Resultados de análises de uso e cobertura da terra |
| `agrishield_insights_ia` | 12 | Cache de briefings gerados pela LLM |
| `agrishield_login` | 7 | Perfis e controle de acesso |

Fonte: [snapshot de 25/11/2026](../evidencias/agrishield/supabase_snapshot_2026-11-25.json) e [contagens das tabelas](../evidencias/agrishield/contagens_tabelas.csv).

A fazenda é a unidade central da aplicação. Observações climáticas e máquinas se relacionam a ela por `id_fazenda`. A chave climática combina fazenda e data; dashboard, geoespacial, jobs e insights guardam o estado vigente por propriedade. Portanto, a contagem desses registros não representa um histórico completo de processamentos ou versões.

Os 504 registros climáticos abrangem 14 propriedades e têm origem declarada `nasa_power`, com datas globais entre 31/07 e 21/10/2026. Cada propriedade possui de 30 a 38 dias distintos persistidos. A amplitude global das datas não equivale a uma série completa de 90 dias por fazenda. As 17 propriedades possuem coordenadas, 14 têm área positiva e nenhuma possui polígono persistido. As tabelas vazias de INMET e MapBiomas indicam que a existência dessas integrações não comprova uso no recorte.

## Cálculos determinísticos de exposição

O AgriShield possui um score operacional do dashboard e um motor de exposição por perigos. O score operacional soma pontos definidos por regras e usa as faixas Ideais, Atenção e Restrição. O motor de exposição calcula exposição hídrica, trafegabilidade, instabilidade, propagação de fogo e tempestades, com as faixas Normal, Atenção, Alerta e Crítico. As classes dos dois fluxos não são intercambiáveis.

No motor, os índices resultam de fórmulas e coeficientes de domínio. A exposição hídrica combina chuva e suscetibilidade territorial; os demais perigos utilizam variáveis como chuva antecedente, declividade, temperatura, umidade e vento. Os componentes estão no [módulo de exposição](https://github.com/ThatsTom/agrishield/tree/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/backend/exposicao). Esses pesos não são importâncias de variáveis aprendidas por um classificador.

A agregação de 90 dias combina severidade S, frequência F, duração D e recorrência R, normalizadas para a escala de 0 a 100:

**Índice de 90 dias = 0,40 × S + 0,30 × F + 0,20 × D + 0,10 × R.**

A severidade é a média das maiores severidades dos eventos, com classes convertidas em 0, 33, 67 e 100. A agregação também considera dias relevantes, maior duração e número de eventos. Sem dias disponíveis, o agregado fica indisponível; com dados e sem evento relevante, vale zero. A cobertura mínima de 80% determina a elegibilidade para publicação. Essas definições estão na [agregação por perigos](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/backend/exposicao/agregacao_perigos.py) e na [política de exposição](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/backend/exposicao/politica.py).

No snapshot, os pesos gerais são 40% para exposição hídrica, 15% para trafegabilidade, 20% para instabilidade, 15% para propagação de fogo e 10% para tempestades. Os padrões do código diferem nos dois primeiros componentes: 30% e 25%. A configuração utilizada depende do repositório de parâmetros ativo. Se um perigo participante não possui dados elegíveis, o motor não publica um score parcial nem redistribui seu peso. Os scores expressam a política implementada; não são probabilidades de sinistro calibradas.

## Interpretação por LLM

A LLM tem uma função textual: explicar contexto estruturado e produzir briefings em português. A documentação registra o uso de `gpt-4o-mini` por inferência na Responses API, com resposta estruturada e cache. O cálculo numérico permanece nos módulos determinísticos. Não há treinamento próprio ou fine-tuning da LLM pela equipe. O fluxo está descrito em [Insights e LLM](https://github.com/ThatsTom/agrishield/blob/a88d79239f43a9f7acad8a089f18ae2b3066ec0d/sobre_o_projeto/INSIGHTS_E_LLM.md).

O briefing principal usa informações selecionadas de dashboard, alertas, previsão, cadastro, território e frota. Ele não recebe automaticamente o resultado completo do motor de exposição, INMET ou MapBiomas. Existem serviços separados para explicação hídrica e dos perigos. Os 12 registros de cache demonstram persistência de saídas, mas não medem sua fidelidade factual ou utilidade para o analista.

## Limites e relação com o estudo IoT

O contexto da aplicação complementa o estudo de classificação ao mostrar uma possibilidade de organização e interpretação de informações para a SOMPO. Essa relação permanece conceitual. A base IoT é sintética, enquanto os cadastros e dados ambientais do AgriShield pertencem a outro fluxo; o inventário de máquinas também não equivale a telemetria contínua.

As contagens, a completude e as distribuições de scores descrevem a aplicação, sem validar previsões de sinistros. A ausência de rótulos independentes de ocorrência e perda, os períodos curtos e heterogêneos e a representação territorial aproximada limitam a avaliação. Uma integração futura dos classificadores exigiria definir o alvo operacional, compatibilizar as variáveis e avaliar resultados com dispositivos e ocorrências reais.

O [histórico Git preservado](../evidencias/agrishield/historico_git.txt) identifica a revisão da aplicação. O [manifesto das fontes](../evidencias/agrishield/manifesto_fontes.csv) registra caminhos, referências permanentes e hashes dos arquivos associados a esse contexto.
