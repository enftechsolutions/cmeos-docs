---
title: Inventário Físico
description: Auditoria óptica do Arsenal CME e dos estoques setoriais, com conciliação de posse e dossiê em PDF.
---
## Auditoria: Inventário Físico e Conciliação de Posse

### Finalidade da Tela

Faz a **auditoria contínua do Arsenal CME e dos estoques setoriais** (RDC 15 / ANVISA). Compara o que o sistema espera encontrar com o que é lido fisicamente, reconcilia diferenças de posse e emite o **Dossiê Regulatório em PDF**.

---

### Como Utilizar

**1. Iniciar o inventário.** Na aba **Novo Inventário**, escolha o **Local Físico a Auditar**:

| Local | Descrição |
| --- | --- |
| **Arsenal Central da CME (Estoque Estéril)** | Estoque estéril da CME |
| **Estoque Setorial (Unidade Satélite)** | Estoque de um setor assistencial |
| **CME, Expurgo (Área Suja)** | Área suja da CME |

Informe, se quiser, a **Prateleira / Sublocalização** (opcional) e clique em **Carregar Acervo e Iniciar Bipagem**. A aba de histórico mostra a quantidade de inventários entre parênteses.

**2. Conferir.** Bipe os itens. Cada item lido é marcado como conferido. O sistema bloqueia a leitura repetida.

**3. Tratar intrusos.** Se um item pertence a outro local, aparece **Intruso detectado** com a divergência (por exemplo, o item consta em **UTI Adulto**, status **Dispensado**). Use **Reconciliar em 1 Clique para** o local auditado ou registre a ocorrência. O painel mostra **Acurácia em Tempo Real**, **Conferidos no Local**, **Pendentes / Faltantes**, **Intrusos / Deslocalizados** e **Posse Externa Justificada**, e as abas **Pendentes**, **Conferidos**, **Intrusos Encontrados** e **Em Terceiros / Trânsito**. **Conferir Manual** confere um item sem bipar.

**4. Acompanhar faltantes.** Itens não lidos ficam como **Faltantes**. Itens em posse externa aparecem como **Posse Externa**, com a remessa e a empresa.

**5. Encerrar.** Clique em **Encerrar e Conciliar Inventário**. A janela **Fechamento do Inventário** mostra a **Taxa de Acurácia** e exige um **desfecho para cada item faltante**: **Bloquear — Em Busca Ativa** (por 7 dias, ajustável em **Prazo Regulatório para Busca Ativa**) ou **Extravio imediato**. Os atalhos **Todos em Busca Ativa** e **Todos como Extravio Imediato** aplicam a todos. Informe o **Responsável Técnico (RT CME / Setor)**, que assina o termo, e as **Observações**, e clique em **Confirmar e Gerar Fechamento**. O sistema gera o protocolo do inventário e o dossiê em PDF.

**6. Consultar o histórico.** A aba **Histórico de Inventários Encerrados** lista protocolo e data, **Acurácia**, **Divergências** e **Auditor / RT**, com **Baixar PDF**. Busque por protocolo, local ou RT.

**7. Pendências.** **Pendências de Busca & Extravios** mostra itens bloqueados em busca por um prazo em dias, até serem localizados ou baixados por extravio.

---

### Notas Importantes

> [!IMPORTANT] A baixa patrimonial por extravio é uma ação do encerramento e deixa histórico. Item em busca fica **bloqueado** durante o prazo.

> [!NOTE] Ao clicar em **Carregar Acervo e Iniciar Bipagem**, o inventário já fica registrado em andamento e aparece na contagem do **Histórico de Inventários**.

> [!NOTE] O acervo esperado do Arsenal inclui itens que ainda estão em etapas de processo (por exemplo, em carga de autoclave). Se não forem bipados, aparecem como faltantes e reduzem a acurácia.

> [!NOTE] O histórico permite baixar o dossiê de qualquer inventário encerrado, a qualquer momento.

---

### Como Essa Tela Impacta o Restante do Sistema

O encerramento atualiza a posse e os status dos itens, gera extravios quando houver e registra a acurácia no histórico. O PDF serve de evidência regulatória.
