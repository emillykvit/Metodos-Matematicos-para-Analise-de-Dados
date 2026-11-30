# Provas 1 e 2 — Métodos Matemáticos para Análise de Dados

Este repositório reúne, em um único notebook, as resoluções da Prova 1 e da Prova Prática 2 da disciplina Métodos Matemáticos para Análise de Dados (UNIFEI).

## Conteúdo

- `provas-1-e-2-metodos-matematicos.ipynb`: as duas avaliações no mesmo notebook.
- `requirements.txt`: bibliotecas necessárias para executar o notebook.
- `customer_data.csv`, `website_ab_test.csv`, `salary.csv` e `notas.csv`: versões reduzidas dos arquivos de dados usados nas resoluções, contendo somente as colunas necessárias e sem nomes de pessoas.
- `CURRICULO.md`: sugestão de descrição para o currículo.
- `RELATORIO_REVISAO.md`: origem dos arquivos e registro das alterações feitas na revisão.

## Como executar

1. Baixe ou clone o repositório.
2. Crie e ative um ambiente virtual Python, se desejar.
3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Abra `provas-1-e-2-metodos-matematicos.ipynb` no Jupyter Notebook, JupyterLab ou VS Code.
5. Execute as células na ordem apresentada.

Os CSVs estão na mesma pasta do notebook para preservar os caminhos relativos usados nas resoluções originais.

## Técnicas demonstradas

Estatística descritiva; boxplots, gráficos de contagem, pizza e dispersão; distribuições de Poisson, normal e binomial; teste t para duas amostras independentes; teste de duas proporções; teste binomial exato; ANOVA; teste t pareado; teste de proporções entre duas amostras; teste Z de uma amostra; e comparação A/B de taxas.

## Observação sobre a revisão

A proposta foi preservar o raciocínio e o estilo das resoluções originais. Os enunciados foram mantidos. Apenas trechos incorretos foram corrigidos, especialmente quando havia variável errada no código, cálculo inadequado ou conclusão estatística que afirmava igualdade sem que o teste permitisse essa afirmação. Consulte `RELATORIO_REVISAO.md` para os detalhes.
