# Dados do projeto

## Conjunto de dados selecionado

Este projeto utiliza o conjunto **Student Performance**, disponibilizado pelo UCI Machine Learning Repository.

O conjunto contém informações sobre estudantes do ensino secundário de duas escolas portuguesas. Os dados incluem notas, características demográficas, contexto familiar, hábitos de estudo e aspectos relacionados à vida escolar.

## Fonte oficial

- Repositório: UCI Machine Learning Repository
- Conjunto: Student Performance
- Página oficial: https://archive.ics.uci.edu/dataset/320/student+performance
- Artigo associado: *Using Data Mining to Predict Secondary School Student Performance*
- Autores: Paulo Cortez e Alice Silva
- Publicação do artigo: abril de 2008

## Contexto

Os dados foram obtidos por meio de relatórios escolares e questionários.

A fonte disponibiliza informações de duas disciplinas:

- Matemática, no arquivo `student-mat.csv`;
- Língua Portuguesa, no arquivo `student-por.csv`.

Neste projeto será utilizado inicialmente o arquivo:

`student-por.csv`

Esse arquivo representa o desempenho dos estudantes na disciplina de Língua Portuguesa.

## Período

A documentação pública consultada não especifica o período exato de coleta dos registros escolares e questionários.

A publicação acadêmica associada ao conjunto foi apresentada em 2008, mas essa data não será utilizada como período dos dados.

## Dimensões do arquivo selecionado

O arquivo `student-por.csv` contém:

- 649 registros;
- 33 colunas;
- Variáveis numéricas;
- Variáveis categóricas;
- Informações demográficas;
- Informações familiares;
- Informações escolares;
- Hábitos e comportamentos;
- Notas dos três períodos.

## Formato

O conjunto é disponibilizado em formato CSV.

O separador utilizado no arquivo é ponto e vírgula:

`;`

Por isso, a leitura com Pandas deverá informar o parâmetro `sep=";"`.

Exemplo:

`df = pd.read_csv("../dados/student-por.csv", sep=";")`

## Dicionário de dados

### Identificação e características demográficas

- `school`: escola frequentada pelo estudante;
- `sex`: sexo informado;
- `age`: idade;
- `address`: tipo de endereço residencial, urbano ou rural;
- `famsize`: tamanho da família;
- `Pstatus`: situação de coabitação dos responsáveis.

### Escolaridade e ocupação dos responsáveis

- `Medu`: nível de escolaridade da mãe;
- `Fedu`: nível de escolaridade do pai;
- `Mjob`: ocupação da mãe;
- `Fjob`: ocupação do pai.

### Escolha da escola e responsáveis

- `reason`: principal motivo para a escolha da escola;
- `guardian`: responsável pelo estudante.

### Deslocamento e estudo

- `traveltime`: tempo de deslocamento entre a residência e a escola;
- `studytime`: tempo semanal dedicado aos estudos;
- `failures`: quantidade de reprovações anteriores.

### Apoio educacional e familiar

- `schoolsup`: recebimento de apoio educacional oferecido pela escola;
- `famsup`: recebimento de apoio educacional familiar;
- `paid`: participação em aulas extras pagas da disciplina;
- `activities`: participação em atividades extracurriculares;
- `nursery`: frequência anterior à educação infantil;
- `higher`: intenção de cursar o ensino superior;
- `internet`: acesso à internet em casa;
- `romantic`: existência de relacionamento afetivo.

### Relações e tempo livre

- `famrel`: qualidade das relações familiares;
- `freetime`: quantidade de tempo livre depois da escola;
- `goout`: frequência de saídas com amigos.

### Consumo de álcool

- `Dalc`: consumo de álcool durante os dias úteis;
- `Walc`: consumo de álcool nos finais de semana.

### Saúde e presença

- `health`: estado de saúde informado;
- `absences`: quantidade de faltas escolares.

### Notas

- `G1`: nota do primeiro período;
- `G2`: nota do segundo período;
- `G3`: nota final do terceiro período.

As notas utilizam uma escala de 0 a 20.

## Observação sobre as notas

As notas `G1`, `G2` e `G3` representam avaliações consecutivas do mesmo estudante.

A nota final `G3` possui uma relação direta com as notas anteriores, especialmente `G1` e `G2`. Essa característica deverá ser considerada ao interpretar correlações ou desenvolver modelos preditivos.

Neste primeiro projeto, o foco será a análise exploratória, não a previsão da nota final.

## Perguntas analíticas iniciais

O conjunto permite investigar questões como:

- Como as notas finais estão distribuídas?
- Qual é a média das notas dos três períodos?
- Como o desempenho evolui entre `G1`, `G2` e `G3`?
- Existe relação entre tempo de estudo e nota final?
- Estudantes com mais faltas apresentam notas menores?
- Há diferenças de desempenho entre as escolas?
- A intenção de cursar o ensino superior está associada ao desempenho?
- Existem diferenças entre estudantes de áreas urbanas e rurais?
- Como as reprovações anteriores se relacionam com a nota final?
- Quais variáveis apresentam maior associação com `G3`?

## Cuidados de interpretação

Os resultados representam os estudantes presentes neste conjunto e não devem ser generalizados automaticamente para todos os estudantes de Portugal ou de outros países.

Associações encontradas durante a análise não devem ser interpretadas automaticamente como relações de causa e efeito.

Variáveis demográficas, familiares e comportamentais serão analisadas de forma agregada e com finalidade exclusivamente educacional.

## Armazenamento no repositório

O arquivo poderá ser armazenado nesta pasta com o nome:

`student-por.csv`

A estrutura esperada será:

`dados/student-por.csv`

Caso o arquivo não seja incluído diretamente no repositório, o usuário deverá obtê-lo na página oficial do UCI Machine Learning Repository.

## Próxima etapa

Depois da obtenção do arquivo, será criado o notebook:

`notebooks/01_conhecendo_os_dados.ipynb`

O notebook será utilizado para:

- Importar o arquivo;
- Verificar suas dimensões;
- Inspecionar as primeiras linhas;
- Examinar os tipos das colunas;
- Procurar valores ausentes;
- Procurar registros duplicados;
- Identificar categorias;
- Produzir estatísticas descritivas iniciais.
