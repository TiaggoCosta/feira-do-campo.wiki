A tecnologia de banco de dados utilizada neste projeto é o MongoDB.

O [MongoDB](https://www.mongodb.com/) é um software de banco de dados orientado a documentos livre, de código aberto e multiplataforma. Classificado como um programa de banco de dados **NoSQL**, o MongoDB usa documentos semelhantes a JSON com esquemas. Suas características permitem que as aplicações modelem informações de modo mais natural, pois os dados podem ser aninhados em hierarquias complexas e continuar a ser indexáveis e fáceis de buscar.
No MongoDB, o javascript pode ser usado em consultas, funções de agregação (como por exemplo MapReduce), e enviado direto ao banco de dados para ser executado, o que facilita para desenvolvedores que conhecem essa linguagem.

Um exemplo de documento da aplicação seria para representar produtos, como mostrado abaixo:


```
{
  "_id": "5cf0029caff5056591b0ce7d",
  "nome": "Tomate",
  "descricao": "Tomate orgânico, muito mais saudável para você e sua familia!",
  "preco": "4.99",
  "vendedor": "Marta",
}
```
