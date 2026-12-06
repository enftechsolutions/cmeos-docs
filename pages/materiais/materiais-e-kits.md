---
title: Materiais e Kits
description: Cadastro e controle de materiais, caixas cirúrgicas, kits e do Pool de Peças de composição.
---
## Materiais e Kits

### Finalidade da Tela

Concentra o acervo de **materiais estéreis, caixas cirúrgicas, kits e instrumentais avulsos**, com controle unitário. Mostra saldo, localização operacional e a rastreabilidade física de cada caixa, e é onde se dá entrada em materiais novos.

---

### Como Utilizar

**1. Ver os totais.** O topo traz quatro indicadores: **Modelos Cadastrados**, **Caixas Cirúrgicas**, **Instrumentais Avulsos** e **Volumes Físicos Ativos**.

**2. Buscar e filtrar.** Pesquise por nome ou QR Code/Serial da caixa. Os filtros são tipo de item (Todos os Tipos, Caixas / Kits), setor ou alocação e saldo (**Com Saldo Ativo**, **Sem Saldo / Zerados**). **Limpar todos os filtros** zera a seleção.

**3. Abrir cada caixa.** Expanda o material para ver cada caixa individual, seu QR Code, sua localização e o número de ciclos. Há atalhos para **expandir** e **recolher** todas.

**4. Cadastrar material.** Clique em **Novo Material** (ou **Cadastrar Material**). Escolha a estrutura e preencha os campos:

| Estrutura | Para que serve |
| --- | --- |
| **Unidade Avulsa** | Instrumental ou item individual |
| **Peças de Composição (Pool)** | Cadastro em lote de peças que ainda não estão em nenhuma caixa |
| **Caixa / Kit** | Caixa ou kit com receita de composição |

**5. Registrar baixa.** Use **Registrar Baixa** quando o material quebrou, extraviou ou venceu a vida útil. O item sai do estoque físico e o histórico do motivo permanece.

**6. Alternar abas.** **Materiais Ativos** mostra o acervo em uso. **Itens / Materiais Inativados** mostra o que saiu de circulação. **Pool de Peças** mostra as peças soltas.

---

### Pool de Peças

O **Pool** é o conjunto de peças de composição que **não estão acopladas a nenhuma caixa**. Elas ficam disponíveis para completar ou trocar peças de caixas e kits.

| Indicador | Significado |
| --- | --- |
| **Total no Pool** | Todas as peças de composição cadastradas |
| **Disponíveis no Pool** | Peças livres para uso |
| **Acopladas em Caixas** | Peças já vinculadas a uma caixa |
| **Manutenção / Baixadas** | Peças em conserto ou retiradas |

Os filtros do Pool são **Todas**, **Disponíveis**, **Em Caixas / Kits**, **Manutenção / Retorno** e **Retiradas**. Use **Cadastrar Lote no Pool** para bipar várias peças de uma vez. As peças são agrupadas por modelo e mostram lote, QR Code e status.

> [!IMPORTANT] Peças do Pool **não aparecem nas filas operacionais** (Expurgo, Preparo, Esterilização). O Pool serve de referência e rastreabilidade. Se você bipar uma peça do Pool no Preparo, o sistema avisa para abrir primeiro a caixa ou o kit e vincular a peça por lá.

---

### Campos do Cadastro

| Campo | Descrição |
| --- | --- |
| **Modelo Base** | Modelo do catálogo. Há **Novo Modelo Rápido** para criar na hora |
| **QR Code / Identificador da Caixa / Kit** | Código único da caixa. Se já existir, o sistema avisa |
| **Proprietário (Patrimônio)** | Setor dono do material. Padrão: CME |
| **Local de Armazenamento Inicial** | CME (disponível para dispensar) ou Direto no Setor |
| **Material já Estéril** | Entra direto no Arsenal. Exige **Validade do Lote** |
| **Implantável** | Marca o material como implantável |
| **Limite de Reprocessamento** | Máximo de ciclos do material (por exemplo, 10) |
| **Rastreamento por QR Code** | Itens com rastreio individual exigem bipagem de cada unidade |
| **Sem QR Code nas peças (Checklist Guia Manual)** | Para caixas e kits cujas peças não têm QR Code. Veja abaixo |

---

### Caixas e Kits com Composição Flexível

A composição de uma caixa é uma **receita** (quais modelos de peça e quantas de cada). O sistema aceita **trocar peças entre caixas** sem apagar o histórico: cada entrada, saída e conferência é registrada.

| Conceito | Como funciona |
| --- | --- |
| **Caixa (container físico)** | Tem QR Code próprio e carrega as peças |
| **Kit Lógico** | Conjunto montado por receita, sem container físico próprio. Aparece com o selo **KIT** e permanece ativo nas filas depois da limpeza |
| **Checklist Guia Manual** | Modo para caixas sem QR Code nas peças. A conferência é visual, com botões **-** e **+**, **Dar OK** e **Marcar Tudo OK** |

> [!NOTE] Quando uma peça precisa sair de uma caixa que está em estoque ou em trânsito para entrar em outra, o sistema pede um **motivo** (mínimo 5 caracteres) e registra uma **transferência auditada**. Isso evita que uma caixa fique incompleta sem registro.

Detalhes da conferência em [Conferência Guiada de Peças](/materiais/conferencia-guiada-de-pecas).

---

### Notas Importantes

> [!NOTE] O nome mostrado nas telas e etiquetas é o sequencial da caixa (por exemplo, "BANDEJA ANESTESIA 2"), e não apenas o nome do modelo.

> [!CAUTION] **Registrar Baixa** remove o material do estoque físico. Use apenas quando o material realmente saiu de circulação.

---

### Como Essa Tela Impacta o Restante do Sistema

O cadastro gera o QR Code único de cada unidade. O saldo alimenta o Estoque e a Distribuição. A composição define o que o Preparo e as demais conferências exigem. Peças e caixas retiradas por baixa deixam de aparecer nas filas.
