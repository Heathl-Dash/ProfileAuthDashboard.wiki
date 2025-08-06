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


`DELETE /fitdata/{fitdata_id}/`
deleta um objeto especifico fitdata
- **Descrição:** consulta o banco de dados, deletando um objeto fitdata, o objeto é pego pelo valor de id e é deletado se, e somente se pertencer ao usuário logado.
Saída (sem retorno)