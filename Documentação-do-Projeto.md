## Hub de Inteligencia artificial - SENAI PR 
## Desafio da Biodiversidade

* Participantes:    
Bruna Fortunato, Daniel , Gabriela, Rafael  
    1. Para cada coluna identique a quantidade de linhas com dados faltantes (em alguns casos, 
    o dado faltante é uma string vazia, em outros casos é uma string contendo algum valor do tipo: "sem informação"). 
    Faça um método que retorna a média de dados faltantes por coluna
        
    2. Para cada item identifique até qual nível taxônomico a ocorrência foi identificada.
    Seis campos definem a espécie: Filo;Classe;Ordem;Familia;Genero;Especie do mais genérico 
    (Filo) para o mais específico (Especie), é comum que em alguns casos, o preenchimento pare em 
    família ou genêro por exemplo.
    def retornaNivelTaxonomicoCadaOcorrencia():
        
    3. Monte filtros de ocorrências por estados, nome de espécie (nome exato ou parte do nome) e 
    categoria de ameaça, e outros filtros que julgar relevante.
        
    4. Crie uma funcionalidade para avaliar se a informação de longitude e latitude 
    corresponde a informação presente na localização, para isso você pode utilizar uma 
    biblioteca de consulta reversa de lat/log como por exemplo  
   [Biblioteca para consulta reversa](https://opencagedata.com/tutorials/geocode-in-python)
    
## Descrição do Projeto

+ **Dados do Objeto:**

    - Classe: desafioBiodiversidade():
    - Retorno da Classe: 




+ **Metodo:**

    - Biodiversidade = desafioBiodiversidade()

### Tópico 1 - Número de dados faltantes

Para a contagem de linhas com informações faltantes por coluna, foi implementada a função “retornaMediaDadosFaltantesPorColuna”. Para isso, a quantidade de colunas da tabela de entrada foi identificada, e uma lista de igual dimensão foi gerada, inicializada com zeros. Cada posição da lista é responsável por contabilizar a quantidade de linhas faltantes da coluna correspondente. Desta forma, a função itera pelas linhas da tabela, e verifica em cada coluna, a ausência de informações, representada pela string “Sem Informações” ou string vazia. Para cada ocorrência, o contador correspondente é incrementado. Por fim, para obter a média dos dados faltantes por coluna, cada contador da lista foi dividido pela quantidade de linhas da tabela. Para a melhor visualização dos resultados, a lista foi transformada em dicionário para a utilização do Dataframe da biblioteca Pandas.

### Tópico 2 - Nível taxonomico

Para o nível taxonomico, criou-se o metodo "retornaNivelTaxonomicoCadaOcorrencia(self)" que aplica a Tabela de dados a busca por cada string desejada a partir da linha que contem os nomes dos campos necessarios pela ordem mais especifica para mais generica. A partir da identificacao da string, aplicou-se um laco for para que fosse necessario percorrer cada amostra de dados preenchidos em suas respectivas colunas. Como condicao, considerou-se a busca por strings diferentes de "Sem informacao". Quando o campo de cada coluna apresenta valores diferentes de "Sem informacao", o dado eh armazenado e retornado ao usuario.  Quando o campo da primeira coluna encontra a string "Sem informacao", percorre-se entao sua coluna atencedente, considerando criterio de parada a condicao da string ser diferente de "Sem informacao".

### Tópico 3 - FIltros de ocorrencias

No tópico 3 foi implementado o método retonaSeOcorrenciaExiste. Este método é responsável por filtrar o nível de ameaça das amostras. Esta função recebe como parâmetro uma string indicando o nível de ameaça que será filtrado.
Na construção do método, inicialmente foi feita a transposição da matriz de dados, a fim de varrer cada coluna. Esta aplicação não é necessária para a resolução da proposta, entretanto, para reaproveitar parte do código criado previamente optou-se por executar desta forma.
Com os dados transpostos, foi feito uma varredura até identificar a coluna que contém as informações do nível de ameaça ("Estado de conservação"). Identificada a coluna, realizou-se sua varredura comparando cada ítem da coluna com a string passada como parâmetro. Para as amostras que correspondiam ao nível de ameaça solicitado, foi coletado sua identificação, nome e criado uma nova lista com estas informações. Por fim também foi criado uma segunda lista com a latitude e longitude das amostras filtradas para ser utilizada como parâmetro do plot do mapa no método 04.

### Tópico 4 - Plot do mapa
No Tópico 4 foi implementado o método metodoPlotMap. Dentro da classe através do método do Tópico 3 há a inserção da Latitude, Longitude e Onde foi coletado os registros. Com posse dessa informação, é adicionado ao mapa as marcações de acordo com a variável que armazena essas informações georreferenciais. O método retorna o mapa, assim, ao chamar o método, ele constroi o mapa e no retorno o Jupyter exibe na caixa de saída de resultados (abaixo ao código).

### Tópico 5 - Avaliação dos resultados e comparação entre os 3 arquivos anteriores
Para a avaliação e comparação dos resultados dos 3 primeiros arquivos csv, foi implementado um novo notebook. 

Inicialmente, foram analisados os dados faltantes das tabelas. Para isso, foi gerado uma tabela contendo 7 colunas(Nome da coluna, quantidade de dados faltantes e média de dados faltantes de cada uma das 3 tabelas). Realizando uma busca pela DataFrame do Pandas, foi possível selecionar as colunas da tabela original que possuem mais de 90% dos seus dados ausentes, que correspondem as informações de Nome da instituição, Reino, Categoria de Ameaça e Jurisdição. Além disso, o número total de dados faltantes por tabela foi registrado (Tabela 1: 31956, Tabela 2: 3295, Tabela 3: 442128). 

Em relação ao nível taxonômico, foi implementado uma função que retorna uma lista de contadores para cada nível taxonômico. A partir desta lista, foi possível observar a totalidade das informações. A tabela 2 demonstrou-se mais completa em relação às demais, com 85.23% das instâncias com todos os níveis taxonômicos informados.

Utilizando o filtro de ocorrências, foi analisado o estado de conservação das espécies de cada tabela. Todas elas demonstraram regiões predominantes de espécies não ameaçadas. A tabela 2, por exemplo, representa uma região com 96.58% de espécies não ameaçadas.

Por fim, foi verificado a conformidade das localizações presentes nas tabelas 1,2,3. Devido ao limite de pesquisas diárias disponibilizadas pela API do GeoCode, foram analisadas somente as 500 primeiras instâncias de cada tabela. A tabela 3 apresentou o maior número de localizações corretas, equivalente a 341 instâncias. A tabela 1 e 2 apresentaram 33 e 106 localizações corretas, respectivamente. 

### Tópico 7 -Teste com outros dois arquivos do PortalBio
No Tópico 7  foi baixado e adicionado na pasta os arquivos "07-PR-testeCsv.csv" e "07-SP-testeCsv.csv", sendo posteriormente nomeados na classe principal. Constanou-se que os outputs estão corretos, apresentando toda as informações e sem erros nas chamadas do método.

### Tópico 8:
* Teste do projeto de um outro grupo

Para execução deste tópico, foi realizado um clone da pasta do github da equipe do Vitor (https://github.com/vitorbezerra/Avaliando_qualidade_dados_de_ocorrencia). Uma vez que a equipe criou um package do exercício, no terminal foram instaladas as dependências da solução em um ambiente e na sequência executado o código. De modo geral, as funções se diferem na sua lógica de construção, porém, alcançam resultados semelhantes. Neste grupo em particular, por se tratar de um arquivo .py desenvolvido fora do jupyter, não há o plot do mapa no tópico 04 (vale ressaltar que o plot do mapa não era obrigatório).

* Criação do package

Inicialmente foi criado um novo branch chamado "feat/package", a fim de evitar qualquer alteração indesejada no branch master do projeto. No branch feat/package foi criado uma nova pasta chamada BioPack, ressaltando que a bibliotexa criada receberá o nome desta pasta. Dentro da pasta BioPack, como não é possível criar um package no formato .ipynb (jupyter) foi inserido uma versão do projeto no formato .py. Também foram criado dois novos arquivos, o primeiro vazio chamado "init.py" e o segundo chamado "setup.py" contendo todas as informações do package e dependências que devem ser instaladas (para este projeto o "numpy", "pandas", "opencage" e "geopy"). Na sequência criou-se um novo ambiente, intalou o python, e dentro da pasta BioPack foi executado o comando "pip install .", instalando desta forma o novo pacote. Ainda foi verificada a instalação com o comando "pip list", certificando que o package estava presente na lista. Por fim foi criado um arquivo de teste para importar o pacote criado e executar o projeto.
