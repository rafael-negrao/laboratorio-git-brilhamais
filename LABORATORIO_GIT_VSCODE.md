# Laboratorio Git com VS Code — Biblioteca Brilha Mais

> Guia visual passo a passo para a aula pratica de Git usando o VS Code.
> Todos os grupos trabalham no MESMO repositorio, simulando uma equipe de desenvolvimento profissional.

---

## O que voce vai usar no VS Code

O VS Code tem uma interface grafica para o Git. Voce nao precisa digitar todos os comandos — mas vai aprender os dois jeitos (visual e terminal) para entender o que acontece por
baixo.

As tres areas principais que vamos usar:

```
┌─────────────────────────────────────────────────────────────────┐
│  VS CODE                                                        │
│                                                                 │
│  [Explorer] [Search] [Git] [Run] [Extensions]  ← Barra lateral │
│      📁        🔍     🌿    ▶        🧩                          │
│                                                                 │
│  ┌──────────┐  ┌──────────────────────────────────────────┐    │
│  │ PAINEL   │  │                                          │    │
│  │ LATERAL  │  │           EDITOR DE CÓDIGO               │    │
│  │          │  │                                          │    │
│  │ Arquivos │  │   biblioteca.py                          │    │
│  │ do       │  │                                          │    │
│  │ projeto  │  │                                          │    │
│  └──────────┘  └──────────────────────────────────────────┘    │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  TERMINAL INTEGRADO  (Ctrl + `)                          │  │
│  │  PS C:\projetos\brilhamais>                              │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  🌿 main  ⚠ 0  ✗ 0   ← Barra de status (rodapé)               │
└─────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Tela inicial do VS Code com o projeto aberto. Observe o icone de branch `main` no rodape esquerdo.

---

## Pre-requisitos

Antes de comecar, verifique:

- [ ] **Git** instalado — abra o terminal e digite `git --version`
- [ ] **Python 3.10+** instalado — `python --version`
- [ ] **VS Code** instalado com a extensao **GitLens** (opcional, mas recomendada)
- [ ] **Conta no GitHub** ativa
- [ ] **Acesso de colaborador** ao repositorio (o Lider Tecnico libera)

### Instalar a extensao GitLens (recomendado)

1. Clique no icone de Extensoes na barra lateral (ou `Ctrl + Shift + X`)
2. Pesquise: `GitLens`
3. Clique em **Install** na extensao publicada por GitKraken

```
┌──────────────────────────────────────────────┐
│  EXTENSIONS                              ✕    │
│  ┌────────────────────────────────────┐       │
│  │ 🔍 GitLens                         │       │
│  └────────────────────────────────────┘       │
│                                               │
│  GitLens — Git supercharged          [Install]│
│  GitKraken · ★★★★★ · 30M downloads            │
└──────────────────────────────────────────────┘
```

> 🖼️ **Print:** Painel de extensoes com GitLens encontrado e botao Install visivel.

---

## Parte 1 — Configuracao Inicial

### 1.1 — Abrir o terminal integrado

Pressione **Ctrl + `** (crase) ou va em **View → Terminal**.

```
┌──────────────────────────────────────────────────────┐
│  TERMINAL                                      + ∨ ✕ │
│                                                       │
│  PS C:\Users\voce\Documents>                          │
│  _                                                    │
└──────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Terminal integrado aberto na parte inferior do VS Code.

### 1.2 — Configurar nome e email no Git (so uma vez na vida)

Digite no terminal:

```powershell
git config --global user.name "Seu Nome Completo"
git config --global user.email "seu.email@exemplo.com"
```

### 1.3 — Clonar o repositorio

No terminal integrado, navegue ate a pasta de projetos e clone:

```powershell
cd C:\projetos
git clone https://github.com/efontes/brilhamais.git
cd brilhamais
```

### 1.4 — Abrir a pasta no VS Code

Apos clonar, abra a pasta do projeto:

- Va em **File → Open Folder**
- Selecione a pasta `brilhamais`
- Clique em **Select Folder**

```
┌──────────────────────────────────────────────────────┐
│  File   Edit   Selection   View   Go   Run   ...      │
│  ┌─────────────────────┐                             │
│  │ New File      Ctrl+N│                             │
│  │ New Window         │                             │
│  │ Open File...  Ctrl+O│                             │
│  │ Open Folder...      │  ← CLIQUE AQUI              │
│  │ ...                 │                             │
│  └─────────────────────┘                             │
└──────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Menu File aberto com a opcao "Open Folder" destacada.

Observe que o rodape do VS Code agora mostra a branch atual:

```
┌────────────────────────────────────────────────────────┐
│                                                        │
│  🌿 main   ⚠ 0   ✗ 0   🔔   Ln 1, Col 1   UTF-8     │
└────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Rodape do VS Code mostrando "main" como branch atual.

---

## Parte 2 — Fluxo de Desenvolvimento por Grupo

### Divisao dos grupos

| Grupo       | Funcao            | Branch                    |
|-------------|-------------------|---------------------------|
| **Grupo 1** | `cadastrar_livro` | `feature/cadastrar-livro` |
| **Grupo 2** | `listar_livros`   | `feature/listar-livros`   |
| **Grupo 3** | `emprestar_livro` | `feature/emprestar-livro` |
| **Grupo 4** | `devolver_livro`  | `feature/devolver-livro`  |
| **Grupo 5** | `destruir_livro`  | `feature/destruir-livro`  |

---

### Passo 1 — Atualizar a main local

No terminal integrado:

```powershell
git checkout main
git pull origin main
```

**O que acontece:** o VS Code atualiza automaticamente o Explorer com os arquivos mais recentes.

> 🖼️ **Print:** Terminal mostrando "Already up to date." ou o resumo dos arquivos baixados.

---

### Passo 2 — Criar sua branch pelo VS Code (jeito visual)

**Opcao A — pelo rodape:**

1. Clique no nome da branch no rodape (`🌿 main`)
2. Aparece uma caixa de comando no topo
3. Selecione **"Create new branch..."**
4. Digite o nome: `feature/nome-da-funcao`
5. Pressione **Enter**

```
┌──────────────────────────────────────────────────────────────┐
│  > Select a branch or tag to checkout                        │
│  ────────────────────────────────────────────────────────    │
│  + Create new branch...                       ← SELECIONE   │
│  + Create new branch from...                               │
│  ──────────────────────────────────────────────────────      │
│    main                                                      │
└──────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Palete de comandos exibindo a opcao "Create new branch..." destacada.

```
┌──────────────────────────────────────────────────────────────┐
│  Branch name                                                 │
│  ────────────────────────────────────────────────────────    │
│  feature/cadastrar-livro                      ← DIGITE AQUI  │
└──────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Campo de texto pedindo o nome da branch. Digite e pressione Enter.

Apos criar, o rodape muda:

```
┌────────────────────────────────────────────────────────────────┐
│  🌿 feature/cadastrar-livro   ⚠ 0   ✗ 0                      │
└────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Rodape agora mostra a nova branch criada.

**Opcao B — pelo terminal:**

```powershell
git checkout -b feature/nome-da-funcao
```

---

### Passo 3 — Editar o codigo no VS Code

> **Cada grupo escreve o proprio codigo Python.** A especificacao do que cada funcao deve fazer (passos numerados + dicas) esta em `LABORATORIO_GIT.md`, na secao do seu grupo. Use-a como guia para implementar, mas **a logica em Python e tarefa de voces**.

1. No **Explorer** (painel esquerdo), clique em `biblioteca.py`
2. Localize a funcao do seu grupo (que contem apenas `pass`)
3. Substitua o `pass` pela sua implementacao, seguindo a especificacao do `LABORATORIO_GIT.md`

```
┌──────────────────────────────────────────────────────────┐
│  EXPLORER                                           ...  │
│  ▼ BRILHAMAIS                                           │
│    📄 biblioteca.py    ← CLIQUE AQUI                     │
│    📄 livros.json                                        │
│    📄 README.md                                          │
└──────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Explorer com biblioteca.py selecionado e aberto no editor.

Ao editar, o arquivo aparece com um ponto (●) na aba indicando alteracoes nao salvas:

```
┌──────────────────────────────────────────────────────────┐
│  ● biblioteca.py  ×                                      │
└──────────────────────────────────────────────────────────┘
```

Salve com **Ctrl + S**. O ponto some quando o arquivo e salvo.

> 🖼️ **Print:** Aba do arquivo com o indicador de alteracao (ponto laranja/branco).

Apos salvar, o icone do **Source Control** na barra lateral ganha um numero indicando arquivos modificados:

```
┌──────────────────┐
│  📁  Explorer    │
│  🔍  Search      │
│  🌿  Source  (1) │  ← aparece o numero 1
│  ▶   Run         │
│  🧩  Extensions  │
└──────────────────┘
```

> 🖼️ **Print:** Barra lateral mostrando o icone do Source Control com o badge "1".

---

### Passo 4 — Fazer o commit pelo VS Code (jeito visual)

1. Clique no icone **Source Control** na barra lateral (ou `Ctrl + Shift + G`)

O fluxo correto no VS Code e: **stage → mensagem → commit**. Siga esta ordem:

**1) Revise e faca o stage do arquivo**

Clique no arquivo em **Changes** para ver o diff (o que mudou). Depois clique no **+** ao lado do arquivo para mover para **Staged Changes**:

```
┌──────────────────────────────────────────────────────────┐
│  SOURCE CONTROL                                    ...   │
│                                                          │
│  Changes                                                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │  M  biblioteca.py                    [ver diff] [+]│  │  ← clique no +
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

Apos clicar no **+**, o arquivo sobe para **Staged Changes**:

```
┌──────────────────────────────────────────────────────────┐
│  SOURCE CONTROL                                          │
│                                                          │
│  Staged Changes                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  M  biblioteca.py                              [-] │  │  ← pronto para commit
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Arquivo movido de "Changes" para "Staged Changes" apos clicar no +.

**2) Digite a mensagem e commite**

```
┌──────────────────────────────────────────────────────────┐
│  SOURCE CONTROL                                    ... ✓ │
│                                                          │
│  Message (Ctrl+Enter to commit on 'feature/...')         │
│  ┌────────────────────────────────────────────────────┐  │
│  │ feat: implementa cadastrar_livro                   │  │  ← DIGITE AQUI
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  [ ✓ Commit ]                      ← CLIQUE PARA COMMITAR│
└──────────────────────────────────────────────────────────┘
```

- Na caixa **"Message"**, digite: `feat: implementa cadastrar_livro`
- Clique no botao **✓ Commit**

> 🖼️ **Print:** Campo de mensagem preenchido e botao Commit visivel no painel Source Control.

**Pelo terminal (equivalente):**

```powershell
git add biblioteca.py
git commit -m "feat: implementa cadastrar_livro"
```

---

### Passo 5 — Enviar para o GitHub (Push)

**Opcao A — pelo VS Code:**

Apos o commit, o botao que aparece depende do historico da branch:

- **Primeira vez** enviando esta branch → aparece **[ Publish Branch ]**
- **Proximas vezes** (branch ja existe no GitHub) → aparece **[ Sync Changes ]** ou setas `↑↓` no rodape

```
┌──────────────────────────────────────────────────────────────────────┐
│  SOURCE CONTROL                                                       │
│                                                                       │
│  [ Publish Branch ]   ← primeira vez: envia a branch ao GitHub        │
│  OU                                                                   │
│  [ Sync Changes ↑1 ] ← proximas vezes: sincroniza com o GitHub        │
└──────────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Painel Source Control apos o commit, mostrando o botao "Publish Branch" (ou "Sync Changes" em pushes subsequentes).

Ou clique nos tres pontos `...` no painel Source Control → **Push**.

```
┌──────────────────────────────────────────────────────────┐
│  SOURCE CONTROL                                    [...]  │
│                                                    ┌───┐ │
│                                                    │Push│ │  ← CLIQUE
│                                                    │Pull│ │
│                                                    │...  │ │
│                                                    └───┘ │
└──────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Menu de opcoes do Source Control com "Push" destacado.

**Opcao B — pelo terminal:**

```powershell
git push -u origin feature/nome-da-funcao
```

---

### Passo 6 — Abrir o Pull Request no GitHub

Apos o push, o VS Code exibe uma notificacao no canto inferior direito:

```
┌────────────────────────────────────────────────────────────┐
│                                          ┌───────────────┐ │
│                                          │ Would you like │ │
│                                          │ to create a   │ │
│                                          │ Pull Request? │ │
│                                          │ [Create PR]   │ │
│                                          └───────────────┘ │
└────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Notificacao pop-up do VS Code perguntando se deseja criar um Pull Request.

Clique em **Create PR** ou va diretamente ao GitHub. La aparece um banner amarelo:

```
┌────────────────────────────────────────────────────────────────────┐
│  GitHub                                                            │
│                                                                    │
│  feature/cadastrar-livro had recent pushes 2 minutes ago          │
│  [ Compare & pull request ]    ← CLIQUE AQUI                       │
└────────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Pagina inicial do repositorio no GitHub com o banner amarelo "Compare & pull request".

No formulario do PR:

```
┌────────────────────────────────────────────────────────────────────┐
│  Open a pull request                                               │
│                                                                    │
│  base: main  ←  compare: feature/cadastrar-livro                  │
│                                                                    │
│  Titulo:                                                           │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ feat: implementa cadastrar_livro                             │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  Descricao:                                                        │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ ## O que foi feito                                           │  │
│  │ Implementa a funcao `cadastrar_livro` que permite            │  │
│  │ adicionar novos livros ao acervo.                            │  │
│  │                                                              │  │
│  │ ## Como testar                                               │  │
│  │ 1. Rodar `python biblioteca.py`                              │  │
│  │ 2. Escolher opcao 1                                          │  │
│  │ 3. Informar titulo e autor                                   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│                           [ Create pull request ]                  │
└────────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Formulario de criacao de PR no GitHub com titulo e descricao preenchidos.

---

## Parte 3 — Resolvendo Conflitos no VS Code

Quando dois grupos editam o mesmo arquivo, o Git nao sabe qual versao manter. O VS Code tem uma interface visual para resolver isso.

### Como chegar a um conflito

O conflito acontece quando voce tenta atualizar sua branch com as mudancas da `main` depois que outro grupo ja fez merge. Para reproduzir:

```powershell
git checkout feature/sua-branch
git pull origin main
```

Se houver conflito, o Git avisa no terminal e o VS Code destaca os arquivos em vermelho no Explorer.

### Como um conflito aparece no editor

```python
<<<<<<< HEAD (Current Change)
def listar_livros(livros):
    pass
=======
def listar_livros(livros):
    if not livros:
        print("Nenhum livro cadastrado.")
    for livro in livros:
        status = "Disponível" if livro["disponivel"] else "Emprestado"
        print(f"[{livro['id']}] {livro['titulo']} — {livro['autor']} ({status})")
    input("Pressione Enter para continuar...")
>>>>>>> feature/listar-livros (Incoming Change)
```

O VS Code destaca o conflito com cores e oferece opcoes de clique:

```
┌──────────────────────────────────────────────────────────────────────┐
│  Accept Current Change | Accept Incoming Change | Accept Both | ...  │
│  ──────────────────────────────────────────────────────────────────  │
│  <<< HEAD (Current Change)                                           │
│  def listar_livros(livros):                                          │
│      pass                                                            │
│  ===                                                                 │
│  def listar_livros(livros):           ← versao com o codigo real     │
│      if not livros: ...                                              │
│  >>> feature/listar-livros (Incoming Change)                         │
└──────────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Editor do VS Code mostrando o conflito com as opcoes "Accept Current Change", "Accept Incoming Change" e "Accept Both" no topo da secao conflitante.

**Como resolver:**

> **Nota:** a ordem `HEAD` / `Incoming Change` depende do cenário. Quando voce faz `git pull origin main` na sua branch, o `HEAD` e sua branch e o `Incoming` e a main. Leia os dois
> lados antes de aceitar.

1. Clique em **Accept Incoming Change** se quiser manter a versao que veio da `main`
    - ou **Accept Current Change** para manter o que esta na sua branch
    - ou edite manualmente o arquivo para combinar os dois lados
2. Revise se o arquivo ficou correto (sem marcadores `<<<` ou `>>>`)
3. Salve com **Ctrl + S**
4. Va ao **Source Control**, faca o stage do arquivo e commite:
    - Mensagem sugerida: `chore: resolve conflito de merge com main`

> 🖼️ **Print:** Arquivo apos a resolucao, sem marcadores de conflito, com o codigo correto.

---

## Parte 4 — Explorando o Historico no VS Code

### Ver o historico de commits (GitLens)

Com a extensao GitLens instalada, clique em **GitLens** na barra lateral ou use `Ctrl + Shift + G`.

```
┌──────────────────────────────────────────────────────────┐
│  GITLENS                                                 │
│  ▼ COMMITS                                               │
│    ● a1b2c3  feat: implementa destruir_livro   Grupo 5  │
│    ● 9876ab  feat: implementa devolver_livro   Grupo 4  │
│    ● 3c1d4f  feat: implementa emprestar_livro  Grupo 3  │
│    ● 4f6a91  feat: implementa listar_livros    Grupo 2  │
│    ● 7c9b3e  feat: implementa cadastrar_livro  Grupo 1  │
│    ● d00c11  Biblioteca inicial                          │
└──────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Painel GitLens mostrando a lista de commits com autor e mensagem.

### Ver historico de um arquivo especifico

1. Abra `biblioteca.py` no editor
2. Clique com o botao direito no editor
3. Selecione **GitLens → Open File History**

> 🖼️ **Print:** Menu de contexto do editor com a opcao "Open File History" do GitLens destacada.

### Ver quem escreveu cada linha (Git Blame)

Com GitLens, ao passar o mouse sobre uma linha do codigo, aparece automaticamente quem fez aquele commit:

```
┌──────────────────────────────────────────────────────────────────┐
│  def cadastrar_livro(livros):              Grupo1 · 5 min ago    │
│      titulo = input("Título: ")            Grupo1 · 5 min ago    │
│      autor = input("Autor: ")              Grupo1 · 5 min ago    │
└──────────────────────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Linhas do codigo com anotacoes inline do Git Blame mostrando autor e tempo.

### Pelo terminal (equivalente)

```powershell
git log --oneline --graph --all
git blame biblioteca.py
```

---

## Desafio Final

### Criar o `.gitignore` pelo VS Code

1. No **Explorer**, clique com o botao direito na raiz do projeto
2. Selecione **New File**
3. Digite `.gitignore` e pressione Enter
4. Cole o conteudo:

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

```
┌──────────────────────────────────────────────────┐
│  EXPLORER                                        │
│  ▼ BRILHAMAIS                                    │
│    📄 .gitignore    ← arquivo recem criado        │
│    📄 biblioteca.py                              │
│    📄 livros.json                                │
│    📄 README.md                                  │
└──────────────────────────────────────────────────┘
```

> 🖼️ **Print:** Explorer mostrando o novo arquivo .gitignore na lista de arquivos.

5. Salve, va ao Source Control, faca o commit e o push seguindo o mesmo fluxo do Passo 4 e 5.

---

## Checklist Final

- [ ] Clonei o repositorio e abri no VS Code
- [ ] Criei minha branch pelo rodape ou pelo terminal
- [ ] Editei `biblioteca.py` e salvei
- [ ] Fiz o stage e o commit pelo painel Source Control
- [ ] Publiquei a branch e abri o Pull Request no GitHub
- [ ] Meu PR foi merged na `main`
- [ ] Atualizei minha `main` local (`git pull origin main`)
- [ ] Rodei `python biblioteca.py` e testei todas as funcoes
- [ ] Explorei o historico pelo GitLens ou pelo terminal
