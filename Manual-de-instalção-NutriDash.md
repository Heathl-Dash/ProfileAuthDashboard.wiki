# Manual
## Requerimentos
Para o funcionamento integral da API é necessária a instalação das seguintes tecnologias.
* Python
* Docker & Docker compose
## Instalação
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
Essa API pode ser utilizada na porta `8001` da aplicação em seu `localhost`, tendo _swagger_ para checagem de todas as rotas disponíveis no endpoint com final `/docs`

*Link completo:*`localhost:8001/docs/`

Para manual completo dessa API acesse a página da wiki [Endpoints NutriDash](https://github.com/Heathl-Dash/ProfileAuthDashboard/wiki/EndPoints-de-NutriDash)