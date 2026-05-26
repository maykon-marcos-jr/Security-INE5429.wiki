<div class="image-pair" style="text-align: center; display: flex; margin: 0 0; gap: 60px;">
  <div class="image-container">
    <img src="Assignments/images/UFSC.png" alt="UFSC" style="flex: 1;width: 100%;   height: 150px;">
  </div>
  <div>
    <p>Universidade Federal de Santa Catarina<br>Centro Tecnológico<br>Departamento de Informática e Estatística<br>Ciência da Computação<br>INE5429 - Segurança em Computação</p>
  </div>
  <div class="image-container">
    <img src="Assignments/images/CTC.png" alt="CTC" style="flex: 1;width: 100%;   height: 150px;">
  </div>
</div>

<div>
<h1 style="text-align: center">Geração de Números Aleatórios e Primalidade</h1>
<p style="text-align: center"> Maykon Marcos Junior</p>
</div>

<div style="page-break-after: always;">
    <p style="text-align: center">Florianópolis<br>2026</p>
</div>

# Bloco 1
---
## Questão 1
---
Pergunta:
- Explique brevemente os algoritmos que você escreveu na atividade VPL - RNG e inclua as referencias que você utilizou para a escrita do algoritmo.

Ambos os algoritmos foram implementados como pedido, usando a modificação de sempre coletar apenas o LSB das iterações para comprar a string binária do número aleatório.
- As funções para cada algoritmo foram implementadas diretamente com um caráter iterativo, com o número de bits desejados sendo um dos parâmetros
- Os parâmetros fixos estipulados são definidos na função que chama ambos os algoritmos, não nos algoritmos em si (favorecendo a reutilização)

Nenhuma referência foi usada além da própria descrição do trabalho e conhecimentos prévios de python.

## Questão 2
---
Pergunta:
- Gere números pseudo-aleatórios de grande porte (até 4096 bits), utilizando os dois algoritmos implementados e submetidos na atividade VPL - RNG. Os tamanhos a serem gerados são: 40, 56, 80, 128, 168, 224, 256, 512, 1024, 2048 e 4096 bits.
- A execução deve ser realizada localmente para medir e identificar o desempenho dos algoritmos.
- Compile os resultados em uma tabela com o Algoritmo, o Tamanho do Número (em bits) e o Tempo de Geração.

| Nº Bits | Algoritmo | Tempo de Geração  |
| ------- | --------- | ----------------- |
| 0040    | LCG       | 0.000012776136398 |
| 0040    | BBS       | 0.000007369041443 |
| 0056    | LCG       | 0.000016701459885 |
| 0056    | BBS       | 0.000010839939117 |
| 0080    | LCG       | 0.000024300098419 |
| 0080    | BBS       | 0.000016828298569 |
| 0128    | LCG       | 0.000040057897568 |
| 0128    | BBS       | 0.000029986619949 |
| 0168    | LCG       | 0.000120608329773 |
| 0168    | BBS       | 0.000084525823593 |
| 0224    | LCG       | 0.000082140684128 |
| 0224    | BBS       | 0.000038899183273 |
| 0256    | LCG       | 0.000070362091064 |
| 0256    | BBS       | 0.000043488264084 |
| 0512    | LCG       | 0.000153416156769 |
| 0512    | BBS       | 0.000094719886780 |
| 1024    | LCG       | 0.000315164804459 |
| 1024    | BBS       | 0.000181944370270 |
| 2048    | LCG       | 0.000595343589783 |
| 2048    | BBS       | 0.000389833450317 |
| 4096    | LCG       | 0.001175893068314 |
| 4096    | BBS       | 0.000734741210938 |

## Questão 3
---
Pergunta:
- A partir dos dados obtidos na Questão 2, construa uma discussão crítica sobre o tempo de execução de ambos os algoritmos em relação ao tamanho dos bits.
- Qual é a complexidade assintótica (Notação Big-O) observada e teórica para cada algoritmo?
- Para avaliar a qualidade dos números gerados, aplique um teste estatístico de aleatoriedade básico (como o Teste de Frequência/Monobit ou utilize uma biblioteca externa adequada). Explique brevemente o funcionamento do teste escolhido, os parâmetros utilizados e discuta se as sequências geradas por ambos os algoritmos foram aprovadas.
- ___Observação___: Para a avaliação da qualidade dos números gerados, devem ser utilizados os valores produzidos em cada iteração do algoritmo implementado, utilize os números gerados para um número de pelo menos 40 bits.


Os valores iniciais de tempo eram bem inconsistentes, então foi feito um sistema de média, onde o tempo para o algoritmo, com os mesmos parâmetros, é mensurado 1000 vezes e então a média é tomada como o valor.
- Na versão da média, ao contrário do esperado, observa-se o algoritmo BBS sendo consistentemente mais rápido do que o LCG, já que o BBS exige menos operações por iteração/bit.
- A complexidade assintótica observada parece linear ao número de bits, portanto logarítmica ao valor do número.

A observação da questão menciona usar os valores produzidos a cada iteração, mas isso pouco relaciona-se com a qualidade do algoritmo em si (depende apenas dos parâmetros usados), então será assumido que a qualidade refere-se apenas ao valor final gerado.
- Para isso, foi usada a função monobit
    - encontrada em https://gist.github.com/StuartGordonReid/3b7926ab5c9a3319bfc2.
    - Ela avalia a distribuição de 1's e 0's na string gerada e mensura o quão próxima de 50% está
- Os parâmetros recomendados pelo VPL fazem com que o LCG sempre retorne uma sequência alternada de 0's e 1's, portanto tem pontuação perfeita (100%) no monobit.
- Os mesmos parâmetros são mais variáveis no BBS, indo de 30% com 60 bits, 84% com 100, 37% com 80 e 75% com 40 bits.
- O teste escolhido pouco pode determinar a qualidade do algoritmo, mas indica fortemente que os parâmetros usados são inadequados para obter aleatoriedade.

## Questão 4
---
Pergunta:
- O Linear Congruential Generator (LCG) destaca-se pela sua extrema velocidade, sendo amplamente utilizado em funções básicas de linguagens de programação. 
    - No entanto, não é recomendado seu uso em criptografia.
- Demonstre, matematicamente ou através de um cenário prático, como um atacante que possua conhecimento de uma pequena sequência de saídas consecutivas do LCG consegue prever todos os números futuros e anteriores, quebrando a segurança do sistema.

```
(X[n+1] - X[n]) mod m = (a . X[n] + c) mod m - (a . X[n-1] + c) mod m
(X[n+1] - X[n]) mod m = a(X[n] - X[n-1]) mod m
[ (X[n+1] - X[n]) / (X[n] - X[n-1]) ] mod m = a mod m
```
Ou seja, conhecendo 3 saídas consecutivas já é possível estimar o multiplicador e o módulo. com os quais é trivial encontrar a variável independente (c), as próximas sementes e qualquer anterior
- Mesmo que exijam-se métodos mais elaborados para encontrar a semente inicial com certeza, bastaria alguma tentativa e erro para encontrar o número atual de bits.

## Questão 5
---
Pergunta:
- Ao contrário do LCG, o algoritmo de Blum Blum Shub (BBS) é considerado criptograficamente seguro.
- Qual é a dificuldade computacional que garante a segurança do BBS, impedindo que um atacante deduza a semente inicial ou os próximos bits apenas observando a saída gerada?

Mesmo sabendo 2 ou 3 entradas seguidas, a aplicação de módulo no quadrado impede uma relação clara e consistente entre 2 entradas consecutivas (a menos que o resultado do quadrado ainda seja menor que m), e mesmo assim saber uma entrada não permite calcular a anterior​ (por causa da raiz quadrada modular).

## Questão 6
---
Pergunta:
- Sobre os algoritmos LCG e BBS.
- Que melhorias foram identificadas para esses algoritmos?
- Quais os riscos/vetores de ataque atuais foram identificados para os algoritmos?

LCG:
- Como melhoria, destacam-se a escolha criteriosa de parâmeros (como o módulo ser um primo grande para um grande período de variabilidade) e usar LCG combinados (ex: somar saídas de dois LCGs com parâmetros distintos) para aumentar o período e reduzir correlações.
- Como risco, há a previsibilidade, na qual obter 3 resultados consecutivos basta para encontrar todos os parâmetros.

BBS
- Como melhoria, a principal também é a escolha criteriosa de parâmetros (primos grandes e congruentes a 3 mod 4; semente coprima de m, etc...) e a combinação com outros geradores de números aleatórios
- Entre os riscos, o maior está na descoberta da semente inicial e o módulo, permitindo refazer todos os passos; mesmo o reuso da semente poderia permitir uma estimativa de m
---
# Bloco 2
---
## Questão 7
---
Pergunta:
- Explique brevemente os algoritmos que você escreveu na atividade VPL - Números Primos e inclua as referências que você utilizou para a escrita do algoritmo.
- Além disso, você testou algum cenário onde os resultados de Fermat e Miller-Rabin foram distintos?
- Qual critério pode ser utilizado para definir qual é a resposta com maior probabilidade de estar certa?

Os algoritmos foram implementados seguindo as descrições nos slides e, para o algoritmo de Euclides do qual o Fermat dependem, inspirados em implementações para o algoritmo estendido de Euclides.
- O algoritmo de Fermat foi implementado como uma simples chamada ao algoritmo de Euclides (implementado separadamente) para verificar se os números são relativamente primos e então verificando se 'a' é uma raiz primitiva de 'p'.
- Referência: https://www.geeksforgeeks.org/python/python-program-for-basic-and-extended-euclidean-algorithms-2/.

Divergência nos algoritmos:
- Na própria descrição do trabalho havia um exemplo (2 561) onde os algoritmos divergiam
- O critério usado é que, se 1 dos algoritmos diz que é composto, então é composto.
- Ambos os algoritmos servem de prova de não-primalidade, então se qualquer 1 deles afirme que é um número composto, esse estará certo.


## Questão 8
---
Pergunta:
- Durante a implementação, nota-se que certos números compostos (como o 561) conseguem passar no teste do Pequeno Teorema de Fermat para praticamente todas as bases co-primas testadas.
- Defina o que são esses números e explique matematicamente por que eles representam uma limitação estrutural irremovível de Fermat, justificando por que simplesmente aumentar a quantidade de bases aleatórias testadas não resolve esse problema de falsos positivos.

Esses são os números de Carmichael:
- Um número composto, sem que nenhum dos primos que o fatoram se repita e tal que:
    - para qualquer primo p que divida o número de Carmichael C, (p-1) divide (C-1).
    - Portanto, ele é um falso positivo para o Teorema Fermat desde que a base seja coprima do número.
- Referência: https://mathcenter.oxford.emory.edu/site/math125/carmichaelNumbers/.


## Questão 9
---
Pergunta:
- Ambos os métodos implementados imprimem "provavelmente primo" e são testes probabilísticos.
- Qual é a relação entre a quantidade de bases “a” testadas e a taxa de erro do algoritmo?
- Se um sistema exige altíssima precisão criptográfica, quantas bases (ou iterações) geralmente são recomendadas para se ter certeza virtual de que um número é primo?

Para o teste baseado no Pequeno Teorema de Fermat:
- Um composto não especial, várias bases detectarão o erro.
- Mas existem os números de Carmichael, que passam para todas as bases coprimas
- Ou seja, a taxa de erro não decai garantidamente.

Já o Teste de Miller-Rabin tem uma garantia forte:
- Para qualquer número composto ímpar n: no máximo 1/4 das bases serão falsos positivos.
    - Referência: https://kconrad.math.uconn.edu/blurbs/ugradnumthy/millerrabin.pdf.
- Ou seja, após 'k' iterações com bases diferentes e independentes a probabilidade decai exponencialmente ((1/4)^k).
- O NIST recomenda pelo menos 25 iterações do Miller Rabin para segurança.
    - https://csrc.nist.gov/csrc/media/Projects/cryptographic-module-validation-program/documents/fips%20140-3/Archived/FIPS%20140-3%20IG%20%5B2024-12-20%5D.pdf

## Questão 10
---
Pergunta:
- No enunciado do trabalho prático de primalidade, para o teorema de Fermat, foi imposta uma regra: verificar se o MDC entre a base “a” e o número “p” é igual a 1 antes de realizar o teste.
- O que ocorreria matematicamente com o resultado da congruência de Fermat se ignorássemos essa regra e tentássemos uma base “a” que compartilha um fator primo com “p”?

Não seria válido, já que o Teorema de Fermat só aplica-se a números relativamente primos.

## Questão 11
---
Pergunta:
- Imagine que você precisa construir o módulo central de geração de números primos gigantes para um protocolo criptográfico.
- Testar a primalidade probabilística de números de 2048 bits consome muitos recursos.
- Descreva um pipeline otimizado: que técnicas de pré-filtragem você aplicaria antes de submeter o número aos testes de Miller-Rabin?
- Caso o número pseudo-aleatório gerado inicialmente seja reprovado na pré-filtragem ou no teste final, é possível utilizar uma estratégia mais eficiente em termos de custo computacional para encontrar o próximo candidato viável, em vez de acionar o gerador de números aleatórios (RNG) para criar um número gigante totalmente novo a partir do zero?

Pré-Filtragem:
- Garantir que o número é ímpar
- Divisão rápida pelos primos de 1-100
- Aplicar o Teorema de Fermat
- Só então Miller-Rabin

Geração de Novo número:
- O método mais direto, porém ingênuo, seria simplesmente testar ímpares maiores que o número aleatório gerado (somar de 2 em 2), mas já evita gerar outro número.
- Há também o uso da adaptação do método de fatoração "wheel" para esse propósito
    - Ele busca evitar testar valores ruins ao replicar padrões entre primos menores
    - Escolhe-se um "tamanho da roda" a partir dos menores primos, por exemplo {2, 3, 5} para formar uma roda = 30, e então escolhem-se os primos nessa roda, {11, 13, 17, 19, 23, 29, 31} e, iniciando com uma base 'n', somam-se só os primos dentro da roda, testando cada 1, depois de "completar a volta na roda", soma-se 30 e itera de novo.
- Referência en.wikipedia.org/wiki/Wheel_factorization.

