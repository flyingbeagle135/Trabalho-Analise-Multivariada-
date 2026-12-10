# Análise Multivariada — Indicadores de Trajetória da Educação Superior

Projeto de análise multivariada dos indicadores de trajetória de cursos de graduação, com foco nos cursos de **Estatística**, utilizando dados do Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP).

## Objetivo

Explorar a estrutura de associação entre indicadores educacionais, aplicar Análise de Componentes Principais (ACP) e identificar grupos de instituições com perfis semelhantes por meio de agrupamento hierárquico.

## Dados

Os dados são provenientes dos **Indicadores de Trajetória da Educação Superior**, disponibilizados pelo INEP:

<https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/indicadores-educacionais/indicadores-de-trajetoria-da-educacao-superior>

O documento utiliza os seguintes indicadores:

- **TAP** — Taxa de Permanência
- **TCA** — Taxa de Conclusão Acumulada
- **TDA** — Taxa de Desistência Acumulada
- **TCAN** — Taxa de Conclusão Anual
- **TADA** — Taxa de Desistência Anual

## Métodos

- Estatística descritiva;
- Correlação de Pearson;
- Análise de Componentes Principais (ACP);
- K-médias;
- Comparação descritiva dos grupos.

> **Nota metodológica:** o código da seção de agrupamento utiliza `hclust()` e `cutree()`, portanto realiza agrupamento hierárquico. Não se trata de K-médias.

## Estrutura do repositório

```text
analise-multivariada/
├── README.md
├── analise-multivariada.Rproj
├── .gitignore
├── data/
│   └── README.md
├── R/
│   └── README.md
├── reports/
│   └── README.md
└── trabalho_analise_multiv.Rmd
```

## Como reproduzir

1. Instale o [R](https://cran.r-project.org/) e o [RStudio](https://posit.co/download/rstudio-desktop/).
2. Baixe ou clone este repositório.
3. Coloque os arquivos de entrada na pasta `data/`:
   - `inep2.xlsx` — utilizado nas etapas em Python via `reticulate`;
   - `df_EST.csv` — utilizado nas etapas em R.
4. Abra `analise-multivariada.Rproj` no RStudio.
5. Instale os pacotes R necessários (veja abaixo).
6. Abra `trabalho_analise_multiv.Rmd` e clique em **Knit** para gerar o relatório.

### Pacotes R utilizados

```r
install.packages(c(
  "reticulate",
  "dplyr",
  "cluster",
  "factoextra",
  "ggplot2",
  "tidyr",
  "knitr",
  "rmarkdown"
))
```

### Dependências Python

O documento solicita, via `reticulate`, os pacotes Python `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn` e `openpyxl`. É necessário ter uma instalação de Python compatível com o `reticulate`.


## Autor

Gabriel
