---
title: Rota de Coleta
description: Coleta de materiais sujos nos setores e descarga no Expurgo da CME.
---
## Limpeza (Expurgo): Rota de Coleta Hospitalar

### Finalidade da Tela

Registra a **coleta de materiais sujos nos setores** e o transporte até o Expurgo. Depois, na CME, o lote é descarregado e o material segue para limpeza.

---

### Como Utilizar

No menu, acesse **Expurgo > Rota de Coleta**.

A tela tem duas etapas, nas abas **1. Coleta no Setor** e **2. Descarregar na CME**. O botão **Histórico** abre os lotes anteriores.

**1. Escolher o setor.** Selecione primeiro o setor onde a coleta acontece. Trocar de setor esvazia o carrinho de coleta.

**2. Adicionar materiais.** Bipe o QR Code ou selecione um modelo do estoque do setor e informe a quantidade. O sistema recusa material já no carrinho, material que consta em outro setor e material que já está na CME ou em trânsito. A quantidade manual não pode passar do saldo do setor.

**3. Caixas e bandejas.** Para caixas é **obrigatório bipar o conteúdo** para validar a integridade. Peças apontadas como desvio ficam registradas. Se a conferência for cancelada, a caixa não entra na coleta. Veja [Conferência Guiada de Peças](/materiais/conferencia-guiada-de-pecas).

Materiais **sem QR Code** (saldo do setor) entram por **Materiais sem QR Code**: escolha o modelo, veja **Disponível para coletar deste modelo** e clique em **Inserir**. Só aparecem modelos que o setor tem em posse.

**4. Identificar o responsável do setor.** Informe o nome ou escaneie o crachá de quem entregou o material (**Conferido por**). Você pode acrescentar uma **Observação da Coleta** e uma **Foto do Comprovante do Carrinho** (câmera ou arquivo), ambas opcionais.

**5. Registrar a coleta.** Clique em **Iniciar Transporte para CME**. O sistema cria o lote **COL-AAAAMMDD-NNNN** e os materiais ficam **em transporte para o Expurgo**. A tela passa sozinha para a etapa 2.

**6. Descarregar no Expurgo.** Na aba de lotes em transporte (colunas Lote, Setor de origem, Conferido por, Coletado por, Data e hora, Volumes, Status), identifique o colaborador do Expurgo pelo crachá e clique em **Descarregar lote no Expurgo**. A mensagem confirma o lote e quantos materiais foram recebidos. É possível descarregar todos os lotes de uma vez.

---

### Histórico de Coletas

**Histórico** lista todos os lotes, com busca por lote, setor ou material e filtros de setor e status. Cada lote mostra **Conferido por**, **Coletado por**, a hora da descarga, **Descarregado por** e **Recebido no Expurgo por**, além de **Comprovante** (quando houve foto) e **Emitir Laudo**.

---

### Notas Importantes

> [!NOTE] O material coletado deixa de contar no estoque do setor e entra no fluxo de limpeza ao ser descarregado.

> [!IMPORTANT] Sem o responsável identificado ou sem ao menos um material no carrinho, o sistema não registra a coleta.

---

### Como Essa Tela Impacta o Restante do Sistema

A coleta cria os lotes em transporte e, ao descarregar, os itens entram no Expurgo, em **Aguardando Limpeza**. A reposição do setor acontece pela [Rota de Distribuição](/distribuicao/rota-de-distribuicao).
