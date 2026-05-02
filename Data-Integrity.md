---
aliases:
  - Integridade
---
**Integridade**:
- garantia de que o conteúdo de uma mensagem não foi alterado por terceiros não autorizados desde o momento do envio.

A solução mais simples para garantir que dados não foram violados seria simplesmente manter uma cópia da mensagem
- Assim, bastara verificar se uma mensagem corresponde a origina
- Mas, o tamanho pode acabar exigindo muito armazenamento
- Por isso, usa funções de [Hash](Hash.md) criptográficas geradas com a mensagem original, de forma que pode-se gerar o hash da mensagem que chegou e comparar com o original
    - O hash atua como um resumo da mensagem