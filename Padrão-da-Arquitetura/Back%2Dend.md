O back-end é focado nas regras de negócio. No padrão **MVC**, isso significa as camadas de modelo e controle.

Para o desenvolvimento do back-end neste projeto são utilizadas as tecnologias NodeJS e Express.

**NodeJS**
[NodeJS](https://nodejs.org/en/) é uma plataforma para construção de aplicações web escaláveis de alta performance usando **JavaScript**. Ele é construído em cima da engine V8 que interpreta JavaScript, criado pela Google e usado no navegador Chrome. Isso quer dizer que o javascript pode ser usado pelo lado do servidor também, e não só pelo browser, como normalmente ocorre.
A principal característica que diferencia o NodeJS de outras tecnologias, como PHP, Java, C#, é o fato de sua execução ser **single-thread**, apenas uma thread é responsável por executar o código Javascript da aplicação, enquanto que nas outras linguagens a execução é multi-thread. A imagem abaixo mostra a diferença da execução do modelo tradicional para o NodeJS.
<IMG  src="https://www.opus-software.com.br/wp-content/uploads/2019/04/Captura-de-Tela-2019-04-22-a%CC%80s-15.26.05-274x300.png"/>

Algumas caracteríscticas do NodeJS são:
- Orientado a eventos
- I/O assíncronas
- Única thread de execução
- Alta performance
- Open-source
- Multiplataforma

**Express**
O [Express](https://expressjs.com/pt-br/) é um framework node para ajudar a organizar um WebApp em uma arquitetura MVC no lado do servidor. Ele ajuda na criação de abstrações de rotas, middlewares, processamento de solicitações e visualizações e muitas outras funções para facilitar a criação de WebApps, API's e RESTFUL.
O Express está voltado para a criação e obtenção de dados a partir do servidor.
O express fornece métodos para especificar qual função é chamada para lidar com requisições HTTP (GET, POST, SET, etc.). Com o middleware express é possível adicionar suporte para cookies, sessões e usuários facilmente.

Com o Express e o NodeJS são expostas as rotas a serem consumidas pelas views do WebApp. Uma rota do aplicativo seria, por exemplo, **/get/produtos** para trazer à view todos os produtos cadastrados, ou então **/get/produtos/{tipo}** para buscar por um tipo de produto específico.


**Referências**
[Node.js – O que é, como funciona e quais as vantagens](https://www.opus-software.com.br/node-js/)
[Node.js — O que é, por que usar e primeiros passos](https://medium.com/thdesenvolvedores/node-js-o-que-%C3%A9-por-que-usar-e-primeiros-passos-1118f771b889)
[Introdução Express/Node](https://developer.mozilla.org/pt-BR/docs/Learn/Server-side/Express_Nodejs/Introdu%C3%A7%C3%A3o)