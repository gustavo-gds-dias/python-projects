# Análise de Dados de Vendas com Pandas

Projeto de análise exploratória de dados desenvolvido com Python e Pandas, utilizando uma base de dados fictícia de vendas.

## Sobre o projeto

O objetivo deste projeto é explorar uma base de dados de vendas, realizar a preparação dos dados e extrair informações que permitam compreender o desempenho comercial de uma empresa fictícia.

A base original possui 1.000 registros. Após a filtragem, foram consideradas 926 vendas concluídas para as análises.

## Análises realizadas

O projeto contempla 20 análises:

1. Vendedor com maior faturamento.
2. Produto mais vendido.
3. Faturamento total.
4. Forma de pagamento mais utilizada.
5. Vendedor com maior número de vendas.
6. Produto com maior faturamento.
7. Vendas por categoria.
8. Faturamento por categoria.
9. Vendas por mês em 2025.
10. Vendas por mês em 2026.
11. Ticket médio geral.
12. Vendas por cidade.
13. Total de descontos concedidos.
14. Desempenho por vendedor, considerando o ticket médio.
15. Desempenho por vendedor.
16. Faturamento por canal de venda.
17. Faturamento por cidade e canal de venda.
18. Quantidade de vendas por estado.
19. Ticket médio por estado.
20. Participação dos canais no faturamento.

## Principais resultados

- **Maior faturamento por vendedor:** Juliana Rocha — R$ 550.271,78.
- **Produto mais vendido:** Caixa de Som — 452 unidades.
- **Faturamento total:** R$ 7.073.428,12.
- **Produto com maior faturamento:** Notebook — R$ 1.427.911,28.
- **Categoria com maior faturamento:** Eletrônicos — R$ 3.359.120,91.
- **Ticket médio geral:** R$ 7.638,69.
- **Maior ticket médio por vendedor:** Rafael Oliveira — R$ 9.393,38.
- **Canal com maior faturamento:** Marketplace — R$ 1.655.724,19.
- **Maior faturamento por cidade e canal:** Belém — Loja Física — R$ 290.186,20.
- **Estado com maior número de vendas:** São Paulo (SP) — 235 vendas.
- **Estado com maior ticket médio:** Bahia (BA) — R$ 10.565,24.
- **Canal com maior participação no faturamento:** Marketplace — 23,41%.

## Tecnologias utilizadas

- **Python:** linguagem utilizada no desenvolvimento do projeto.
- **Pandas:** biblioteca utilizada para leitura, filtragem, agrupamento, manipulação e análise dos dados.
- **Jupyter Notebook:** ambiente utilizado para desenvolver e documentar as análises.
- **Microsoft Excel:** utilizado como apoio para visualização da base de dados.
- **CSV:** formato utilizado para armazenar os dados analisados.

## Estrutura do projeto

```text
analise-vendas-pandas/
│
├── analise_vendas.ipynb
├── vendas_1000.csv
├── vendas_1000.xlsx
└── README.md
```

## Origem dos dados

Os arquivos `vendas_1000.csv` e `vendas_1000.xlsx` contêm dados fictícios, criados para fins educacionais e de prática em análise de dados. Os registros não representam transações de uma empresa real.

O arquivo CSV foi utilizado na análise com Pandas, enquanto a planilha Excel serviu como apoio para consulta e visualização dos dados.

## Como executar

1. Clone este repositório.
2. Instale as bibliotecas necessárias:

```bash
pip install pandas jupyter
```

3. Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

4. Abra o arquivo `analise_vendas.ipynb`.

**Observação:** mantenha o arquivo CSV na mesma pasta do notebook para que a leitura dos dados funcione corretamente.

## Conclusão

O projeto permitiu praticar conceitos de manipulação e análise de dados com Python e Pandas, explorando informações de vendas por meio de filtros, agrupamentos, ordenações, agregações e cálculos estatísticos.

As análises possibilitaram identificar padrões de faturamento, desempenho de vendedores, produtos de destaque e diferenças entre regiões e canais de venda.