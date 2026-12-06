---
title: Regras Operacionais
description: Regras de rastreabilidade e movimentação de instrumentais entre caixas cirúrgicas e kits.
---
## Regras Operacionais da CME

### Finalidade da Tela

Configura as regras de rastreabilidade e movimentação de instrumentais entre **caixas cirúrgicas e kits**. Hoje a tela tem um grupo: **Composição Flexível (Pool de Instrumentais)**.

---

### Como Utilizar

1. Acesse **Configurações > Regras Operacionais**.
1. Em **Composição Flexível (Pool de Instrumentais)**, a tela informa que todas as caixas e kits operam por receita lógica, com leitura individual de QR Code, histórico N:M por pinça e painel de divergências.
1. Use a chave **Bloquear transferência de pinças entre caixas**:

| Estado da chave | O que significa |
| --- | --- |
| **Desativado (padrão), Transferência Livre** | Permite transferir automaticamente uma pinça vinculada a outra caixa parada ou em preparo, desde que ela não esteja em ciclo ativo |
| **Ativado, Transferência Bloqueada** | O sistema impede a transferência de pinças entre caixas |

4. Clique em **Salvar Configuração**. O sistema informa quantas peças já vinculadas a caixas foram integradas ao Pool.


---

### Notas Importantes

> [!IMPORTANT] A alteração é **auditada** em Log de Processos e vale apenas para a sua instituição.

> [!NOTE] Quando a transferência está bloqueada, a [Conferência Guiada de Peças](/materiais/conferencia-guiada-de-pecas) mostra o aviso **Transferência Bloqueada** ao tentar usar uma peça de outra caixa.

---

### Como Essa Tela Impacta o Restante do Sistema

A regra vale para o Preparo, a Coleta, o Expurgo, o Envio Externo e demais pontos de conferência de caixa. Veja [Materiais e Kits](/materiais/materiais-e-kits).
