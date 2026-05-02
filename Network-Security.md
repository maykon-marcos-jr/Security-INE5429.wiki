---
aliases:
  - OWASP
  - Segurança em Redes
---
# Rastreabilidade Online
---
HTTP/3 (QUIC) ainda é stateless:
- Cookies mantêm sessão,
- Estão sendo substituídos por JWT e passkeys.
- Tokens como nova ‘moeda de confiança’.

___JWT___:
- ___Header___:
    - Informações sobre o tipo de token e o algoritmo de autenticação
- ___Payload___:
    - "Afirmações" sobre a entidade e dados adicionais
- ___Signature___:
    - Verifica a autenticidade do token
- Atributos modernos: Secure, HttpOnly, SameSite.

Privacy Sandbox (2025)
- Fim dos third-party cookies
- Novos rastros: browser fingerprinting, behavioral biometrics.

Controle de Domínio de Acesso
- ___SOP___: Same-Origin Policy
    - scripts de uma origem não acessam dados de outra.
- __CORS__: Mecanismo de Exceção Controlada
    - Isola domínios a menos que seja permitido na definição
- APIs mal configuradas:
    - Exposição de Dados
    - Access-Control-Allow-Origin: `*`.
# OWASP
---
Open Web Application Security Project.
- Organização aberta e comunitária
    - ferramentas, guias e código open source e gratuítos.
- Cataloga as vulnerabilidades mais críticas desde 2003.
- Objetivo: entender classes de falha, não só ataques isolados.
    - E melhorar a segurança de software globalmente.
    - Segurança é prevenir falhas de design, não só corrigir bugs.
- Produz padrões: Top 10, ASVS, SAMM, Cheat Sheets.
- O Top 10 é consenso global e base para compliance (PCI-DSS, NIST, etc.).

Evolução do Top 10 (2017 → 2021 → 2025)
- 2017: foco técnico
    - Injeção, XSS, CSRF.
- 2021: foco em design e supply chain.
    - _Broken Access Control_ subiu ao topo.
    - _Insecure Design_ e _Software Integrity Failures_ surgiram.
    - _Cryptographic Failures_ substituiu _Sensitive Data Exposure_.
- 2025 (draft): incluirá _Prompt Injection_ e _AI Misuse_.

Top 10 2021
1. ___A01___: Broken Access Control
    1. Autorização mal implementada.
    2. Usuários acessam recursos/ações não autorizadas
        1. escala de privilégios
    3. Erros comuns:
        1. endpoints aceitando IDs arbitrários, falta de checagem de owner.
    4. Impacto:
        1. vazamento de dados, alteração indevida, privilégio lateral.
    5. Mitigações:
        1. Centralizar autorização (_policy engine_).
        2. _Deny by default_; checar ownership em cada request.
        3. Testes automatizados (_fuzzing de endpoint_, testes de força).
2. ___A02___: Cryptographic Failures
    1. Chaves fracas, dados sem criptografia.
    2. Falhas na proteção de dados em repouso/trânsito
    3. Exposição de segredos em repositórios ou logs.
    4. Impacto: desencriptação de dados sensíveis, falsificação de tokens.
    5. Mitigações:
        1. Usar TLS moderno (1.2+/1.3) e algoritmo aceitos (AES-GCM, RSA-PSS, ECDSA).
        2. Gerenciamento de segredos (vaults), rotação de chaves e não logar segredos.
        3. Criptografia por padrão em storage (envelope encryption).
3. ___A03___: Injection
    1. SQL, NoSQL, Template, Prompt Injection.
    2. Vetor: entrada do usuário interpretada como comando.
    3. Impacto: fuga de dados, execução remota, corrupção de sistema.
    4. Mitigações:
        1. Parametrização (prepared statements), validação/escaping, uso de ORM.
        2. Principio de menor privilégio no DB.
        3. Testes SAST/DAST e laboratórios (Juice Shop/PortSwigger).
4. ___A04___: Insecure Design
    1. Falhas de arquitetura/idade de projeto
        1. falta de threat modelling.
    2. Não é só bug: é erro de concepção
        1. flows inseguros, falta de limites.
    3. Impacto:
        1. sistemas inseguros desde a base, difíceis de remediar.
    4. Mitigações:
        1. Threat modeling (STRIDE, PASTA), revisão arquitetural e requisitos de segurança (ASVS).
        2. Design por segurança: least privilege, fail-safe defaults.
5. ___A05___: Security Misconfiguration
    1. Serviços default, headers ausentes, configurações default, serviços expostos.
    2. Exemplos: consoles admin abertos, debug em produção, CORS `*`.
    3. Impacto: superfície aumentada para exploração simples.
    4. Mitigações:
        1. Harden imagens/containers, remover serviços desnecessários, checklist de hardening.
        2. Automação: IaC checks, policy-as-code (OPA, Terraform Sentinel).
6. ___A06___: Vulnerable Components
    1. Dependências desatualizadas, bibliotecas com CVEs.
    2. Cadeia de suprimentos: pacotes comprometidos ou builds contaminados.
    3. Impacto: invasão via terceiro, escala rápida de comprometimento.
    4. Mitigações:
        1. SCA (Software Composition Analysis), SBOM, policy de atualização e pinning.
        2. Assinatura de artefatos e verificação de integridade no pipeline.
7. ___A07___: Identification & Auth Failures
    1. Senhas fracas, má gestão de sessão, tokens expostos.
    2. Impacto: account takeover, escalonamento de privilégio.
    3. Mitigações:
        1. MFA (preferivelmente passkeys/WebAuthn), políticas de sessão seguras (SameSite, HttpOnly), rotação e revogação de tokens.
        2. Rate limiting, proteção contra credential stuffing.
8. ___A08___: Software Integrity Failures
    1. Pipeline e CI/CD inseguros.
        1. Não verificam integridade; artefatos não assinados.
    2. Risco: inserção de código malicioso, builds comprometidos (supply chain).
    3. Impacto: código malicioso em produção, grandes breaches (ex.: MOVEit como contexto de supply chain).
    4. Mitigações:
        1. Assinatura de artefatos, builds reprodutíveis, SBOM e verificação de dependências.
        2. Revisões de pipeline e controles de acesso ao CI.
9. ___A09___: Security Logging & Monitoring
    1. Falta de logs úteis ou monitoramento → detecção lenta.
        1. Logs incompletos, ausência de correlação ou retenção inadequada.
    2. Impacto: ataque detectado tardiamente, resposta lenta.
    3. Mitigações:
        1. Logs centralizados (SIEM), alertas por IOC/TTP, retenção e integridade de logs.
        2. Playbooks de resposta e drills regulares.
10. ___A10___: Server-Side Request Forgery (SSRF)
    1. Servidor é induzido a fazer requisições arbitrárias (interna/externa).
- Vetor: upload de URL, fetch de recursos externos sem validação.
- Impacto: acesso a rede interna, exfiltração, pivoting.
- Mitigações:
    - Validar/whitelist de URLs, isolar requests de servidores, bloquear metadata endpoints (169.254...).
    - Network egress controls, proxies autenticados.