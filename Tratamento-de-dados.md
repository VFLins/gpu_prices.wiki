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

### 2.1.1 Garantindo a qualidade dos preços

...
