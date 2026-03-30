# Task Tracker
Aplicação de linha de comando para gerenciamento de tarefas Desenvolvida em Ruby.
---

# 1. Visão Gereal
O Task Tracker é uma aplicação CLI (Command Line Interface) desenvolvida em Ruby para gerenciamento de tarefas. O projeto permite que usuários adicionem, atualizem, excluam e listem tarefas diretamente pelo terminal, com persistência dos dados em sqlite.

---

# 2. Comandos Disponíveis
A aplicação aceita comandos via linha de comando com a sintaxe:

```bash
ruby taskTracker.rb <comando> [argumentos]
```

Ou, caso o executável esteja no PATH:
```bash
task-cli <comando> [argumentos]
```
## 2.1 Referência de Comandos
| Comando | Argumento(s) | Descrição |
| ------- | ------------ | --------- |
| add     | < descrição > | Adicona uma nova tarefa com a Descrição fornecida |
| update | < id > <nova descrição> | Atualiza a descrição de uma tarefa existente|
| delete | < id > | Remove permanentemente uma uma tarefa pelo seu ID |
| mark-in-progress | < id > | Altera o status da tarefa para 'in-progress' |
| mark-done | < id > | altera o status da tarefa para 'done' |
| list | (sem argumento) | Lista todas as tarefas cadastradas"|
| list todo| todo | Lista somente tarefas com status 'todo' |
| list in-progress| in-progress | Lista somente tarefas com status 'in-progress' |
| list done| done | Lista somente tarefas com status 'done' |
