---
aliases:
  - Contenção de Incidentes
  - Detecção de Incidentes
  - Resposta a Incidentes
---
Evento:
- qualquer ocorrência observável (log, conexão, falha).
- A resposta depende de classificar corretamente o evento
    - nem todo log é incidente.

Alerta:
- evento identificado como potencialmente anômalo.

Incidente:
- confirmação de violação de política ou segurança.
- Incidentes podem ser técnicos, físicos ou humanos

Ciclo de Resposta a Incidentes (NIST SP 800-61)
1. Preparação
2. Detecção e análise
    1. Detectar padrões (TTPs) e correlações anômalas.
    2. Detecção efetiva = dados + contexto + correlação.
3. Contenção, erradicação e recuperação
4. Lições aprendidas
- O ciclo é contínuo e retroalimentado (CTEM).
    - Resposta é um processo de melhoria constante, não eventos isolados

Contenção
- Isolar sistemas comprometidos para evitar propagação.
- __Curto Prazo__: bloquear IPs, desconectar endpoints.
- __Médio prazo__: aplicar patches, redefinir credenciais.
- Equilíbrio entre conter o ataque e manter operação.
    - A contenção é cirúrgica,
    - deve agir rápido, mas sem paralisar o negócio.

Erradicação e Recuperação
- Remover vetores e artefatos do ataque.
- Restaurar sistemas a partir de backups verificados.
- Validar integridade e reinstalar controles.
- Comunicação clara com stakeholders.
- Recuperar é reconstruir com segurança, não apenas “voltar ao ar”.

Lições Aprendidas
- Pós-mortem técnico e organizacional.
- Documentar causas-raiz e eficácia dos controles.
- Atualizar planos, playbooks e treinamentos.
- Criar loop de feedback
    - melhoria contínua.
- Cada incidente é um experimento involuntário
    - aproveite para fortalecer o sistema.

Automatizações
- ___Playbook___: roteiro de ações para tipos específicos de incidentes.
    - Exemplo: Phishing Playbook
    - isolar email, bloquear domínio, alertar usuários.
- ___SOAR___: automação de resposta
    - ex.: bloqueio, notificação, coleta de evidência.
- Automatizar reduz tempo de reação e erro humano.

Comunicação coordenada
- equipes, stakeholders, imprensa, ...
- Transparência controlada evita perda de confiança.
- Planos de crise e continuidade devem prever incidentes cibernéticos.
- Conformidade:
    - LGPD,
    - NIS2,
    - DORA.
- Resposta técnica sem comunicação amplifica o dano reputacional.