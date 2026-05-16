# Laboratorio Git Colaborativo — Biblioteca Brilha Mais

> Aula pratica de Git para iniciantes usando um projeto real em Python.
> Todos os grupos trabalham no MESMO repositorio, simulando uma equipe de desenvolvimento profissional.

---

## Objetivo

Ao final desta aula, voce sera capaz de:

- Clonar um repositorio remoto e configurar o ambiente local
- Criar branches para isolar suas tarefas
- Fazer commits seguindo o padrao **Conventional Commits**
- Abrir Pull Requests (PRs) no GitHub
- Resolver conflitos de merge quando dois grupos mexem no mesmo arquivo
- Explorar o historico do projeto (log, blame, graph)
- Criar tags de versao e usar `.gitignore`

**Duracao estimada:** ~60 minutos
**Formato:** 5 grupos de 3 alunos, cada grupo implementando uma funcao diferente no mesmo repositorio.
**Projeto base:** `Biblioteca Brilha Mais` — sistema CLI em Python para gerenciamento de emprestimo de livros.

---

## Pre-requisitos

Antes de comecar, verifique se voce tem tudo pronto:

- [ ] **Git** instalado (`git --version` deve responder)
- [ ] **Python 3.10+** instalado (necessario para `match/case`)
- [ ] **Conta no GitHub** ativa
- [ ] **Acesso de colaborador** ao repositorio `brilhamais` (o Lider Tecnico libera)
- [ ] Editor de codigo (VS Code, PyCharm, ou qualquer um que voce goste)
- [ ] Terminal aberto na pasta de projetos

Configure seu nome e email no Git (so precisa fazer uma vez na vida):

```shell script
git config --global user.name "Seu Nome Completo"
git config --global user.email "seu.email@exemplo.com"
```

> **Analogia:** isso e como assinar um livro de presenca. Cada commit que voce fizer vai levar sua assinatura.

---

## Estrutura da Dinamica

A turma sera dividida em **5 grupos de 3 alunos**. Cada grupo implementa uma funcao diferente do sistema e segue um fluxo: **branch -> codigo -> commit -> push -> Pull Request**.

### Papeis dentro do grupo (3 alunos)

| Papel | Responsabilidade |
|---|---|
| **Desenvolvedor** | Escreve o codigo Python da funcao designada |
| **Operador Git** | Executa os comandos Git (branch, add, commit, push) |
| **Revisor** | Confere o codigo, escreve a descricao do PR e valida o resultado |

> Os papeis podem girar a cada commit para que todos pratiquem.

### Divisao dos grupos e funcoes

| Grupo | Funcao a implementar | Branch a criar |
|---|---|---|
| **Grupo 1** | `cadastrar_livro` | `feature/cadastrar-livro` |
| **Grupo 2** | `listar_livros` | `feature/listar-livros` |
| **Grupo 3** | `emprestar_livro` | `feature/emprestar-livro` |
| **Grupo 4** | `devolver_livro` | `feature/devolver-livro` |
| **Grupo 5** | `destruir_livro` | `feature/destruir-livro` |

### Papel extra: Lider Tecnico

O **Lider Tecnico** (pode ser o professor ou um aluno designado) e responsavel por:

- Preparar o repositorio inicial e dar acesso aos grupos
- Revisar e fazer o merge dos Pull Requests
- Mediar a resolucao de conflitos
- Criar a tag final `v1.0`

---

## Parte 1 — Configuracao Inicial

> Checkpoint: ao final desta parte, todo aluno tera o repositorio clonado e estara apto a criar uma branch.

### 1.1 — O Lider Tecnico prepara o repositorio (so o Lider faz)

O Lider Tecnico garante que o repositorio `brilhamais` esta no GitHub, com os arquivos `biblioteca.py` (com as funcoes vazias) e `livros.json`, e libera acesso de colaborador para todos os alunos.

### 1.2 — Todos os alunos clonam o repositorio

Cada aluno, no proprio terminal, executa:

```shell script
git clone https://github.com/efontes/brilhamais.git
cd brilhamais
```

**Decomposicao do comando `git clone`:**

```
git clone https://github.com/efontes/brilhamais.git
│   │     │
│   │     └── URL do repositorio remoto (de onde baixar)
│   └──────── subcomando: copiar repositorio inteiro para sua maquina
└──────────── chama o programa git
```

> **Analogia:** `git clone` e como tirar uma xerox de um livro inteiro da biblioteca para levar para casa. Voce leva o conteudo, o historico (todas as edicoes ja feitas) e a etiqueta de onde veio.

### 1.3 — Verifique se esta tudo certo

```shell script
git status
git remote -v
git branch -a
```

Voce deve ver:

- `git status` -> "nothing to commit, working tree clean"
- `git remote -v` -> aparece `origin` apontando para o GitHub
- `git branch -a` -> a branch atual e `main`

> **Checkpoint:** se algum desses comandos falhar, peca ajuda antes de continuar.

---

## Parte 2 — Desenvolvimento por Grupo

> Checkpoint: cada grupo termina esta parte com um Pull Request aberto no GitHub.

Cada grupo seguira **exatamente o mesmo fluxo de 5 passos**, mudando apenas o nome da branch e o codigo da funcao.

### Fluxo geral (vale para todos os grupos)

#### Passo 1 — Atualize sua main local

Sempre comece pela `main` atualizada. E como pegar o livro mais recente da estante antes de comecar a escrever.

```shell script
git checkout main
git pull origin main
```

**Decomposicao do `git pull`:**

```
git pull origin main
│   │    │      │
│   │    │      └── nome da branch remota
│   │    └───────── nome do remoto (apelido para o GitHub)
│   └────────────── subcomando: baixar e mesclar mudancas do remoto
└────────────────── programa git
```

#### Passo 2 — Crie sua branch de feature

```shell script
git checkout -b feature/nome-da-funcao
```

**Decomposicao:**

```
git checkout -b feature/nome-da-funcao
│   │        │   │
│   │        │   └── nome da nova branch (segue convencao feature/...)
│   │        └────── flag -b = "branch": criar nova
│   └─────────────── subcomando: trocar para uma branch
└─────────────────── programa git
```

> **Analogia:** uma branch e como uma copia rascunho do projeto. Voce pode bagunca-la a vontade sem afetar a versao oficial (`main`). Quando estiver pronta, voce "cola" de volta na `main` via Pull Request.

#### Passo 3 — Implemente a funcao no arquivo `biblioteca.py`

Abra o `biblioteca.py` no editor, localize a funcao vazia (so com `pass`) que cabe ao seu grupo, e substitua o `pass` pelo codigo correto.

> **IMPORTANTE:** mexa **somente** na funcao do seu grupo. Nao apague comentarios nem outras funcoes.

#### Passo 4 — Commit no padrao Conventional Commits

```shell script
git add biblioteca.py
git status
git commit -m "feat: implementa funcao X"
```

**Decomposicao do `git commit`:**

```
git commit -m "feat: implementa funcao X"
│   │      │   │     │
│   │      │   │     └── descricao curta no imperativo
│   │      │   └──────── tipo do commit (feat, fix, docs, refactor, test...)
│   │      └──────────── flag -m: mensagem inline
│   └─────────────────── subcomando: criar um commit (foto do estado atual)
└────────────────────── programa git
```

**Tipos comuns de Conventional Commits:**

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correcao de bug |
| `docs` | Apenas documentacao |
| `refactor` | Mudanca de codigo sem alterar comportamento |
| `test` | Adicionar/ajustar testes |
| `chore` | Tarefas auxiliares (build, dependencias) |

> **Analogia:** um commit e como tirar uma foto do estado do projeto e colar no album do historico, com uma legenda explicando o que mudou.

#### Passo 5 — Push e abertura do Pull Request

```shell script
git push -u origin feature/nome-da-funcao
```

**Decomposicao do `git push`:**

```
git push -u origin feature/nome-da-funcao
│   │    │  │      │
│   │    │  │      └── nome da branch local a enviar
│   │    │  └───────── apelido do remoto
│   │    └──────────── -u: define upstream (lembra do par local↔remoto para proximos pushes)
│   └───────────────── subcomando: enviar commits locais para o remoto
└───────────────────── programa git
```

Apos o push, va ao GitHub. Aparecera um botao amarelo **"Compare & pull request"**.

1. Clique no botao
2. Confira que a base e `main` e a comparada e sua branch `feature/...`
3. Use como titulo o mesmo padrao do commit (ex.: `feat: implementa cadastrar_livro`)
4. Na descricao, explique brevemente o que a funcao faz e como testar
5. Clique em **Create pull request**

> **Checkpoint:** o PR esta aberto e visivel para o Lider Tecnico revisar.

---

### Codigo de cada grupo

A seguir, a implementacao exata que cada grupo deve colar na funcao correspondente.

---

#### Grupo 1 — `cadastrar_livro`

**Branch:** `feature/cadastrar-livro`

```shell script
git checkout main
git pull origin main
git checkout -b feature/cadastrar-livro
```

**O que a sua funcao precisa fazer:**

1. Pedir ao usuario o **titulo** e o **autor** do livro (use `input(...)`).
2. Gerar um **novo ID**, que deve ser o maior ID ja existente na lista `livros` somado a 1. Se a lista estiver vazia, o ID inicial e 1.
3. Adicionar um novo dicionario na lista `livros` com as quatro chaves: `id`, `titulo`, `autor` e `disponivel` (este ultimo comecando como `True`).
4. Chamar `salvar_livros(livros)` para persistir as alteracoes no `livros.json`.
5. Imprimir uma mensagem de confirmacao com o titulo e o ID gerados.
6. Aguardar o usuario pressionar Enter antes de voltar ao menu.

> **Dicas:**
> - O dicionario de cada livro tem o formato `{"id": ..., "titulo": ..., "autor": ..., "disponivel": ...}`.
> - Use uma _generator expression_ com `max(..., default=0)` para descobrir o maior ID sem quebrar quando a lista esta vazia.
> - `input("Pressione Enter para continuar...")` e o padrao usado em todas as outras funcoes do projeto.

**Commit, push e PR:**

```shell script
git add biblioteca.py
git commit -m "feat: implementa cadastrar_livro"
git push -u origin feature/cadastrar-livro
```

---

#### Grupo 2 — `listar_livros`

**Branch:** `feature/listar-livros`

```shell script
git checkout main
git pull origin main
git checkout -b feature/listar-livros
```

**O que a sua funcao precisa fazer:**

1. Se a lista `livros` estiver vazia, imprimir `"Nenhum livro cadastrado."` e seguir adiante.
2. Caso contrario, **percorrer a lista** e, para cada livro, imprimir uma linha no formato:

   ```
   [<id>] <titulo> — <autor> (<status>)
   ```

   onde `<status>` deve ser `"Disponível"` quando `disponivel` for `True`, e `"Emprestado"` caso contrario.
3. Ao final, aguardar o usuario pressionar Enter antes de voltar ao menu.

> **Dicas:**
> - Use uma expressao condicional (`"Disponível" if ... else "Emprestado"`) para definir o status.
> - F-strings (`f"[{livro['id']}] ..."`) deixam a formatacao muito mais simples.
> - Esta funcao **nao altera** dados — nao precisa chamar `salvar_livros`.

**Commit, push e PR:**

```shell script
git add biblioteca.py
git commit -m "feat: implementa listar_livros"
git push -u origin feature/listar-livros
```

---

#### Grupo 3 — `emprestar_livro`

**Branch:** `feature/emprestar-livro`

```shell script
git checkout main
git pull origin main
git checkout -b feature/emprestar-livro
```

**O que a sua funcao precisa fazer:**

1. Pedir ao usuario o **ID do livro** que deseja emprestar.
2. **Validar** que o valor digitado e um numero inteiro. Se nao for, imprimir `"ID inválido."`, aguardar Enter e encerrar a funcao.
3. **Procurar** o livro na lista `livros` pelo `id`:
   - Se encontrar e o campo `disponivel` for `True`: trocar para `False`, chamar `salvar_livros(livros)` e imprimir `"Livro '<titulo>' emprestado com sucesso."`.
   - Se encontrar mas o livro ja estiver emprestado: imprimir `"Livro já está emprestado."` (nao alterar nada).
   - Se nao encontrar nenhum livro com aquele ID apos percorrer toda a lista: imprimir `"Livro não encontrado."`.
4. Em todos os caminhos, aguardar o usuario pressionar Enter antes de voltar ao menu.

> **Dicas:**
> - Use `try/except ValueError` em volta do `int(input(...))` para capturar entradas invalidas.
> - Um `for ... in livros:` combinado com `if livro["id"] == id_livro:` resolve a busca.
> - Quando achar o livro, use `return` depois de tratar — assim a mensagem `"Livro não encontrado."` so executa quando o `for` termina sem encontrar nada.

**Commit, push e PR:**

```shell script
git add biblioteca.py
git commit -m "feat: implementa emprestar_livro"
git push -u origin feature/emprestar-livro
```

---

#### Grupo 4 — `devolver_livro`

**Branch:** `feature/devolver-livro`

```shell script
git checkout main
git pull origin main
git checkout -b feature/devolver-livro
```

**O que a sua funcao precisa fazer:**

A logica e bem parecida com `emprestar_livro`, **so que invertida**.

1. Pedir o **ID do livro** que esta sendo devolvido.
2. Validar a entrada com `try/except` — se nao for inteiro, imprimir `"ID inválido."`, aguardar Enter e encerrar.
3. Percorrer a lista `livros` procurando o ID:
   - Se encontrar e o livro estiver **emprestado** (`disponivel == False`): trocar para `True`, salvar com `salvar_livros(livros)` e imprimir `"Livro '<titulo>' devolvido com sucesso."`.
   - Se encontrar mas o livro ja estiver disponivel: imprimir `"Livro já está disponível."`.
   - Se nao encontrar: imprimir `"Livro não encontrado."`.
4. Sempre aguardar Enter antes de voltar ao menu.

> **Dica:** use o codigo de `emprestar_livro` como referencia e inverta as condicoes — `if not livro["disponivel"]` ao inves de `if livro["disponivel"]`.

**Commit, push e PR:**

```shell script
git add biblioteca.py
git commit -m "feat: implementa devolver_livro"
git push -u origin feature/devolver-livro
```

---

#### Grupo 5 — `destruir_livro`

**Branch:** `feature/destruir-livro`

```shell script
git checkout main
git pull origin main
git checkout -b feature/destruir-livro
```

**O que a sua funcao precisa fazer:**

1. Pedir o **ID do livro** que sera removido.
2. Validar a entrada com `try/except`. Se nao for inteiro: imprimir `"ID inválido."`, aguardar Enter e encerrar.
3. Percorrer a lista `livros` procurando o ID:
   - Se encontrar: **remover o livro** da lista, chamar `salvar_livros(livros)`, imprimir `"Livro removido com sucesso."`, aguardar Enter e encerrar.
   - Se nao encontrar nenhum livro com aquele ID: imprimir `"Livro não encontrado."` e aguardar Enter.

> **Dicas:**
> - Para remover um item de uma lista pelo indice, use `livros.pop(i)`.
> - Use `enumerate(livros)` no `for` para ter acesso simultaneo ao indice `i` e ao livro.
> - Alternativa mais simples: `livros.remove(livro)` (mas exige ter o objeto, nao o indice).

**Commit, push e PR:**

```shell script
git add biblioteca.py
git commit -m "feat: implementa destruir_livro"
git push -u origin feature/destruir-livro
```

---

## Parte 3 — Integracao e Conflitos

> Checkpoint: ao final desta parte, a `main` contera todas as 5 funcoes integradas.

### 3.1 — O Lider Tecnico faz o merge dos PRs

O Lider abre cada Pull Request no GitHub, revisa o codigo, e clica em **Merge pull request**, na seguinte ordem sugerida:

1. PR do Grupo 1 (`cadastrar_livro`)
2. PR do Grupo 2 (`listar_livros`)
3. PR do Grupo 3 (`emprestar_livro`)
4. PR do Grupo 4 (`devolver_livro`)
5. PR do Grupo 5 (`destruir_livro`)

**O que acontece:**

- O primeiro PR sera merged sem problemas — a `main` so tinha `pass` nas funcoes.
- A partir do segundo, o GitHub vai dizer "This branch has conflicts that must be resolved" se as alteracoes encostarem nas mesmas linhas (o que e provavel, pois todos editaram o mesmo arquivo).

> **Analogia:** imagine dois bibliotecarios escrevendo no mesmo paragrafo de um caderno ao mesmo tempo. Quando os dois entregam, alguem tem que decidir como combinar as duas versoes.

### 3.2 — Resolvendo conflitos pelo GitHub (recomendado para iniciantes)

No proprio PR com conflito, o GitHub mostra o botao **"Resolve conflicts"**. Ao clicar, voce ve algo assim:

```
<<<<<<< feature/listar-livros
def listar_livros(livros):
    if not livros:
        print("Nenhum livro cadastrado.")
    for livro in livros:
        ...
=======
def listar_livros(livros):
    pass
>>>>>>> main
```

**Como ler o conflito:**

```
<<<<<<< feature/listar-livros     ← inicio da versao da SUA branch
(codigo da sua branch)
=======                           ← divisor
(codigo que esta na main agora)
>>>>>>> main                      ← fim da versao da main
```

**Como resolver:**

1. Apague as linhas com `<<<<<<<`, `=======` e `>>>>>>>`
2. Mantenha o codigo que **deve permanecer** (em geral, o da sua feature, pois e o que adiciona valor)
3. Verifique que outras funcoes ja integradas continuam la
4. Clique em **Mark as resolved** -> **Commit merge** -> volte ao PR e clique em **Merge pull request**

### 3.3 — Resolvendo conflitos pelo terminal (avancado)

Se preferir resolver localmente:

```shell script
git checkout feature/sua-branch
git pull origin main
```

Se houver conflito, o Git avisa. Abra o arquivo, resolva manualmente os marcadores `<<<<<<<`, depois:

```shell script
git add biblioteca.py
git commit -m "chore: resolve conflito de merge com main"
git push
```

**Decomposicao da resolucao:**

```
git add biblioteca.py     ← marca o arquivo como "conflito resolvido"
git commit -m "..."       ← cria o commit de merge
git push                  ← atualiza o PR no GitHub
```

> **Checkpoint:** apos os 5 merges, a branch `main` deve ter todas as funcoes funcionando.

### 3.4 — Todos atualizam a main local

Depois que o Lider terminar os merges, **cada aluno** roda:

```shell script
git checkout main
git pull origin main
python biblioteca.py
```

Teste o sistema! Cadastre um livro, liste, empreste, devolva, exclua.

---

## Parte 4 — Exploracao do Historico

> Checkpoint: voce sabe inspecionar o passado do projeto e descobrir quem fez o que.

Agora que temos um historico rico (5 features de 5 grupos diferentes), e hora de explorar.

### 4.1 — Linha do tempo visual

```shell script
git log --oneline --graph --all
```

**Decomposicao:**

```
git log --oneline --graph --all
│   │   │         │       │
│   │   │         │       └── inclui TODAS as branches, nao so a atual
│   │   │         └────────── desenha o grafo ASCII das ramificacoes
│   │   └──────────────────── uma linha por commit (resumido)
│   └──────────────────────── subcomando: listar commits
└──────────────────────────── programa git
```

Voce vera algo como:

```
*   a1b2c3d (HEAD -> main) Merge pull request #5 (destruir_livro)
|\
| * f4e5d6a feat: implementa destruir_livro
|/
*   9876543 Merge pull request #4 (devolver_livro)
|\
| * 1234567 feat: implementa devolver_livro
...
```

> **Analogia:** e o mapa do metro do seu projeto. Cada estacao e um commit, cada linha colorida e uma branch.

### 4.2 — Quem escreveu cada linha do arquivo?

```shell script
git blame biblioteca.py
```

Mostra, linha a linha, quem foi o ultimo a alterar e em qual commit.

> Use isso quando quiser entender quem implementou uma certa parte (ou descobrir quem culpar por um bug — daí o nome "blame", culpa).

### 4.3 — Commits de um autor especifico

```shell script
git log --author="Nome Parcial"
```

Filtra o historico por autor. Util para revisar contribuicoes individuais.

### 4.4 — Ver o conteudo de um commit especifico

Pegue o hash com `git log --oneline` e:

```shell script
git show a1b2c3d
```

Mostra a mensagem do commit, autor, data e o diff (o que mudou).

### 4.5 — Diferencas entre branches

```shell script
git diff main..origin/feature/cadastrar-livro
```

Mostra o que esta diferente entre `main` e a branch indicada.

> **Exercicio:** escolha 2 comandos desta parte e mostre o resultado para o Lider Tecnico.

---

## Desafio Final

> Checkpoint: o projeto possui uma tag de versao e um `.gitignore` adequado.

### Desafio 1 — Criar a tag `v1.0`

Tags marcam pontos importantes no historico (lancamentos de versao).

```shell script
git checkout main
git pull origin main
git tag -a v1.0 -m "Versao 1.0 — todas as funcionalidades basicas implementadas"
git push origin v1.0
```

**Decomposicao do `git tag`:**

```
git tag -a v1.0 -m "Versao 1.0 — ..."
│   │   │  │    │   │
│   │   │  │    │   └── mensagem da tag
│   │   │  │    └────── flag -m: mensagem inline
│   │   │  └─────────── nome da tag
│   │   └────────────── -a: tag anotada (com autor, data e mensagem)
│   └────────────────── subcomando: gerenciar tags
└────────────────────── programa git
```

> **Analogia:** uma tag e como colocar um post-it dourado em uma pagina especifica do livro de historico: "aqui foi o lancamento oficial".

Quem cria a tag normalmente e o **Lider Tecnico**, mas todos devem rodar `git fetch --tags` e depois `git tag` para confirmar que `v1.0` apareceu localmente.

### Desafio 2 — Adicionar `.gitignore` para Python

Crie um arquivo chamado `.gitignore` na raiz do projeto com o conteudo:

```
__pycache__/
*.pyc
*.pyo
.env
.venv/
venv/
.idea/
.vscode/
```

> **Por que?** Esses arquivos sao gerados pelo Python ou pelo seu editor e nao devem viver no repositorio — sao "lixo" especifico da sua maquina.

Fluxo Git para entregar:

```shell script
git checkout main
git pull origin main
git checkout -b chore/adiciona-gitignore
# crie o arquivo .gitignore com o conteudo acima
git add .gitignore
git commit -m "chore: adiciona .gitignore para Python"
git push -u origin chore/adiciona-gitignore
```

Abra o PR no GitHub e peca ao Lider Tecnico para fazer o merge.

### Desafio Extra (opcional, se sobrar tempo)

- Crie um README.md mais completo descrevendo o projeto, como rodar e os autores.
- Adicione uma funcao nova (ex.: `buscar_por_autor`) em uma branch propria.
- Configure um alias util: `git config --global alias.lg "log --oneline --graph --all"`. Agora `git lg` faz o mesmo que o comando longo.

---

## Problemas Comuns e Solucoes

### "Permission denied (publickey)" no push

Voce nao configurou autenticacao com o GitHub. Use HTTPS com token pessoal, ou configure SSH. Pergunte ao Lider Tecnico.

### "Updates were rejected because the remote contains work..."

Sua branch local esta atras do remoto. Faca:

```shell script
git pull --rebase origin main
```

Depois resolva eventuais conflitos e tente o push de novo.

### Commitei na `main` por engano

Calma. Mova seu commit para uma branch nova:

```shell script
git branch feature/minha-funcao
git reset --hard origin/main
git checkout feature/minha-funcao
```

> **Cuidado:** `git reset --hard` apaga alteracoes nao commitadas. Use somente se tiver certeza.

### Editei o arquivo errado / quero descartar tudo

```shell script
git checkout -- biblioteca.py
```

Descarta alteracoes nao commitadas no arquivo.

### "fatal: refusing to merge unrelated histories"

Repositorio inicial diferente. Resolva com:

```shell script
git pull origin main --allow-unrelated-histories
```

### O `python biblioteca.py` da erro de sintaxe

Provavelmente o `match/case` exige Python 3.10+. Confira com `python --version`. Se for menor, instale a versao atual ou use `python3.10` no comando.

### Conflito que nao consigo entender

Chame o Lider Tecnico. Conflitos sao normais — fazem parte do trabalho em equipe.

---

## Checklist Final da Aula

Marque conforme for concluindo:

- [ ] Clonei o repositorio
- [ ] Criei minha branch `feature/...`
- [ ] Implementei minha funcao em Python
- [ ] Fiz commit no padrao Conventional Commits
- [ ] Fiz push e abri o Pull Request
- [ ] Meu PR foi merged na `main`
- [ ] Atualizei minha `main` local apos os merges
- [ ] Rodei `python biblioteca.py` e testei o sistema completo
- [ ] Explorei o historico com `git log --oneline --graph --all`
- [ ] Vi a tag `v1.0` no repositorio
- [ ] O `.gitignore` esta na `main`

---

## O que voce aprendeu hoje

- **Fluxo profissional de Git:** branch -> commit -> push -> PR -> merge
- **Conventional Commits** como padrao de mensagens
- **Pull Requests** como mecanismo de revisao de codigo
- **Conflitos de merge** sao naturais e tem como ser resolvidos
- **Historico do Git** e uma ferramenta poderosa de auditoria e aprendizado
- **Tags** marcam versoes importantes
- **`.gitignore`** mantem o repositorio limpo

Parabens! Voce acabou de colaborar em um projeto real, no mesmo repositorio, em paralelo com outros 4 grupos. Esse e o dia-a-dia de qualquer equipe de software.
