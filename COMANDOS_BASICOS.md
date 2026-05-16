# Comandos Basicos de Terminal

> Referencia rapida para trabalhar com arquivos e pastas nos tres ambientes mais comuns.
> Use esta folha de consulta durante as aulas e projetos.

---

## Legenda

| Simbolo | Significa |
|---------|-----------|
| `PS>` | Prompt do PowerShell (Windows) |
| `C:\>` | Prompt do CMD (Windows) |
| `$` | Prompt do Linux/macOS (Bash/Zsh) |
| `<nome>` | Substitua pelo valor real |

---

## 1. Onde estou? (diretorio atual)

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `pwd` | `cd` (sem argumentos) | `pwd` |

**Exemplo de saida:**

```
PS> pwd
C:\Users\voce\projetos

C:\> cd
C:\Users\voce\projetos

$ pwd
/home/voce/projetos
```

---

## 2. Listar arquivos e pastas

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `ls` ou `dir` | `dir` | `ls` |
| `ls -la` | `dir /a` | `ls -la` |

**Exemplo:**

```
PS> ls
    Diretório: C:\projetos\brilhamais

Mode    Name
----    ----
d----   .git
-a---   biblioteca.py
-a---   livros.json
-a---   README.md
```

```
$ ls -la
total 32
drwxr-xr-x  5 voce voce 4096 mai 15 10:00 .
drwxr-xr-x 12 voce voce 4096 mai 15 09:00 ..
drwxr-xr-x  8 voce voce 4096 mai 15 10:00 .git
-rw-r--r--  1 voce voce 1234 mai 15 10:00 biblioteca.py
-rw-r--r--  1 voce voce  512 mai 15 10:00 livros.json
-rw-r--r--  1 voce voce  256 mai 15 10:00 README.md
```

> **Dica (`ls -la` no Linux):** a coluna da esquerda mostra permissoes (`d` = pasta, `-` = arquivo), depois dono e tamanho.

---

## 3. Navegar entre pastas (`cd`)

| Acao | PowerShell | CMD | Linux |
|------|------------|-----|-------|
| Entrar em uma pasta | `cd <pasta>` | `cd <pasta>` | `cd <pasta>` |
| Voltar uma pasta | `cd ..` | `cd ..` | `cd ..` |
| Ir para a raiz do disco | `cd \` | `cd \` | `cd /` |
| Ir para pasta home | `cd ~` | `cd %USERPROFILE%` | `cd ~` |
| Caminho com espaco | `cd "Meus Projetos"` | `cd "Meus Projetos"` | `cd "Meus Projetos"` |

**Exemplo:**

```
PS> cd C:\projetos\brilhamais
PS> pwd
C:\projetos\brilhamais

PS> cd ..
PS> pwd
C:\projetos
```

```
$ cd /home/voce/projetos/brilhamais
$ pwd
/home/voce/projetos/brilhamais

$ cd ..
$ pwd
/home/voce/projetos
```

> **Dica:** Use `Tab` para autocompletar nomes de pastas e arquivos nos tres ambientes.

---

## 4. Criar pasta

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `mkdir <nome>` | `mkdir <nome>` | `mkdir <nome>` |
| `mkdir pasta1, pasta2` | `mkdir pasta1 & mkdir pasta2` | `mkdir pasta1 pasta2` |
| `mkdir -p a/b/c` | `mkdir a\b\c` | `mkdir -p a/b/c` |

**Exemplo:**

```
PS> mkdir meus-projetos
    Diretório: C:\Users\voce

Mode  Name
d---- meus-projetos

$ mkdir -p projetos/python/brilhamais
$ ls projetos/python/
brilhamais/
```

> **Dica:** `mkdir -p` no Linux cria todas as pastas intermediarias de uma vez (evita erro se ja existirem).

---

## 5. Criar arquivo vazio

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `New-Item <nome> -ItemType File` | `type nul > <nome>` | `touch <nome>` |
| `New-Item a.txt, b.txt -ItemType File` | `type nul > a.txt & type nul > b.txt` | `touch a.txt b.txt` |

**Exemplo:**

```
PS> New-Item notas.txt -ItemType File
    Diretório: C:\projetos

Mode   Name
-a--- notas.txt

$ touch notas.txt
$ ls
notas.txt
```

---

## 6. Ver conteudo de um arquivo

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `Get-Content <arquivo>` ou `cat <arquivo>` | `type <arquivo>` | `cat <arquivo>` |
| Ver pagina por pagina | `more <arquivo>` | `less <arquivo>` |
| Ver primeiras linhas | `Get-Content <arquivo> -TotalCount 10` | `head -n 10 <arquivo>` |
| Ver ultimas linhas | `Get-Content <arquivo> -Tail 10` | `tail -n 10 <arquivo>` |

**Exemplo:**

```
PS> cat livros.json
[
    {
        "id": 1,
        "titulo": "Biblia Sagrada",
        ...
    }
]

$ head -n 5 biblioteca.py
import json, os

ARQUIVO = "livros.json"

def limparTela():
```

---

## 7. Copiar arquivos e pastas

| Acao | PowerShell | CMD | Linux |
|------|------------|-----|-------|
| Copiar arquivo | `Copy-Item <origem> <destino>` | `copy <origem> <destino>` | `cp <origem> <destino>` |
| Copiar pasta inteira | `Copy-Item <pasta> <destino> -Recurse` | `xcopy <pasta> <destino> /e /i` | `cp -r <pasta> <destino>` |

**Exemplo:**

```
PS> Copy-Item biblioteca.py biblioteca_backup.py
PS> ls
-a--- biblioteca.py
-a--- biblioteca_backup.py

$ cp -r brilhamais brilhamais_backup
$ ls
brilhamais/  brilhamais_backup/
```

---

## 8. Mover ou renomear arquivos e pastas

| Acao | PowerShell | CMD | Linux |
|------|------------|-----|-------|
| Mover arquivo | `Move-Item <origem> <destino>` | `move <origem> <destino>` | `mv <origem> <destino>` |
| Renomear arquivo | `Rename-Item <nome> <novo-nome>` | `ren <nome> <novo-nome>` | `mv <nome> <novo-nome>` |

**Exemplo:**

```
PS> Rename-Item rascunho.py versao_final.py

$ mv rascunho.py versao_final.py
```

> **Atencao:** renomear e mover usam o mesmo comando no Linux (`mv`). Se o destino e uma pasta existente, o arquivo e movido; se nao existe, o arquivo e renomeado.

---

## 9. Deletar arquivos e pastas

> ⚠️ **Cuidado:** esses comandos nao enviam para a lixeira — o arquivo some diretamente!

| Acao | PowerShell | CMD | Linux |
|------|------------|-----|-------|
| Deletar arquivo | `Remove-Item <arquivo>` | `del <arquivo>` | `rm <arquivo>` |
| Deletar pasta vazia | `Remove-Item <pasta>` | `rmdir <pasta>` | `rmdir <pasta>` |
| Deletar pasta com conteudo | `Remove-Item <pasta> -Recurse` | `rmdir /s /q <pasta>` | `rm -rf <pasta>` |

**Exemplo:**

```
PS> Remove-Item rascunho.py
PS> Remove-Item pasta-antiga -Recurse

$ rm rascunho.py
$ rm -rf pasta-antiga/
```

> ⚠️ **`rm -rf` no Linux e `rmdir /s /q` no CMD nao tem volta. Use com cuidado.**

---

## 10. Limpar a tela do terminal

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `cls` ou `Clear-Host` | `cls` | `clear` |

---

## 11. Procurar texto dentro de arquivos

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `Select-String "<texto>" <arquivo>` | `findstr "<texto>" <arquivo>` | `grep "<texto>" <arquivo>` |
| Busca recursiva em pasta | `Get-ChildItem -Recurse -Filter *.py \| Select-String "<texto>"` | `findstr /s "<texto>" *.py` | `grep -r "<texto>" .` |

**Exemplo — encontrar onde a funcao `salvar_livros` e chamada:**

```
PS> Select-String "salvar_livros" biblioteca.py
biblioteca.py:14:def salvar_livros(livros):
biblioteca.py:27:    salvar_livros(livros)

$ grep "salvar_livros" biblioteca.py
def salvar_livros(livros):
    salvar_livros(livros)
```

---

## 12. Executar um programa Python

| PowerShell | CMD | Linux |
|------------|-----|-------|
| `python biblioteca.py` | `python biblioteca.py` | `python3 biblioteca.py` |
| Ver versao do Python | `python --version` | `python --version` | `python3 --version` |

> **Requer Python 3.10+** para o projeto Biblioteca Brilha Mais (uso de `match/case`).

> **Dica Linux:** em muitos sistemas, `python` pode apontar para Python 2. Prefira sempre `python3`.

---

## 13. Autocompletar e atalhos uteis

| Acao | Atalho |
|------|--------|
| Autocompletar nome de arquivo/pasta | `Tab` |
| Repetir ultimo comando | Seta `↑` |
| Cancelar comando em execucao | `Ctrl + C` |
| Limpar linha atual | `Ctrl + U` (Linux) |
| Historico de comandos | `history` (Linux/PS) / `doskey /history` (CMD) |

---

## Resumo rapido — cola de bolso

```
┌──────────────────┬───────────────────────────┬───────────────────────────┬──────────────────────────┐
│ Acao             │ PowerShell                │ CMD                       │ Linux                    │
├──────────────────┼───────────────────────────┼───────────────────────────┼──────────────────────────┤
│ Onde estou?      │ pwd                       │ cd                        │ pwd                      │
│ Listar           │ ls                        │ dir                       │ ls                       │
│ Entrar em pasta  │ cd <pasta>                │ cd <pasta>                │ cd <pasta>               │
│ Voltar           │ cd ..                     │ cd ..                     │ cd ..                    │
│ Criar pasta      │ mkdir <nome>              │ mkdir <nome>              │ mkdir <nome>             │
│ Criar arquivo    │ New-Item <nome> -ItemType File │ type nul > <nome>    │ touch <nome>             │
│ Ver arquivo      │ cat <arquivo>             │ type <arquivo>            │ cat <arquivo>            │
│ Copiar           │ Copy-Item orig dest       │ copy orig dest            │ cp orig dest             │
│ Mover/Renomear   │ Move-Item orig dest       │ move orig dest            │ mv orig dest             │
│ Deletar arquivo  │ Remove-Item <arquivo>     │ del <arquivo>             │ rm <arquivo>             │
│ Deletar pasta    │ Remove-Item <pasta> -Recurse │ rmdir /s /q <pasta>    │ rm -rf <pasta>           │
│ Limpar tela      │ cls                       │ cls                       │ clear                    │
│ Buscar texto     │ Select-String "x" arq     │ findstr "x" arq           │ grep "x" arq             │
│ Rodar Python     │ python script.py          │ python script.py          │ python3 script.py        │
└──────────────────┴───────────────────────────┴───────────────────────────┴──────────────────────────┘
```
