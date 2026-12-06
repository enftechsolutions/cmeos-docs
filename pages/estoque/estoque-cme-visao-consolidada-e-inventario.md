---
title: Estoque CME — Visão Consolidada e Inventário
description: Gestão de patrimônio, materiais estéreis, rastreabilidade individual e controle de validades da CME.
---
## Estoque e Armazenamento CME

### Finalidade da Tela

Tela central de gestão patrimonial da CME. Reúne **patrimônio, materiais estéreis, rastreabilidade individual e controle de validades**. No topo ficam os botões **Estoque dos Setores**, **Transferir Materiais** e **Registrar Baixa**. As abas são **Estoque e Materiais**, **Controle de Validade**, **Itens Emprestados**, **Dashboard e Indicadores CME** e **Exportar Relatórios**, e cada aba mostra a quantidade de itens entre parênteses.

---

### Como Utilizar

**1. Acompanhar o quadro de disponibilidade.** Os totais mostram **Patrimônio Geral CME** (itens físicos cadastrados), **Disponíveis (Prontos)**, **Em Processamento** (expurgo, preparo ou autoclave), **Emprestados / Setores** e a **Taxa de Disponibilidade**.

**2. Buscar e filtrar (aba Estoque e Materiais).** Use a **Busca Rápida** por material, serial, lote ou modelo. Em **Mais filtros de busca**:

| Filtro | Opções |
| --- | --- |
| **Categoria / Classe** | Todas, Linha Respiratória, Caixas / Kits Cirúrgicos, Instrumental, Avulso e Insumo |
| **Localização** | CME (Arsenal Central), setores, Em Trânsito |
| **Situação** | Disponível, em uso, emprestado e demais |
| **Etapa CME** | Trânsito, expurgo, preparo, esterilização, pronto |

**3. Ler o Inventário Consolidado.** Cada linha é um material, com **Total**, **Disponível**, **Processando**, **Em Uso** e a barra de **Disponibilidade**. **Ver Itens** (ou **Ver Unidades Físicas**) abre cada unidade com serial, localização física, proprietário, **Situação / Posse**, ciclos e validade.

**4. Rastrear.** Em cada unidade, **Rastreabilidade Reversa e Histórico** abre a linha do tempo do item. **Ver Detalhes do Empréstimo e Posse** mostra com qual setor o material está.

**5. Encaminhar para reprocessamento.** Use **Encaminhar para Reprocessamento** em itens vencidos ou próximos do vencimento que estejam no Arsenal da CME.

**6. Controle de Validade.** Veja **Vencidos**, **Vencendo em até 7 dias** e **Vencendo em até 30 dias**, com a **Situação do Prazo** de cada item. O filtro de prazo aceita 7, 15 e 30 dias e uma data customizada. Selecione itens e use **Exportar PDF de Cobrança** ou **Exportar CSV**.

**7. Itens Emprestados.** Lista os **materiais da CME em posse de outros setores**, com **Solicitar Recolha / Encaminhar para Reprocessamento**.

**8. Transferir materiais.** O botão **Transferir Materiais** abre a janela **Transferência de Estoque** (acesso de gestor). Escolha o **Setor de Origem** (por padrão, a CME) e o **Setor de Destino**. Alterne entre **Por Quantidade** e **Itens Selecionados**. Em **Materiais a Transferir**, escolha os materiais disponíveis (use **Adicionar outro material** para mais linhas) e preencha a **Observação Justificativa**, obrigatória. Confirme em **Confirmar Transferência**. Só itens estéreis prontos podem ser transferidos, e o mesmo material não pode aparecer em duas linhas.

**8b. Registrar baixa definitiva.** O botão **Registrar Baixa** abre **Registrar Baixa Definitiva** (descarte ou saída permanente do patrimônio). Há dois modos:

| Modo | Como funciona |
| --- | --- |
| **Por Lote** | Escolha o **Setor proprietário**, a **Localização**, o **material** (filtros Todos, Instrumental, Respiratório, Caixas e Avulso, mais a busca), o **lote** (opcional) e a **quantidade**. A tela mostra o **Saldo de itens disponíveis para baixa** |
| **Unitário (Scan)** | Bipe ou digite o serial do item |

Em ambos, escolha a **Natureza / Motivo da Baixa** (**Danificado / Quebrado (descarte)**, **Extraviado / Perdido** ou **Retirado / Saída Definitiva**) e escreva a **Justificativa Técnica**, que é obrigatória. O item baixado muda para o status correspondente (por exemplo, **Danificado**) e sai do estoque disponível.

> [!CAUTION] Na versão 1.4.0 o modo **Unitário (Scan)** responde **Item não encontrado** mesmo para um serial que existe. Use o modo **Por Lote** com quantidade 1 enquanto isso não é corrigido.

**9. Exportar.** Gere relatórios em **PDF** ou **CSV** de estoque e de validades.

---

### Notas Importantes

> [!NOTE] Itens sem validade aparecem como **Sem Validade**. Isso é normal para materiais que estão em reprocessamento (expurgo, preparo), porque a validade e o lote anteriores são zerados quando o material volta ao fluxo.

> [!IMPORTANT] Material fora da CME (em posse de um setor) **não pode ser reprocessado** daqui. É obrigatório receber a devolução física no Expurgo antes.

> [!NOTE] Peças do Pool e kits desmontados não aparecem na listagem. Para consultá-los, use [Materiais e Kits](/materiais/materiais-e-kits).

> [!CAUTION] Caixas marcadas como **Incompleta** aparecem sinalizadas. Confira a composição antes de dispensar.

---

### Como Essa Tela Impacta o Restante do Sistema

A tela consulta o saldo e alimenta as exportações. **Encaminhar para Reprocessamento** envia o item ao fluxo de limpeza. **Transferir Materiais** muda o setor proprietário do material, com histórico.
