---
title: Conferência Guiada de Peças
description: Conferência da composição de caixas e kits, com bipagem, modo manual, avarias e transferências auditadas.
---
## Conferência Guiada de Peças

### Finalidade da Tela

A **Conferência de Caixa** confere se a caixa ou o kit tem todas as peças da receita. A mesma janela é aberta em vários momentos do fluxo, e registra peças faltantes, avariadas, extraviadas ou trocadas.

---

### Onde ela aparece

| Momento | Contexto exibido |
| --- | --- |
| Recepção do material sujo | Recepção no Expurgo Sujo |
| Coleta nos setores | Rota de Coleta Setorial |
| Montagem para esterilização | Preparo e Montagem de Caixa |
| Limpeza química | Desinfecção Manual |
| Troca com o setor | Troca Direta / Baixa |
| Saída para reprocessadora | Envio para Processamento Externo |
| Retorno da sala cirúrgica | Check-out do Centro Cirúrgico |

---

### Como Utilizar

**1. Escolher o modo de conferência.**

| Modo | Quando | Como |
| --- | --- | --- |
| **Bipagem** | Peças com QR Code | Bipe o QR Code ou digite o serial e pressione Enter. Também é possível **Ler com a câmera** |
| **Checklist Guia Manual** | Caixas sem QR Code nas peças | Confira a caixa física e dê OK item a item. Use **-** e **+** para a quantidade, **Dar OK** por item ou **Marcar Tudo OK** |

**2. Acompanhar a receita.** O cabeçalho mostra **Receita (conferidos / esperados)**. A tela tem abas **Receita**, **Bipadas** e **Avaria / Extravio**, e um filtro por nome ou serial. Para caixas grandes (100 ou mais instrumentais) use o filtro.

**3. Peça que não pertence.** Se a peça bipada não é permitida na caixa, o sistema avisa. Se ela está em outra caixa ou em trânsito, aparece a **Confirmação de Transferência Auditada**: informe a origem e o motivo (mínimo 5 caracteres) e confirme.

**4. Apontar problema na peça.** Use **Avaria** para registrar avaria, quebra ou extravio. Os tipos são **Quebra por mau uso**, **Quebra por desgaste** e **Extravio em assistência**. A peça segue para manutenção ou para extraviado, conforme a escolha.

**5. Substituir uma peça.** Use **Substituir** para trocar por outra peça do Pool ou da caixa.

**6. Concluir.** Se faltar peça ou houver ocorrência, o sistema pede confirmação antes de concluir. A caixa fica marcada como **Incompleta** e o preparo exige justificativa.

---

### Descrição dos Campos e Elementos

| Elemento | Descrição |
| --- | --- |
| **Modelo do Instrumental / Conferido / Situação** | Linha da receita com a quantidade conferida |
| **Serial / Instrumental / Origem** | Peças bipadas, com a origem quando vieram de outra caixa |
| **Marcar Tudo OK** | Modo manual: confirma todos os itens |
| **Apontar Avaria, Quebra ou Extravio** | Registra a ocorrência |
| **Remover da lista** | Retira uma peça bipada por engano |
| **Transferência Bloqueada** | Aparece quando a regra do hospital impede a transferência entre caixas |

---

### Notas Importantes

> [!IMPORTANT] Instrumentais **com QR Code** devem ser lidos individualmente. É isso que garante a cadeia de posse e a rastreabilidade.

> [!NOTE] Ocorrências abertas aqui (peça faltante, avaria, reaparecimento) aparecem no painel [Divergências de Caixas](/auditoria/divergencias-de-caixas) para a Enfermagem tratar.

---

### Como Essa Tela Impacta o Restante do Sistema

Cada conferência grava histórico de composição da caixa. Divergências viram ocorrências auditáveis. Peças avariadas ou extraviadas saem da caixa e seguem para Manutenção ou para o status extraviado. No Preparo, a conferência define se a caixa pode ser embalada completa ou incompleta.
