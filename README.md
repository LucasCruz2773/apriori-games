# Apriori Games

Análise de cestas de compras (market basket analysis) em vendas de jogos com o algoritmo **Apriori**, para descobrir regras de associação entre títulos comprados juntos.

## Objetivo

A partir do histórico de compras por cliente, identificar combinações frequentes de jogos e gerar regras do tipo *"quem compra X também tende a comprar Y"*, úteis para recomendação e cross-sell.

## Dataset

Arquivo: [`datasets/game_sales.csv`](datasets/game_sales.csv)

| Coluna     | Descrição              |
| ---------- | ---------------------- |
| Client ID  | Identificador do cliente |
| Game ID    | Identificador do jogo    |
| Game Name  | Nome do jogo             |

Cada linha representa uma compra de um jogo por um cliente.

## Estrutura do projeto

```
apriori_games/
├── apriori_games.ipynb   # Notebook com EDA + Apriori
├── datasets/
│   └── game_sales.csv
├── Pipfile
└── Pipfile.lock
```

## O que o notebook faz

1. **Carrega e explora os dados** — clientes únicos, jogos únicos, top 10 mais vendidos e percentual de ocorrência.
2. **Prepara a matriz de compras** — pivot table cliente × jogo (binária: comprou / não comprou) e heatmap de correlação.
3. **Aplica Apriori** — itemsets frequentes com `min_support=0.30`.
4. **Gera regras de associação** — métrica de confiança (`min_threshold=0.7`), com lift e demais indicadores do `mlxtend`.

## Requisitos

- Python 3.11
- [Pipenv](https://pipenv.pypa.io/)

## Como rodar

```bash
# Instalar dependências
pipenv install

# Ativar o ambiente e abrir o Jupyter
pipenv shell
jupyter notebook apriori_games.ipynb
```

Ou, com o kernel do Pipenv já registrado no Jupyter/VS Code/Cursor, abra `apriori_games.ipynb` e execute as células em ordem.

## Principais bibliotecas

| Biblioteca | Uso                                      |
| ---------- | ---------------------------------------- |
| pandas     | Manipulação dos dados                    |
| plotly     | Gráficos interativos (EDA)               |
| matplotlib / seaborn | Heatmap de correlação           |
| mlxtend    | `apriori` e `association_rules`          |

## Parâmetros usados

- **Suporte mínimo:** 30% (`min_support=0.30`)
- **Confiança mínima:** 70% (`min_threshold=0.7`)
