# Aluma

Tutoria com Inteligência Artificial vinculada à turma real da escola.

Seus alunos já usam IA para copiar resposta. O Aluma é a IA que a escola controla — e que se
recusa a dar a resposta. Ele mostra ao aluno **o que** estudar e **como** estudar, pergunta de
volta, dá exemplos e o obriga a chegar sozinho. Para o professor, transforma isso em um mapa de
onde a turma travou.

O nome vem de *aluno* + *lumina* (luz): iluminar o caminho, não andar por ele.

## Contexto acadêmico

Projeto do curso de Ciência da Computação da Universidade Federal do Tocantins — Campus Palmas,
desenvolvido ao longo de um semestre em duas disciplinas:

- **Desenvolvimento Webmobile** — implementação do aplicativo. A stack é definida pela ementa.
- **Projeto de Sistemas** — modelagem e viabilidade, com participação na competição Sebrae Supernova.

## Apresentação

Slides da apresentação final de Desenvolvimento Webmobile (02/12/2026):
[`docs/apresentacao/Aluma-02-12-DWM.pptx`](docs/apresentacao/Aluma-02-12-DWM.pptx)
— no GitHub, clique em "Download raw file" para baixar.

## Status

V1 funcionando, com contas fictícias: marca e controle da escola, trilha do professor com o
PDF da aula, tutora que ensina com método, foto da questão com fórmulas desenhadas e painel
de onde a turma trava. Quatro releases publicadas, com tag no GitHub; em todo pull request o
GitHub Actions roda o lint do app e os testes do servidor.

Próximos passos: validar com escolas de Palmas e adequar à LGPD e ao ECA Digital antes de
qualquer uso com aluno real.

O acompanhamento sprint a sprint fica em [`docs/sprints.md`](docs/sprints.md).

Decisões, riscos e pendências ficam em [`PROJECT-CONTEXT.md`](PROJECT-CONTEXT.md) — é a fonte da
verdade do projeto. Antes de propor mudança de rumo, consulte lá.

Slides da apresentação final (02/12/2026):

- [Cópia em PDF no repositório](docs/slide/web/apresentacao.pdf)

## O que a V1 entrega

| # | Funcionalidade |
|---|---|
| 1 | Login por e-mail e senha, com papéis de aluno, professor e administrador |
| 2 | Professor cria a turma e o conteúdo da matéria; o aluno entra pelo código da turma |
| 3 | Trilha do aluno: tópicos com status de não iniciado, em andamento ou dominado |
| 4 | Chat de tutoria socrática sobre um tópico |
| 5 | Exercícios com correção e explicação do erro |
| 6 | Painel do professor com o mapa de onde a turma está travando |

Recorte da V1: uma disciplina e uma série.

**Fora da V1**, no roadmap: gamificação, notificações, relatório para coordenação, painel do
responsável, correção de redação, resumos e flashcards, modo offline. Chat entre alunos está fora
permanentemente.

## Arquitetura

```
[App Expo — aluno]        [App Expo — professor]
         \                        /
          →  API REST (contrato tipado)  ←
                       |
               +-------+-------+
               |               |
          Banco de dados   Serviço de IA
```

Duas regras definem o desenho:

1. **A chave da API de IA nunca fica no app.** Toda chamada de IA passa pelo servidor. Chave no
   app é chave pública, e chave pública é conta zerada por terceiros.
2. **O app não decide regra de negócio.** Quem pode ver o quê é decidido no servidor, sempre.

## Stack

| Camada | Tecnologia |
|---|---|
| App (web e mobile, mesmo código) | React Native + Expo |
| Linguagem | TypeScript |
| Navegação | Expo Router |
| API | REST, com contrato tipado e documentado |
| Testes e CI | Lint e testes a cada push, via GitHub Actions |
| IA | Provedor em camada trocável, começando pelo plano gratuito |

**Distribuição:** aplicação universal — roda no navegador e no celular a partir do mesmo código.
Web primeiro; publicação em loja fica para depois.

**Alvo:** celular modesto em rede instável. Tela pequena primeiro, payload leve, o app precisa
abrir em 3G.

## Como rodar

Pré-requisitos: [Node.js](https://nodejs.org) LTS (20 ou superior), Git e, para testar em
aparelho real, o [Expo Go](https://expo.dev/go) instalado no celular.

```bash
git clone https://github.com/BECKMAN700/aluma.git
cd aluma
npm install
npx expo start
```

O Expo exibe um QR Code no terminal: leia com o Expo Go para abrir no celular, ou tecle `w` para
abrir no navegador.

## Publicar a versão web (issue #49)

O `netlify.toml` na raiz já descreve o build (`npx expo export -p web`, publica `dist/`) e a
`EXPO_PUBLIC_API_URL` do backend publicado — não é segredo, por isso pode ficar no arquivo (a
chave do Gemini vive só no servidor, nunca no app).

1. Em [app.netlify.com](https://app.netlify.com): **Add new site > Import an existing project**,
   conecte o GitHub e escolha `BECKMAN700/Aluma`.
2. O Netlify lê o `netlify.toml` sozinho (branch a publicar: `develop`, ou `main` depois que a
   `develop` entrar lá). Confirma o deploy.
3. Teste o link publicado **no celular com dados móveis**, não no Wi-Fi da faculdade — é o
   cenário real do professor abrindo no dia da apresentação.
4. Avise o link no grupo.

Se a `GEMINI_API_KEY` do Render mudar de conta ou o backend for redeployado com outra URL,
atualize `EXPO_PUBLIC_API_URL` no `netlify.toml` e reimplante.

## Fluxo de trabalho

O projeto usa **Git Flow com duas branches de longa duração**:

- **`develop`** — onde o trabalho do dia a dia se integra. É daqui que você sai e é para cá que
  o seu Pull Request aponta.
- **`main`** — só recebe versão entregue e apresentável, vinda da `develop`.

**Ninguém trabalha direto em nenhuma das duas.** Sem exceção, inclusive o responsável pelo
projeto. Só entra código revisado e aprovado por Pull Request.

```bash
git checkout develop
git pull

git checkout -b feature/nome-da-tarefa
# ... suas alterações ...
git add .
git commit -m "feat: adiciona tela de login"

git push -u origin feature/nome-da-tarefa
# abra o Pull Request no GitHub, com base na develop, e aguarde a revisão
```

Nomes de branch: `feature/...` para funcionalidade nova, `fix/...` para conserto de erro,
`docs/...` para documentação, `chore/...` para manutenção e configuração.

**Depois que o seu PR for mergeado, apague a branch.** O botão aparece no próprio PR. Continuar
commitando numa branch já mergeada gera conflito — foi o que aconteceu no PR #11.

Commits e títulos de PR com prefixo (`feat`, `fix`, `docs` ou `chore`), em português, no
imperativo e curtos: `fix: corrige validação do e-mail`. A tabela dos prefixos está em
[`docs/sprints.md`](docs/sprints.md).

O trabalho é dividido em **fatias verticais por funcionalidade, não por camada** — assim ninguém
fica bloqueado esperando o outro. Tarefas ficam nas Issues do GitHub; o cronograma, no Trello.

## Convenções de código

- Estrutura na raiz, sem `src/` — é o padrão do expo-router e é o que o projeto usa: telas em
  `app/`, componentes em `components/`, chamadas de API isoladas em `services/`, tema e
  constantes em `constants/`, hooks em `hooks/`, tipos do domínio em `types/`.
- Import sempre pelo alias `@/`, que aponta para a raiz: `@/components/card`, nunca
  `../../components/card`.
- Nomes de código em inglês; texto de interface em português.
- Nada de `any` em TypeScript sem um comentário justificando.

## Regras invioláveis

Nada abaixo é negociável, com uma exceção registrada: a regra 8 está suspensa enquanto o projeto
é só demonstração.

1. Ninguém trabalha direto na `main` nem na `develop`. Tudo por branch e Pull Request revisado.
2. Chave de API, senha ou segredo nunca entram no código, no commit, na URL ou no log.
3. Toda entrada de usuário é hostil até prova em contrário: valide no servidor.
4. Em erro ou dúvida sobre permissão, negue e pare. Nunca "deixa passar por enquanto".
5. Nada de dado falso ou mock no caminho de produção. O seed é isolado e sinalizado.
6. A IA nunca entrega a resposta do exercício. É requisito de produto, não preferência.
7. Nenhum dado de aluno cruza a fronteira da sua turma ou escola.
8. **Suspensa na fase de apresentação (07/10/2026):** LGPD para menores, consentimento dos pais
   e exclusão sob pedido. A demonstração usa contas fictícias; a regra volta antes de qualquer
   uso com aluno real.

## Equipe

A equipe não é a mesma nas duas disciplinas. Quem está nas duas carrega tanto o código
quanto os artefatos da Supernova; quem está só em uma responde por aquela frente.

| Nome | Função | GitHub | Web/Mobile | Projeto de Sistemas |
|---|---|---|---|---|
| João Pedro Beckman | Responsável pelo projeto, decisão final | [@BECKMAN700](https://github.com/BECKMAN700) | sim | sim |
| Giordano Bruno de Moura Fragoso Santos | Desenvolvedor | [@GiordanOBru](https://github.com/GiordanOBru) | sim | sim |
| Thales Rafael | Desenvolvedor | [@thalesrafael10](https://github.com/thalesrafael10) | sim | sim |
| Antonio Carlos | Desenvolvedor | [@Acgsop](https://github.com/Acgsop) | sim | não |
| Iagor | Desenvolvedor | [@iagorlrnc](https://github.com/iagorlrnc) | sim | não |
| Flávio | Desenvolvedor | [@flaviohen16](https://github.com/flaviohen16) | não | sim |
| Gustavo Bringel | Desenvolvedor | [@GustavoBringel](https://github.com/GustavoBringel) | não | sim |

Anna Beatriz Moura de Oliveira ([@bibimoura](https://github.com/bibimoura)) participou da
Sprint #3 e saiu do grupo em outubro/2026.
