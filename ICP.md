---
aliases:
  - Aplicações de Chave Pública
  - Infraestrutura de Chave Pública
tags:
  - Crypto
  - Infrastructure
  - Publick-Key
---

Conjunto de hardware, software, pessoas, políticas e procedimentos necessários para gerenciar, armazenar, distribuir e revogar [Certificados Digitais](Digital-Certificates.md),
- Visa desenvolver uma maneira segura, conveniente e eficiente de obtê-los
# Entidades de uma ICP
---
1. Autoridades Certificadoras ([AC](Digital-Certificates.md#Autoridade%20Certificadora%20(AC)))
2. Autoridades de registro ([AR](Digital-Certificates.md#Autoridade%20de%20Registro%20(AR)))
3. ___Entidade Final___
    1. o usuário final,
    2. pode ser uma pessoa, dispositivo, computador, etc.
4. __emissor de LCR's__:
    1. opcional
    2. pode ser a AC ou alguma outra entidade
5. __repositório__:
    1. local de armazenamento de certificados e LCR's
```mermaid
stateDiagram
    direction RL
    pki_users: Usuários PKI
    pki_entis: Entidades de Gerência PKI
    repo: Repositório de Cert./LCR
    
    state pki_users {
        EF: Entidade Final
    }
    
    state pki_entis {
        AC: Autoridade de Certificação
        AR: Autoridade de Registro
        EL: Emissor de LCR
        AC2: Autoridade de Certificação (2)
    }
    
    EF --> repo: Recuperação Cert./LCR
    EF --> AR
    EF --> AC: Registro </br> Inicialização </br> Certificação </br> Recuperação de Pares de Chave </br> Atualização de Pares de Chave </br> Revogar Pedido
    
    AC --> AR
    AR --> AC
    AC --> AC2: Cross-Certificação
    AC --> EL
    AC --> repo: Publicação de Cert./LCR
    
    AR --> repo: Publicação de Certificados
    EL --> repo: Publicação de LCR
```

Uma AC também possui um certificado
- que vincula a identidade da AC à sua chave pública
- é utilizado na verificação dos certificados emitidos por ela
- Esse certificado é auto-assinado e armazenado em um repositório público
- Por isso, podem haver Autoridades Certificadoras que certifiquem outras AC's hierarquicamente.
- Ou também baseado em modelos de confiança, sem depender de uma hierarquia
    - Como os baseados em Teia de Confiança (_Web of Trust_)
# Exemplos
---
## ICP-Brasil
---
Segue o padrão hierárquico
- Possui uma ___AC___ raiz, autoridades certificadoras de primeiro nível, de segundo nível e autoridades de registro
- Usada no sistema financeiro, poder judiciário, sistema tributário, receituário e dispensação de medicamentos, etc.
    - Assinatura [gov.br](https://assinador.iti.br/).
    - AC equivalente à AC Raiz da ICP Brasil, vinculada ao gov.br
    - Quem tem nível de autenticação prata ou ouro no gov.br consegue emitir um certificado
- Identidade derivada de bases de dados do governo
## OpenPGP
---
Baseada em Teia de Confiança (_Web of Trust_):
- Cada AC usa certificados auto-assinados que são validados por outras AC que decidem confiar nela.
## SPKI
---

## IBE
---
