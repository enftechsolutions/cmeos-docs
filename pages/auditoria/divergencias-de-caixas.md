---
title: Divergências de Caixas
description: Painel da Enfermagem para tratar peças ausentes, transferências auditadas e reaparecimentos em caixas e kits.
---
## Auditoria: Divergências de Composição de Caixas

### Finalidade da Tela

Painel de **reconciliação da Enfermagem**. Reúne as ocorrências geradas nas conferências: peças ausentes, transferências auditadas entre caixas e peças que reapareceram depois de dadas como faltantes.

---

### Como Utilizar

**1. Ver o resumo.** Os indicadores mostram **Ocorrências Abertas**, **Reapareceu (Aguard. Ciência)**, **Concluídas com Ciência** e **Encerradas como Extravio**.

**2. Filtrar e percorrer.** Os filtros são **Todas**, **Reapareceu, Aguardando Ciência**, **Abertas**, **Concluídas** e **Extravio**. A tabela traz **Caixa / Kit**, **Etapa / Detecção**, **Peças / Divergência**, **Status**, **Data / Reconciliação** e **Ações**, com paginação.

**3. Tratar uma ocorrência.** Escolha a ação na linha:

| Ação | Quando usar | O que registra |
| --- | --- | --- |
| **Dar Ciência** | A peça reapareceu e a Enfermagem toma ciência | Observação opcional. Ocorrência concluída com ciência |
| **Resolver** | A divergência foi resolvida manualmente | Justificativa obrigatória (mínimo 5 caracteres) |
| **Extravio** | A peça não será encontrada | Justificativa obrigatória. Pode marcar a peça como extraviada no inventário |

---

### Status das ocorrências

| Status | Significado |
| --- | --- |
| **Aberta** | Divergência detectada e ainda sem tratativa |
| **Reapareceu, Aguardando Ciência** | A peça apareceu no fluxo depois de apontada como ausente |
| **Concluída com Ciência** | Tratada pela Enfermagem |
| **Encerrada (Extravio)** | Encerrada como extravio |

---

### Notas Importantes

> [!IMPORTANT] As tratativas são registradas de forma imutável, com usuário, data e justificativa. Elas fazem parte da auditoria.

> [!NOTE] Ao encerrar como extravio, a caixa **Marcar peça(s) identificada(s) no snapshot como EXTRAVIADO no inventário** controla se o inventário também recebe a baixa.

---

### Como Essa Tela Impacta o Restante do Sistema

Ocorrências abertas geram avisos não bloqueantes em etapas como a dispensação. O encerramento por extravio atualiza o inventário. Todo o histórico aparece na rastreabilidade da caixa.
