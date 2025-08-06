# Manual da API ProfileDash
## Requerimentos
Para o funcionamento integral da API ProfileDash é necessária a instalação das seguintes tecnologias:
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

GOOGLE_CLIENT_ID={ID_CLIENTE_GOOGLE}
GOOGLE_CLIENT_SECRET={CHAVE_GOOGLE}

RABBITMQ_DEFAULT_HOST=rabbitMQ-profile-events
RABBITMQ_DEFAULT_USER=ProfileDashboardRabbiting
RABBITMQ_DEFAULT_PASS=DashboardRabitter14
RABBITMQ_DEFAULT_VHOST=/
RABBITMQ_DEFAULT_PORT=5672
```
> O Google clinte `ID` e secret, devem ser solicitados aos colaboradores ou adicionar um próprio.
### Criação das networks
Para a comunicação entre os demais componentes dos sistemas, é necessário que eles fiquem conectados via networks (redes) Docker. Para isso, execute as seguintes linhas:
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
# Uso
Para fazer uso da API acesse `localhost` na porta `8000`. A API possui `swagger`, para acesso utilize o enpoint de final `swagger/schema/`
*Link completo* `localhost:8000/swagger/schema/`

Para informação completa sobre, acesse o manual da wiki[Endpoints ProfileDash](https://github.com/Heathl-Dash/ProfileAuthDashboard/wiki/Endpoints-ProfileDash)