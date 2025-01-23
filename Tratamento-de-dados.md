# 1 Introdução

Uma grande parte do que faz o `gpu_prices` ser útil é o tratamento empregado nos dados que são ingeridos. É importante garantir a qualidade dos dados para que as informações mostradas sejam confiáveis. Além disso, antes de fazer visualizações e recomendações, é necessário que eles passem por transformações que os tornem "próprios para consumo". Nesta página, vamos entrar em detalhes sobre como isso é feito aqui no **Indicador de Preços das GPUs**.

# 2 Origem dos dados

Infelizmente, não há como ter todos os dados necessários para o seu projeto de dados em um só lugar (normalmente). Para o indicador de preços, nós precisamos de dados de preços e, também, um pouco menos óbvio, de dados de demanda. Já para fazer comparativos de desempenho do hardware nas mais diversas aplicações que uma placa de vídeo pode ter, precisamos de uma medida de desempenho em todos os casos de uso possíveis e, para cada um deles, uma fonte de dados diferente.

Um dos maiores desafios deste projeto é a integração desses dados. É preciso que o programa não tenha dúvidas de que o score de desempenho em uma tarefa está ligado à placa de vídeo Y e que o dado de preço, em um momento específico, também está relacionado à mesma. Só assim será possível comparar todas as placas de vídeo umas com as outras em sua relação custo-benefício para aquela tarefa específica.

Outra grande dificuldade está em garantir a qualidade dos dados, é importante que os dados de desempenho estejam corretos e atualizados para evitar que análise de custo-benefício gere resultados imprecisos. Outra coisa que afeta bastante a qualidade dos dados é garantir que os preços estão sempre bem representativos da real precificação destes produtos, ou seja, são preços recentes e estão corretos.

A partir daqui, vamos discutir cada origem de dado de acordo com o tipo, entrando em detalhes sobre seu método de coleta e tratamento:

## 2.1 Dados de preços

Os dados de preços são provenientes de um banco de dados local, que é atualizado diariamente com a tecnologia do meu outro projeto [Price Indexr](https://github.com/VFLins/price_indexr/tree/central). Antes de renderizar a página web do **Indicador de Preços das GPUs**, , é preciso fornecer o caminho para o banco de dados SQLite que o Price Indexr criou, utilizando o seguinte comando:

```powershell
rscript render.R C:\caminho\para\o\banco\de\dados\price_indexr.db
```

Este comando cria um arquivo `frontend/assets/dbpath.rds` que é [ignorado pelo git](https://github.com/VFLins/gpu_prices/blob/main/.gitignore). Depois de fazer isso pela primeira vez, só será necessário usar rscript render.R, pois o arquivo criado será utilizado para lembrar onde procurar pelo banco de dados. Será necessário executar este comando novamente apenas se o caminho para o arquivo mudar.

Antes de começar a renderizar o documento, o script `backend/scripts/update_prices.R` coleta dados dos últimos 6 meses de preços, realiza algumas manipulações, e armazena em backend/data/prices.rds. Como sempre serão apenas os seis últimos meses, o tamanho deste arquivo não deve crescer significativamente com o tempo. Este arquivo binário está no formato [RDS](https://stat.ethz.ch/R-manual/R-devel/library/base/html/readRDS.html) e é acompanhado pelo Git. Você pode fazer o _download_ e obter uma boa amostra dos dados que tenho no meu banco de dados.

O tratamento envolvido na manipulação dos dados originais de preços pode ser conferido diretamente no arquivo [`update_prices.R`](https://github.com/VFLins/gpu_prices/blob/main/backend/scripts/update_prices.R) por quem tiver algum conhecimento em programação (está escrito em R, mas a linguagem que você conhece não importa). Em resumo, o tratamento inicial desses dados envolve:

1. Coleta das tabelas `prices` e `products`
2. Junção das tabelas pelas chaves primária de `products` e estrangeira de `prices`
3. Ajuste no nome de algumas colunas
4. Transformação dos tipos de dados em colunas de datas
5. Remoção de linhas redundantes (duplicatas)

## 2.2 Dados de Desempenho

Placas de vídeo podem ser adquiridas para acelerar diversos tipos de demandas computacionais, entre elas estão:

1. Jogos eletrônicos
2. Codificação de vídeo (ex.: para editores de vídeo e _livestreams_)
3. Modelagem 3D
4. IA generativa

Uma pessoa pode tomar a decisão de adquirir uma placa de vídeo para qualquer uma destas finalidades, ou até uma combinação delas, como o **Indicador de Preços das GPUs** tem o objetivo de ajudar pessoas em sua decisão, seja qual for a sua necessidade, é necessário que tenhamos dados de desempenho em todos estes casos de uso.

### 2.2.1 Dados de desempenho em jogos

A principal medida de desempenho em jogos eletrônicos é o _FPS médio¹_, essa métrica é obtida quando uma placa de vídeo é testa em uma seleção de jogos de alta demanda gráfica, é obtido uma FPS médio para cada jogo, e em seguida uma "*média das médias*", o resultado será um número que serve como indicador de desempenho da placa de vídeo.

Praticamente todos os jogos que possuem algum nível de demanda gráfica relevante incluem opções de efeitos visuais, o jogador pode escolher uma configuração que garante mais efeitos visuais quando o desempenho de sua placa de vídeo permite oferecer uma experiência fluida com bons visuais, mas em um hardware mais limitado, pode ser necessário remover alguns efeitos visuais para chegar em uma fluidez desejável. O nível mínimo que se considera jogável são 30 FPS, mas o ideal é que sua placa de vídeo consiga fazer 60 FPS ou mais.

Para se produzir um conjunto de dados de desempenho em jogos como esse, seria necessário que alguém tenha todas estas placas e todos estes jogos, para que possa fazer uma bateria de testes para cada placa de vídeo. Isto não é fazível para uma pessoa comum, mas pode ser para uma empresa que trabalha com isso, por isso o conjunto de dados usado para esta métrica vem de produtores de conteúdos relacionados à hardware.

Existem muitos destes espalhados pelo mundo, mas nem todos deixam seus conjuntos de dados para ser facilmente coletados, elencando alguns que disponibilizam seus dados publicamente, ordenado a partir daqueles onde é mais fácil coletar (esta lista não é nada exaustiva):

1. Tom's Hardware
2. TechPowerUp
3. Gamers Nexus
4. Adrenaline
5. Notebookcheck

O **Indicador de Preços das GPUs** atualmente usa dados do Tom's Hardware justamente por [esta tabela](https://www.tomshardware.com/reviews/gpu-hierarchy,4388.html) imbutida na página, que torna os dados mais fáceis de serem coletados, os demais portais costumam colocar estes dados em imagens em vez de texto e/ou espalhados por muitas páginas diferentes em vez de uma só, o que torna complicada a coleta e manutenção do conjunto de dados.

Acessando a tabela do Tom's Hardware, você poderaá perceber que nem todos os espeços estão preenchidos com dados, e que alguns modelos de placas de vídeo podem não estar presentes lá, esta falha pode ser "emendada" ao adicionar dados de outras fontes, mas infelizmente isto pode introduzir imprecisões nas comparações entre o desempenho das placas de vídeo por diferenças entre as metodologias e os demais componentes dos computadores usados nos testes.

> [!IMPORTANT]
> **Adição futura:** O custo de ter imprecisões pode ser maior do que não ter nenhum dado para usar, o fato de apenas uma fonte de dados ser usada atualmente é considerada uma limitação do projeto, no futuro, mais fontes de dados serão adicionadas, como redundâncias. Ao encontrar ausência em um dado da fonte principal, procura-se na secundária, terciária, e assim por diante, buscando maximizar a quantidade de informação disponível.

> [!NOTE]
> 1. **FPS** (_Frames per second_), é uma medida de quantas imagens uma placa de vídeo consegue produzir por segundo enquanto processa uma cena gráfica. Uma placa de vídeo mais poderosa conseguirá produzir mais imagens por segundo, tornado a experiência de _gameplay_ mais fluida, e portanto é mais desejável que uma menos poderosa, mas o custo de aquisição mais alto pode deixar o _gamer_ indeciso sobre qual placa de vídeo seria ideal para a sua necessidade.

### 3.1.1 Garantindo a qualidade dos preços

...
