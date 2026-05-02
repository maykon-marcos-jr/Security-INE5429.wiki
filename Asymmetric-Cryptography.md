---
aliases:
  - Assymmetric Cryptography
  - Criptografia Assimétrica
  - Criptografia de Chave Pública
  - Public Key Cryptography
---
```mermaid
---
config:
  look: classical
  theme: neutral
  layout: dagre
---
stateDiagram
    A: Texto Claro X
    B: Algoritmo de Cifragem
    C: Chave K1
    D: Algoritmo de Decifragem
    F: Texto Claro X
    E: Chave K2
    A --> B
    C --> B
    B --> D: Y = E(X, K1)
    E --> D
    D --> F: X = D(Y, K2)
```

Usa chaves diferentes para criptografar e descriptografar ($K1 \neq K2$)
- Exige matemática muito mais complexa e custosa
    - Chaves bem maiores também
- Contém sempre uma chave pública (pk) e uma secreta/privada (sk)
    - Nem sempre a pk é para criptografar e a sk para descriptografar, 
    - para [assinatura digital](Digital-Signatures.md) é o contrário
- Deve ser computacionalmente inviável descobrir a sk a partir da pk ou decifrar uma mensagem usando a chave de cifragem.
# Aplicações e Categorias
---
Há 3 categorias de cripto-sistemas assimétricos
- Cifragem/decifragem
    - Usa a pública para cifrar e a provada para decifrar
- [Assinatura digital](Digital-Signatures.md)
    - Usa a chave privada para cifrar, e a pública para decifrar (permite conferir que foi a privada que cifrou).
- Troca de chaves
    - Usa cripto assimétrica para criptografar chaves simétricas.

Ainda existem problemas quanto a garantir que a chave pública pertença a quem diz.

| Algoritmo      | Cripto/Decripto | Assinatura Digital | Troca de Chaves |
| -------------- | --------------- | ------------------ | --------------- |
| RSA            | Sim             | Sim                | Sim             |
| Curva Elíptica | Sim             | Sim                | Sim             |
| Diffie-Hellman | Não             | Não                | Sim             |
| DSS            | Não             | Não                | Não             |

## Diffie Hellman
---
Baseado no problema do [logaritmo discreto](Number-Theory.md#Logaritmo%20Discreto).
- Dado $\large Y = z^x \mod P$, mesmo com __z__, __Y__ e __P__; é computacionalmente inviável calcular __x__.
- Vulnerável a Man-In-The-Middle
    - Pois permite fabricar a comunicação
    - Resolvido com [autenticação](Auth-Protocols.md)
- Focado para permitir troca de chaves com segurança

Usado em:
1. <u>TLS</u>/<u>SSL</u>:
    1. Protocolo utilizado na proteção de tráfego web (HTTPS),
    2. frequentemente utiliza DH para estabelecer conexões seguras. 
    3. Importante na proteção de dados sensíveis trafegados pela internet
2. <u>SSH</u>:
    1. Provê acesso remoto seguro à sistemas computacionais.
    2. Utiliza DH para criar uma chave entre cliente e servidor para a transmissão de dados cifrados.
3. <u>VPN</u>:
    1. Usado para estabelecer um canal de comunicação seguro na internet.
    2. Utiliza DH para estabelecer um túnel seguro entre cliente e o servidor VPN

### Funcionamento
---
Parâmetros Públicos:
- ___p___: Número Primo
    - Costuma-se usar p de 2048 bits
- ___z___: Raiz Primitiva de $\mathbb{Z}_p^*$.

Parâmetros Privados:
- $X_a \text{ e } X_b$: Números Aleatórios menores que _p_.

Algoritmo:
0. Pessoa ___A___ e ___B___ estão se comunicando.
1. Pessoa ___A___ gera $X_a$ e pessoa ___B___ $X_b$.
2. Pessoa ___A___ gera $\large Y_a = z^{X_a} \mod p$ e ___B___ gera $\large Y_b = z^{X_b} \mod p$
    1. Usando suas chaves privadas
3. Ambos compartilham sua chaves públicas.
4. Pessoa ___A___ define sua chave simétrica como $\large K = (Y_b)^{X_a} \mod p$ e pessoa ___B___ como $\large K = (Y_a)^{X_b} \mod p$, ambos chegando na _mesma chave_
5. porque $(Y_a)^{X_b} \mod p = (z^{X_a})^{X_b} \mod p = (z^{X_b})^{X_a} \mod p$.
## RSA
---
Cálculos em $ℤ_n$, onde $n = p \cdot q$.
- Utiliza [números primos](Number-Theory.md) ___p___ e ___q___
    - Valores secretos aleatórios
    - cada primo tem entre 512 e 1024 bits
- uma chave é a _inversa multiplicativa_ da outra
    - chave pública = {e,n}
    - chave privada = {d,n}
- segurança baseada na dificuldade de fatorar n
    - que tem entre 1024 e 2048 bits

Cifragem e decifragem (<u>c</u> é a mensagem cifrada e <u>m</u> a mensagem original)
- $\huge c = E(m, e) = m^e \mod n$.
    - $\large c, m \in ℤ_n$.
- $\huge m = D(c, d) = c^d \mod n$.
    - Porque $\large c^d = (m^e)^d = (m^d)^e$.

Geração de chaves
- __p__, __q__ primos
    - valores secretos e escolhidos
- $n = p \cdot q$
    - valor público e calculado
- $\phi(n) = \phi(p \cdot q) = \phi(p) \cdot \phi(q) = (p-1)(q-1)$
    - valor secreto
    - só quem sabe ___p___ e ___q___ consegue calcular
- As chaves <u><b>e</b></u> e <u><b>d</b></u> são inversas multiplicativas módulo ϕ(n)
    - Escolhemos o <u><b>e</b></u> tal que: $\large mdc(ϕ(n),e) = 1 \land 1 < e < ϕ(n)$.
        - garante que ***<u><b>e</b></u>*** terá inversa
    - Calculamos <u>d</u> tal que $e \cdot d ≡ 1 (\mod ϕ(n))$.
        - ou seja: $\large (e \cdot d) \mod ϕ(n) = 1$.
        - ou ainda: $\large (e \cdot d) = k \cdot \phi(n) + 1$.
    - Ou seja, <u><b>d</b></u> é a inversa multiplicativa de <u><b>e</b></u> módulo ϕ(n)
        - encontrada com o [Algoritmo de Euclides Estendido](Number-Theory.md#Algoritmo%20de%20Euclides%20Estendido). 
### Requisitos
---
1. __Corretude__: É possível encontrar valores para ___e___, ___d___, ___n___ tal que $\huge \forall{m} < n : m^{e d} \mod n = m$.
    1. Como $\large c^d = (m^e)^d = m^{1 + k \cdot \phi(n)} = m \times (m^{\phi(n)})^k$,
    2. pelo [Teorema de Euler](Number-Theory.md#Teorema%20de%20Euler), $\large m^{\phi(n)} \equiv 1 (\mod n)$ e $\large c^d \equiv (m^{\phi(n)})^k \times m \equiv m (\mod n)$.
    3. Dessa forma, decifrar com $m^{ed} \mod n$ encontra a mensagem original para qualquer $m < n$.
2. É relativamente fácil calcular $\large m^e \mod n$ e $\large c^d \mod n$ para para todo $m < n$.
    1. Cifragem e Decifragem usam exponenciação modular, que é eficiente ao usar a propriedade de [Aritmética Modular](Number-Theory.md#Aritmética%20Modular) para multiplicação, reduzindo uma grande exponencial em várias menores (cujo resultado pode ser reusado, _repeated squares_)
    2. ___e___ precisa ser escolhido para a eficiência nas multiplicações
        1. Normalmente, $e = 2^{16} + 1 = 65537$, 3, ou 17
            1. Como ___d___ precisa ser grande para aumentar a resistência a força bruta, é mais comum que ___e___ seja menor (para que sua inversa seja grande)
        2. São valores que tem 2 bits = 1 e o resto 0
3. É inviável determinar ___d___, mesmo conhecendo ___e___ e ___n___.
    1. Difícil pelo problema do [Logaritmo Discreto](Number-Theory.md#Logaritmo%20Discreto).
### Ataques
---
A chance de sucesso para qualquer tipo de ataque depende da implementação do algoritmo e da escolha dos parâmetros vulneráveis.
1. ___Força bruta___:
    1. tentar todas as possibilidades de chave privada
2. ___Ataques matemáticos___:
    1. Fatorar ___n___ para descobrir ___p___ e ___q___
        1. permite o cálculo de $ϕ(n) = (p – 1)(q – 1)$ e a determinação de $d ≡ e^{-1} (\mod ϕ(n))$.
    2. Determinar ϕ(n) diretamente, sem a necessidade de ___p___ e ___q___.
        1. assim como antes, permite determinar ___d___.
    3. Determinar d diretamente.
3. ___Timming attacks___:
    1. explora variações de tempo na execução de uma operação criptográfica
4. ___Ataques em hardware___:
    1. induzir erros de hardware em um módulo criptográfico para descobrir informações sobre a chave
5. ___Chosen cipher-text attack___:
    1. o atacante consegue acesso à mensagem original correspondente a uma cifra para descobrir informações sobre a chave

## Curvas Elípticas (ECC)
---
Mesma segurança de RSA com qualquer chave e usando chaves menores (ECC de 256 bits equivale a RSA de 2048 bits)
- _usa somas e multiplicações no lugar de multiplicações e exponenciação modular_.
- Mas os parâmetros das curvas ainda precisam ser seguras, e tem uma lista das boas
- Mas ele é bem mais moderno e mesmo testado comparado ao RSA (que é de 77).
    - E não é resistente a computadores quânticos mesmo.

___Curva elíptica___: E(a,b)
- Conjunto de pontos (x,y) que satisfaz a equação $y^2 = x^3 + ax + b$
- Variáveis e coeficientes estão restritos a valores em um conjunto especial de elementos ($E_p(a, b) = \mathbb{Z}_p$)
- Também define um ponto no infinito ___O___.

Propriedades
- Pontos na curva são fechados, então somar e multiplicar 2 pontos na curva resulta em outro ponto na curva
- Identidade: $P + O = P$.
- Inversa: $P = (x, y) \iff -P = (x, -y)$.
- $P + (-P) = O$.
- Ordem de um Ponto: O número pelo qual ele precisa ser multiplicado para chegar na origem.
    - é um caso especial do problema do logaritmo discreto, que é mais fácil
    - ordem _n_ de P: $n \cdot P = O$.

Para a criptografia:
- $\large P_2 = k \cdot P_1 | P_1, P_2 \in E_p(a, b) \land k < p$.
    - $P_1$ e $P_2$ são pontos na curva públicos
    - mas mesmo os conhecendo é inviável encontrar a chave k.
    - "Dividir" m ponto equivale a encontrar o logaritmo discreto.
- O uso para criptografia é equivalente ao Diffie-Hellman.
    - Ainda usa o problema do logaritmo discreto, só que em curvas elípticas, encontrando o multiplicador $k$ ao invés do expoente $x$.
### Funcionamento
---
Parâmetros Públicos
- ___p___: Número primo ou potência de 2 ($2^m$)
- ___a, b___: parâmetros para a curva $E_p(a, b)$.
- ___G___: ponto $(x_1, y_1)  \in E_p(a, b)$ cuja ordem é um valor grande __n__
    - A ordem é o menor inteiro tal que $nG = O$.

Parâmetros Privados
- $\large n_a$: Número aleatório < n gerado pela pessoa ___A___ (chave privada).
- $\large n_b$: Número aleatório < n gerado pela pessoa ___B___ (chave privada).

__Algoritmo Para a Troca de Chaves__:
1. Pessoa ___A___ calcula $\large P_a = n_a \times G$ e envia à Pessoa ___B___.
    1. Chave pública de A
2. Pessoa ___B___ calcula $\large P_b = n_b \times G$ e envia à Pessoa ___A___.
    1. Chave pública de B
3. Ambos conseguem obter a mesma chave com: $K = n_a \times P_b = n_b \times P_a$.

___Algoritmo para Cifrar e Decifrar Mensagens___:
1. Geram-se as chaves privadas $n_a, n_b$ e públicas $P_a, P_b$.
2. A pessoa ___A___ codifica a mensagem secreta $P_m$ usando ___k___ e cifra usando $P_b$ para enviar $C_m$.
    1. $\large C_1 = k \cdot G$
    2. $\large C_2 = P_m + k \cdot P_b$.
    3. $\large C_m = \set{C_1, C_2}$.
3. o código $C_m$ é enviado à pessoa ___B___.
4. A pessoa ___B___ consegue decifrar usando sua chave privada.
    1. $\large P_m = C_2 - n_b \cdot C_1$.
    2. $\large P_m = (P_m + kP_b) - n_b(kG) = P_m + k \cdot n_b \cdot G - n_b \cdot k \cdot G$.