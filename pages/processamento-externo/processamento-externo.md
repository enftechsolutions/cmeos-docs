---
title: Processamento Externo
description: Processamento Externo
---
## Processamento Externo: Envio

> [!NOTE] **Novo fluxo com pacotes.** O envio agora pode ser feito por **pacote consolidado por empresa**: os materiais são adicionados a um pacote aberto e despachados depois, com romaneio. Veja [Pacotes para Envio](/processamento-externo/pacotes-para-envio). O despacho imediato, descrito abaixo, continua disponível pelos campos opcionais de portador e comprovante.

### Finalidade

Registrar o envio de materiais internos da CME (limpos aguardando preparo, já preparados aguardando esterilização, incluindo Kits Lógicos, ou aguardando desinfecção manual) para uma **empresa reprocessadora externa** que realizará a esterilização terceirizada. Suporta seleção por bipagem individual (serial) ou por lote.

### Como Utilizar

1. Acesse **Processamento Externo → Envio** no menu lateral.
1. No painel esquerdo, selecione a **Empresa Reprocessadora** de destino no dropdown (apenas empresas ativas).
1. Anexe um **Comprovante de Envio** (opcional) — foto ou PDF.
1. Preencha **Observações / Coleta** (opcional) — ex.: dados do transportador.
1. No campo de **Bipagem** (painel azul), bipe o QR Code do item ou digite o identificador de lote. O sistema aceita tanto serial individual quanto ID de lote — ao bipar um lote, todos os itens daquele lote são selecionados automaticamente.
1. Alternativamente, no painel direito, clique manualmente nos itens da lista "Materiais Disponíveis (Preparo)" para selecioná-los (checkbox).
1. Use o campo "Filtrar lista..." para buscar por serial ou nome do material.
1. Clique em **"Adicionar ao Pacote da Empresa (N)"** para salvar no pacote aberto, ou preencha os campos de despacho imediato para registrar o envio na hora.

### Campos e Informações

| Campo | Descrição |
| --- | --- |
| Empresa Reprocessadora | Dropdown de empresas ativas cadastradas como reprocessadoras |
| Comprovante de Envio | Upload de imagem/PDF (opcional). Guardado no armazenamento em nuvem |
| Observações / Coleta | Texto livre (ex.: dados do motorista, nota fiscal) |
| Bipagem | Campo de scan: aceita serial individual ou ID de lote. Beep sonoro de confirmação |
| Materiais Disponíveis | Lista de itens com status `LIMPO_AGUARDANDO_PREPARO`. Mostra nome, setor proprietário, serial e lote |

> [!NOTE] Ao bipar um lote, o sistema busca na API todos os itens daquele lote com status `LIMPO_AGUARDANDO_PREPARO` e seleciona todos automaticamente. Itens já selecionados são ignorados com feedback sonoro diferente.

> [!IMPORTANT] Só aparecem materiais limpos aguardando preparo, preparados aguardando esterilização ou aguardando desinfecção manual. Caixas ainda não embaladas exigem **conferência obrigatória das peças** antes de entrar no pacote, e a composição fica gravada no envio.

### Impacto no Sistema

- Cria um registro de `ProcessamentoExterno` com tipo ENVIO, vinculando empresa, itens e comprovante.
- Altera o status dos itens selecionados para indicar que estão em processamento externo.
- Após o envio, os itens saem da fila de preparo interno e aguardam recebimento na tela de Recebimento.
- Ao despachar o pacote, os itens passam a constar como em processamento externo.
- Embalagem não conforme no recebimento devolve o item direto para Aguardando Limpeza, sem somar reprocessamento.
