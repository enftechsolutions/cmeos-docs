---
title: Gestão de Manutenção
description: Triagem técnica da CME, manutenção externa com fornecedores, baixa patrimonial e laudos.
---
## Gestão de Manutenção, Avarias e Laudos

### Finalidade da Tela

Controla o material avariado: **triagem técnica da CME**, manutenção externa com fornecedores (OS e custos), reparo interno, **baixa patrimonial** e emissão de laudos.

---

### Como Utilizar

**1. Ver os totais.** O topo mostra **Total Manutenção**, **Triagem CME**, **Externa** e **Laudos Concluídos**.

> [!NOTE] Triagem CME somada à Externa fecha com o Total Manutenção, tanto aqui quanto em Indicadores.

**2. Buscar e filtrar.** Pesquise por material, serial, motivo ou fornecedor. Filtre por setor proprietário.

**2b. Escolher a aba.** **Triagem Técnica CME** (aguardando diagnóstico), **Em Manutenção Externa** (com fornecedor) e **Histórico & Laudos Concluídos**. O número de cada aba aparece entre parênteses.

**3. Tratar um material.** Em **Aguardando Triagem Técnica**, escolha uma ação:

| Ação | Quando usar | Resultado |
| --- | --- | --- |
| **Despachar Externo** | Conserto ou afiação especializada | Informe fornecedor, número da OS e defeito constatado. O material fica em manutenção externa |
| **Reparo Interno** | Reparo feito na própria CME | Registra o serviço. O material segue direto ao Expurgo |
| **Condenar material** | Sem conserto | Exige justificativa técnica de pelo menos 5 caracteres. Registra baixa patrimonial |
| **Receber do Fornecedor** | Material voltou do conserto | Informe o serviço executado. O material segue ao Expurgo. Se veio de uma caixa, volta vinculado a ela |

**4. Consultar o histórico.** A aba **Histórico & Laudos Concluídos** lista os desfechos: **Concluído (Retorno Externo)**, **Concluído (Reparo Interno)** e **Baixa Patrimonial (Condenado)**. Use **Ver OS** para o laudo prévio e emita o laudo do serviço.

---

### Descrição dos Campos e Elementos

| Coluna | Descrição |
| --- | --- |
| **Material / Serial** | Material e QR Code |
| **Fornecedor / OS Externa** | Fornecedor e número da OS |
| **Desfecho / Laudo Técnico** | Resultado do tratamento |
| **Defeito / Ocorrência** | Motivo da entrada em manutenção |
| **Caixa de Origem** | Caixa da qual a peça veio, quando houver |
| **Tempo** | Tempo em manutenção |
| **Ações Operacionais** | Botões de tratamento |

---

### Notas Importantes

> [!CAUTION] **Condenar material** é baixa definitiva. O item é retirado de circulação.

> [!NOTE] Material reparado, interno ou externo, **nunca volta direto ao estoque**. Ele passa pelo Expurgo para higienização.

---

### Como Essa Tela Impacta o Restante do Sistema

As ações atualizam o status do material e a caixa de origem. Os totais alimentam o painel de Indicadores. Laudos concluídos ficam disponíveis para consulta e auditoria.
