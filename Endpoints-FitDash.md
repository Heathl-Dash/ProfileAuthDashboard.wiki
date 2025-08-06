# EndPoints FitDash

## Base dos EndPoints
todos os endpoints do serviço FitDash tem como base `/api/v1/fit`, portanto os exemplos não contarão com essa parte da rota, ficando subentendido que ela a usa.
exemplo `/todo/` na realidade é `/api/v1/fit/todo/`.

## fitData
os endpoints responsáveis por disponibilizar dados de atividades físicas do usuário.

`GET /fitdata/`
Retorna uma lista contendo os dados de atividades físicas do usuario

**Descrição**: Lista todos os dados de atividades físicas do usuário, agrupados por dia.

Saída (200 OK):
JSON
```
[
{
        "id": 5,
        "steps": 20,
        "distance": "20.00",
        "burned_calories": "107.3100",
        "user_id": 8,
        "fit_date": "2025-06-30"
},
...
]
```

`GET /fitdata/week/`
Retorna uma lista contendo os dados de atividades físicas do usuário da semana anterior

**Descrição**: Lista os dados de atividades físicas do usuário, agrupados por dia, esses dados são consultados a partir de uma view materializada contendo apenas dados da semana anterior

Saída (200 OK):
JSON
```
[
{
        "id": 5,
        "steps": 20,
        "distance": "20.00",
        "burned_calories": "107.3100",
        "user_id": 8,
        "fit_date": "2025-06-30"
},
...
]
```

`POST /fitdata/`

adicionar dados de atividades físicas praticadas pelo usuário em um dia.
- **Descrição:** Cria um novo item do tipo fit data, associando ao usuario logado e a um dia, se o usuario já tiver um cadastro com o dia marcado no banco de dados é executada uma ação de update.

- **Entrada (Corpo da Requisição):**
JSON
```
{
	"steps": 20,
	"distance":20,
	"burned_calories":107.31,
	"fit_date": "2025-06-30"
}
```
Saida(201 Created)

`GET /fitdata/{fitdata_id}/`
pegar o valor especifico de um fitdata
- **Descrição:** consulta o banco de dados, buscando por um id em especifico. retorna se o objeto existir e pertencer ao usuario logado.
JSON
```
{
        "id": 5,
        "steps": 20,
        "distance": "20.00",
        "burned_calories": "107.3100",
        "user_id": 8,
        "fit_date": "2025-06-30"
}
```

Saida (200 ok)

**Erros**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`PATCH /fitdata/{fitdata_id}/`
atualiza um objeto especifico fitdata
- **Descrição:** consulta o banco de dados, atualizando os dados de um objeto fitdata, o objeto é pego pelo valor de id e atualizado se, e somente se pertencer ao usuario logado
- **Entrada (Corpo da Requisição):**
JSON
```
{
        "id": 5,
        "steps": 20,
        "distance": "20.00",
        "burned_calories": "107.3100",
        "user_id": 8,
        "fit_date": "2025-06-30"
}
```

Saída (200 ok)

**Erros**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`DELETE /fitdata/{fitdata_id}/`
deleta um objeto especifico fitdata
- **Descrição:** consulta o banco de dados, deletando um objeto fitdata, o objeto é pego pelo valor de id e é deletado se, e somente se pertencer ao usuário logado.
Saída (204 No Content)
não retorna nada

**Erros**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

## Habits
Endpoints para gerenciar os hábitos de um usuário.

`GET /habit/`

Retorna uma lista de hábitos do usuário.

- **Descrição:** Lista todos os hábitos criados pelo usuário. É possível filtrar por hábitos positivos, negativos ou ambos.

Saída (200 OK):

JSON

```
{
  "title": "Ler um livro",
  "description": "Ler 30 minutos por dia",
  "positive": true,
  "negative": false,
  "positive_count": 5,
  "negative_count": 0,
  "user_id": 1,
  "id": 1,
  "created": "2025-08-05T12:00:00"
}
```

`GET /habit/export/`

Retorna uma planilha de habitos

- **Descrição:** endpoint que retorna uma planilha com os habitos do usuário organizados

- **Parâmetros de Query:**

  - formato(opcional, str): pode ser csv ou xlsx, define qual formato de saida da planilha, a saida padrão é ".csv".


Saída (200 OK):
- A saída é um arquivo de planilha (podendo ser .csv ou .xlsx).

`POST /habit/`

Cria um novo hábito para o usuário.

- **Descrição:** Cria um novo hábito e o associa ao usuário logado.

- **Entrada (Corpo da Requisição):**

JSON
```
{
  "title": "Parar de fumar",
  "description": "Evitar cigarros",
  "positive": false,
  "negative": true
}
```
Saída (201 Created):

Retorna o objeto HabitRead do hábito criado.

**Erros**

- -400 Bad Request: o hábito deve ser positivo, negativo ou misto.

JSON

```
{
  "title": "Parar de fumar",
  "description": "Evitar cigarros",
  "positive": false,
  "negative": true,
  "positive_count": 0,
  "negative_count": 0,
  "user_id": 1,
  "id": 2,
  "created": "2025-08-05T12:05:00"
}
```


`GET /habit/{habit_id}`

Obtém um hábito específico por ID.

- **Descrição:** Busca um único hábito pelo seu ID. O hábito deve pertencer ao usuário logado.

- **Parâmetros de Caminho:**

  - habit_id (int): O ID do hábito.

  - Saída (200 OK):

  - Retorna o objeto HabitRead do hábito encontrado.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`PATCH /habit/{habit_id}`

Atualiza um hábito existente.

**Descrição**: Atualiza parcialmente os dados de um hábito.

- **Parâmetros de Caminho:**

  - habit_id (int): O ID do hábito a ser atualizado.

- **Entrada (Corpo da Requisição):**

JSON

```
{
  "title": "Parar de fumar (versão atualizada)",
  "description": "Resistir à vontade de fumar"
}
```
Saída (200 OK):

Retorna o objeto HabitRead do hábito atualizado.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`DELETE /habit/{habit_id}`

Deleta um hábito por ID.

- **Descrição:** Remove um hábito do banco de dados. O hábito deve pertencer ao usuário logado.

- **Parâmetros de Caminho:**

- habit_id (int): O ID do hábito a ser deletado.

Saída (204 No Content):

Retorna uma resposta vazia.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`PATCH /habit/{habit_id}/add-positive-counter`

Incrementa o contador positivo de um hábito.

- **Descrição:** Aumenta o contador positive_count de um hábito.

- **Parâmetros de Caminho:**

  - habit_id (int): O ID do hábito.

Saída (200 OK):

Retorna o objeto Habit do hábito com o contador atualizado.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`PATCH /habit/{habit_id}/add-negative-counter`

Incrementa o contador negativo de um hábito.

- **Descrição:** Aumenta o contador negative_count de um hábito.

- **Parâmetros de Caminho:**

   - habit_id (int): O ID do hábito.

Saída (200 OK):

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

## To-Dos (Tarefas)
Endpoints para gerenciar listas de tarefas.

`GET /todo/`

Lista todas as tarefas do usuário.

- **Descrição:** Retorna uma lista de todas as tarefas de um usuário, com opções de paginação.

Saída (200 OK):

Retorna uma lista de objetos ToDoRead.

`GET /todo/export/`

Retorna uma planilha de todos

- **Descrição:** endpoint que retorna uma planilha com os todos do usuário organizados

- **Parâmetros de Query:**

  - formato(opcional, str): pode ser csv ou xlsx, define qual formato de saida da planilha, a saida padrão é ".csv".


Saída (200 OK):
- A saída é um arquivo de planilha (podendo ser .csv ou .xlsx).

`GET /todo/{todo_id}`

Obtém uma tarefa específica por ID.


Saída (200 OK):

Retorna o objeto ToDoRead da tarefa.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`POST /todo`

Cria uma nova tarefa.

- **Descrição:** Cria uma nova tarefa e a associa ao usuário.

- **Entrada (Corpo da Requisição):**

Um objeto ToDoCreate.

JSON

```
{
  "title": "Pagar contas",
  "description": "Pagar aluguel e internet"
}
```
Saída (201 Created):

Retorna o objeto ToDoRead da tarefa criada.

`PATCH /todo/{todo_id}`

Atualiza uma tarefa existente.

- **Descrição:** Atualiza parcialmente os dados de uma tarefa.

- **Parâmetros de Caminho:**

  - todo_id (int): O ID da tarefa.

- **Entrada (Corpo da Requisição):**

Um objeto ToDoUpdate. Os campos são opcionais.

JSON

```
{
  "title": "Pagar contas (atualizado)",
  "done": true
}
```
Saída (200 OK):

Retorna o objeto ToDoRead da tarefa atualizada.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`DELETE /todo/{todo_id`

Deleta uma tarefa por ID.

- **Descrição:** Remove uma tarefa do banco de dados.

- **Parâmetros de Caminho:**

  - todo_id (int): O ID da tarefa a ser deletada.

Saída (204 No Content):

Retorna uma resposta vazia.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.

`PATCH /todo/{todo_id}/done-toggle`
Alterna o status de conclusão de uma tarefa.

- **Descrição:** Marca a tarefa como concluída ou a desmarca, criando ou deletando um registro no histórico de conclusões.

- **Parâmetros de Caminho:**

  - todo_id (int): O ID da tarefa.

Saída (200 OK):

Retorna o objeto ToDoRead com o status done atualizado.

**Erros:**

-404 Not Found: Se o hábito não for encontrado 

-403 se o hábito não pertencer ao usuário.