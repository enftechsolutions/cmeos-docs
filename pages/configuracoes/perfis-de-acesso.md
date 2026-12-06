---
title: Perfis de Acesso
description: Perfis que definem quais telas cada usuário enxerga e o que pode fazer nelas.
---
## Perfis de Acesso

### Finalidade da Tela

Controla **quais telas cada perfil enxerga e o que pode fazer nelas**. Cada usuário recebe um perfil, e é ele que libera ou bloqueia módulos e ações (visualizar, cadastrar, editar, excluir) em todo o sistema.

---

### Como Utilizar

**1. Consultar a lista.** A tela **Perfis de Acesso** lista os perfis do hospital. Use o campo **Buscar perfil** para localizar um.

**1b. Ler os cartões.** Cada perfil aparece como um cartão com a etiqueta **Local** (criado pelo hospital) ou **Global** (gabarito do sistema), a descrição, o número de usuários que o usam e a quantidade de **módulos visíveis**. O botão é **Editar** nos perfis locais e **Editar gabarito** nos globais.

**1c. Perfis que acompanham o sistema.** Os gabaritos globais são **Administrador**, **Enfermeiro**, **Técnico de Enfermagem**, **Requisitor - Enfermeiro/Fisio/fono**, **Supervisor Setorial** e **System Admin**. O hospital também pode ter perfis locais, como o **Operador Clinico**.

**2. Perfis globais.** Perfis marcados como **globais** são **gabaritos fixos do sistema**. Eles não podem ser editados. Para adaptar um deles, use **Duplicar para customizar** na lista.

**2b. Ler a matriz de permissões.** Ao abrir um perfil (botão **Editar** ou **Editar gabarito**), a tabela lista cada módulo com as colunas **Ver**, **Criar**, **Editar** e **Excluir**, e os atalhos **alternar tudo** e **limpar**. Os módulos ficam em grupos: **Visão Geral**, **Processamento CME & Centro Cirúrgico**, **Fluxo de Distribuição**, **Arsenal e Inventário**, **Cadastros e Configurações** e **Administração e Segurança**. Abaixo dos módulos ficam as **capacidades**, que são permissões especiais: **Forçar finalização de ciclo**, **Solicitar/atender em nome de terceiros**, **Ver histórico de todos os setores**, **Ver código de validação no histórico**, **Gerenciar plano e faturamento** e **Importar usuários em lote**. A **Prévia do menu** mostra como ficará o menu desse perfil.

**3. Criar um perfil.** Clique em **Novo Perfil de Acesso** e preencha:

| Campo | Descrição |
| --- | --- |
| **Nome do perfil** | Nome obrigatório. Perfis do sistema têm nome protegido |
| **Descrição** | Para que serve o perfil |
| **Acesso financeiro** | Libera faturas, assinatura e notificações de pagamento |
| **Permissões e Capacidades** | Telas e ações liberadas |

**4. Salvar.** Ao salvar um perfil já em uso, o sistema avisa quantos usuários o utilizam e pede confirmação em **Salvar e aplicar**. Se houver alterações não salvas, ao sair o sistema pergunta se deseja descartá-las.

**5. Excluir.** O botão de exclusão pede confirmação (**Excluir perfil de acesso?**).

---

### Notas Importantes

> [!IMPORTANT] Um perfil só pode conceder permissões que **quem o cria também possui**. Isso impede escalonamento de privilégio.

> [!NOTE] Quando o perfil de um usuário é alterado, ele pode precisar entrar novamente para que o novo acesso valha.

> [!CAUTION] Perfil com acesso irrestrito (Superadministrador) ignora todas as travas de módulos e capacidades. Reserve-o para quem realmente precisa.

---

### Como Essa Tela Impacta o Restante do Sistema

O perfil define o menu que o usuário vê e as ações liberadas em cada tela e API. Veja também [Usuários](/configuracoes/usuarios).
