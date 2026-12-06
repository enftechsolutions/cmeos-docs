---
title: Rota de Distribuição
description: Montagem do carrinho com cestos por setor, saída em rota e confirmação de entrega.
---
## Distribuição: Rota de Distribuição Hospitalar

### Finalidade da Tela

Organiza a reposição de materiais estéreis aos setores. A CME monta um **carrinho com um cesto por setor**, sai em rota pelo hospital e confirma a entrega em cada setor. Também trata a baixa de trocas e a troca patrimonial na entrega.

---

### Como Utilizar

**1. Montar o carrinho (aba "1. Montar Carrinho").** Adicione ao carrinho os setores para os quais houve coleta e que precisam de reposição. O sistema lista **Setores com materiais coletados aguardando reposição**. Clique no setor para criar o cesto dele.

**2. Escolher o cesto ativo.** Clique no cesto desejado e use **Ativar para Bipagem** para definir para qual setor a próxima bipagem vai.

**3. Bipar os materiais.** Bipe o QR Code ou digite o código do material estéril. O material é puxado do Arsenal para o cesto ativo. O sistema recusa material vencido, fora do arsenal ou já colocado em outro cesto.

**4. Caixas incompletas.** Se houver caixa marcada como **Incompleta** no carrinho, marque a caixa de ciência antes de iniciar a rota.

**5. Iniciar a rota.** Com ao menos um setor e um material, clique em **Iniciar Rota do Carrinho**. O sistema cria o lote **DIS-AAAAMMDD-NNNN** e os materiais passam para **em trânsito**. Você pode registrar uma observação da rota e fotos (opcionais).

**6. Entregar (aba "2. Carrinho em Rota").** O cartão do lote mostra a saída, o condutor e os cestos **A entregar**. Em cada setor, clique em **Entregar no Setor**, confira os materiais e identifique quem recebeu, **pelo crachá ou digitando nome e matrícula**. Clique em **Confirmar Entrega**. Quando todos os cestos são entregues, a tela volta a **Nenhum carrinho em rota**.

**7. Consultar.** **Histórico** lista as rotas anteriores. **Pendências** mostra o que ainda aguarda reposição. **Coleta** leva à [Rota de Coleta](/limpeza-expurgo/rota-de-coleta).

---

### Notas Importantes

> [!IMPORTANT] Material com validade estéril vencida **não entra** no cesto.

> [!NOTE] Um setor só pode ter **um cesto** por carrinho.

> [!NOTE] Você pode bipar qualquer material estéril do Arsenal no cesto. Ele não precisa ser uma das pendências do setor.

> [!IMPORTANT] **Troca patrimonial na entrega.** Ao confirmar a entrega, o material passa a ser patrimônio do **setor de destino**, e o item sujo equivalente que o setor tinha volta a ser da CME. No [Estoque Setorial](/estoque/estoque-setorial-analise-de-arsenais-e-unidades) o item entregue aparece como **Patrimônio Próprio** do setor, em **Posse**, na etapa **Em Uso Clínico**.

> [!CAUTION] Antes de sair em rota, o sistema exige ao menos um setor com cesto e ao menos um material nos cestos.

---

### Como Essa Tela Impacta o Restante do Sistema

Iniciar a rota tira os materiais do Arsenal e os coloca em trânsito. A confirmação de entrega registra a posse no setor, com o nome de quem recebeu. A coleta de materiais sujos do mesmo setor acontece em [Rota de Coleta](/limpeza-expurgo/rota-de-coleta).
