---
title: Pacotes para Envio
description: Lotes consolidados por empresa reprocessadora, aguardando coleta, com romaneio e despacho.
---
## Processamento Externo: Pacotes para Envio

### Finalidade da Tela

Em vez de enviar cada material separadamente, a CME monta um **pacote consolidado por empresa reprocessadora**. O pacote fica aberto, em **Aguardando Coleta**, até a reprocessadora buscar. Esta tela lista os pacotes em preparação e fecha o envio com romaneio e despacho.

---

### Como Utilizar

**1. Montar o pacote.** Em **Preparar Envio**, escolha a **Empresa Reprocessadora**, bipe os materiais (QR Code individual, caixa ou lote) e clique em **Adicionar ao Pacote da Empresa**. O pacote da empresa fica aberto para receber mais materiais depois.

**2. Abrir o pacote.** Em **Pacotes em Preparação para Envio**, clique em **Abrir** no pacote da empresa. A tela mostra o **Resumo do Pacote**, com material, composição, serial e quantidade.

**3. Ajustar.** Use **Adicionar Mais Materiais** para incluir itens. Use **Remover** para tirar um item. Ele é devolvido para a fila anterior. O campo de filtro busca por material ou serial.

**4. Imprimir o romaneio.** **Imprimir Romaneio** gera o documento com empresa, operador CME, seriais, composição, quantidades e os campos de assinatura do **Responsável CME (Entrega)** e do **Portador da Empresa Reprocessadora (Coleta)**. Habilite pop-ups no navegador.

**5. Despachar.** Clique em **Despachar Remessa** e preencha:

| Campo | Descrição |
| --- | --- |
| **Coletado por (Portador da Reprocessadora)** | Nome do motorista ou portador |
| **Comprovante / Romaneio Assinado** | Foto ou PDF (opcional) |
| **Observações** | Notas sobre a coleta |

Confirme em **Confirmar Despacho**.

---

### Quais materiais entram

| Situação do material | Pode entrar |
| --- | --- |
| Limpo, aguardando preparo | Sim |
| Já preparado, aguardando esterilização (inclui Kits Lógicos) | Sim |
| Aguardando desinfecção manual | Sim |

> [!IMPORTANT] **Caixas ainda não embaladas exigem conferência obrigatória das peças** antes de entrar no pacote. O sistema grava a composição da caixa no momento do envio, como um registro fixo (snapshot). Veja [Conferência Guiada de Peças](/materiais/conferencia-guiada-de-pecas).

---

### Descrição dos Campos e Elementos

| Elemento | Descrição |
| --- | --- |
| **Aguardando Coleta** | Situação do pacote aberto |
| **Volume(s)** | Quantidade de itens no pacote |
| **Requer Conferência / Composição Pronta** | Indica se a caixa precisa de conferência antes de entrar |
| **Resumo do Pacote** | Lista dos itens do pacote |
| **Despachar Remessa** | Fecha o pacote e registra a saída |

---

### Notas Importantes

> [!NOTE] Também é possível registrar um **despacho imediato**, preenchendo os campos opcionais (portador e comprovante) na própria tela de preparação.

> [!NOTE] Se uma embalagem voltar não conforme no recebimento, o material retorna direto para **Aguardando Limpeza** e **não soma** um reprocessamento.

---

### Como Essa Tela Impacta o Restante do Sistema

Ao despachar, os materiais do pacote passam para **Em Processamento Externo**. O recebimento acontece em [Recebimento Externo](/processamento-externo/processamento-externo-recebimento-externo) e o [Histórico](/processamento-externo/processamento-externo-historico) registra a remessa.
