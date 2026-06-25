# Segurança em Computação
---

---

---
```mermaid
---
config:
  theme: dark
---
graph TB
    subgraph D1[Dataset-Original]
        direction TB
        S1[Split 1]
        subgraph I2[Iteração 1]
            direction TB
            S2[Split 2]
            S3[Split 3]
            S4[Split 4]
            S5[Split 5]
        end
    end
    subgraph D2[Treino-Validação]
        direction TB
        Tr1[Sub-Split 1]
        subgraph II2[Treino]
            direction TB
            Tr2[Sub-split 2]
            Tr3[Sub-split 3]
            Tr4[Sub-split 4]
            Tr5[Sub-split 5]
        end
    end
    S1 --> T1[Teste]
    I2 --> D2
    II2 --> T2[Treino]
    Tr1 --> V1[Validação]
```
