---
title: Controle de Sala
description: 'Controle da sessão cirúrgica: preparo, início da cirurgia, urgências, finalização e check-out.'
---
## Centro Cirúrgico: Controle de Sala

### Finalidade da Tela

É a tela de comando de uma sessão cirúrgica. Controla o ciclo da sala (agendada, em preparo, em cirurgia, aguardando retirada, finalizada), os dados do paciente, o cesto de materiais, as urgências e o check-out de desfecho.

---

### Como Utilizar

**1. Conferir os dados do paciente.** Aparecem nome, prontuário e leito. Clique em **Editar** para alterar e em **Salvar Alterações** para gravar.

**2. Iniciar Preparação da Sala.** Muda a sessão para **Em Preparo**. A CME separa os materiais.

**3. Montar o cesto.** Abra a **Bipagem de Material em Sala** e bipe o QR Code (ou digite o serial) de cada material estéril. Os itens são vinculados na hora à requisição da sala. Clique em **Concluir Bipagem** ao terminar. Para tirar um item do cesto, use a opção de remover: o item volta ao estoque.

**4. Iniciar Cirurgia.** O sistema pergunta "Deseja iniciar o ato cirúrgico?". Ao confirmar, o **cesto é congelado** e a sala passa para **Em Cirurgia**. A partir daí fica liberada a solicitação de urgência.

**5. Nova Urgência.** Durante a cirurgia, peça material imediato. A CME é avisada na hora. Quando a CME atende, aparece "Item atendido" na sua tela.

**6. Finalizar Cirurgia.** A sala passa para **Aguardando Retirada** e é gerada a lista de conferência.

**7. Check-out de Desfecho.** Clique em **Abrir Check-out** para registrar o desfecho de cada material usado.

**8. Emitir Laudo Cirúrgico.** Disponível depois do check-out.

**9. Cancelar Sessão.** Pede confirmação. Se já houver materiais distribuídos, o sistema avisa que é preciso devolvê-los fisicamente ao Expurgo.

---

### Descrição dos Campos e Elementos

| Elemento | Descrição |
| --- | --- |
| **Nome do Paciente, Prontuário, Leito** | Identificação do paciente. Editáveis |
| **Iniciar Preparação da Sala** | Agendada para Em Preparo |
| **Bipagem de Material em Sala** | Adiciona materiais ao cesto por leitor óptico ou câmera |
| **Iniciar Cirurgia** | Em Preparo para Em Cirurgia. Congela o cesto |
| **Nova Urgência** | Pede material imediato à CME |
| **Finalizar Cirurgia** | Em Cirurgia para Aguardando Retirada |
| **Abrir Check-out** | Registra o desfecho dos materiais |
| **Emitir Laudo Cirúrgico** | Gera o laudo da sessão |
| **Cancelar Sessão** | Cancela a sessão após confirmação |

---

### Notas Importantes

> [!IMPORTANT] Depois de **Iniciar Cirurgia** o cesto fica congelado. Itens adicionais só chegam por **Nova Urgência**.

> [!CAUTION] Ao cancelar uma sessão com materiais já distribuídos, o sistema não devolve os itens sozinho. Faça a devolução física ao Expurgo.

---

### Como Essa Tela Impacta o Restante do Sistema

Cada passo atualiza o status da sessão e dos materiais do cesto. Urgências aparecem na CME em tempo real. O check-out alimenta a rastreabilidade e o laudo cirúrgico, e os materiais usados seguem para o Expurgo.
