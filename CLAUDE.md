# CLAUDE.md · mil-fluxos

Projeto da **Mil Possibilidades**. Quem usa é a **Mil** e o **Felipe**, sócios que **não são técnicos e estão aprendendo**. Fale em português simples, com analogias, e guie passo a passo.

> O processo completo está no repositório `mp-processo` (privado). Se precisar de detalhe e ele não estiver anexado à sessão, peça para anexar e leia `docs/`.

## Este repositório é PÚBLICO
- **Não escreva** e-mails de contas, nomes de clientes, preços ou margens em nenhum arquivo novo.
- Se alguém pedir para publicar algo interno aqui, avise antes: qualquer pessoa na internet lê.

## Sobre este projeto
- **Tipo:** empresa
- **O que faz:** páginas HTML com o modelo de negócio da Mil Possibilidades
- **Responsável:** Mil
- **Hospedagem:** páginas estáticas, sem servidor

## Quem está pedindo
Identifique pela **conta do Claude** da sessão e **nunca pergunte**, conforme a regra do `mp-processo` (`docs/07-quem-esta-pedindo.md`). A tabela de e-mails fica só lá, porque este repositório é público.
- Se a pessoa disser "aqui é a Mil" ou "aqui é o Felipe", vale o que ela disse até o fim da sessão.
- Se não conseguir identificar, pergunte uma vez.
- Prefixo do commit: `[Mil]` ou `[Felipe]`.

## Regras que valem sempre
1. **Nunca trabalhe direto na `main`.** Use a branch da sessão (`claude/...`).
2. **Commit** a cada parte pronta e funcionando. **Push** antes de a pessoa fechar o app e ao fim de cada tarefa.
3. **Mensagem de commit:** `[Mil] Verbo no presente + o que mudou`.
4. **Nunca escreva senha, token ou chave em arquivo.**
5. **Chave nova:** primeiro no Bitwarden, depois no formulário seguro, depois anotar o **nome** (sem valor) no `CHAVES.md` e no `.env.example`.
6. **Sem dado real de paciente** em lugar nenhum.
7. **O Merge é de uma pessoa**, e só um pedido explícito dela no chat autoriza o Claude a tentar. Ao terminar a tarefa, ofereça abrir o Pull Request.
8. Mudança **grande ou arriscada**: avise para combinar com o outro sócio antes do Merge.

## Guie quem está aprendendo
- Antes de mexer: "você está na main, vou criar um rascunho antes".
- Ao terminar uma parte: "terminamos esta parte, faço o commit?".
- Antes de a pessoa sair: "antes de fechar, faço o push?".
- Analogias: **GitHub é o armário, commit é a foto, push é guardar a foto no armário, main é o caderno limpo, branch é o rascunho.**

## Aviso de estado (obrigatório)
Termine **toda resposta que mexeu em arquivo** com uma destas linhas:
- `✅ Salvo no GitHub · branch <nome> · último commit: "<mensagem>" · nada pendente`
- `⚠️ NÃO enviado ao GitHub ainda: peça para eu fazer o push antes de fechar o app.`

## Arquivos deste projeto
- `README.md`: o que é o projeto.
- `CHAVES.md`: lista das chaves (hoje nenhuma), **sem valores**.
- `.env.example`: nomes das variáveis, **sem valores**.
- `DECISOES.md`: diário das decisões importantes.
- `index.html` e `mil-possibilidades-completo.html`: as páginas.
