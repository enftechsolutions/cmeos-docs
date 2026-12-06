---
title: Comportamentos Conhecidos
description: Situações da versão 1.4.0 que costumam gerar dúvida e como contorná-las.
---
## Comportamentos Conhecidos da Versão 1.4.0

Esta página reúne situações observadas em testes completos de uso da versão 1.4.0. Elas não impedem o trabalho, mas costumam gerar dúvida. Para cada uma há a forma segura de seguir. A equipe técnica já tem o registro de todas.

---

### Datas e horários

| Situação | O que fazer |
| --- | --- |
| Datas sem hora (validade do lote, limpeza terminal de equipamento, data de manutenção) podem aparecer **um dia antes** em algumas telas. Exemplo: validade 30/06 aparece como 29/06 na Rastreabilidade | Confie na data digitada. Em dúvida, confira no cartão do item ou na etiqueta. O cálculo de validade feito pelo sistema (embalagem, método externo) mostra a data correta |
| O mesmo registro pode aparecer com **uma hora de diferença** entre telas | Alinhe o **Fuso Horário Operacional** em [Meus Dados](/meus-dados/meus-dados) com o fuso do computador |
| O **Custo Total** de uma manutenção de equipamento usa máscara em centavos: digitar `150` vira R$ 1,50 | Digite `15000` para R$ 150,00 |

---

### Telas que não limpam depois de concluir

Em [Recebimento](/processamento-externo/processamento-externo-recebimento-externo) e em [Entrada de Insumos](/entrada-de-material/entrada-de-insumos-rouparia) a operação é registrada, mas a lista conferida continua na tela. **Não repita o clique em Efetivar ou Finalizar.** Recarregue a página para ver a lista atual.

Na lista de [Usuários](/configuracoes/usuarios), um usuário recém-criado pode só aparecer depois de recarregar.

---

### Bipagem e distribuição

| Situação | O que fazer |
| --- | --- |
| Bipar o **mesmo serial duas vezes** em um atendimento de requisição ou no cesto cirúrgico conta duas vezes | Bipe cada unidade uma vez |
| Uma **urgência** pedida na sala é dispensada **por lote** e fica sem serial no cesto. O serial aparece como `--` | Registre o serial no check-out se precisar identificar a peça |
| A **baixa do estoque** na dispensação e o cesto cirúrgico seguem a **ordem de validade do modelo** (o que vence primeiro sai primeiro), não o serial exato que foi bipado | Confira no cartão do item qual serial foi de fato reservado |

---

### Caixas e Pool de Peças

| Situação | O que fazer |
| --- | --- |
| A conferência de peças feita no **Expurgo** (por exemplo, 1/1) **não vem para o Preparo**. No Preparo a caixa volta a **0/1** e mostra **Falta 1** | Refaça a conferência guiada no Preparo antes de finalizar |
| Peças cadastradas pelo **Pool** com o proprietário padrão aparecem com o setor **CME Geral** na lista de Materiais | Informe o setor proprietário quando houver a opção, para o saldo ficar no setor certo |
| No **check-out** da cirurgia todos os itens vêm marcados como **Utilizado** | Ajuste cada item antes de **Confirmar Check-out**. Itens **Utilizado** só voltam ao estoque depois da baixa no Expurgo pelo Ticket |
| No **check-out** de uma caixa, a peça que falta e foi registrada como **Avaria** também pode abrir uma **divergência** da caixa | Ao tratar a divergência, informe na justificativa que a peça já foi para a Manutenção |
| **Reparo Interno** de uma peça do Pool a devolve direto ao Pool, sem passar pelo Expurgo, apesar do texto da tela | Se a rotina da CME exige reprocessamento depois do reparo, envie a peça ao Expurgo manualmente |

---

### Inventário Físico e Manutenção

| Situação | O que fazer |
| --- | --- |
| A lista esperada do **Inventário Físico** inclui itens que estão em **processo** (Expurgo, preparo, carga na autoclave). Se você fechar com **Busca Ativa**, esses itens ficam **bloqueados** | Antes de iniciar, conclua ou libere os ciclos em andamento. Itens bloqueados são liberados em **Pendências de Busca & Extravios**, com **Item Localizado** ou bipando o QR Code |
| Depois de **Confirmar e gerar fechamento**, a tela continua mostrando os números do inventário | Não clique de novo em **Encerrar e Conciliar**. Abra um **Novo Inventário** |
| **Confirmar Extravio** dá baixa definitiva com um clique, sem pedir confirmação | Confira o serial antes de clicar |
| **Emitir Laudo** pode levar cerca de 8 segundos | Aguarde a janela carregar. CNES e contato do fornecedor aparecem como **—** quando não estão cadastrados |

---

### Cadastros e importação

| Situação | O que fazer |
| --- | --- |
| A linha de exemplo do **Baixar Modelo** de usuários não passa na validação (CPF inválido, perfil e setor de exemplo não existem) | Apague a linha de exemplo e preencha com dados reais |
| **Setores** personalizados só podem ser **renomeados**. Não há excluir nem inativar | Renomeie o setor que deixou de ser usado |
| **Excluir** uma **Reprocessadora** só a **inativa**. Ela continua na lista com a etiqueta **Inativa** | É o comportamento esperado para manter o histórico |
| Em **Equipamentos**, o **Consumo de Água** de um ciclo aceita número negativo | Digite apenas valores positivos |
| Em **Recipientes**, valores inválidos (por exemplo, tempo de ciclo 0) são ignorados e a tela diz **atualizado** | Confira o valor na lista depois de salvar |
| O cadastro por **link de convite** deixa o usuário **ativo** na hora, já com setor e perfil | Use convites só com perfis operacionais e prazo curto |

---

### Requisições, materiais e Centro Cirúrgico

| Situação | O que fazer |
| --- | --- |
| Não há botão de cancelar em **Meus Pedidos**. O cancelamento de uma requisição é o **Encerramento Forçado**, no modal de atendimento. Ele pede o código de validação e um motivo com **5 ou mais caracteres**. Ao concluir, o modal fica aberto sem aviso | Confira o status **CANCELADO** na fila e feche o modal |
| Em **Materiais**, depois de **Inativar** ou **Reativar** uma unidade, a lista do modal pode aparecer vazia | Feche e abra o modal de novo. A ação já foi gravada. A reativação também exige um motivo com 5 ou mais caracteres |
| As **Salas** do Centro Cirúrgico só podem ser **inativadas e ativadas**, não renomeadas | Crie uma sala nova se o nome precisar mudar |
| No **Modelo de cirurgia**, a quantidade de um item do cesto não é editada na lista | Remova o item e adicione de novo com a quantidade certa |
| O **CSV do Estoque Setorial** sai sem acentos nos cabeçalhos, com status em código (por exemplo `AGUARDANDO_LIMPEZA`) e separado por `;` | Abra no Excel escolhendo o delimitador ponto e vírgula |
| Em **Indicadores**, **Material Distribuído** e **Velocidade de Preparo** podem ficar em 0 mesmo com movimentação | Use os históricos de Requisições e do Preparo |
| A validação de um **Bowie-Dick** reprovado usa textos de carga ("Carga reprovada") | O teste não tem carga. Leia como **teste reprovado** |
| Na **Rota de Coleta**, o sistema aceita bipar um item que já está no Expurgo e só recusa ao clicar em **Iniciar transporte** | Bipe só itens que estão no setor. Se aparecer a recusa, retire o item do carrinho |
| No **Estoque Externo**, a tabela mostra zero por alguns segundos antes de carregar. O filtro **No Expurgo** não lista itens "Aguardando Expurgo" | Espere carregar e use a lista sem filtro de status |
| No **Novo Agendamento** do Centro Cirúrgico, uma data passada é aceita e o procedimento padronizado pode ficar como "Procedimento geral" | Confira data e procedimento na lista depois de salvar. Para o cesto, monte os materiais na própria sala |
| Na **Busca Rápida** (Ctrl K), palavras com acento podem não achar a tela | Digite sem acento (por exemplo, "inventario") |
| Na importação de **Empresas Externas**, um nome que já existe é criado de novo | Confira a lista antes de importar. A importação de Modelos ignora os que já existem |
| Na importação de **Caixas com Composição**, a pré-visualização marca como válida uma caixa que já existe. O aviso "Já possuíam composição" só vem no resultado final, e a composição existente não é alterada | Confira o catálogo antes de importar. Para mudar a composição de uma caixa que já existe, edite-a no catálogo |
| No cadastro de **Caixa / Kit** em Novo Material, o aviso pode dizer "0 no Pool" mesmo com peças livres no Pool | Confira a aba **Pool de Peças** antes de cadastrar mais peças |
| No cadastro de peças do **Pool**, bipar o mesmo serial duas vezes seguidas muito rápido o coloca duas vezes na lista. **Cadastrar** com a lista vazia não avisa nada | Bipe cada peça uma vez, confira a lista e remova repetidas com **Limpar lista** |
| Em **Registrar Baixa Por Lote**, uma quantidade acima do saldo é reduzida ao saldo sem aviso | Confira o **Saldo de Itens Disponíveis para Baixa** antes de confirmar |
| Em **Despachar Remessa**, o nome do portador não é obrigatório | Informe sempre o portador, para o histórico mostrar quem levou |
| **Imprimir Romaneio** abre uma janela nova | Libere pop-ups para o CME.OS no navegador |
| Ao ler o **QR Code de uma máquina** (lavadora ou autoclave), a página da carga pode falhar com "This page couldn't load" | Abra o ciclo pelo menu **Expurgo** ou **Esterilização**. A equipe técnica já tem o registro |
| A página **Catálogo de Parceiros** (`/catalogo`) mostra fornecedores de exemplo, que não são reais | Ignore a página. Os fornecedores de verdade ficam em **Empresas Externas** |
| Na **Rota de Distribuição**, o nome de quem recebeu não é obrigatório | Informe sempre o recebedor, para o histórico mostrar quem assinou |

---

### Troca direta sem crédito

A baixa em [Registrar Saída](/entrada-de-material/troca-direta-entrega-e-quitacao) só conclui quando o item entregue pelo setor já está **estéril no Arsenal**. Antes disso, o sistema não conclui e a tela pode não explicar o motivo. Aguarde o item chegar ao estoque e repita a baixa.

---

### Processos e ciclos

| Situação | O que fazer |
| --- | --- |
| O **timer** do ciclo de autoclave e de lavadora usa o tempo padrão cadastrado no **equipamento**, e não o tempo do tipo de ciclo (por exemplo, o ciclo Bowie-Dick de 4 min inicia contando 60 min) | Use o tempo real do ciclo (tipo escolhido e display da máquina) como referência. Quando o ciclo terminar antes do timer, use **Fim Forçado de Ciclo**, que fica registrado no log |
| **Desinfecção Manual**: o botão **Finalizar** conclui na hora, sem confirmação | Só clique quando o tempo de imersão tiver acabado |
| A tela **Esterilização concluída** mostra **Validade –** | A validade correta está no estoque e na Rastreabilidade |
| Respiratório lavado em **termodesinfectora** não passa pela Desinfecção Manual | É o comportamento esperado. Para forçar a desinfecção manual, lave o item na limpeza manual |

---

### Estoque e baixa

O modo **Unitário (Scan)** de **Registrar Baixa** responde **Item não encontrado**. Use o modo **Por Lote** com quantidade 1. Veja [Estoque CME](/estoque/estoque-cme-visao-consolidada-e-inventario).

---

### Rastreabilidade e indicadores

| Situação | O que fazer |
| --- | --- |
| A Rastreabilidade mostra alguns **códigos internos** como título de etapa (por exemplo, `DISTRIBUICAO_AUTOMATICA_FIFO`, `INICIO_CIRURGIA`, `RETORNO_ARSENAL`) | Leia o código como o nome da etapa. O início da desinfecção manual aparece com o rótulo de esterilização automatizada |
| **Total Distribuído** e o relatório **Distribuição Geral** em Indicadores podem aparecer zerados mesmo com entregas feitas, enquanto **Campeões Saída** mostra o volume | Use **Campeões Saída** e os históricos de Requisições e da Rota de Distribuição |
| O card **Troca Direta** em Indicadores também conta coletas do Expurgo e entradas sem crédito | Considere o número como "entradas por setor" |
| **Consumo de água e de energia** aparecem zerados | Os valores só aparecem quando o consumo é informado nos ciclos |

---

### Cadastros

| Situação | O que fazer |
| --- | --- |
| O **CNPJ** de Reprocessadoras e Empresas Externas aceita números inválidos (por exemplo, dígitos repetidos) | Confira o CNPJ antes de salvar |
| O aviso de **cookies** pode voltar ao navegar | Escolha **Recusar** ou **Aceitar** quando aparecer |

Se encontrar algo fora do esperado, anote a tela, o horário e o serial do item e envie à equipe técnica.
