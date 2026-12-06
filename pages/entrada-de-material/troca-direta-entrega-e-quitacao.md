---
title: Troca Direta: Entrega e Quitação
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
1. Selecione os itens, escaneie o **crachá do retirante** (**Quem está retirando?**) e clique em **Confirmar e Quitar**.

> [!IMPORTANT] A confirmação gera a movimentação de estoque automática para o setor de destino. Se o item não consta no protocolo ou já foi quitado, o sistema recusa.

---

### Como Essa Tela Impacta o Restante do Sistema

A entrega tira o material estéril do Arsenal e o coloca na posse do setor. Quando todos os saldos zeram, o protocolo fica **Finalizado e Quitado** e aparece assim em [Registros Gerais](/entrada-de-material/registros-gerais).
