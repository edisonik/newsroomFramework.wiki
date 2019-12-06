### Descrição da interface do sistema
A tela de criação e edição de artigos possui os campos de **título**, **subtítulo**(ou 'sutian') e **texto** que são de inserção textual e também possui os campos de **editoria** e **autores** que são de seleção múltipla.

> O botão **Anotar** executa o algoritmo de anotação sobre o texto e salva o artigo gerando uma lista de conceitos encontrados. (Conforme citado por Vitor em seu TCC)

Os conceitos podem ser desmarcados da lista por quem está anotando caso não tenham de fato uma correspondência semântica com o texto e também podem ser adicionados por meio do seletor com rótulo **Conceitos a adicionar**, conforme dito no TCC.

Após a anotação é gerada na mesma página uma lista com os cinco artigos supostamente mais relacionados com o artigo que
está sendo editado.

***
### Modelo do banco de dados
O banco de dados contém todos os dados do sistema de gerenciamento de conteúdo e as triplas RDF das anotações
semânticas em um mesmo banco relacional.

> Cada artigo pode estar relacionado a várias editorias e a vários autores assim como uma dada editoria e um 
dado autor pode estar relacionado a vários artigos. Cada artigo possui zero ou mais artigos publicados relacionados.

Os artigos publicados possuem o **conteúdo do artigo** que aparece na web(HTML), o **arquivo RDF** de anotações
semânticas do mesmo e uma **data de publicação**.

***
### A anotação
A anotação semântica feita no sistema é uma anotação semi-automática. O algoritmo de anotação recebe o texto e usando a ontologia produz uma lista de anotações sugeridas.

> O algoritmo divide o texto do artigo em uma lista de listas em que cada item da lista é um período do texto dividido em palavras na ordem em que as mesmas estão no período. Em seguida é construída uma lista com todos os conceitos a serem procurados no texto.

* Mais informações podem ser encontradas no TCC desse projeto.