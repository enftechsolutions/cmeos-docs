---
title: Usuários
description: Como criar, importar e convidar os colaboradores que acessam o CME.OS.
---
## Equipe e Usuários

### Finalidade da Tela

É aqui que o administrador cadastra os colaboradores que acessam o sistema, define o **perfil de acesso**, o **cargo**, o **crachá** e os **setores** de cada um. Toda ação registrada no CME.OS é rastreada ao usuário que a executou.

No menu, acesse **Configurações > Usuários**. A tela **Equipe e usuários** tem três botões no topo: **Importar planilha**, **Convidar equipe** e **Novo usuário**.

---

### Como consultar a lista

A tabela mostra **Nome** (com o e-mail), **Perfil**, **Setores** e **Status**. A busca procura por nome, e-mail, crachá e cargo ao mesmo tempo. Os filtros separam por **perfil**, **setor** e **status** (por padrão, só **Ativos**). A paginação oferece 10, 15, 25 ou 50 linhas por página. Clique no nome para abrir o usuário.

---

### Como cadastrar um usuário

1. Clique em **Novo usuário**. Abre um painel lateral com três abas.
1. Preencha as abas e clique em **Criar usuário**.

**Aba Dados**

| Campo | Observação |
| --- | --- |
| **Foto de perfil** | Opcional. Tire pela câmera ou carregue JPG, PNG ou WEBP de até 5 MB |
| **Nome completo** | Obrigatório |
| **CPF** | Obrigatório. O sistema valida os dígitos e recusa com **CPF inválido** |
| **Telefone** e **Data de nascimento** | Opcionais |
| **Cargo** | Opcional. Cargos que o hospital já cadastrou |
| **Conselho profissional** | Opcional. Exemplo: COREN-SP |
| **Crachá / matrícula** | Somente números e **único**. Se já existir, o sistema avisa **Crachá já cadastrado**. O crachá é o que identifica a pessoa quando ela é bipada ou digitada em telas como Requisição, Coleta e Troca Direta |

**Aba Acesso**

| Campo | Observação |
| --- | --- |
| **E-mail de login** | Obrigatório |
| **Nome de usuário** | Gerado a partir do nome. O sistema confere se está livre (**Verificando…**) |
| **Perfil de acesso** | Obrigatório. Veja [Perfis de Acesso](/configuracoes/perfis-de-acesso) |

**Aba Setores**

Adicione **ao menos um setor**. Cada setor pode ser marcado como **Principal** ou **Membro**.

> [!NOTE] O formulário não pede senha. O sistema envia ao e-mail do usuário um **link de ativação** para ele criar a própria senha.

> [!IMPORTANT] Obrigatórios: nome, CPF válido, e-mail, perfil e ao menos um setor. Quando algum falta, o painel marca a aba com erro.

> [!NOTE] Salvar pode levar alguns segundos e o botão fica como **Salvando…**. Se a lista não mostrar o novo usuário na hora, recarregue a página.

---

### Convidar equipe (link de cadastro)

Em vez de cadastrar um por um, gere um **link compartilhado** para que os colaboradores se cadastrem sozinhos.

1. Clique em **Convidar equipe**.
1. Escolha o **Setor de Destino** e o **Perfil de Acesso** (obrigatórios).
1. Se quiser, ligue **Acesso de Supervisor do Setor**: quem entrar por esse convite verá todos os pedidos e dados do setor.
1. Informe o **Limite** de usos e a **Validade** em horas (de 1 a 720).
1. Clique em **Gerar Link de Convite**, copie o link e envie pelo WhatsApp ou e-mail.

> [!CAUTION] O servidor só deixa atribuir um perfil de acesso irrestrito (como o do administrador da plataforma) a quem já tem esse poder. Mesmo assim, prefira perfis operacionais nos convites.

---

### Importar planilha (CSV)

**Importar planilha** cria vários usuários de uma vez a partir de um arquivo CSV. É preciso ter a capacidade **Importar usuários em lote** no perfil.

1. Cadastre antes os **Setores**. É obrigatório, porque cada usuário precisa estar em um setor.
1. Os perfis já existem. Cargos que ainda não existem são **criados automaticamente** na importação.
1. Clique em **Baixar Modelo**, preencha o arquivo e envie com **Selecionar Arquivo** (ou arraste o CSV).
1. O sistema mostra o relatório: **Importados**, **Falhas** (com o motivo) e **Total** processado.

Cada linha precisa de **nome, e-mail, perfil, setor e crachá numérico**. Os motivos de falha são claros, por exemplo: crachá ausente, **Perfil '...' não encontrado**, **E-mail já está em uso**, **Crachá já cadastrado**.

> [!WARNING] Quem é criado pela importação aparece na lista com **Sem setor**, mesmo com o setor preenchido na planilha. Abra o usuário, vá à aba **Setores** e adicione o setor. Para editar o usuário importado, o painel exige **nome com ao menos 3 letras** e **CPF válido**, então preencha a planilha com o CPF.

---

### Notas Importantes

> [!IMPORTANT] O perfil **System Admin** é da equipe técnica da plataforma. Não atribua a funcionários da instituição.

> [!CAUTION] Quando um colaborador sai da instituição, abra o usuário, vá à aba **Acesso**, desligue **Conta ativa** e confirme **Desativar**. A mudança vale ao clicar em **Salvar**. Usuário inativo não entra no sistema e some do filtro **Ativos**. Na mesma aba ficam **Redefinir senha** e o interruptor **Responsável Técnico (RT) da CME**. Só um colaborador pode ser o RT, e a rubrica dele sai nos laudos oficiais.

> [!NOTE] O login é exclusivo do CME.OS. Não existe login social nem integração com outros sistemas.

---

### Como Essa Tela Impacta o Restante do Sistema

**Rastreabilidade.** Cada movimentação (recebimento no Expurgo, conclusão de ciclo, liberação, distribuição) grava o usuário responsável.

**Identificação por crachá.** Telas de balcão, coleta, troca direta e devolução pedem o crachá de um usuário cadastrado. Crachá inexistente retorna **Usuário não encontrado**.

**Controle de acesso.** O perfil define o menu e as ações de cada pessoa.

**Lotação por setor.** O setor do usuário pré-seleciona e filtra informações no dia a dia.
