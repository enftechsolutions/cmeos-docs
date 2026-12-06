---
title: 'Troca Direta: Entrega e Quitação'
description: Entrega de material estéril ao setor com o crédito da troca e devolução de saldo em protocolos de troca direta.
---
## Troca Direta: Entrega de Material Estéril e Quitação

### Finalidade da Tela

Depois que o setor entrega material sujo e ganha **crédito de troca** em [Registrar Entrada](/entrada-de-material/registrar-entrada), estas telas fecham o ciclo: a CME **entrega o material estéril** correspondente e **quita o saldo** do protocolo.

---

### Entrega de Material Estéril (Resgatar Crédito)

**1. Localizar o crédito.** Informe o **código numérico de 6 dígitos** fornecido no Expurgo e clique para consultar. A tela mostra **Setor Solicitante**, **Código**, **Solicitante** e **Data**.

**2. Ver o saldo.** O **Saldo de Materiais a Entregar** lista cada material e a quantidade **pendente**.

**3. Bipar o item estéril.** Use **Bipar Item Estéril** (leitor ou câmera). O sistema confere se o item consta na troca e se ainda não foi quitado, e se o item estéril existe no estoque. Quando é uma caixa, a conferência das peças é registrada.

**4. Concluir.** Cada item entregue baixa o saldo. Use **Nova Consulta** para tratar outro protocolo.

---

### Devolução de Material (Baixa de Saldo)

No menu, acesse **Registrar Saída**, que abre a baixa de saldo dos protocolos de troca direta. A entrega de material estéril é aberta pelo botão **Entregar / Baixar** das trocas pendentes em **Registro Geral de Movimentações**.

Para protocolos identificados pelo código do protocolo (por exemplo, TD-12345):

1. Informe o código em **Localizar Protocolo**.
1. A tela lista **Itens Pendentes para Retirada**, com a quantidade de **Saída** e o **Retirado** até agora.
1. A tela mostra o **setor**, **Aberto em**, o **Solicitante da Troca** e, para cada material, **Saída**, **Retirado** e **Saldo**, com um campo de quantidade.
1. Em **Quem está retirando?**, digite ou bipe o **crachá de um usuário cadastrado**. O sistema mostra nome, cargo e matrícula. Crachá que não existe retorna **Usuário não encontrado** e o botão fica desabilitado.
1. Clique em **Confirmar e Quitar**.

> [!IMPORTANT] A confirmação gera a movimentação de estoque automática para o setor de destino. Se o item não consta no protocolo ou já foi quitado, o sistema recusa.

> [!NOTE] **Entrada sem crédito.** Quando a entrada foi registrada com **É Troca Direta?** desligado, o protocolo só devolve ao setor **o mesmo item que ele entregou**, e só depois de ele estar **estéril no Arsenal**. Se o item ainda está em limpeza, preparo ou esterilização, a baixa não é concluída. Aguarde o item ficar pronto e tente de novo.

> [!NOTE] **Entrada com crédito (1:1).** A baixa retira um item equivalente do acervo da CME (pela ordem de cadastro, o mais antigo primeiro) e, ao concluir, o item sujo que o setor entregou passa a ser patrimônio da CME.

---

### Como Essa Tela Impacta o Restante do Sistema

A entrega tira o material estéril do Arsenal e o coloca na posse do setor. Quando todos os saldos zeram, o protocolo fica **Finalizado e Quitado** e aparece assim em [Registros Gerais](/entrada-de-material/registros-gerais).
