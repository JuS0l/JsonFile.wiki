### Descrição detalhada do código da estrutura geral

Nesta página, iremos descrever toda a estrutura geral da aplicação descrita do sorteio de filmes de fantasia, que carrega uma lista de filmes de um arquivo JSON, mostrando na tela inicial um botão escrito "Sorteio!!!", que ao ser clicado, exibe os dados de um filme sorteado aleatoriamente.

### Importações

![image](https://github.com/user-attachments/assets/d69b08d9-cf37-4448-bd76-0fbd288627ef)

Neste trecho, temos as importações necessárias para funcionalidades externas utilizadas na aplicação.

### Criação da Função principal do Dart

![image](https://github.com/user-attachments/assets/17c90137-8be1-4962-83cb-e4425583b80b)
 
Neste trecho, temos a função principal do Dart, que é o ponto de entrada da aplicação, onde tudo começa quando o app é executado. Temos a inicialização da aplicação com o "runApp()", o MaterialApp fornece estrutura de design Material e o MainApp() é o widget principal do app.

### Criação da Classe MainApp (StatefulWidget)

![image](https://github.com/user-attachments/assets/62c0f714-2dd6-4f69-895d-e10c98a5104a)

Aqui temos o MainApp, que é um widget com estado (StatefulWidget), permitindo atualizações dinâmicas na interface, seu estado é gerenciado pela classe MainAPP.

### Criação da Classe MainAPP (State)

![image](https://github.com/user-attachments/assets/f7236541-649f-4bc4-baaa-87f4b6ad1fc7)

Este código controla se os detalhes do filme devem ser mostrados na segunda linha do trecho. Na terceira linha temos a criação da lista de objetos Filme, na quarta linha temos a variável que representa o filme escolhido aleatoriamente, e na última linha, temos um contador que representa o total de filmes carregados.

###  Criação da Função readJson()

![image](https://github.com/user-attachments/assets/6121833e-4050-4b88-926c-3a87d331c4d9)

Neste código, temos a função readJson(), que lê e carrega os dados dos filmes do arquivo "filmes.json" dos assets, decodifica o JSON em objetos Filme e atualiza o estado com a nova lista e o total.

### Criação da Função sorteiaFilme()

![image](https://github.com/user-attachments/assets/d6b9645d-f250-46d8-8fb9-f8410107d9f8)

Nesta parte do código, temos a função sorteiaFilme(), que gera um índice aleatório, que seleciona um filme da lista, além de ativar a exibição do filme sorteado com "mostrarFilme = true".

### initState()

![image](https://github.com/user-attachments/assets/c8e15bd0-6d21-46a6-9d49-217995304108)

Aqui temos o initState(), que é chamado ao criar o widget e garante que os filmes sejam carregados assim que o app inicia.

### Método build()

![image](https://github.com/user-attachments/assets/d51f4439-db48-426d-8ca8-c900b9365737)

O método build() é responsável por construir a interface visual do app, montando a tela principal.

### Criação do Botão "Sorteio!!!"

![image](https://github.com/user-attachments/assets/af0012e3-eaaf-4c87-8dd9-aeb54d98bce9)

Neste código, temos a criação do botão "Sorteio!!!", que ao ser clicado, chama a função SorteiaFilme(), que sorteia um filme aleatório da lista.

### Detalhes do filme sorteado

![image](https://github.com/user-attachments/assets/b887a5d6-6d99-4e00-a8a3-57e0ab884095)
![image](https://github.com/user-attachments/assets/1af3412f-84b7-49d2-9158-b7d3ce7130ce)

Neste trecho, o código mostrado exibe os dados do filme sorteado, após ser realizado um sorteio.

### Conclusão da estrutura

Nesta página, temos a explicação do código da estrutura geral da aplicação que exibe os dados dos filmes de fantasia sorteados, explicando cada função e detalhe dos blocos de códigos usados no Main.dart, explicando o código geral. 





