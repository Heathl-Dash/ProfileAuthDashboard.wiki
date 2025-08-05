# EndPoints de NutriDash

## Habits (Hábitos)
Endpoints para gerenciar os hábitos de um usuário.

`GET /habits/`

Retorna uma lista de hábitos do usuário.

- **Descrição:** Lista todos os hábitos criados pelo usuário. É possível filtrar por hábitos positivos, negativos ou ambos.

- **Parâmetros de Query:**

  - skip (opcional, int): Número de itens a pular. Padrão: 0.

  - limit (opcional, int): Número máximo de itens a retornar. Padrão: 100.

  - positive (opcional, bool): Filtra por hábitos positivos.

  - negative (opcional, bool): Filtra por hábitos negativos.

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


`POST /habits/`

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


`GET /habits/{habit_id}`

Obtém um hábito específico por ID.

- **Descrição:** Busca um único hábito pelo seu ID. O hábito deve pertencer ao usuário logado.

- **Parâmetros de Caminho:**

  - habit_id (int): O ID do hábito.

  - Saída (200 OK):

  - Retorna o objeto HabitRead do hábito encontrado.

**Erros:**

404 Not Found: Se o hábito não for encontrado ou não pertencer ao usuário.

`PATCH /habits/{habit_id}`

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

404 Not Found: Se o hábito não for encontrado ou não pertencer ao usuário.

`DELETE /habits/{habit_id}`

Deleta um hábito por ID.

- **Descrição:** Remove um hábito do banco de dados. O hábito deve pertencer ao usuário logado.

- **Parâmetros de Caminho:**

- habit_id (int): O ID do hábito a ser deletado.

Saída (204 No Content):

Retorna uma resposta vazia.

**Erros:**

404 Not Found: Se o hábito não for encontrado ou não pertencer ao usuário.

`PATCH /habits/{habit_id}/add-positive-counterPOST /water-goal/`

Incrementa o contador positivo de um hábito.

- **Descrição:** Aumenta o contador positive_count de um hábito.

- **Parâmetros de Caminho:**

  - habit_id (int): O ID do hábito.

Saída (200 OK):

Retorna o objeto HabitRead do hábito com o contador atualizado.

**Erros:**

400 Bad Request: Se o hábito não estiver marcado como positivo ou misto.

404 Not Found: Se o hábito não for encontrado ou não pertencer ao usuário.

`PATCH /habits/{habit_id}/add-negative-counter`

Incrementa o contador negativo de um hábito.

- **Descrição:** Aumenta o contador negative_count de um hábito.

- **Parâmetros de Caminho:**

   - habit_id (int): O ID do hábito.

Saída (200 OK):

Retorna o objeto HabitRead do hábito com o contador atualizado.

**Erros:**

400 Bad Request: Se o hábito não estiver marcado como negativo ou misto.

404 Not Found: Se o hábito não for encontrado ou não pertencer ao usuário.

## To-Dos (Tarefas)
Endpoints para gerenciar listas de tarefas.

`GET /todos/`

Lista todas as tarefas do usuário.

- **Descrição:** Retorna uma lista de todas as tarefas de um usuário, com opções de paginação.

- **Parâmetros de Query:**

  - skip (opcional, int): Número de itens a pular. Padrão: 0.

  - limit (opcional, int): Número máximo de itens a retornar. Padrão: 100.

Saída (200 OK):

Retorna uma lista de objetos ToDoRead.

`GET /todos/history`

Lista o histórico de tarefas concluídas.

- **Descrição:** Retorna um histórico das tarefas que foram marcadas como concluídas pelo usuário.

Saída (200 OK):

Retorna uma lista de objetos TodoHistoryRead.

`GET /todos/{todo_id}`

Obtém uma tarefa específica por ID.

- **Descrição:** Busca uma tarefa pelo seu ID. A tarefa deve pertencer ao usuário logado.

- **Parâmetros de Caminho:**

  - todo_id (int): O ID da tarefa.

Saída (200 OK):

Retorna o objeto ToDoRead da tarefa.

**Erros:**

404 Not Found: Se a tarefa não for encontrada ou não pertencer ao usuário.

`POST /todos`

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

`PATCH /todos/{todo_id}`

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

404 Not Found: Se a tarefa não for encontrada ou não pertencer ao usuário.

`DELETE /todos/{todo_id`

Deleta uma tarefa por ID.

- **Descrição:** Remove uma tarefa do banco de dados.

- **Parâmetros de Caminho:**

  - todo_id (int): O ID da tarefa a ser deletada.

Saída (204 No Content):

Retorna uma resposta vazia.

**Erros:**

404 Not Found: Se a tarefa não for encontrada ou não pertencer ao usuário.

`PATCH /todos/{todo_id}/done-toggle`
Alterna o status de conclusão de uma tarefa.

- **Descrição:** Marca a tarefa como concluída ou a desmarca, criando ou deletando um registro no histórico de conclusões.

- **Parâmetros de Caminho:**

  - todo_id (int): O ID da tarefa.

Saída (200 OK):

Retorna o objeto ToDoRead com o status done atualizado.

**Erros:**

404 Not Found: Se a tarefa não for encontrada ou não pertencer ao usuário.

## Water Goal (Meta de Água)
Endpoints para gerenciar a meta diária de consumo de água.

`GET /water-goal/`
Obtém a meta de água do usuário.

- **Descrição:** Retorna a meta diária de consumo de água do usuário, incluindo as garrafas cadastradas.

Saída (201 Created):

Retorna o objeto WaterGoalRead da meta de água.

**Erros:**

404 Not Found: Se o usuário não tiver uma meta de água cadastrada.

`POST /water-goal`

Cria uma meta de água.

- **Descrição:** Cria uma nova meta de consumo de água para o usuário.

- **Entrada (Corpo da Requisição):**

Um objeto WaterGoalCreate. O peso é opcional e pode ser usado para calcular a meta.

JSON

```
{
  "ml_drinked": 0,
  "weight": 70.5
}
```
Saída (201 Created):

Retorna o objeto WaterGoalRead da meta criada.

`PATCH /water-goal/`

Atualiza a meta de água.

- **Descrição:** Atualiza a meta de consumo de água do usuário.

- **Entrada (Corpo da Requisição):**

Um objeto WaterGoalUpdate. Os campos são opcionais.

JSON

```
{
  "ml_goal": 2500,
  "ml_drinked": 500
}
```
Saída (201 Created):

Retorna o objeto WaterGoalRead da meta atualizada.

**Erros:**

404 Not Found: Se o usuário não tiver uma meta de água.

`DELETE /water-goal/`

Deleta a meta de água do usuário.

- **Descrição:** Remove a meta de água e todas as garrafas e registros de ingestão associados.

Saída (204 No Content):

Retorna uma resposta vazia.

**Erros:**

404 Not Found: Se o usuário não tiver uma meta de água.

## Water Intakes (Ingestão de Água)
Endpoints para registrar o consumo de água.

`POST /water-goal/intakes/`
Registra uma nova ingestão de água.

- **Descrição:** Adiciona um novo registro de ingestão de água, incrementando o total de ml_drinked na meta do usuário.

- **Entrada (Corpo da Requisição):**

Um objeto WaterIntakeCreate.

JSON

```
{
  "water_goal_id": 1,
  "ml": 250
}
```
Saída (200 OK):

Retorna o objeto WaterIntakeRead do registro criado.

`GET /water-goal/intakes`
Lista o resumo da ingestão de água por semana.

- **Descrição:** Retorna a soma total de água consumida por dia em uma semana.

- **Parâmetros de Query:**

reference (opcional, date): Uma data para servir de referência para a semana. Padrão: a data atual.

Saída (200 OK):

Retorna uma lista de objetos WaterIntakeSummary.

JSON

```

[
  {
    "date": "2025-08-01",
    "total_ml": 1500
  },
  {
    "date": "2025-08-02",
    "total_ml": 2000
  }
]
```

## Water Bottles (Garrafas de Água)
Endpoints para gerenciar as garrafas de água.

`GET /water-bottles/`
Lista todas as garrafas do usuário.

- **Descrição:** Retorna uma lista de todas as garrafas de água cadastradas pelo usuário.

Saída (200 OK):

Retorna uma lista de objetos WaterBottleRead.

`GET /water-bottles/{water_bottle_id}`
Obtém uma garrafa específica por ID.

- **Descrição:** Busca uma garrafa pelo se- u ID.

- **Parâmetros de Caminho:**

  - water_bottle_id (int): O ID da garrafa.

Saída (200 OK):

Retorna o objeto WaterBottleRead da garrafa encontrada.

**Erros:**

404 Not Found: Se a garrafa não for encontrada ou não pertencer ao usuário.

`POST /water-bottles/`
Cria uma nova garrafa de água.

- **Descrição:** Cria uma nova garrafa de água e a associa à meta de água do usuário.

- **Entrada (Corpo da Requisição):**

Um objeto WaterBottleCreate.

JSON

```
{
  "bottle_name": "Garrafa de 1 litro",
  "ml_bottle": 1000,
  "id_bottle_style": 2
}
```
Saída (201 Created):

Retorna o objeto WaterBottleRead da garrafa criada.

`PATCH /water-bottles/{water_bottle_id}`
Atualiza uma garrafa de água.

- **Descrição:** Atualiza os dados de uma garrafa de água existente.

**Parâmetros de Caminho:**

   - water_bottle_id (int): O ID da garrafa.

- **Entrada (Corpo da Requisição):**

Um objeto WaterBottleUpdate. Os campos são opcionais.

JSON

```
{
  "bottle_name": "Garrafa pequena",
  "ml_bottle": 500
}
```
Saída (201 Created):

Retorna o objeto WaterBottleRead da garrafa atualizada.

**Erros:**

404 Not Found: Se a garrafa não for encontrada ou não pertencer ao usuário.

`DELETE /water-bottles/{water_bottle_id}`
Deleta uma garrafa de água.

- **Descrição:** Remove uma garrafa de água por ID.

**Parâmetros de Caminho:**

  - water_bottle_id (int): O ID da garrafa.

Saída (204 No Content):

Retorna uma resposta vazia.

**Erros:**

404 Not Found: Se a garrafa não for encontrada ou não pertencer ao usuário.

## Nutrição (IA)
Endpoints que utilizam IA para fornecer informações nutricionais.

`POST /api/v1/nutri/nutrition-info-ai-request`
Obtém informações nutricionais de um alimento usando IA.

- **Descrição:** Envia o nome de um alimento para um modelo de IA (GPT-4o-mini) e recebe informações nutricionais detalhadas em formato JSON.

- **Entrada (Corpo da Requisição):**

Um objeto AskAliment.

JSON

```
{
  "aliment": "Maçã"
}
```
Saída (200 OK):

Retorna um objeto JSON com dados nutricionais, conforme a resposta do modelo de IA.

**Erros:**

502 Bad Gateway: Se a resposta do modelo não for um JSON válido.

500 Internal Server Error: Se ocorrer um erro na comunicação com a API da OpenAI.







