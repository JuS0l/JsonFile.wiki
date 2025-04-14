### Descrição detalhada do código filme.dart

Nesta página, iremos detalhar o desenvolvimento da classe Filme, no arquivo filme.dart, com a explicação detalhada do código na aplicação Mobile.

### Criação da classe Filme

![image](https://github.com/user-attachments/assets/dde80c7c-4fe5-4c52-9433-1aa12bd2b8d9)

Na primeira linha da imagem acima, temos a criação da classe Filme, junto com a abertura de chaves, que significa que tudo que está dentro das chaves estará na classe. Abaixo dessa linha, temos a criação dos atributos, A palavra 'late' é usada para adiar a inicialização de uma variável não-nula, logo em seguida temos a indicação do tipo de variável, e após isso, temos o nome do atributo e o fechamento da linha com ponto e vírgula, conforme na imagem acima.

### Criação de construtor padrão

![image](https://github.com/user-attachments/assets/09151ad5-ae3f-47c9-919d-289da53588e7)

Neste trecho do código, temos um construtor sem parâmetros que inicializa todos os atributos com strings vazias, utilizando o nome do atributo da classe, seguido de um símbolo de igual e de aspas vazias, atribuindo um valor inicial vazio, que será futuramente preenchido com os dados do arquivo JSON.

### Criação de construtor nomeado

![image](https://github.com/user-attachments/assets/765438dc-7d00-4767-b9c0-8b9c85549a62)

Neste trecho do código, temos um construtor nomeado, chamado v, criado em "Filme.v()", que permite inicializar todos os atributos diretamente. Já o uso de "this.atributo" indica que o valor passado ao construtor será atribuído diretamente ao atributo correspondente.

### Criação de construtor a partir do JSON

![image](https://github.com/user-attachments/assets/16b11f99-b12b-4873-b298-af75620c8085)

Neste trecho, temos a criação de um construtor nomeado, que serve para criar um objeto Filme a partir de um mapa (Map), vindo de um arquivo em formato JSON. A primeira linha do código define um construtor nomeado chamado fromJson, que recebe como parâmetro um Map onde a chave é uma String, o valor é do tipo dynamic (que pode ser String, int, bool, entre outros), sendo que esse mapa representa um JSON decodificado, com os dados de um filme. Na linha abaixo, temos dois pontos que permitem que os atributos sejam inicializados antes do corpo do construtor, após isso temos o nome do atributo, o símbolo de igual que atribui um valor, os colchetes com o nome do atributo original que está dentro do arquivo Json, e a definição do tipo do atributo, linha finalizada por ponto e vírgula.

### Criação do Método ToJson()

![image](https://github.com/user-attachments/assets/ed6c6c8e-86b9-4e11-93ee-e823a9f93654)

Já aqui, temos a criação do método ToJson(), que converte o objeto Filme de volta para um mapa (JSON). A primeira linha define um método chamado toJson, que retorna um Map<String, dynamic>, esse mapa representa a estrutura de um objeto convertida em formato JSON e o operador => é uma forma curta de return. Já nas próximas linhas, ele cria um par "chave:valor", onde a chave (em 'aspas') é o nome usado no JSON e o valor é o atributo da classe Filme. E a última chave amarela na foto acima representa o fechamento da classe.




