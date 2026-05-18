# Tickets da Disciplina — TecInfo

Este diretório contém os tickets das atividades práticas de HTML e CSS. Cada ticket descreve uma tarefa a ser implementada, seguindo o modelo utilizado em times de desenvolvimento reais (similar ao Trello ou Jira).


## Como Ler um Ticket

Cada ticket segue a mesma estrutura. Antes de começar a codificar, leia o ticket inteiro:

1. **Contexto** — entenda o que deve ser feito e por quê.
2. **Design de Referência** — veja o resultado esperado (imagem ou descrição visual).
3. **Especificação Técnica** — tabela com os elementos HTML obrigatórios e a descrição do CSS esperado.
4. **Regras de Negócio** — restrições específicas (mínimo/máximo de itens, classes obrigatórias etc.).
5. **Critérios de Aceite** — checklist que você deve marcar antes de entregar.
6. **Entrega** — instruções de como criar a branch e fazer o commit no GitHub.
7. **DoD (Definition of Done)** — o que significa "terminado" para aquela tarefa.

---

## Fluxo de Trabalho com Git

Todas as atividades devem ser entregues em uma **branch separada da `main`**.
### Passo a passo para cada atividade

```bash
# 1. Certifique-se de que está na main e atualizada
git checkout main
git pull origin main

# 2. Crie uma branch para a atividade (veja o nome exato no ticket)
git checkout -b feature/navbar-seunome

# 3. Crie o arquivo da atividade (ex.: navbar.html)
# ... escreva o código ...

# 4. Adicione e faça o commit
git add navbar.html
git commit -m "feat: implementa navbar"

# 5. Envie a branch para o GitHub
git push origin feature/navbar-seunome
```

### Padrão de nome das branches

| Atividade | Formato da branch |
|---|---|
| Navbar | `feature/navbar-seunome` |
| Banner | `feature/banner-seunome` |
| Galeria | `feature/galeria-seunome` |
| Default Page | `feature/default-page-seunome` |
| Projeto Final | `dev` ou `feature/projeto-final-seunome` |

> Substitua `seunome` pelo seu nome real (sem espaços, em minúsculas). Exemplo: `feature/navbar-joao`.
