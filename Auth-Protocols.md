---
aliases:
  - Autenticação
  - Protocolos de Autenticação

tags:
  - Auth
---
**Autenticação**:
- mecanismo utilizado para verificar se as mensagens recebidas vêm da origem afirmada e não foram alteradas (integridade).
- Usa códigos de autenticação de mensagens e [assinaturas digitais](Digital-Signatures.md)
# [MAC](MAC.md)
----
Interessante quando:
- a confidencialidade não é um requisito importante.
    - por exemplo, verificação de autenticidade de programas de computador
- existe uma alta demanda e necessidade de eficiência
    - não é possível decifrar todas as mensagens recebidas, a autenticação é feita de maneira seletiva
- a mensagem é enviada para vários destinatários (broadcast)
    - mensagens são enviadas em claro para todos, mas apenas um destinatário possui a chave secreta e verifica a integridade/autenticidade
    - se ocorrer um problema, os outros destinatários são notificados por um alarme geral
# [Assinaturas Digitais](Digital-Signatures.md)
---
[MAC](MAC.md) protege emissor e destinatário de terceiros, mas não um do outro, já que ambos conhecem a chave usada
- É possível forjar uma mensagem, negar a autoria e atribuí-la ao outro indevidamente (já que se não foi 1 só pode ser o outro).
    - Permitiria fraudar documentos digitais.
- Para isso, além da chave comum, deve ser incluído uma _[assinatura](Digital-Signatures.md)_ do criador que apenas ele poderia ter.
- Garante ___integridade___, ___autenticidade___ e ___não-repúdio___.

# [Certificados Digitais](Digital-Certificates.md)
---
Em um protocolo de [assinatura](Digital-Signatures.md), ou mesmo qualquer criptografia de chave pública, é necessário validar que a chave pública pertence ao destinatário:
1. É necessário uma Autoridade confiável para verificar a identidade do destinatário e a vinculá-la com a sua chave pública
2. Isso é feito através de um ___certificado digital___.
