# Trabalhos

Todos os trabalhos devem ser colocados na sua conta no Github, crie um repositório com o nome “Algoritmos-\<Iniciais do seu nome\>” e coloque os trabalhos dentro de uma pasta com nome “trabalhos”. O trabalho deve ser enviado até a data prevista, caso contrário, não será validado. Comece a fazer o trabalho o quanto antes, para evitar imprevistos.

1. Criar uma classe “Matriz” que encapsula a memória alocada dinamicamente para uma matriz mxn. Fazer “overload” do operador “[]”! (Push até: 21/09/2018)
1. 
	1. Para a classe “Matriz” criada no trabalho anterior, fazer overload do operador “=” ([“assignment”](https://en.cppreference.com/w/cpp/language/copy_assignment)) e do [construtor por cópia](https://en.cppreference.com/w/cpp/language/copy_constructor).(Push até: 01/10/2018) 
	1. Criar uma pasta “resumos” e dentro colocar um arquivo texto “ponteiros.md” com um resumo sobre os conceitos de ponteiros, o texto deve estar formatado em [Markdown](https://guides.github.com/features/mastering-markdown/). O resumo deve ter dois “commits”. Em uma primeira versão, adicione apenas as suas ideias, na segunda versão, faça uma busca bibliográfica e melhore o texto. Não esqueça de adicionar as referências!(Push até: 01/10/2018)
	1. Criar um programa que calcula a área sob uma função pelo método de [Riemann](https://pt.wikipedia.org/wiki/Integral_de_Riemann). A função Riemann deve receber um ponteiro para uma função que será integrada, um vetor com os parâmetros para a função, o intervalo de integração, uma quantidade de retângulos e retornará uma aproximação para a área sob a curva.(Push até: 01/10/2018)
1. Fazer um “Fork” do repositório de um colega. Separar a implementação da declaração (criar arquivos .cpp e .h) da classe “Matriz” do repositório do colega. Criar “testes” unitários para a classe “Matriz”. Fazer um “Pull request” para o repositório original do colega e discutir as alterações feitas.  O trabalho termina quando o colega estiver satisfeito com as alterações e aceitar o seu “Pull request”. (Terminar até 22/10/2018)

1. Implementar os operadores “+”, ”-”, “*” para a classe Matriz com as operações padrões de soma, subtração e multiplicação de matrizes.  Implementar também o operador “<<” para permitir imprimir um objeto Matriz através do comando “cout”. Criar testes para estes operadores! (Push até: 22/10/2018)

1. Criar uma lista circular duplamente encadeada. A classe "CircularList" que encapsula essa lista deve ter um ponteiro "position" que aponta para algum "node" da lista. A lista precisa ter métodos para: pegar o valor para o qual "position" aponta; apagar o "node" para o qual "position" aponta e fazer "position" apontar para o próximo "node"; fazer "position" apontar para o próximo "node"; fazer "position" apontar para o "node" anterior. Além de outros métodos quem venham a ser necessários para uma boa utilização da classe. Testar o código! (Push até: 31/10/2018)

1. Trabalho sobre custo computacional:
	1. Escrever um resumo sobre custo computacional (dar referências, usar regras da ABNT) em um arquivo “RESUMO.MD” numa pasta “buscas_e_custo”.
	1. Implementar a busca binária e a busca “ingênua”, as funções devem receber ponteiros definindo os elementos de início e fim da busca e o elemento a ser buscado.  A função deve retornar um ponteiro para a posição na qual se encontra o elemento de interesse, caso contrário, a função retorna um ponteiro nulo. Testar com gtests. (Colocar os códigos na pasta “buscas_e_custo/codigos”)
	1. Realizar simulações computacionais para comprovar o custo computacional das duas buscas em números aleatórios, como foi feito em aula. Plotar os gráficos no gnuplot e disponibilizar os scripts utilizados no também no repositório. (colocar os arquivos em “buscas_e_custo/graficos”)
	1. Adicionar ao resumo a sua análise sobre o custo computacional das buscas, com os gráficos e referências da literatura em (ABNT). 
