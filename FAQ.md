
Como todo bom projeto, vamos começar com um FAQ (frequently asked questions).

### De onde viemos e para onde vamos (na computação)? 

É importante pesquisar um pouco sobre a história da computação, para entender os porquês das tecnologias modernas e o que esperar de mudanças para o futuro. Mas esta é uma pergunta que depende de muitas outras áreas: física, química, economia, política. Pois o hardware depende da física e química, mas o que se deseja e se pode fazer com estes hardwares dependem da economia e política. 

### O que é um Algoritmo?

> sequência finita de regras, raciocínios ou operações que, aplicada a um número finito de dados, permite solucionar classes semelhantes de problemas.

É uma receita para se resolver algum problema "bem posto".

### O que é uma Estrutura de Dados?

>Estrutura de dados é o ramo da computação que estuda os diversos mecanismos de organização de dados para atender aos diferentes requisitos de processamento.

É procurar uma maneira conveniente de organizar os dados para facilitar o processamento.

### Qual a melhor linguagem de programação para implementar Algoritmo?

> É difícil fazer previsões, especialmente sobre o futuro.

Muitas linguagens foram criadas e esquecidas, de maneira que, provavelmente, muitas linguagens de hoje serão esquecidas. Como as linguagens são muitas vezes criadas com propósitos específicos, é importante estar apto a aprender qualquer uma, no caso, a mais conveniente para o trabalho em questão.

### Um código é um texto como qualquer outro?

Não, não e não! Dificilmente uma só pessoa trabalha num programa sozinha, pois os programas têm ficado cada vez mais complexos e longos, de maneira que é importante desenvolver códigos que sejam claros e de fácil compreensão, possibilitando que terceiros possam dar manutenção e continuidade ao trabalho. Diferentemente de textos, códigos têm diferentes versões, sendo que as novas versões podem apresentar problemas (bugs) e às vezes é preciso voltar a versão anterior (revert).

### Como gerenciar códigos?

Antigamente (mas até hoje algumas pessoas ainda fazem isto), os desenvolvedores mantinham diferentes versões dos arquivos dos programas em diferentes pastas numeradas denotando as diferentes versões. Qual o problema disto? Uma vez detectado um problema (bug) era impossível saber com precisão em que pasta (versão) continha um código sem erros, pois não era possível saber o que foi alterado em cada versão. Para resolver este tipo de problema, várias ferramentas foram desenvolvidas. Atualmente, a mais conhecida é o [Git](https://git-scm.com/).

### Como desenvolver um "bom" código?

O que pode ser considerado um bom código é subjetivo. Mas, em geral, algumas regras básicas podem ser encontradas.
As minhas prediletas são as do [Zen do Python](https://www.python.org/dev/peps/pep-0020/):

* Beautiful is better than ugly.
* Explicit is better than implicit.
* Simple is better than complex.
* Complex is better than complicated.
* Flat is better than nested.
* Sparse is better than dense.
* Readability counts.
* Special cases aren't special enough to break the rules.
* Although practicality beats purity.
* Errors should never pass silently.
* Unless explicitly silenced.
* In the face of ambiguity, refuse the temptation to guess.
* There should be one-- and preferably only one --obvious way to do it.
* Although that way may not be obvious at first unless you're Dutch.
* Now is better than never.
* Although never is often better than *right* now.
* If the implementation is hard to explain, it's a bad idea.
* If the implementation is easy to explain, it may be a good idea.
* Namespaces are one honking great idea -- let's do more of those!


Adote um padrão de código, por exemplo [C++ Coding Standard](https://users.ece.cmu.edu/~eno/coding/CppCodingStandard.html)

### Como testar o código?

> Os programas fazem o que eles deveriam, não o que gostaríamos que eles fizessem.

Assim que escrevemos um programa, para testar inserimos alguns dados e imprimimos o resultado do programa, a fim de ver se os resultados são os que esperamos.  Este tipo de desenvolvimento é conhecido como "Print driven development", e tem algumas desvantagens. Se alterarmos o código, para garantir que ela ainda faz o que deveria e que nenhum erro foi introduzido, precisamos, manualmente, fazer vários testes novamente. Para evitar este trabalho manual, é recomendado usar uma metodologia de desenvolvimento conhecida como [TDD](http://tdd.caelum.com.br/) (Test Driven Development), e um framework de testes, por exemplo, para C++ temos o [Google Tests](https://github.com/google/googletest).
