O padrão adotado para o desenvolvimento é o **MVC** - Model View Controller. Neste modelo a apresentação dos dados e interação dos usuários (front-end) são separados dos métodos que interagem com o banco de dados (back-end), mas as camadas são interconectadas através de um controlador. 

O padrão **MVC** tem o benefício de isolar as regras de negócio da lógica de apresentação (interface com o usuário). Isso possibilita que se tenham várias interfaces para o usuário que podem ser modificadas sem que haja a necessidade da alteração das regras de negócio.

O funcionamento do **MVC** é muito simples: quando um evento é executado na interface, por exemplo um clique em um botão, a interface (**view**) irá se comunicar com o controlador (**controller**) que por sua vez se comunica com as regras de negócio (**model**).

**Model**
O model é a ponte entre as camadas de view e controller. É a parte lógica da aplicação, que gerencia o comportamento dos dados através de regras de negócio, lógica e funções. Esta camada espera por chamadas das funções, que permitem o acesso para os dados a serem coletados, gravados ou exibidos.

**View**
View pode ser qualquer saída de representação dos dados, como uma tabela ou um diagrama. É onde os dados solicitados do model são exibidos. A view também possibilita as interações com o usuário, e irá interagir com o controller. Um exemplo dessa interação é um botão disponibilizado em uma view, no qual um usuário clica e aciona uma ação no controller.

**Controller**
Controller é o componente final do MVC, ele faz a mediação da entrada e saída, comandando a view e o model para serem alterados de forma apropriada conforme a solicitação do usuário.

Na figura abaixo tem-se um exemplo de fluxo no MVC considerando que o usuário deseja buscar por um produto específico na aplicação web.
![MVC.png](/.attachments/MVC-2b0d9de2-148e-486c-8521-a56a5da12fc0.png)


**Referências**
[MVC - Wikipédia](https://pt.wikipedia.org/wiki/MVC)
[Introdução MVC - Dev Media](https://www.devmedia.com.br/introducao-ao-padrao-mvc/29308)