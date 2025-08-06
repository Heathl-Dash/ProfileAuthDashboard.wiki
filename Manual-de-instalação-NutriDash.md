# Manual
## Requerimentos
Para o funcionamento integral da API é necessária a instalação das seguintes tecnologias.
* Python
* Docker & Docker compose
## Instalação
### Configuração `.env`
Cria um arquivo .env na raiz do projeto e coloque o seguinte conteúdo.
```
#Postgres:
DB_USER=postgres
DB_PASSWORD=senhasenha
DB_HOST=nutriDash_db
DB_PORT=5432
DB_NAME=nutri_dash_db
DATABASE_URL=postgresql://${DB_USER}:${DB_PASSWORD}@${DB_HOST}:${DB_PORT}/${DB_NAME}

#Open API:
OPENAI_API_KEY={CHAVE_IA}

#Criptografia:
SECRET_KEY=Havoc
ALGORITHM=HS256

#RabbitMQ
RABBITMQ_DEFAULT_HOST=rabbitMQ-profile-events
RABBITMQ_DEFAULT_USER=ProfileDashboardRabbiting
RABBITMQ_DEFAULT_PASS=DashboardRabitter14
RABBITMQ_DEFAULT_VHOST=/
RABBITMQ_DEFAULT_PORT=5672
RABBITMQ_QUEUE_NAME=user.events.nutridash
RABBITMQ_EXCHANGE_NAME=user.events
RABBITMQ_EXCHANGE_TYPE=fanout
```
> A chave de permissão para uso da _IA_ deve ser solicitada aos colaboradores, ou adicionando sua própria. Atentando para possíveis alterações no arquivo de caminho `app/api/routers/nutrition_info_ai_request.py`. 
### Criação das networks
Para a comunicação entre os demais componentes dos sistemas é necessário que eles fiquem conectados via _networks_(redes) Docker, para isso, rode as seguintes linhas. 
```
docker create network gateway-shared-net
docker create network rabbit-MQ-extern-network 
```
> OBS: Se já tiver configurado essas redes na instalção das outras API's do HealthDash, ignore essa etapa.
### Conteinerização
Para a criação dos contêineres rode o seguinte comando.
```
docker compose build
```
Em seguida para ativá-los
```
docker compose up -d
```
## Uso
Essa API pode ser utilizada na porta `8001` da aplicação em seu `localhost`, tendo _swagger_ para checagem de todas as rotas disponíveis no endpoint com final `/docs`.

*Link completo:*`localhost:8001/docs/`.

Para manual completo dessa API acesse a página da wiki [Endpoints NutriDash](https://github.com/Heathl-Dash/ProfileAuthDashboard/wiki/EndPoints-de-NutriDash).