---
title: Impressora de Etiquetas
description: Configuração da impressora, do modo de conexão e do tamanho da etiqueta de rastreabilidade.
---
## Configuração de Impressão

### Finalidade da Tela

Define **como e onde as etiquetas com QR Code são impressas**. A configuração fica salva **no navegador do computador** em uso, então cada estação de trabalho tem a sua.

---

### Como Utilizar

**1. Escolher o modelo de hardware.**

| Modelo | Quando usar |
| --- | --- |
| **QZ Tray (USB / Rede / Qualquer)** | Qualquer impressora instalada no Windows (USB, rede ou compartilhada). É a opção mais compatível |
| **Zebra / Elgin / Argox (ZPL, Serial)** | Impressoras ZPL ligadas por porta serial |
| **Impressora Comum (HTML / PDF)** | Impressora de escritório. Abre o diálogo do navegador ou baixa o PDF |

**2. Escolher o modo de conexão.** As opções são **QZ Tray (WebSocket local)**, **USB Serial (Web Serial API, porta COM)**, **Diálogo do Navegador / Download** e **Rede (IP)**.

**3. Informar a impressora.** No QZ Tray, digite o nome como aparece em Impressoras e Scanners do Windows. Deixe vazio para usar a padrão.

**4. Definir o tamanho da etiqueta.**

| Tamanho | Uso |
| --- | --- |
| **105x27 mm** | Padrão CME |
| **40x25 mm** | Pequena |
| **50x30 mm** | Média |
| **100x50 mm** | Grande |
| **Personalizado** | Informe largura e altura em mm e clique em **Definir** |

**5. Testar.** Em **Teste de Saída**, clique em **Executar Teste** para imprimir uma etiqueta de teste. Em **QZ Tray, Conexão Local**, use **Testar Conexão** para verificar se o serviço está ativo.

---

### Como instalar o QZ Tray

1. Acesse qz.io/download e baixe o instalador para o seu sistema.
1. Execute o instalador. Ele instala como serviço.
1. Mantenha o ícone do QZ Tray ativo na bandeja do sistema.
1. Na primeira impressão, o navegador pede para confiar no certificado. Aceite.
1. Informe o nome da impressora nesta tela.

---

### Notas Importantes

> [!IMPORTANT] A **USB Serial** só funciona com impressoras que têm **porta COM / serial**. Impressoras USB instaladas no Windows com o driver do fabricante **não aparecem** na seleção de porta. Nesse caso, use o **QZ Tray**.

> [!NOTE] O indicador no topo mostra se a impressão está **Pronto** ou **Inoperante**. Use **Atualizar** para verificar de novo.

---

### Como Essa Tela Impacta o Restante do Sistema

Todas as impressões de etiqueta (fim do Preparo, validação do ciclo de esterilização e recebimento de material externo) usam esta configuração.
