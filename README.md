# Biblioteca Brilha Mais

Aplicativo de linha de comando (CLI) para gerenciamento de empréstimo e manutenção de livros.

## Como executar

```bash
python biblioteca.py
```

Requer **Python 3.10 ou superior** (uso de `match/case`). Não há dependências externas — apenas a biblioteca padrão do Python (`json`, `os`).

## Funcionalidades

| Opção | Função |
|-------|--------|
| 1 | Cadastrar novo livro |
| 2 | Listar todos os livros |
| 3 | Emprestar livro |
| 4 | Devolver livro |
| 5 | Excluir livro (destruir) |
| 0 | Sair |

## Estrutura do projeto

```
brilhamais/
├── biblioteca.py   # Lógica da aplicação e loop do menu
└── livros.json     # Banco de dados local (array de objetos JSON)
```

## Modelo de dados

Cada livro armazenado em `livros.json` possui os seguintes campos:

```json
{
  "id": 1,
  "titulo": "Nome do Livro",
  "autor": "Nome do Autor",
  "disponivel": true
}
```

O campo `disponivel` alterna entre `true` (disponível para empréstimo) e `false` (emprestado). O repositório já vem com 10 livros de exemplo para testar.

## Materiais da aula

- [`LABORATORIO_GIT.md`](LABORATORIO_GIT.md) — laboratório prático de Git (terminal) — versão do aluno (sem solução em Python)
- [`LABORATORIO_GIT_GABARITO.md`](LABORATORIO_GIT_GABARITO.md) — gabarito do professor com as implementações Python prontas
- [`LABORATORIO_GIT_VSCODE.md`](LABORATORIO_GIT_VSCODE.md) — laboratório prático de Git (VS Code visual)
- [`COMANDOS_BASICOS.md`](COMANDOS_BASICOS.md) — referência de comandos de terminal (PowerShell / CMD / Linux)
