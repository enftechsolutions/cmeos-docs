---
title: 'Processamento Externo: Recebimento Externo'
description: Recebimento de materiais retornados de empresa reprocessadora externa.
---
## Processamento Externo: Recebimento

### Finalidade

Registrar o **retorno de materiais esterilizados externamente**, integrando-os ao estoque com validade calculada automaticamente pelo método de esterilização da empresa. Suporta recebimento total ou parcial.

### Como Utilizar

1. Acesse **Processamento Externo → Recebimento** no menu lateral.
1. A tela lista as **remessas aguardando retorno**, uma por empresa, com a data de envio e a quantidade de volumes. Abra a remessa que chegou.
1. Em **Conferência de Itens**, **bipe cada volume recebido** (campo "Bipe o QR Code da caixa ou item estéril") ou marque os itens manuais. Cada item conferido muda para **Conferido** e o contador mostra **Conferidos: n de n volumes**. A coluna **Data de validade estéril** mostra a validade que será gravada em cada item.
1. Se um volume voltou fora do padrão (embalagem violada, por exemplo), use **Rejeitar / Enviar ao Expurgo** na linha do item.
1. Em **Responsáveis e Transporte**, confira **Recebido por / Responsável CME** (vem preenchido com o seu usuário) e, se quiser, informe o **Entregador (Empresa Reprocessadora)**.
1. Em **Método utilizado**, escolha o método de esterilização da empresa (por exemplo, **Óxido de Etileno (30 dias)**). A validade dos itens é recalculada: data de hoje mais os dias do método.
1. Em **Documentação e Laudos**, anexe, se tiver, o **Comprovante** e o **Laudo de Esterilização**. Use **Câmera** ou **Carregar Arquivo / Galeria** (imagens ou PDF, até 5 MB).
1. Preencha **Observações / Entrega** (opcional).
1. Clique em **Efetivar Recebimento**. A mensagem **Recebimento processado com sucesso!** confirma. O evento **Recebimento Estéril** aparece no [Histórico](/processamento-externo/processamento-externo-historico).

### Campos e Informações

| Campo | Descrição |
| --- | --- |
| Remessa | Empresa, data de envio e quantidade de volumes |
| Conferência de Itens | Bipagem do serial. Mostra item/serial, material, setor e a data de validade estéril |
| Recebido por | Responsável da CME, preenchido com o usuário logado |
| Entregador | Pessoa da empresa que entregou. Opcional. Quando vazio, o histórico mostra **Não informado** |
| Método utilizado | Métodos cadastrados na [Reprocessadora](/configuracoes/reprocessadoras), com os dias de validade |
| Comprovante e Laudo de Esterilização | Opcionais. Câmera ou arquivo, até 5 MB |
| Observações / Entrega | Texto livre |

> [!NOTE] A validade é calculada como **data de hoje + dias do método**. Exemplo: recebimento em 06/12/2026 com Óxido de Etileno (30 dias) grava validade 05/01/2027.

> [!IMPORTANT] Na versão 1.4.0 o recebimento **não exige laudo**. Anexe o laudo mesmo assim sempre que a empresa o entregar, porque ele é a evidência da esterilização externa.

> [!CAUTION] Depois de efetivar, a tela continua mostrando a remessa conferida até você recarregar a página. **Não clique de novo em Efetivar Recebimento.** Recarregue a página para ver a lista atualizada.

### Impacto no Sistema

- Os itens voltam ao estoque estéril com a validade calculada pelo método.
- A movimentação registra o método, o responsável e os anexos do recebimento externo.
- Itens rejeitados vão para o Expurgo e não contam como recebidos.
- O [Histórico](/processamento-externo/processamento-externo-historico) passa a mostrar o evento **Recebimento Estéril** da empresa.
