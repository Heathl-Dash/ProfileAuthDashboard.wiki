# Manual da API FitDash
## Requerimentos
Para o funcionamento integral da API FitDashé necessária a instalação das seguintes tecnologias:
* Python
* Docker & Docker compose
## Instalação
### Configuração .env
Crie um arquivo .env na raiz do projeto e adicione o seguinte conteúdo:
```
POSTGRES_DB=Profile_DB
POSTGRES_PASSWORD=Dashboard13%$@
POSTGRES_USER=DashboardMaster
DB_PORT=5432
DB_ENGINE=django.db.backends.postgresql
DB_HOST=profiledashboard-db
SECRETJWT=Havoc
ACCESS_TIME=60
REFRESH_TIME=10

RABBITMQ_DEFAULT_HOST=rabbitMQ-profile-events
RABBITMQ_DEFAULT_USER=rabbit_user
RABBITMQ_DEFAULT_PASS=rabbit_password
RABBITMQ_DEFAULT_VHOST=/
RABBITMQ_DEFAULT_PORT=5672
```
### Criação das networks
Para a comunicação entre os demais componentes dos sistemas, é necessário que eles fiquem conectados via networks (redes) Docker. Para isso, execute as seguintes linhas:
> só crie as networks se ainda não tiver criado
```
docker create network gateway-shared-net
docker create network rabbit-MQ-extern-network
```
### Conteinerização
Para a criação dos contêineres, execute o seguinte comando:
```
docker compose build
```
Em seguida, para ativá-los:
```
docker compose up -d
```

Para informação completa sobre, acesse o manual da wiki[Endpoints FitDashboard](https://github.com/Heathl-Dash/ProfileAuthDashboard/wiki/Endpoints-ProfileDash)