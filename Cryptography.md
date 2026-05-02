---
aliases:
  - Conceitos de Criptografia
  - Criptografia
  - Princípios de Criptografia
---
```mermaid
---
config:
  look: classical
  theme: neutral
  layout: dagre
---
stateDiagram
    A: Texto Claro
    B: Algoritmo de Cifragem
    C: Chave K1
    D: Algoritmo de Decifragem
    F: Texto Claro
    E: Chave K2
    A --> B
    C --> B
    B --> D: Y = E(X, K1)
    E --> D
    D --> F: X = D(Y, K2)
```
- Em [Criptografia Simétrica](Symmetric-Cryptography.md), $K1 = K2$.
- Em [Criptografia Assimétrica](Asymmetric-Cryptography.md), $K1 \neq K2$.
# Principio de Kerckhoffs
---
Um criptossistema deve ser seguro ainda que o adversário conheça todos os detalhes do sistema, com exceção da chave secreta.
- Um criptossistema envolve a especificação completa de chaves e seu uso na cifragem e decifragem.

Importância: Não utilizamos o segurança pela obscuridade
-  Se um sistema depende de ninguém saber como funciona, ele não é seguro
# Criptografia
---
Área que estuda os esquemas usados para cifrar e decifrar.
- Tipos de operações usadas para transformar texto claro em cifrado
- Número de Chaves usados
- A forma como o texto claro é processado
## Criptoanálise
---
Área que estuda técnicas de cifragem sem o conhecimento da chave
- Força bruta
- Ataque na natureza do algoritmo (falhas de vazamento de informações)
- Características do texto (claro ou cifrado)
## [Criptografia Simétrica](Symmetric-Cryptography.md)
---
Remetente e destinatário usam a mesma chave para cifrar e decifrar
- Precisa de algum comum acordo para envio da chave
## [Criptografia Assimétrica](Asymmetric-Cryptography.md)
---
Remetente e destinatário usam um par de chaves públicas e privadas
- Não precisa combinar a chave
- Basta cifrar com a chave publica do destinatário

Existe tanto cifrar com a chave publica e decifrar com a chave privada (mais comum) ou o contrário (para [assinatura digital](Digital-Signatures.md))
## Usos de Criptografia
---
Hoje em dia, substituição e permutação são combinados
### Baseado em Substituição
---
Funciona substituindo cada caractere por outro seguindo alguma regra
#### Mono-Alfabéticos
---
Substituem cada caractere de uma mensagem por outro do mesmo alfabeto seguindo alguma regra
- Cifra de Cesar e variantes
    - $c = E(m, k) = (m + k) \mod N$.
    - _c_ é o caractere cifrado
    - m é o caractere original
    - N é o tamanho do alfabeto usado
    - k é o número de posições "puladas"; na cifra de césar, k = 3.
- Muito suscetíveis à análise de frequência
    - o símbolo mais comum deve ser o caractere mais comum ...

Playfair:
- Usava uma tabela de símbolos em que substituíam-se pares de letras de acordo com uma senha, ao invés de cada letra.
- Ainda é possível realizar análise de frequência com as sílabas mais comuns
#### Poli-alfabéticos
---
Apesar do nome, usam conjuntos de substituições mono-alfabéticas
- Cifrador de Vigenère: 26 cifras de César

Evoluiu para usar XOR com uma chave secreta
- Cifrador de Vernam: Transforma o texto e a chave em bits; com a mensagem cifrada sendo um XOR bit-wise do texto e chave, o que é reversível
    - $c_i = m_i \oplus k_i$.
    - $m_i = c_i \oplus k_i$.

___Fraqueza___: Tamanho da chave
- Se a chave for muito menor do que o texto, a repetição permite identificar a chave ou parte dela
- Uma chave aleatória e de uso único do mesmo tamanho do texto (_One-Time Pad_) gera uma criptografia __Incondicionalmente Segura__ (_perfect secrecy_), pois a força bruta geraria múltiplos (se não infinitos) textos plausíveis.
    - Mas então, para enviar N bits sem risco de interceptação, precisa-se 1º enviar de N bits (a chave) ao receptor, sem revelá-los jamais
### Baseado em Permutação
---
Não substitui as letras, só reordena/permuta
- Por exemplo, dividir a mensagem em um número de linhas, ler ela como se fossem colunas e transpor linhas e colunas
- Ainda permite análise por frequência de letras
### Máquinas de Rotores
---
Auge da criptografia clássica
- Era o usado na máquina enigma alemã e Purple japonesa
- combina substituição e permutação automaticamente
- cada rotor (cilindro da máquina de escrever) é um cifrador mono-alfabético, que gira cada vez que é usado, transpondo a cifra na próxima vez
    - isso para cada cilindro.
- 26 x 26 x 26 alfabetos diferentes antes de ter repetição
## Esteganografia
---
Baseada em esconder a mensagem na mídia portadora
- Seja com tinta invisível, marcando caracteres, micro-pontos em uma fotografia, ...
- Focada em Repúdio da Mensagem, cifrada ou não