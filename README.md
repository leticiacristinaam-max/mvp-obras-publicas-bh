# MVP — Obras públicas concluídas em Belo Horizonte

Análise exploratória e pré-processamento de dados das obras públicas da Prefeitura de Belo Horizonte (Sudecap). O trabalho foi desenvolvido como MVP da Pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

**Autora:** Letícia Cristina Araújo Marcos

## Perguntas investigadas

- **H1:** As obras concluídas estão distribuídas de forma desigual entre as regionais de Belo Horizonte?
- **H2:** O porte das obras (área da intervenção, em m²) varia conforme a temática?

A análise é **descritiva**: não há treinamento de modelos.

## Resumo dos resultados

- **Base:** 598 obras concluídas, sem valores ausentes nem registros duplicados. A área de cada obra (m²) foi calculada a partir do polígono do mapa e vai de 88,68 m² a 2.328.378,15 m² (mediana de 3.836,29 m²).
- **H1 — parcialmente sustentada:** as obras estão espalhadas pelas 9 regionais, com desigualdade moderada: de 47 (Oeste, 7,9%) a 78 (Centro-Sul, 13,0%).
- **H2 — parcialmente sustentada:** a área típica varia por temática. Mobilidade tem a maior mediana (76.616 m²) e Saúde a menor (1.434 m²). Infraestrutura (4.645 m²) e Educação (3.862 m²), porém, ficam próximas.

## Decisões de pré-processamento

| Decisão | O que foi feito |
|---|---|
| D1 | Remoção de 3 colunas com valor único (`STATUS`, `GRUPO`, `EMPRESA_RESPONSAVEL`) |
| D2 | Exclusão da categoria "Diversos" apenas da comparação entre regionais (H1). Ela é mantida nas demais análises porque reúne 10 das 16 obras de Mobilidade |
| D3 | Comparação entre remover as áreas extremas (critério IQR) e mantê-las com escala logarítmica. Escolhida a segunda opção, porque a remoção descartaria 75 obras legítimas e inverteria a ordem entre Infraestrutura e Educação |

## Observações e limitações

- A análise é **descritiva**: não há modelo preditivo, logo não há divisão treino/teste.
- O arquivo é uma "fotografia" da carteira em novembro/2026 e contém apenas obras concluídas. Não há valores financeiros, datas nem prazos.
- A área do polígono aproxima o porte da intervenção, mas não equivale a área construída nem a custo.
- A contagem por regional não considera população nem demanda. As diferenças são descritivas, sem teste estatístico.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_Obras_Publicas_BH (1).ipynb` | Notebook com o relatório completo: problema, dados, análise exploratória, decisões de pré-processamento, conclusão e checklist |
| `20261103_obras_publicas.csv` | Cópia fiel, sem alterações, do arquivo de novembro/2026 do conjunto "Obras públicas" (598 obras, 9 colunas, separador `;`, UTF-8) |

## Fonte dos dados

- Portal de Dados Abertos da PBH, conjunto "Obras públicas": https://dados.pbh.gov.br/dataset/obras-publicas_2
- Licença: Creative Commons Atribuição (CC BY)
- Data de obtenção: 24/11/2026

O portal da PBH recusa downloads automáticos feitos pelo Colab (erro HTTP 403). Por isso, o notebook lê a cópia do arquivo guardada neste repositório.

## Como executar

1. Abra o notebook no Google Colab: https://colab.research.google.com/drive/1dm7kH0ZvjsY4qVVzOndcG_4WOAZ0lOjK?usp=sharing
2. Clique em **Ambiente de execução → Executar tudo**.

Não é preciso fazer upload de arquivos nem usar contas ou senhas: os dados são lidos diretamente deste repositório.

## Dependências

Todas já vêm instaladas no Google Colab, e as versões usadas são impressas na seção 3 do notebook:
- Python 3
- pandas
- numpy
- matplotlib
- seaborn
- shapely

Não há operações aleatórias, portanto não foi necessário fixar sementes.
