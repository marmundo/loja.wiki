# Introdução
Apesar do paradigma orientado a objetos estar sendo cada vez mais difundido no processo de desenvolvimento de software, no entanto persistir (armazenar os objetos em um banco de dados) não é uma tarefa simples e produtiva.

O mercado este dominado pelos bancos de dados relacionais. Neste contexto, o mapeamento do modelo orientado a objetos para o relacional é uma necessidade importante no processo de desenvolvimento de software.

Existe diversos frameworks para o mapeamento objeto relacional, onde o mais conhecido é o Hibernate.

# Mapeamento Objeto Relacional

Uma Camada de Persistência de Objetos é uma biblioteca que permite a realização do processo de persistência (isto é, o armazenamento e manutenção do estado dos objetos em algum meio não-volátil, como um banco de dados) de forma transparente.

## Vantagens

Dentre as diversas vantagens obtidas com a utilização da Camada de Persistência, pode-se destacar o fato do analista/programador poder trabalhar como se estivesse em um sistema completamente orientado a objetos.

Outra vantagem é que os acessos realizados diretamente ao banco de dados da aplicação são isolados, e os processos de construção de consultas e operações de manipulação de dados são centralizados em uma camada inacessível ao programador. Esse encapsulamento torna as aplicações mais confiáveis, permitindo até mesmo que o próprio SGBD ou a estrutura de suas tabelas possam ser alterados sem a necessidade de revisar e recompilar os programas.

## Regras de Mapeamento

Os objetos encapsulam atributos e operações. Os bancos de dados relacionais representam de forma eficiente os atributos, mas são limitados na representação das operações. Desta forma podemos estabelecer uma analogia entre objetos e tabelas, e entre atributos e colunas.

Para mapear um objeto em uma tabela relacional, os atributos desse objeto são representados através de colunas na tabela.

### Regras

1. Todas as tabelas (ou relações) devem ter uma chave primária. Em um sistema orientado a objetos, cada objeto é único. Essa unicidade é garantida através da introdução de um “identificador de objetos” (OID – Object IDentifier). Esse OID é gerado pelo sistema, não podendo ser alterado pelo usuário.
2. Mapeamento de atributos: 
- Os atributos simples são mapeados para colunas. 
- Os atributos compostos podem ser mapeados em várias colunas.
- Já os atributos multivalorados devem ser mapeados em tabelas onde a chave primária é composta pela chave primária da tabela que representa a classe que contém o atributo multivalorado e pela chave primária que representa o atributo multivalorado.
![Atributo multivalorado](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image005.png)
3. Herança: pode-se mapear este conceito de três formas. A primeira é simplesmente criar uma tabela para cada classe. A segunda forma é criar uma única tabela para toda a hierarquia de classes. Por último, pode-se criar uma tabela para cada classe concreta.
- Na técnica de criação de uma tabela para cada classe, os atributos da tabela são os atributos específicos da classe e mais uma coluna de chave estrangeira que referencia a chave primária da tabela pai. As desvantagens do uso dessa técnica é que são geradas muitas tabelas no banco de dados, fazendo com que haja uma demora maior para ler e gravar os dados. Por esse mesmo motivo, algumas consultas acabam sendo bastante dificultadas, obrigando a criação de views para agilizar o processo.
![tabela para cada classe](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image011.png)
- A classe raiz é tomada por base, pois é nela que todos os atributos são armazenados. Essa técnica facilita as consultas, pois os dados de um objeto estão em uma única tabela. O principal problema é que há um desperdício de espaço no banco de dados. Além disso, a performance pode ser prejudicada.
![heranca em uma tabela](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image014.jpg)
- Caso se opte por criar uma tabela para cada classe concreta, deve-se incluir em cada tabela tanto os atributos específicos, quanto os atributos herdados da classe que ela representa. Como os dados de uma classe ficam todos em uma única tabela, as consultas são facilitadas.
![uma tabela por classe](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image016.jpg)

## Associações
### Associações Muitos-para-Muitos
Devemos criar uma tabela associativa em que a chave primária é composta pelas chaves primárias das tabelas associadas à tabela associativa.
![muito para muitos](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image018.jpg)
### Associações Muitos-para-Muitos com Classe de Associação
Aplica-se a regra da associação muitos-para-muitos e os atributos da classe associativa permanecerão na tabela que é gerada para mapear a associação
![a2](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image019.png)
### Associações Um-para-Muitos
A tabela cujos registros podem ser endereçados diversas (lado Muitos do relacionamento) vezes é a que herda a referência da tabela cuja correspondência é unitária.
![a3](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image022.jpg)
### Associações Um-para-Muitos com Classe de Associação
Aplica-se a regra da associação um-para-muitos e os atributos da classe associativa são herdados como atributos normais pela tabela que herda a chave estrangeira.
![a4](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image024.jpg)
### Associações Um-para-Um
Nesse tipo de associação, o analista deve optar por gerar uma única tabela no modelo relacional, ou então gerar duas tabelas (uma para cada classe).
Se for escolhida a primeira opção, os atributos da classe agregada devem ser colocados na mesma tabela da classe agregadora. Nessa técnica, a performance é melhor, pois é preciso acessar uma única tabela. Além disso, o objeto agregado é automaticamente excluído quando o objeto agregador é eliminado, não havendo a necessidade da implementação de triggers ou rotinas especiais na aplicação para garantir a consistência do banco de dados. A grande desvantagem dessa técnica é que a incorporação dos atributos aumenta a quantidade de páginas que são recuperadas em cada acesso à tabela.

No caso da opção ser pela geração de duas tabelas, uma delas deve herdar como um atributo normal (chave estrangeira) a chave primária da outra tabela. Essa técnica facilita a manutenção das tabelas e torna a estrutura do banco de dados mais flexível. Porém, as consultas necessitam de uma operação de junção (join) ou pelo menos dois acessos ao banco de dados. Se o acesso aos dados de ambas as tabelas não for muito freqüente, esta alternativa é aceitável, caso contrário, essa alternativa pode não ser a mais adequada. Outra desvantagem de gerar uma tabela para cada classe é que para manter a consistência do banco de dados entre essas tabelas, por ocasião de operações de exclusão de objetos, é necessário implementar triggers ou rotinas especiais na aplicação.
![](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image026.jpg)
![](https://www.devmedia.com.br/Imagens/gold/SQL/40/08%20-%20SQL42_Mapeamento_OO_Relacional_V3.gladstone_arquivos/image028.jpg)
## Referencias
[1](https://www.devmedia.com.br/tecnicas-de-mapeamento-objeto-relacional-revista-sql-magazine-40/6980)