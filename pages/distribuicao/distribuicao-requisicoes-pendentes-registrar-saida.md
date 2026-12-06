---
title: 'Distribuição: Requisições Pendentes (Registrar Saída)'
description: 'Fila de atendimento da CME para requisições setoriais, urgências e trocas pendentes. No menu: Distribuição, Registro Geral de Movimentações.'
---
## Distribuição: Registro Geral de Movimentações e Fila de Atendimento

### Finalidade da Tela

Reúne a **fila de atendimento da CME**: requisições setoriais, urgências do Centro Cirúrgico e trocas diretas pendentes. É aqui que a CME confere o código do solicitante e **registra a saída** dos materiais.

---

### Como Utilizar

**1. Escolher a aba.**

| Aba | O que mostra |
| --- | --- |
| **Setorial** | Fila de atendimento das requisições dos setores |
| **Trocas com Crédito** | Protocolos de troca direta 1:1 e rotas de coleta com materiais limpos a entregar |
| **Trocas Sem Crédito** | Materiais em reprocessamento na CME cujo setor retirará o próprio exemplar esterilizado (retorno próprio) |
| **Histórico de Registros** | Registros já concluídos. Veja [Registros Gerais](/entrada-de-material/registros-gerais) |

**2. Filtrar.** Use a **Busca Geral** (paciente, solicitante, setor, item ou código) e **Mais filtros de busca**: setor de destino, prioridade (**Apenas Urgências**, **Apenas Agendadas**) e período.

**3. Priorizar.** A fila mostra prioridade (**Urgência**, **Agendado** ou **Normal**) e se a cirurgia está **Em Cirurgia**. Requisições de urgência e antigas devem ser atendidas primeiro. Quando uma urgência chega da sala cirúrgica, a tela avisa e oferece **Ir para Sala**.

**4. Atender uma requisição.** Abra **Ver Itens Solicitados** para ver material, quantidade solicitada, atendidos e aguardando. Clique em **Verificar Entrega** (ou **Validar Código e Atender Solicitação**) e informe o **código de validação** do solicitante. Depois da validação, selecione os itens físicos a dispensar.

**5. Atender uma troca.** Em **Trocas com Crédito**, clique em **Entregar / Baixar**. A tela mostra por material o **Recebido (Entrada)**, o **Entregue (Saída)** e o **Saldo Pendente**. **Ver Histórico** abre a linha do tempo do protocolo.

**6. Atualizar.** **Atualizar Fila** recarrega a lista.

---

### Descrição dos Campos e Elementos

| Coluna | Descrição |
| --- | --- |
| **Horário / Data** | Quando a requisição foi criada ou está agendada |
| **Código** | Código de validação de 6 dígitos |
| **Destino e Solicitante** | Setor e quem pediu |
| **Prioridade** | Urgência, Agendado ou Normal |
| **Itens / Saldo** | Itens pedidos e, nas trocas, o saldo pendente |
| **Status** | Pendente, Em Cirurgia, Quitado |

Na troca, os tipos são **Troca 1:1** (com crédito), **Rota de Coleta** e **Sem Crédito** (retorno próprio).

---

### Notas Importantes

> [!IMPORTANT] A validação do código garante que o material está sendo entregue ao destino correto.

> [!NOTE] Requisição imediata expira em 24 horas. Requisição agendada expira 24 horas após o horário agendado. O sistema fecha as expiradas automaticamente.

> [!NOTE] Material com validade vencida não pode ser dispensado. Itens saem pela regra de validade mais antiga primeiro.

---

### Como Essa Tela Impacta o Restante do Sistema

Atender uma requisição muda o item físico para distribuído (ou consumido, para material de uso único), registra a movimentação com o atendente e atualiza a posse do setor. A baixa de troca atualiza o saldo do protocolo, que ao chegar a zero fica **Quitado**.
