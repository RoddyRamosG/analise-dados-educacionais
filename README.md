# Análise de Dados Educacionais

Projeto autoral de análise exploratória de dados educacionais desenvolvido com Python.

O objetivo é aplicar técnicas de importação, diagnóstico, limpeza, transformação, análise e visualização de dados, documentando todas as decisões tomadas durante o processo.

## Status do projeto

🚧 Projeto em desenvolvimento.

## Objetivo

Desenvolver uma análise exploratória completa de um conjunto de dados educacionais, transformando dados brutos em informações claras e relevantes.

Este projeto busca demonstrar competências em:

- Importação de dados;
- Inspeção e diagnóstico inicial;
- Identificação de valores ausentes;
- Identificação de registros duplicados;
- Conversão de tipos;
- Limpeza e transformação;
- Estatística descritiva;
- Agrupamento e comparação de variáveis;
- Criação de visualizações;
- Interpretação de resultados;
- Documentação e reprodução da análise.

## Contexto

Dados educacionais podem ser utilizados para compreender características de estudantes, instituições, avaliações e diferentes fatores associados ao desempenho acadêmico.

A análise será orientada por perguntas claras, evitando a criação de gráficos ou cálculos sem uma finalidade analítica definida.

## Conjunto de dados

O projeto utiliza o conjunto **Student Performance**, disponibilizado pelo UCI Machine Learning Repository.

Os dados representam estudantes do ensino secundário de duas escolas portuguesas e incluem notas, características demográficas, informações familiares, hábitos de estudo e aspectos da vida escolar.

A análise utilizará inicialmente o arquivo `student-por.csv`, relacionado ao desempenho na disciplina de Língua Portuguesa.

A documentação detalhada da fonte, das variáveis e dos cuidados de interpretação está disponível em `dados/README.md`.

## Perguntas iniciais

As perguntas definitivas serão ajustadas depois da escolha e do diagnóstico do conjunto de dados.

Inicialmente, o projeto pretende investigar:

- Como os resultados educacionais estão distribuídos?
- Quais grupos apresentam maiores e menores médias?
- Existem valores ausentes ou inconsistências relevantes?
- Quais variáveis parecem estar associadas ao desempenho?
- Existem diferenças relevantes entre categorias ou grupos?
- Há valores atípicos que precisam ser investigados?
- Quais conclusões podem apoiar decisões educacionais?

## Etapas do projeto

### 1. Seleção e documentação dos dados

- Escolha do conjunto de dados;
- Verificação da origem;
- Registro do período e contexto;
- Identificação das variáveis;
- Análise das condições de uso e redistribuição.

### 2. Diagnóstico inicial

- Quantidade de linhas e colunas;
- Nomes das variáveis;
- Tipos de dados;
- Valores ausentes;
- Registros duplicados;
- Estatísticas descritivas;
- Categorias existentes.

### 3. Limpeza e transformação

- Correção de tipos;
- Tratamento de valores ausentes;
- Remoção ou análise de duplicidades;
- Padronização dos nomes das colunas;
- Criação de variáveis derivadas;
- Documentação das decisões tomadas.

### 4. Análise exploratória

- Análises univariadas;
- Comparações entre grupos;
- Distribuições;
- Correlações, quando aplicáveis;
- Identificação de valores atípicos;
- Respostas às perguntas analíticas.

### 5. Visualização e interpretação

- Criação de gráficos;
- Escolha adequada do tipo de visualização;
- Títulos e eixos claros;
- Interpretação escrita de cada resultado;
- Seleção das principais descobertas.

### 6. Documentação e publicação

- Revisão dos notebooks;
- Preparação do README;
- Registro das conclusões;
- Instruções para reprodução;
- Publicação da versão final.

## Estrutura do repositório

```text
analise-dados-educacionais/
├── dados/
│   └── README.md
├── imagens/
│   └── README.md
├── notebooks/
│   └── README.md
├── src/
│   └── README.md
├── .gitignore
└── README.md
```

### `dados/`

Documentação dos conjuntos de dados utilizados no projeto.

Caso o arquivo seja muito grande ou não permita redistribuição, esta pasta apresentará as instruções necessárias para sua obtenção.

### `notebooks/`

Notebooks utilizados nas diferentes etapas da análise.

A estrutura planejada é:

- `01_conhecendo_os_dados.ipynb`;
- `02_limpeza_e_transformacao.ipynb`;
- `03_analise_exploratoria.ipynb`.

### `imagens/`

Gráficos e imagens utilizados na apresentação dos resultados e na documentação principal.

### `src/`

Funções e módulos Python reutilizáveis durante o desenvolvimento da análise.

## Tecnologias planejadas

- Python;
- Pandas;
- NumPy;
- Matplotlib;
- Seaborn;
- Jupyter Notebook;
- Git;
- GitHub.

## Como executar

As instruções completas serão adicionadas após a seleção do conjunto de dados e a criação dos primeiros notebooks.

A execução deverá seguir, de forma geral, estas etapas:

1. Clonar ou baixar o repositório;
2. Criar um ambiente virtual;
3. Instalar as dependências;
4. Obter o conjunto de dados;
5. Executar os notebooks na ordem indicada.

## Progresso

- [x] Criação do repositório;
- [x] Definição da estrutura inicial;
- [x] Criação do README inicial;
- [x] Criação do `.gitignore`;
- [ ] Escolha do conjunto de dados;
- [ ] Documentação da fonte dos dados;
- [ ] Preparação do ambiente;
- [ ] Diagnóstico inicial;
- [ ] Limpeza e transformação;
- [ ] Análise exploratória;
- [ ] Criação das visualizações;
- [ ] Interpretação dos resultados;
- [ ] Finalização da documentação;
- [ ] Publicação da versão final.

## Critérios de qualidade

O projeto deverá:

- Apresentar perguntas analíticas claras;
- Explicar a origem e o contexto dos dados;
- Justificar as decisões de limpeza;
- Evitar alterações sem explicação;
- Relacionar cada gráfico a uma pergunta;
- Interpretar os resultados encontrados;
- Apresentar limitações;
- Ser organizado e reproduzível;
- Utilizar commits progressivos;
- Manter documentação atualizada.

## Aprendizados esperados

Durante o desenvolvimento, pretendo ampliar conhecimentos em:

- Manipulação de DataFrames;
- Limpeza de dados;
- Estatística descritiva;
- Análise exploratória;
- Visualização de dados;
- Formulação de perguntas analíticas;
- Interpretação de resultados;
- Organização de projetos;
- Documentação técnica;
- Boas práticas de Git e GitHub.

## Próximos passos

O próximo passo será escolher um conjunto de dados educacionais com documentação clara e variáveis suficientes para limpeza, análise e visualização.

Depois da escolha, serão definidos:

- Escopo da análise;
- Perguntas definitivas;
- Dicionário de dados;
- Dependências do projeto;
- Primeiro notebook de diagnóstico.

## Autor

**Roddy Ramos Gonzáles**

Bacharelando em Tecnologia da Informação com ênfase em Ciência de Dados, em busca de uma oportunidade de estágio em Ciência de Dados, Análise de Dados ou Business Intelligence.

- [GitHub](https://github.com/RoddyRamosG)
- [LinkedIn](https://www.linkedin.com/in/roddy-ramos-g-38483a1a/)
- [E-mail](mailto:roddyramos@gmail.com)
