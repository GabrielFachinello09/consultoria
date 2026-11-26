# Análise Exploratória dos Pedidos da NovaMart
 
## Objetivo
 
Analisar a base fictícia `pedidos_novamart.csv` (20.000 pedidos entregues da loja virtual NovaMart) e explicar, em linguagem simples, como estão as compras, as entregas e a satisfação dos clientes. A análise usa estatística descritiva (`info()`, `describe()`), histogramas e boxplots, e termina com uma conclusão para o gestor.
 
## Arquivos
 
- `analise_novamart.ipynb`: notebook com códigos, saídas, gráficos e explicações em Markdown.
- `pedidos_novamart.csv`: base de dados utilizada.
- `README.md`: este arquivo.

## Bibliotecas utilizadas
 
- Python 3
- pandas
- seaborn (instala o matplotlib junto)
- Jupyter Notebook (ou JupyterLab / VS Code com extensão Jupyter)

## Como executar
 
1. Clone o repositório ou baixe os três arquivos para a mesma pasta.
2. Instale as dependências:
```
pip install pandas seaborn notebook
```
 
3. Abra o notebook:
```
jupyter notebook analise_novamart.ipynb
```
 
4. Execute **Kernel > Restart & Run All**. O CSV é lido com caminho relativo (`pd.read_csv("pedidos_novamart.csv")`), então o notebook e o CSV precisam estar na mesma pasta.
 